_Owner: Jesus Rodriguez, Pramit Patel, Humberto Pineda | Last updated: 2026-01-11 | Status: Draft_

# FAQ

## Purpose
The beginnings of a knowledge base; keep answers short and link to deeper pages.

## Questions

**Q:** Why are the DigiClips repos private? 
 
**A:** The repository is not owned by students but by sponsors Bob and Henry. They plan to get investors on board to make this an actual company. That's why only approved members will have access to the codebase. See *Developer Setup & Project Conventions* for more details.

**Q:** Why does the project work at one time, but then fail randomly other times?

**A:** This project has multiple groups working on it. Sometimes groups may introduce a bug, or on-premise bugs (like power outages) can occur, which can make the project stop working suddenly. Therefore, it's very important as team members to coordinate and check in with other groups weekly.

**Q:** Why did the earlier documentation mention using Docker, but now  PM2 is used instead of Docker? 
 
**A:** After discussing it with our sponsors, we came to the conclusion that Docker works well for lighter projects, which this project was not. PM2 is better for long-running services on Linux and is more time-efficient compared to Docker. See *Decision Log* for details.

**Q:** Why was Apache used to protect the backend server?  

**A:** Apache behaves like a public-facing server, serving front-end files while forwarding all API requests to the node backend. This is done using reverse proxy rules, which allow the backend to operate privately on port 3000. Exposing the backend directly causes security issues. Users can only interact with the service through the Apache reverse proxy server. 

**Q:** Why does the AWS instance need a VPN connection to work? 

**A:** The DigiClips database is stored on premises at Bob's and Henry's place. For security and cost reasons, the database is not exposed to the public internet. So, any contributor who wants to work on this project would need a secure OpenVPN connection. This can only be obtained through an OpenVPN file, which is obtained from Henry. Otherwise, your instance will not be able to connect to their MySQL database.

**Q:** Where can I go to reach out to other teams?

**A:** All other teams communicate with each other through a special Discord Channel. In order to access this channel, reach out to Bob and Henry for the access link. Once you click on this link, it will ask you to fill out some information about the department you work for. Once inside, there are sub-channels where you can reach out to specific departments. 
