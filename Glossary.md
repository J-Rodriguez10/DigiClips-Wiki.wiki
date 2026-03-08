_Owner: Jesus Rodriguez | Last updated: 2026-03-07 | Status: Draft_

# Glossary

## Purpose
Project-specific terms and abbreviations.

| Term | Meaning |
|------|---------|
| Angular | The frontend framework used to build the DigiClips user interface. It compiles into static files that are served to users' browsers. |
| Apache | The web server running on the AWS instance that serves the Angular frontend and forwards API requests to the backend using reverse proxy rules. |
| API | The interface used by the frontend to communicate with the backend services. DigiClips API routes handle login, search queries, and other requests. |
| AWS Lightsail | A simplified Amazon cloud service used to host the DigiClips application on a virtual server (instance). |
| Bitnami Node.js Image | A preconfigured Lightsail server image that includes Apache, Node.js, and other tools needed to run a web application. |
| CI/CD | Continuous Integration / Continuous Deployment. A process that automatically builds, tests, and deploys software updates. |
| deploy.sh | A deployment script that pulls the latest code, installs dependencies, rebuilds Angular, and restarts PM2. |
| Express | The Node.js framework used to create the DigiClips backend API that processes requests from the frontend. |
| Instance | The virtual server on Lightsail that hosts the DigiClips Search Engine and Website. |
| Node.js | The runtime environment used to run the backend JavaScript server for DigiClips. |
| OpenVPN | The VPN client used to securely connect the Lightsail instance to the sponsor’s private MySQL database. |
| PM2 | A process manager for Node.js that keeps the backend running, restarts it automatically if it crashes, and manages logs. |
| Reverse Proxy | A server configuration where Apache receives incoming requests and forwards API calls internally to the backend service. |
| Repository (Repo) | A GitHub project containing the DigiClips source code (SE and Website repos). |
| Snapshot (Lightsail) | A full backup of the server used for rollbacks or disaster recovery. |
| Static Build | The compiled Angular production files that are served by Apache to the user's browser. |
| VPN Tunnel | The encrypted connection between AWS and the sponsor’s internal network that allows secure database access. |