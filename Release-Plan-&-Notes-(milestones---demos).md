_Owner: Jesus Rodriguez, Pramit Patel, Humberto Pineda | Last updated: 2026-03-07 | Status: Draft_

# Release Plan & Notes (milestones/demos)

> For each milestone: what’s new, how to try it, and known issues. Helps you plan demos, communicate change, and track progress over the term.

## Milestones

### Milestone 1 — Infrastructure Stabilization (Target: Winter Term Sprint 1)

**What’s new**
The old DigiClips AWS instance had to be studied and reverse-engineered to identify the infrastructure weaknesses. After exploring the instance, several weak points were found, and the team was able to create a more established and stable instance, leveraging newer cloud services and technologies. For added security, a reverse proxy architecture was created through Apache. PM2 was also used as a long-running service to deploy the backend process. Finally, the VPN connection was established, letting the back-end communicate with the private MySQL database. 

**How to try it**
1. Open the shared DigiClips AWS instance 
2. Check the AWS console logs to ensure the front-end loaded correctly 
3. Log in with Bob's credentials with no errors
4. Submit a search request using the search engine and confirm that the backend responded

**Known issues**
- Without having the VPN properly configured, this entire project will not work. 
- In addition, some infrastructure features can only be fixed if on-premises, so some hardware issues will be out of one's control.

---

### Milestone 2 — Application Updates and Feature Validation (Target: Winter Term Sprint 2)

**What’s new**
The outdated Angular front-end language was upgraded to the newer version. After changing the front-end syntax, the frontend and backend were tested again to ensure end-to-end communication, fixing bugs along the way. However, the most important feature implemented was the application logic for logging in, searching topics, and media transfer. Having this foundation allowed teams to tackle other problems, like validating user registration. This used AWS SES email integration, which is currently being run in sandbox mode.

**How to try it**
1. Enter the DigiClips' deployed shared instance 
2. Log in using a pre-approved account 
3. Perform a search query in the search engine and verify that results are returned 
4. If the account is being used as a subscriber, test subscriber-only functionality, such as media transfer 

**Known issues**
- For security reasons, AWS's SES feature is being tested in sandbox mode, which means both the sender and receiver email addresses need to be verified first. 
- Therefore, new register users would need to be approved by administrators before being able to log in and contribute, which will take some time. 

---

### Milestone 3 — Documentation, Workflow Improvements, and CI Exploration (Target: Winter Term Sprint 3)

**What’s new**
A wiki was created for this project, breaking down various things relating to DigiClips, such as the architecture, deployment process, and expectations. Onboarding guides for future development teams were created. In addition, videos explaining the more complicated aspects of this project were also made to make it easier for newcomers. Finally, continuous integration and automated processes were included to improve the quality of code pushed into the codebase. 

**How to try it**
1. Follow the onboarding MD files, along with the tutorials, to get situated
2. Review the various pages in the project Wiki to get information on system architecture and set-up instructions. 
3. Submit a test pull request or an issue request, and fill out the template provided 

**Known issues**
- CI/CD automation is always an ongoing improvement, which means future teams will need to add more test cases to cover other systems
- Technology is changing rapidly, which means current documentation and tutorials may need to be updated in the future. 

---

## Demo readiness checklist (per milestone)

- [ ] Demo videos are recorded and uploaded to the Alpha folder
- [ ] Wiki documentation is updated to reflect the latest system architecture
- [ ] Deployment environment verified and ready for demonstration