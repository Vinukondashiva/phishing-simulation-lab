# Advanced Phishing Simulation Lab (GoPhish + Docker + Ngrok)

A hands-on cybersecurity awareness lab built to simulate phishing campaigns in a controlled environment, using [GoPhish](https://getgophish.com/), Docker, and Ngrok, running entirely on a Kali Linux virtual machine.

> ⚠️ **Disclaimer:** This project is for educational and authorized security-awareness testing purposes only. Phishing simulations should only ever be run against users who have given informed consent (e.g. employees as part of a sanctioned internal awareness program). Do not use this workflow to target anyone without explicit authorization.

## 📋 Overview

This repo documents a complete, end-to-end walkthrough of standing up a phishing simulation platform and running awareness campaigns, including:

- Deploying GoPhish inside a Docker container on Kali Linux
- Configuring an external SMTP relay for email delivery
- Exposing the local campaign server to the internet with Ngrok tunneling
- Designing custom, non-malicious "awareness" landing pages and corporate-style lure templates
- Capturing and analyzing campaign telemetry (opens, clicks, and engagement)
- Troubleshooting common setup issues

## 🛠️ Tech Stack

| Component | Purpose |
|---|---|
| **Kali Linux (VM)** | Lab host environment |
| **Docker / docker-compose** | Isolated GoPhish deployment |
| **GoPhish** | Open-source phishing simulation framework |
| **Gmail SMTP (App Password)** | Outbound mail delivery for test campaigns |
| **Ngrok** | Secure tunnel to expose the local campaign server publicly |

## 🚀 Project Workflow

1. **Environment Setup** — Deployed GoPhish via `docker-compose`, mapping the admin UI (3333) and campaign ports (80/443).
2. **Mailer Configuration** — Generated a Gmail App Password (with 2-Step Verification enabled) to configure a GoPhish Sending Profile over TLS (port 587).
3. **Tunneling** — Installed and configured Ngrok to forward a public HTTPS endpoint into the local Docker container, making campaign links reachable from outside the host machine.
4. **Template & Landing Page Design** — Built corporate-style lure emails (e.g. HR bonus notice, VPN certificate update) paired with harmless, meme-based "you've been phished" awareness pages instead of real credential harvesting.
5. **Campaign Execution & Analysis** — Ran test campaigns against a consenting internal test group and reviewed GoPhish's built-in metrics: emails sent, opened, links clicked, and data submitted.
6. **Troubleshooting** — Documented fixes for common issues like port conflicts and SMTP delivery failures.

## 📊 Results

Campaign dashboards tracked the full funnel (sent → opened → clicked → submitted → reported) along with per-recipient timelines and device/browser metadata, demonstrating how GoPhish can be used to measure human risk factors in a security awareness program.

## 📄 Full Report

See [`GoPhish_Phishing_Simulation_Report.pdf`](./GoPhish_Phishing_Simulation_Report.pdf) for the complete step-by-step write-up, including configuration screenshots and campaign results.

## 🎯 Key Takeaways

- GoPhish + Docker makes it fast to spin up a repeatable, isolated phishing simulation environment.
- Gmail App Passwords are a practical way to route test emails through a reliable SMTP relay without standing up a mail server.
- Ngrok tunneling is useful for lab/demo environments, but production awareness campaigns should use a proper domain and hosting setup rather than a tunneling service.
- Pairing realistic lures with an immediate, friendly "you got phished" landing page turns a simulation into a teachable moment rather than just a test.

---

*Author: Sivamani Vinukonda*
