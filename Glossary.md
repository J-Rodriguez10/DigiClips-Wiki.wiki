_Owner: Jesus Rodriguez | Last updated: 2026-01-10 | Status: Draft_

# Glossary

## Purpose
Project-specific terms and abbreviations.

| Term | Meaning |
|------|---------|
| AWS Lightsail | A simplified Amazon cloud service used to host the DigiClips application on a virtual server (instance). |
| Bitnami Node.js Image | A preconfigured Lightsail server image that comes with Node.js, Nginx, PM2, and security hardening already set up. |
| CI/CD | An automated process for building and deploying updates; not implemented yet but planned. |
| deploy.sh | A deployment script that pulls the latest code, installs dependencies, rebuilds Angular, and restarts PM2. |
| Instance | The virtual server on Lightsail that hosts the DigiClips Search Engine and Website. |
| Nginx | The web server that serves the Angular frontend and forwards API requests to the Node.js backend. |
| OpenVPN 3 | The VPN client used to securely connect the Lightsail instance to the sponsor’s private MySQL database. |
| PM2 | A process manager for Node.js that keeps the backend running, restarts it automatically if it crashes, and manages logs. |
| Repository (Repo) | A GitHub project containing the DigiClips source code (SE and Website repos). |
| Snapshot (Lightsail) | A full backup of the server used for rollbacks or disaster recovery. |
| VPN Tunnel | The encrypted connection between AWS and the sponsor’s internal network that allows secure database access. |
