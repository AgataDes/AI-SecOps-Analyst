# 🛡️ AI SecOps Analyst

## 🖼️ Workflow Preview
![Workflow Screenshot](./Screen_Workflow_AISecOpsAnalyst.png) 
*Visual representation of the n8n nodes and logic.*


![n8n](https://img.shields.io/badge/Automation-n8n-FF6C37?style=flat-square&logo=n8n)
![Ollama](https://img.shields.io/badge/AI-Ollama-white?style=flat-square)
![Docker](https://img.shields.io/badge/Infrastructure-Docker-2496ED?style=flat-square&logo=docker)
![Security](https://img.shields.io/badge/Domain-SecOps-blue?style=flat-square)

An automated security pipeline that monitors Nginx server logs, detects cyber threats using a local LLM, and manages incident reporting autonomously.

---

## 🌟 The "Virtual Guard" Concept
Imagine running a small e-commerce store or a blog. Your server is constantly probed by bots attempting to find vulnerabilities or brute-force passwords. 

This project acts as an **Autonomous Virtual Guard**:
- **Real-time Monitoring:** It connects to an Nginx Docker container and parses live `access.log` entries.
- **Smart Detection:** Instead of simple keyword matching, it uses AI to understand the *intent* behind the traffic.
- **Privacy-First:** All analysis happens locally via Ollama. Your sensitive server logs never leave your infrastructure.

## 🚀 Key Features
- **AI-Driven Threat Analysis:** Leverages **Qwen 2.5 (7B)** to identify SQLi, Brute-force, and Path Traversal.
- **Evidence-Based Reporting:** Sends structured alerts via Gmail with the **original log file attached** for forensic auditing.
- **Automated Maintenance:** A self-healing pipeline that resets the log file post-analysis to optimize disk space and prevent data redundancy.
- **Local Infrastructure:** Powered by Docker, ensuring a realistic server environment.

## 🛠️ Tech Stack
- **Orchestration:** [n8n](https://n8n.io/)
- **AI Engine:** [Ollama](https://ollama.com/) (Qwen 2.5 7B Model)
- **Framework:** LangChain with Memory Buffer Window
- **Runtime:** Docker (Nginx container)
- **Language:** JavaScript (Node.js) for binary buffer management

## 🔄 Workflow Breakdown
The workflow is organized into four logical phases:

1. **PHASE 1: Ingestion** – Fetches logs from the Docker volume.
2. **PHASE 2: Intelligence** – The AI Agent analyzes the log content, utilizing its memory to spot persistent attack patterns.
3. **PHASE 3: Reporting** – Gmail integration sends a warning to the admin with the log analysis and the raw file.
4. **PHASE 4: Automated Maintenance** – A JavaScript node creates an empty binary object to overwrite the processed log, readying the system for the next cycle.

## ⚙️ Setup & Installation
1. **Prepare Nginx:**
   ```bash
   docker run -d -p 8888:80 --name secure-server nginx