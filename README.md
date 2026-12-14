# Ansible Project

An Ansible automation repository for configuring, patching, and deploying applications to Ubuntu/Debian servers across development and production environments.

## Repository Structure

```text
ansible-project/
├── index.html                                  # Static webpage deployed by deploy-webpage.yml
├── inventories/
│   ├── dev_inv                                 # Development server inventory
│   └── prod_inv                                # Production server inventory
├── playbooks/
│   ├── deploy-django-app.yml                   # Installs Docker/Compose v2 and deploys Django Notes App
│   ├── deploy-webpage.yml                      # Installs Nginx and deploys index.html
│   ├── install-nginx.yml                       # Installs, starts, and enables Nginx
│   ├── install-packages-by-os.yml              # Conditionally installs Docker and AWS CLI on Debian/Ubuntu
│   ├── patch-server.yml                        # Runs apt dist-upgrade and reboots Ubuntu servers
│   └── show-date.yml                           # Prints the current system date on target hosts
└── README.md
```

## How It Works

1. **Control Node to Managed Nodes**: Ansible runs from your control machine and connects to the target EC2/Ubuntu servers over SSH—no agent installation is required on the target servers.
2. **Inventories (`inventories/`)**:
   - `dev_inv` and `prod_inv` define the `[servers]` host group (`dev_1` and `prod_1`) along with shared connection variables under `[servers:vars]`:
     - `ansible_python_interpreter=/usr/bin/python3`
     - `ansible_user=ubuntu`
     - `ansible_ssh_private_key_file=/home/ubuntu/.ssh/ansible-all-access-key.pem`
   - Choosing `-i inventories/dev_inv` or `-i inventories/prod_inv` determines which environment a playbook targets.
3. **Playbooks (`playbooks/`)**: Each YAML file automates a specific operational or deployment workflow using Ansible modules (`apt`, `service`, `copy`, `git`, `reboot`, `command`) and privilege escalation (`become: yes`) where root access is needed.

## Playbooks Overview

| Playbook | Target Group | Privilege Escalation | What It Does |
| :--- | :--- | :--- | :--- |
| `playbooks/show-date.yml` | `servers` | No | Executes the `date` command on managed hosts to verify execution and system time. |
| `playbooks/install-nginx.yml` | `servers` | Yes | Installs the latest `nginx` package, starts the service, and enables it on boot. |
| `playbooks/install-packages-by-os.yml` | `servers` | Yes | Installs `docker.io` and conditionally installs `awscli` when `ansible_distribution` is `Debian` or `Ubuntu`. |
| `playbooks/deploy-webpage.yml` | `servers` | Yes | Installs and starts `nginx`, then copies `index.html` to `/var/www/html`. |
| `playbooks/deploy-django-app.yml` | `Servers` | Yes | Adds Docker's official GPG key and APT repository, installs Docker Engine & Docker Compose v2, starts Docker, clones the `django-notes-app` repository into `/var/www/django-notes-app`, builds and starts containers with `docker compose up -d --build`, and verifies running containers with `docker ps`. |
| `playbooks/patch-server.yml` | `servers` | Yes | Updates the APT cache, performs a `dist` upgrade, and reboots the server on `Ubuntu` hosts. |

## Prerequisites

- **Ansible** installed on your control node.
- **SSH key** matching the target servers, placed at `/home/ubuntu/.ssh/ansible-all-access-key.pem` (or updated in `inventories/dev_inv` and `inventories/prod_inv`) with `chmod 400` permissions.
- **Target servers** running Ubuntu/Debian with Python 3 installed and passwordless `sudo` enabled for the `ubuntu` user.

## Usage

### 1. Test Inventory Connectivity

Verify that Ansible can reach your servers over SSH:

```bash
# Development
ansible -i inventories/dev_inv servers -m ping

# Production
ansible -i inventories/prod_inv servers -m ping
```

### 2. Run a Playbook

Pass the target inventory with `-i` and the desired playbook path:

```bash
# Check date on dev servers
ansible-playbook -i inventories/dev_inv playbooks/show-date.yml

# Install Nginx on dev servers
ansible-playbook -i inventories/dev_inv playbooks/install-nginx.yml

# Install Docker & AWS CLI based on OS
ansible-playbook -i inventories/dev_inv playbooks/install-packages-by-os.yml

# Deploy the static webpage
ansible-playbook -i inventories/dev_inv playbooks/deploy-webpage.yml

# Deploy the Django Notes application with Docker Compose v2
ansible-playbook -i inventories/dev_inv playbooks/deploy-django-app.yml

# Apply security patches and reboot (use with caution in production)
ansible-playbook -i inventories/prod_inv playbooks/patch-server.yml
```

### 3. Dry Run (Check Mode)

Preview changes without modifying the target servers:

```bash
ansible-playbook -i inventories/dev_inv playbooks/install-nginx.yml --check
```

## Notes

- **Inventory Configuration**: Before running against your own infrastructure, update `ansible_host` and `ansible_ssh_private_key_file` in `inventories/dev_inv` and `inventories/prod_inv`.
- **Host Group Case Sensitivity**: `playbooks/deploy-django-app.yml` sets `hosts: Servers` (uppercase `S`), while `inventories/dev_inv` and `inventories/prod_inv` define `[servers]` (lowercase `s`). Update `hosts` to `servers` (or add a `[Servers]` group) before executing that playbook.
- **Webpage Source Path**: `playbooks/deploy-webpage.yml` specifies `src: index.html`, while `index.html` resides at the repository root. If Ansible looks relative to the `playbooks/` directory, update `src` to `../index.html` or run accordingly.
