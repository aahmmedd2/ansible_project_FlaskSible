# FlaskSible

An Ansible automation project that deploys a Flask web application
with a Redis-backed visitor counter and Nginx as a reverse proxy
on an Ubuntu server.

## Project Overview

The application displays a custom welcome page with a visitor
counter that increases on every page refresh.

The entire infrastructure is configured using a single Ansible
playbook.

## Technologies

- Ansible
- Ubuntu Linux
- Python Flask
- Gunicorn
- Nginx
- Redis
- Jinja2
- Systemd

## Architecture

```mermaid
flowchart TD
    A[Browser] -->|Port 80| B[Nginx]
    B -->|Port 8000| C[Gunicorn]
    C --> D[Flask Application]
    D -->|Port 6379| E[Redis]
```

## Ansible Roles

| Role | Description |
|------|-------------|
| common | Install required packages and create the application user and group |
| database | Install and configure Redis with password authentication |
| webserver | Deploy Flask, configure Gunicorn, Systemd and Nginx |

## Requirements

- Ubuntu server
- Ansible Core 2.20.1 (tested version)
- Python 3
- SSH access
- A user with sudo privileges

## Configuration

The project uses a single Ubuntu VM for both the web server
and database server.

Update the following files according to your environment.

- `inventory/hosts` — Target server address
- `ansible.cfg` — SSH username and Ansible settings
- `group_vars/all.yml` — Application variables, ports and paths

The Redis password is generated automatically and stored
outside the project directory.

## Deployment

Run the following commands from the project directory.

### Check connectivity

```bash
ansible all -m ping
```

### Check playbook syntax

```bash
ansible-playbook playbook.yml --syntax-check
```

### Run the playbook

```bash
ansible-playbook playbook.yml
```

## Application Access

Open the following URL in a browser on the Ubuntu VM.

http://127.0.0.1

Refresh the page to increase the visitor counter.

## Health Check

```bash
curl http://127.0.0.1/health
```

Expected response

```json
{
  "redis": "ok"
}
```

## Idempotency

Running the playbook a second consecutive time produces
the following result on the tested environment.

```text
ok=26 changed=0 unreachable=0 failed=0
```

## Author

Ahmed Mostafa