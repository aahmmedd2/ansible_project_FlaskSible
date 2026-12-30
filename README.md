# FlaskSible

FlaskSible deploys a Flask visitor counter on two Ubuntu servers with one Ansible playbook. The web server runs Nginx and Gunicorn. Flask stores the visit count in Redis on a separate database server.

## Architecture

```mermaid
flowchart TD
    ctl["Ansible controller"] -->|"SSH 22"| web
    ctl -->|"SSH 22"| db
    browser["Browser"] -->|"HTTP 80"| nginx

    subgraph web["Web server"]
        nginx["Nginx"] -->|"127.0.0.1:8000"| gunicorn["Gunicorn"]
        gunicorn -->|"WSGI"| flask["Flask"]
    end

    subgraph db["Database server"]
        redis["Redis"]
    end

    flask -->|"Private network, TCP 6379"| redis
```

| Inventory host | Lab address | Ansible roles |
| --- | --- | --- |
| `web` | `192.168.252.2` | `common`, `webserver` |
| `db` | `192.168.252.3` | `common`, `database` |

The controller runs Ansible Core 2.20.1. Both managed servers run Ubuntu 26.04 LTS in Multipass.

## Setup

1. Set both private IPs in [inventory/hosts](inventory/hosts). Keep the alias `db` because [group_vars/all.yml](group_vars/all.yml) reads the Redis address from `hostvars['db']['ansible_host']`.

2. Set the SSH user and private key path in [ansible.cfg](ansible.cfg). The lab uses `ubuntu` and `~/.ssh/flasksible`. Verify both SSH host keys and ensure the user can run sudo. Use `-K` when running the playbook if sudo requires a password.

3. Ensure Python 3 is installed on both hosts and the web server can reach the database on port 6379 over the private network. Keep Redis off the public internet.

4. Customize the page text, ports and paths in [group_vars/all.yml](group_vars/all.yml). Ansible generates the Redis password on the controller and reuses it from `~/.ansible/redis_flask_pass`. Keep that file and the SSH private key outside the repository.

## Deploy

Run these commands on the controller from the repository root.

```bash
ansible all -m ping
ansible-playbook playbook.yml --list-hosts
ansible-playbook playbook.yml
```

The `common` role installs utilities and creates the application account on both hosts.

The `database` role configures Redis on `db`.

The `webserver` role deploys Flask, the systemd service and Nginx on `web`, then checks that Flask can reach Redis.

## Verify

Open [the visitor counter](http://192.168.252.2/) from a machine that can reach the web server.

Replace the example IP if your inventory differs.

Each refresh sends a new `GET /` request and increments the Redis key `flasksible:visits`.

Check Redis connectivity through Nginx without incrementing the counter.

```bash
curl -fsS http://192.168.252.2/health
```

Expected response

```json
{
  "redis": "ok"
}
```

## Idempotency

To check idempotency, run the playbook again immediately.

```bash
ansible-playbook playbook.yml
```

With unchanged configuration and a valid package cache, expect the following result for both hosts.

```text
changed=0
unreachable=0
failed=0
```

## Author

Ahmed Mostafa