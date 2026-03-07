_Owner: Jesus Rodriguez, Pramit Patel, and Humberto Pineda | Last updated: 2026-01-10 | Status: Draft_

# System Design (with diagrams)
## High-Level Architecture

The DigiClips tech stack is made up of the following systems. At a high level, the architecture consists of:
- An angular frontend
- Node.js backend
- AWS Lightstail hosting both frontend and backend
- On-premises database using MySQL

These components work together to carry out DigiClips' features.

---

## Data Flow

More specifically, communication between these systems follows this exact structure. First, the user interacts with the deployed AWS frontend. The frontend then sends a request to the deployed backend, which then travels to on-premises servers and gathers the necessary data from the database. Once that is gathered, the data travels back from the database to the frontend, finishing the communication cycle.

---

## Component Communication

The deployed backend and the on-premise database working together are only possible through a VPN connection. A secure VPN connection needs to be established from AWS instances to the database, which will be done through port manipulations and configuration. Therefore, direct access to the database through the frontend will not happen.

---

## Key Assumptions

This current design and plan work following these assumptions:
- The sponsors' database will continue to remain private
- A VPN connection is necessary to communicate with the private database
- Some other running parts are out of the team's scope

With these assumptions, the boundaries and constraints are clearer.

## Diagram
Here is a better way to visualize the tech stack:
<img width="1058" height="426" alt="Fig 1. System architecture showing the relationship between user, Angular 19, AWS Lightsail, MySQL database, and media storage." src="https://github.com/user-attachments/assets/9b328d2b-6f99-441e-8910-c374d39dcee6" />

Fig 1. System architecture showing the relationship between user, Angular 19, AWS Lightsail, MySQL database, and media storage.

---

## AWS Node Instance Architecture

The past section focused on the high-level overall tech architecture for DigiClips. However, the AWS instance also has several layers that work together to get it running. 

During this term, the team analyzed an existing AWS deployment to find a better way to host it. The past architecture didn't leverage AWS features correctly. So, the newer architecture incorporates many of the modern and commonly used cloud technologies and services.

The new proposed architecture makes use of the following technologies:

### Apache Web Server
Apache is the entry point for users to access the public web server on AWS Lightsail. All HTTPS requests from users begin at the Apache server. In addition, it is also responsible for serving the angular front end files to the user. Apache acts as a barrier from direct HTTPS requests, internally forwarding traffic to the back-end service.

### Angular Frontend
When Angular's frontend files are built, the static production files are created using Angular's build process. These files are placed in Apache's root directory so it can directly serve the UI to the user's browser. 

### Node / Express Backend
For this project, the backend runs on Port 3000 and processes all the requests coming from Apache (the frontend). The backend is made using Express as the framework with Node.js as the base.

### PM2 Process Manager
PM2 is used to manage the backend process for DigiClips. It ensures that the Node.js server continues to run even if the process ends up crashing or the server restarts. Essentially, PM2 is a better version of the forever package, frequently used to keep processes up and running even after the terminal is closed.

### OpenVPN Connection
Since the database is on-premises, a VPN connection is needed for the backend to communicate with the MySQL database. This security connection is created using OpenVPN. Once the VPN tunnel is active, queries will then be able to be sent back and forth. 

---

### Internal Request Flow

The AWS instance request flow works as follows :
The user access apache web server, which then reverse proxy forwards request to the back end running on Port 3000. The back end then sends the query or action to the private MySQL database using a secure VPN tunnel. The data then travels back to the user.

## Diagram
Here is a better way to visualize the tech stack:

<img width="1792" height="976" alt="Image" src="https://github.com/user-attachments/assets/efe074a4-4ee0-4b33-9db8-9c7a50eee06b" />

Fig 2. The new proposed system architecture for AWS Lightsail, showing the flow between the techstacks. Apache serves the Angular frontend and reverse-proxies API calls to a Node/Express backend managed by PM2, which securely queries a private MySQL database through an OpenVPN tunnel.
