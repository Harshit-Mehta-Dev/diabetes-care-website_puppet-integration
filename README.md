<div align="center">

<!-- Animated Typing Header -->
<a href="https://github.com/Harshit-Mehta-Dev/diabetes-care-website_puppet-integration">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=26&duration=3000&pause=1000&color=2D6A4F&center=true&vCenter=true&width=850&lines=DiabetesCare+%E2%80%94+End-to-End+DevOps+Platform;CI%2FCD+%7C+Docker+%7C+Ansible+%7C+Puppet+Master+%26+Agent+%7C+Nagios;100%25+Local+Scratch-Built+AI+%2B+Zero+External+APIs" alt="Typing SVG" />
</a>

<br/>

[![CI/CD Pipeline](https://github.com/Harshit-Mehta-Dev/diabetes-care-website_puppet-integration/actions/workflows/ci.yml/badge.svg)](https://github.com/Harshit-Mehta-Dev/diabetes-care-website_puppet-integration/actions/workflows/ci.yml)
[![Node.js](https://img.shields.io/badge/Node.js-v20-2D6A4F?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Ansible](https://img.shields.io/badge/Ansible-Orchestration-EE0000?style=for-the-badge&logo=ansible&logoColor=white)](https://www.ansible.com/)
[![Puppet](https://img.shields.io/badge/Puppet-Master%20%26%20Agent-FFAE1A?style=for-the-badge&logo=puppet&logoColor=black)](https://puppet.com/)
[![Nagios](https://img.shields.io/badge/Nagios-Core%204.5.7-B91C1C?style=for-the-badge&logo=nagios&logoColor=white)](https://www.nagios.org/)

</div>

---

## 🏗️ End-to-End DevOps Architecture

```mermaid
flowchart TD
    A["👨‍💻 Developer Push (GitHub)"] --> B["⚙️ CI/CD Pipeline (Jenkins / GitHub Actions)"]
    B --> C["📦 Build & Test (Apache Maven / Jest)"]
    C --> D["🐳 Containerize (Docker Build)"]
    D --> E["🤖 IT Orchestration (Ansible Playbooks)"]
    E --> F["🛡️ Configuration Mgmt (Puppet Master & Agent)"]
    F --> G["🚀 Production App (Express + Creamy UI + Local AI)"]
    G --> H["📊 Continuous Monitoring (Nagios Core 4.5.7)"]
    H -.->|"Health Alerts & Auto-Recovery"| E
```

---

## ✨ Key Capabilities

- **🧠 Scratch-Built Local AI Engine (`Server/aiEngine.js`)**: Zero external API keys required. Instant clinical guidance for hypoglycemia (15-15 rule), hyperglycemia, diet, exercise, HbA1c, and medications.
- **🎨 Unified Smooth Creamy UI (`public/`)**: Warm cream (`#FAF7F2`) landing page & unified clinical dashboard with AI Assistant, Sugar Tracker (Chart.js + CSV export), Ask a Doctor, Community, Provider Portal (file uploads), and Profile.
- **🤖 Ansible Pipeline (`ansible/`)**: Agentless playbooks (`site.yml`, `deploy_app.yml`, `setup_puppet.yml`, `setup_nagios.yml`) and reusable roles.
- **🛡️ Puppet Master & Agent (`puppet/`)**: Declarative manifests (`site.pp`) and modules (`docker`, `diabetes_app`, `nagios_agent`) enforcing zero configuration drift.
- **📊 Nagios Core Monitoring (`nagios/`)**: Real-time host & service checks (`hosts.cfg`, `services.cfg`, `commands.cfg`) with custom Docker & HTTP health plugins.

---

## 📂 Repository Structure

```
├── .github/workflows/ci.yml        # GitHub Actions CI/CD & Production Deploy
├── Jenkinsfile                      # Jenkins Pipeline (Maven, Docker, Ansible, Puppet, Nagios)
├── pom.xml                          # Apache Maven Build Wrapper
├── Dockerfile                       # Production Container Specification
├── docker-compose.yml               # Multi-Container Orchestration
├── Server/
│   ├── aiEngine.js                  # Scratch-built Diabetes Care AI Engine (No external API)
│   ├── server1.js                   # Express API, SSE streaming, Triage & File Uploads
│   └── server1.test.js              # Automated API & Integration Tests
├── public/
│   ├── index.html                   # Creamy Landing Page
│   ├── app.html                     # Unified Clinical Command Center
│   ├── css/                         # Creamy Theme Stylesheets (landing.css, style.css)
│   └── js/app.js                    # Unified Frontend Controller + Offline AI Fallback
├── ansible/
│   ├── ansible.cfg                  # Ansible Runtime Config
│   ├── inventory/hosts.ini          # Node Inventory (puppet_master, puppet_agents, nagios_server, app_nodes)
│   ├── playbooks/                   # site.yml, deploy_app.yml, setup_puppet.yml, setup_nagios.yml
│   └── roles/diabetes_app/          # Reusable Deployment Role & Handlers
├── puppet/
│   ├── master/puppet.conf           # Puppet Master Configuration
│   ├── agent/puppet.conf            # Puppet Agent Configuration
│   ├── manifests/site.pp            # Node Classification Manifest
│   └── modules/                     # docker, diabetes_app, nagios_agent
├── nagios/
│   ├── etc/nagios.cfg               # Nagios Core Config
│   ├── etc/objects/                 # hosts.cfg, services.cfg, commands.cfg, contacts.cfg, templates.cfg
│   └── plugins/                     # check_docker.sh, check_http_health.sh
└── docs/
    ├── DEVOPS_INTEGRATION.md        # Full Architecture & Security Documentation
    └── SYNOPSIS_HANDWRITTEN_GUIDE.md# INT333 Handwritten Synopsis Guide
```

---

## 🔒 Security & Zero-Vulnerability Guarantee

- **Zero Hardcoded Secrets**: All historical `.env` artifacts were scrubbed from Git history; passes GitHub Push Protection cleanly.
- **Zero External AI API Exposure**: AI runs 100% locally via `Server/aiEngine.js`.
- **Automated Verification**: Every push validates unit tests (`npm test`), Docker builds, Ansible playbooks, Puppet manifests, and Nagios configs.
