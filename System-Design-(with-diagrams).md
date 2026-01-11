_Owner: Jesus Rodriguez, Pramit Patel, and Humberto Pineda | Last updated: 2026-01-10 | Status: Draft_

# System Design (with diagrams)
## High-Level Architecture

The DigiClips tech stack is made up of the following systems. At a high level, the architecture consists of:
- An angular frontend
- Node.js backend
- AWS Lightstail hosting both frontend and backend, specifically through PM2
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