# Ansible Assignment 5

## Objective
Create an Ansible role with:
- Version specific installation
- OS independent support
- Variable configuration
- Jinja2 templates
- Handlers
- Support for Ubuntu and CentOS

---

## Project Structure

ansible-assignment5/
│
├── inventory
├── playbook.yml
├── README.md
│
└── roles/
    └── webserver/
        ├── tasks/
        ├── handlers/
        ├── templates/
        ├── vars/
        └── defaults/

---

## Features

- Apache installation using Ansible role
- Dynamic configuration using variables
- Jinja2 template support
- Service restart using handlers
- Ubuntu and CentOS compatible
- Version specific package installation

---

## Run the Playbook

### Run on all servers

```bash
ansible-playbook -i inventory playbook.yml
