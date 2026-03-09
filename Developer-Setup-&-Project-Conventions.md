_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# Developer Setup & Project Conventions

> Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”
## Access and Code Availability

Since the DigiClips repo is private, those without explicit permission cannot access or view the codebases. However, even with permission to clone the necessary repos, to get the backend to actually work, an OVPN permission file along with OpenVPN is necessary to access the on-premise database, and a local instance of the on-premise database is also required, all of which can only be received through the sponsors. Those without permission and a proper VPN setup can still visit the frontend through a deployed AWS Lightstail URL.

With that in mind, the setup process can still be discussed if all those things were obtained.

---

## Repository Structure

For our scope, we have access to two repositories, which are the Website and the SE (Search Engine) repo. Each follows the same overarching structure of the following:

- Frontend lives in the root level of the repo
- Backend is embedded in the frontend through its directory named "server"
- Configuration files and package lists are stored alongside the application
- Cloud instance follows the same file structure as the local instance

---

## Setting Up and Running the Project

Assuming one has access to a local instance of the database, an active VPN connection, and permission to clone repos, the following steps will result in a local instance to run:

1. Clone the repo
2. Run `"npm i"` on the root level (frontend)
3. Run `"npm i"` inside the `"server"` directory (backend)
4. Run `"npm start"` on the root level in one terminal for the frontend
5. Run `"npm start"` again on another terminal, but this time in the `"server"` directory for the backend

Have both terminals/processes running before accessing the frontend URL to view the page.

---

## AWS Deployment & Onboarding Resources

Because the DigiClips infrastructure involves several moving parts (AWS instance configuration, VPN setup, reverse proxy configuration, and backend process management), a detailed onboarding guide was created for future teams.

These resources include:
- Step-by-step AWS instance setup
- Deployment instructions for the DigiClips Search Engine
- Apache reverse proxy configuration
- PM2 backend process management
- OpenVPN configuration for database access
- Troubleshooting steps discovered during this project

Full onboarding and deployment materials can be found here:

**AWS Setup & Deployment Guide:**  
https://drive.google.com/drive/folders/10ycBRPInRjIWB6PWUdPVrpra8GGiB3Km?usp=sharing

These materials include written documentation and supporting resources that walk through the full environment setup used during this project.

