# Barista Cafe | AWS Jenkins Docker CI/CD

A static website deployment lab using three Ubuntu 24.04 EC2 instances, GitHub webhooks, Jenkins Freestyle and Multi-configuration jobs, Docker and Apache2.

## Architecture

```mermaid
flowchart TD
 D[Developer EC2] -->|Git push| G[GitHub]
 G -->|Webhook| J[Jenkins controller EC2]
 J --> M[Built-in node: Docker / Apache]
 J -->|Agent connection| S[Slave EC2: Docker / Apache]
```

## Implementation
- Freestyle job deploys on the built-in node.
- Multi-configuration job deploys on built-in and slave nodes.
- GitHub push events trigger checkout, image rebuild and container replacement.
- Image: `webserver-image`; container: `container1`; host port: `5000`.

## Repository setup
Place these files alongside the original Barista Cafe `index.html`, CSS, JavaScript and images in the website root. See [SETUP.md](SETUP.md) for configuration. The template is not bundled; see [CREDITS.md](CREDITS.md).

## Jenkins build commands
```bash
sudo docker rm -f container1 || true
sudo docker build -t webserver-image .
sudo docker run -itd --name container1 -p 5000:80 webserver-image
```

## Verification
Access `http://<master-public-ip>:5000` and `http://<slave-public-ip>:5000`. Edit `index.html`, commit and push to `master`, then verify automatic builds and updated pages. Add your actual screenshots to `screenshots/`.

## Scope
Container replacement may cause brief downtime. No deployment results are claimed until verified on the actual servers.
