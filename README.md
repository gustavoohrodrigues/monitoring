# Ansible Role: Monitoring

This role deploys and configures monitoring services for Linux servers.

---

## 📌 Overview

The **monitoring** role is responsible for installing and configuring monitoring components used to observe system health, availability, and performance.

Monitoring is essential in production environments and helps detect issues early.

---

## 🚀 Features

* Monitoring agent deployment
* Metrics exposure
* Infrastructure observability
* Automated configuration

---

## 🧰 Requirements

* Ansible >= 2.9
* Linux system

---

## 📂 Role Structure

```
monitoring/
├── tasks
├── handlers
├── templates
├── defaults
├── vars
└── meta
```

---

## ⚙️ Role Variables

Example variables:

```yaml
monitoring_enabled: true
monitoring_port: 9100
```

---

## ▶️ Example Playbook

```yaml
- hosts: monitoring_nodes
  become: true
  roles:
    - gustavoohrodrigues.monitoring
```

---

## 📦 Installation

```bash
ansible-galaxy install gustavoohrodrigues.monitoring
```

---

## Author

**Gustavo Henrique Rodrigues**

SysAdmin

LinkedIn
https://www.linkedin.com/in/gustavo-henrique-rodrigues-3070a5260

---

## 📜 License

MIT
