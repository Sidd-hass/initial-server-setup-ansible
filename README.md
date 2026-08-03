# Initial Server Setup with Ansible

This repository contains a set of Ansible playbooks and roles for preparing a Linux server with common baseline configuration tasks. It is designed to automate:

- connectivity validation
- data disk provisioning and mounting
- Linux user and SSH access setup
- Docker installation and basic configuration
- Linux audit logging configuration

The project is organized around reusable roles, each responsible for one area of system configuration.

## Project overview

The repository uses Ansible to apply configuration changes in a repeatable way. The main entry points are the playbooks in the playbooks directory. Each playbook calls one or more roles from the roles directory.

### Main components

- ansible.cfg: global Ansible settings
- inventory/hosts.ini: inventory definition for target hosts
- inventory/group_vars/all.yml: shared variables such as users and SSH keys
- playbooks/: top-level playbooks for each setup stage
- roles/: modular configuration units for disk, users, Docker, and auditing

## Prerequisites

Before running the playbooks, make sure the following are available:

- Ansible installed on the control machine
- SSH access to the target host(s)
- Sudo privileges on the target server(s)
- The required Ansible collections installed

Install required collections if needed:

```bash
ansible-galaxy collection install ansible.posix community.general
```

## Repository structure

```text
.
├── ansible.cfg
├── inventory/
│   ├── hosts.ini
│   └── group_vars/
│       └── all.yml
├── playbooks/
│   ├── 01-test-connect.yml
│   ├── 02-disk.yml
│   ├── 03-users.yml
│   ├── 04-docker.yml
│   └── 05-audit.yml
└── roles/
    ├── audit/
    ├── disk/
    ├── docker/
    └── users/
```

## How the project works

Ansible reads the inventory and applies playbooks to the selected hosts. Each playbook uses one or more roles, and each role contains tasks, defaults, templates, and handlers.

### Execution flow

1. The control machine reads the inventory from inventory/hosts.ini.
2. Ansible loads variables from inventory/group_vars/all.yml and role defaults.
3. The selected playbook runs the relevant role tasks on the target host(s).
4. Results are printed in the terminal and any configured services are started or restarted.

## Inventory and variables

### Inventory file

The inventory file is located at inventory/hosts.ini. It currently defines a local host entry:

```ini
[local]
localhost ansible_connection=local
```

This means the disk playbook is configured to run against the local machine by default.

### Shared variables

The file inventory/group_vars/all.yml contains shared variables such as:

- project_dir: the project path used for readonly access rules
- readonly_group: the Linux group that should receive readonly access
- users: a list of users, including sudo status and public SSH keys

Update this file before applying the users role.

## Playbooks and what they do

### 1. Test connection

Playbook: playbooks/01-test-connect.yml

Purpose:
- verifies the target host is reachable
- runs a simple ping test
- prints the hostname of the remote machine

Run:

```bash
ansible-playbook playbooks/01-test-connect.yml
```

### 2. Configure data disk

Playbook: playbooks/02-disk.yml

Purpose:
- prepares a block device as a filesystem
- creates a mount point
- mounts the disk and updates /etc/fstab
- adjusts reserved blocks on the filesystem

Default configuration is defined in roles/disk/defaults/main.yml:

- disk_device: /dev/nvme1n1
- filesystem_type: ext4
- mount_point: /data0
- mount_options: defaults,nofail
- reserved_blocks: 0

Run:

```bash
ansible-playbook playbooks/02-disk.yml
```

> Note: this playbook is currently configured to target localhost. If you want to configure a remote machine, update the host target in the playbook or inventory.

### 3. Configure Linux users

Playbook: playbooks/03-users.yml

Purpose:
- installs the ACL package
- creates a readonly group
- creates user accounts
- installs SSH public keys
- grants sudo privileges to selected users
- assigns readonly access to the configured project path
- writes sudoers snippets

This role reads user definitions from inventory/group_vars/all.yml and creates system accounts accordingly.

Run:

```bash
ansible-playbook playbooks/03-users.yml
```

### 4. Install Docker

Playbook: playbooks/04-docker.yml

Purpose:
- installs prerequisite packages
- adds the official Docker apt repository
- installs Docker Engine and related packages
- configures the Docker daemon JSON file
- enables and starts Docker and containerd
- verifies Docker and Docker Compose availability

Default package list and daemon settings are defined in roles/docker/defaults/main.yml.

Run:

```bash
ansible-playbook playbooks/04-docker.yml
```

### 5. Configure audit logging

Playbook: playbooks/05-audit.yml

Purpose:
- installs auditd and related plugins
- configures audit log size and rotation behavior
- installs a command execution audit rule
- enables and starts the audit service
- verifies the audit subsystem status

The audit rule template is defined in roles/audit/templates/cmd_audit.rules.j2 and logs command executions using the audit subsystem.

Run:

```bash
ansible-playbook playbooks/05-audit.yml
```

## Role details

### Role: disk

Location: roles/disk/

Responsibilities:
- checks whether the target device already has a filesystem
- creates a filesystem if needed
- creates the mount point
- mounts the device and updates /etc/fstab
- adjusts reserved blocks

### Role: users

Location: roles/users/

Responsibilities:
- creates Linux users
- adds SSH authorized keys
- configures sudo access for admin users
- creates a readonly group and applies ACL-based access
- installs sudoers snippets

### Role: docker

Location: roles/docker/

Responsibilities:
- installs required OS packages
- sets up the Docker apt repository
- installs Docker packages
- writes Docker daemon configuration
- starts and enables Docker services

### Role: audit

Location: roles/audit/

Responsibilities:
- installs audit packages
- configures auditd parameters
- installs command audit rules
- enables auditd service

## Recommended execution order

For a fresh server, the recommended order is:

```bash
ansible-playbook playbooks/01-test-connect.yml
ansible-playbook playbooks/02-disk.yml
ansible-playbook playbooks/03-users.yml
ansible-playbook playbooks/04-docker.yml
ansible-playbook playbooks/05-audit.yml
```

This sequence gives you a safe setup path from connectivity checks through baseline system hardening.

## Customization tips

You can adapt the setup by editing:

- inventory/hosts.ini to point to the correct host(s)
- inventory/group_vars/all.yml to add or change users and SSH keys
- roles/disk/defaults/main.yml to change disk device settings
- roles/docker/defaults/main.yml to change Docker package or daemon settings
- roles/audit/defaults/main.yml to change audit log configuration values

## Security notes

- Always review the generated sudoers configuration before using it in production.
- Ensure SSH public keys are trusted and correct before applying the users role.
- Test the playbooks in a non-production environment first.
- Be careful when changing disk device settings, because they can affect data on the target disk.

## Summary

This Ansible project automates a standard Linux server bootstrap and hardening workflow. It is useful for setting up a new machine with:

- remote access
- storage configuration
- Docker support
- basic audit logging

With a small amount of configuration in the inventory and variables files, the playbooks can be reused across many systems.
