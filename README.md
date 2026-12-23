# AI DevOps Lab

My hands-on notes and labs from a DevOps course, organised by topic.

## Contents

| Folder | What's inside |
|--------|---------------|
| [Linux](./Linux/README.md) | Users, permissions, processes, ports, Nginx, disk and load commands |
| [AWS](./AWS/README.md) | IAM, EC2, EBS, Elastic IP, Security Groups, ELB, Auto Scaling |
| [git](./git/README.md) | SSH keys, clone/pull/push, branching |
| [docker](./docker/README.md) | Images, containers, networks, volumes, Dockerfile, Compose, YAML |
| [kubernetes](./kubernetes/README.md) | minikube, kubeadm, kubctl, volumes, imperative and Declarative approach|
| Azure | Coming soon |
| Google-Cloud | Coming soon |

## Quick Reference

| Need | Command |
|------|---------|
| Connect to EC2 | `ssh -i key.pem ubuntu@<ip>` |
| Fix key permissions | `chmod 400 key.pem` |
| Show listening ports | `ss -tulnp` |
| Run container | `docker run -d -p 8080:80 --name web nginx` |
| Shell into container | `docker exec -it web bash` |
| Build image | `docker build -t name:tag .` |
| Start Compose app | `docker compose up -d` |

## Learning path

Linux → AWS → Git → Docker → Docker Compose / YAML → CI/CD (GitHub Actions)
