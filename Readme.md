# Proxmox Automation - Terraform + Ansible

IaC automation for Proxmox VE.

## Files

- deploy-vm.yml - VM deployment playbook
- init-proxmox.yml - Proxmox init playbook
- remove-gateway.yml - Gateway removal
- ansible.cfg - Ansible config
- hosts - Inventory
- group_vars/ - Variables
- plugins/ - Lookup plugins
- roles/ - Ansible roles

## Quick Start

1. Edit hosts
2. Configure group_vars
3. ansible-playbook init-proxmox.yml
4. ansible-playbook deploy-vm.yml

## Author

NetworkThinkTank Labs
