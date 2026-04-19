# Ansible Multi-Server Automation Project

## 📌 Description
This project automates server setup using Ansible roles for multiple Linux servers (Ubuntu & CentOS).

## ⚙️ Features
- System update (Debian & RedHat support)
- Common tools installation
- Nginx web server deployment
- Multi-server support

## 🧱 Structure
- site.yml → main playbook
- roles/common → basic setup
- roles/nginx → web server setup

## 🚀 Usage
```bash
ansible-playbook -i inventory site.yml
