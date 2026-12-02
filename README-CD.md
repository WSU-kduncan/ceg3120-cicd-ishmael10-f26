# Project 7 - CD

## Part 4 - Project Description & Diagram

### Continuous Deployment Project Overview

Project Goal:
The goal of this project is to automatically deploy my containerized site from Project 6 onto an AWS EC2 server. When I push a new version tag, GitHub Actions builds and pushes the image to DockerHub, and then a GitHub webhook pings my EC2 instance to pull and restart the container.

Tools Used:
- AWS EC2: Runs the Ubuntu 26.04 LTS server (`100.58.13.17`) hosting Docker and the webhook listener.
- Docker: Pulls `kangleos/ceg3120-project6:latest` from DockerHub and runs the Apache container on port 80.
- Bash (`refresh.sh`): Stops/removes the old container, pulls `latest`, and starts a new detached container.
- adnanh's `webhook` & `systemd`: Listens on port `9000` for GitHub payloads, checks the HMAC signature and workflow status, and runs `refresh.sh`. `systemd` keeps it running in the background and on reboot.
- GitHub Webhooks: Sends a JSON payload to my EC2 server once the GitHub Action finishes.
- DockerHub: Hosts the `kangleos/ceg3120-project6` image so EC2 can pull updates.

Continuous Deployment Diagram:

```mermaid
flowchart LR
    subgraph GH["GitHub (WSU-kduncan/ceg3120-cicd-ishmael10-f26)"]
        A["Push semver tag (v1.2.0)"] --> B["GitHub Actions builds image"]
        B --> C["Workflow completes with success"]
        C --> D["GitHub Webhook sends workflow_run POST"]
    end

    subgraph DH["DockerHub (kangleos/ceg3120-project6)"]
        B --> E["New latest image pushed to registry"]
    end

    subgraph AWS["AWS EC2 Instance (100.58.13.17)"]
        D --> F["webhook service on port 9000"]
        F --> G["Validates X-Hub-Signature-256 & rules"]
        G --> H["Runs deployment/refresh.sh"]
        H --> I["Stops/removes old container & pulls latest"]
        E --> I
        I --> J["Starts new detached container on port 80"]
    end
```

What is Not Working:
Everything required is working.

---

## Part 1 - Script a Refresh

### EC2 Instance Details
- AMI: Ubuntu Server 26.04 LTS (HVM), SSD Volume Type (`ami-02fffd5f990bcc920`, 64-bit x86)
- Instance Type: `t2.medium` (2 vCPU, 4 GiB RAM)
- Volume Size: `30 GiB` `gp3` root volume
- Elastic IP: `100.58.13.17`
- Security Group Inbound Rules:
  - SSH (TCP 22): My IP (`130.108.104.21/32`) and WSU IP block (`130.108.0.0/16`)
  - HTTP (TCP 80): Anywhere (`0.0.0.0/0`)
  - Custom TCP (Port 9000): My IP (`130.108.104.21/32`) and GitHub's webhook IP ranges from `https://api.github.com/meta` (`hooks` list)
- Security Group Justification: SSH is locked to my IP and WSU so random people can't try to SSH in. Port 80 is open to `0.0.0.0/0` so anyone can view the site. Port 9000 only allows GitHub's webhook IPs (plus my IP for testing) so random people can't hit my webhook endpoint.

![Instance and Security Group](images/ec2-sg.png)
Shows the EC2 instance running with the Elastic IP and the inbound security group rules including port 9000.

### Docker Setup on EC2 (Ubuntu 26.04 LTS)
Update `apt`, install `docker.io`, and add `ubuntu` to the docker group so I don't need `sudo`:
```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker ubuntu
newgrp docker
```
Installing `docker.io` on Ubuntu pulls in the dependencies automatically (`containerd`, `runc`, etc.).

To check that Docker is installed and works without `sudo`:
```bash
docker --version
docker ps
```

![Docker on EC2](images/ec2-docker.png)
Shows Docker 29.1.3 installed on EC2 and `docker ps` running without `sudo`.

### Testing on EC2 Instance
Pull the image from DockerHub and run it on port 80:
```bash
docker pull kangleos/ceg3120-project6:latest
docker run -d -p 80:80 --name site kangleos/ceg3120-project6:latest
```
- `-it` vs `-d`: `-it` attaches your terminal to the container so it stops when you exit SSH. `-d` runs it in the background so it stays up after you log out, which is what I'd recommend once testing is done.
- Verification: Run `docker ps` to see `site` up on `0.0.0.0:80->80/tcp`, then open `http://100.58.13.17` in a browser to make sure the page loads.

![Site from Image](images/ec2-site.png)
Shows the container running on port 80 and the site loading at `http://100.58.13.17`.

### Scripting Container Application Refresh
- Refresh Script: [`deployment/refresh.sh`](deployment/refresh.sh)

The script sets `IMAGE="kangleos/ceg3120-project6:latest"` and `CONTAINER="site"`. It stops and removes the old container (`|| true` so it doesn't fail if nothing's running), pulls `latest`, and starts a new detached container with `--restart always` on port 80.

To test it, I ran `chmod +x ~/deployment/refresh.sh`, checked `docker ps`, ran `~/deployment/refresh.sh`, and ran `docker ps` again to verify the container ID changed.

![Refresh Script](images/refresh-script.png)
Shows `docker ps` before and after running `refresh.sh`, swapping container `117e83186428` for `e7cbbfa2fbdf`.

![Restart Behavior](images/restart-behavior.png)
Shows the restart policy is `always` via `docker inspect`, and `uptime` + `docker ps` after a reboot proves the container came back on its own.

---

## Part 2 - Listen

### Configuring a `webhook` Listener on EC2
- Hook Definition File: [`deployment/hooks.json`](deployment/hooks.json)

Install `webhook` and check the version:
```bash
sudo apt install -y webhook
webhook -version
```

Summary of `hooks.json`:
Defines one hook (`redeploy-site`) that runs `/home/ubuntu/deployment/refresh.sh` from `/home/ubuntu/deployment`. The `trigger-rule` checks three things with an `and` block:
1. `X-Hub-Signature-256` matches the HMAC-SHA256 hash using my shared secret.
2. `action` in the payload is `completed`.
3. `workflow_run.conclusion` in the payload is `success`.

To make sure it loaded, I ran `webhook -hooks /home/ubuntu/deployment/hooks.json -verbose` and checked for `loaded: redeploy-site`. Once it's running as a service, I check logs with `sudo journalctl -u webhook -n 20 --no-pager` and check `docker ps` to see if the `CONTAINER ID` and `CREATED` time changed.

![Hook Loaded](images/hook-loaded.png)
Shows `webhook` loading `/home/ubuntu/deployment/hooks.json` and serving `redeploy-site` on port 9000.

### Configuring a `webhook` Service on EC2
- Service File: [`deployment/webhook.service`](deployment/webhook.service)

Summary of `webhook.service`:
Located at `/etc/systemd/system/webhook.service`. It waits for `network.target` and `docker.service`, runs as `ubuntu`, starts `/usr/bin/webhook -hooks /home/ubuntu/deployment/hooks.json -verbose`, and sets `Restart=always`.

Enable and start it:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now webhook
```
Verify with `systemctl status webhook` (`active (running)` and `enabled`) and `sudo journalctl -u webhook` to see it catching payloads and running `refresh.sh`.

![Webhook Service](images/webhook-service.png)
Shows `webhook.service` is `active (running)` and `enabled` after rebooting EC2.

---

## Part 3 - Send a Payload

### Configuring a GitHub Webhook
In the repo under Settings > Webhooks > Add webhook:
- Payload URL: `http://100.58.13.17:9000/hooks/redeploy-site`
- Content type: `application/json`
- Secret: same secret from `hooks.json`
- Events: individual events -> unchecked Pushes, checked only Workflow runs

Why `workflow_run` instead of `push`:
`push` fires right when I push a tag, before GitHub Actions even finishes building and pushing the new image to DockerHub, so EC2 would just pull the old `latest`. Using `workflow_run` with `completed` + `success` makes sure the new image is actually on DockerHub first.

Verifying delivery and sender validation:
I checked Recent Deliveries in GitHub for a green `200` and matched it with `sudo journalctl -u webhook` on EC2. To make sure only GitHub can trigger it, I sent an unsigned `curl` POST from my Mac to `http://100.58.13.17:9000/hooks/redeploy-site`. Without `X-Hub-Signature-256`, `webhook` rejected it and the container ID didn't change.

![Payload Delivery](images/payload-delivery.png)
Shows the green `200` delivery in GitHub Recent Deliveries and the matching `webhook` log running `refresh.sh`.

![Negative Test](images/negative-test.png)
Shows the unsigned `curl` POST failing the trigger rules while the `docker ps` container ID (`e7cbbfa2fbdf`) stayed the same.

![End to End](images/end-to-end.png)
Shows `docker ps` before and after pushing a new tag (container changed to `706eb3255b1e`) and the updated site live at `http://100.58.13.17` without logging into EC2.

### GitHub Webhooks vs. DockerHub Webhooks
| Feature | GitHub Webhooks (`workflow_run`) | DockerHub Webhooks |
| :--- | :--- | :--- |
| Event & Timing | Fires when a GitHub Actions workflow changes state; filtering to `completed` + `success` triggers right after the new image is pushed. | Fires directly when a new image tag is pushed to DockerHub. |
| Sender Verification | Uses an HMAC-SHA256 signature in `X-Hub-Signature-256` with a shared secret so EC2 can verify it came from GitHub. | No shared-secret HMAC signature header, just a `callback_url`, making it harder to verify the sender. |

Which I would use and why:
I'd use GitHub Webhooks because I can verify every request with a shared-secret HMAC signature and lock port 9000 down to GitHub's IP ranges, while `workflow_run` still waits until the new image is on DockerHub.

---

## Resources

- [adnanh's `webhook` Hook Rules](https://github.com/adnanh/webhook/blob/master/docs/Hook-Rules.md) - Used for the `payload-hmac-sha256` and `workflow_run` rules in `hooks.json`.
- [GitHub Docs - Validating Webhook Deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries) - Used to check the `X-Hub-Signature-256` header format.
- [GitHub Docs - Webhook Events and Payloads](https://docs.github.com/en/webhooks/webhook-events-and-payloads) - Used to look up the `workflow_run` payload fields.
- [Docker Docs - DockerHub Webhooks](https://docs.docker.com/docker-hub/repos/manage/webhooks/) - Used to compare DockerHub webhooks with GitHub webhooks.
- [Linux Handbook - Creating systemd Services](https://linuxhandbook.com/create-systemd-services/) - Used to format `webhook.service`.
- Google Gemini: Used for help setting up EC2, Docker, `webhook`, and `systemd`, checking `hooks.json`, and structuring the Mermaid diagram and README. Prompt used: *"take me step by step one more time think it through"*.