_Owner: Jesus Rodriguez, Pramit Patel, Humberto Pineda | Last updated: 2026-01-10 | Status: Draft_

# Project Overview & Goals

### What is DigiClips?
DigiClips is a multimedia digital service that provides users with the ability to retrieve clips, articles, and reports on recent events. This service is targeted towards independent reporters, journalists, or writers who are interested in receiving unbiased news for research purposes. 


### Problem
As of now, DigiClips only provides access to authorized users and has been running mostly on premises. However, this setup has made it harder to manage and scale. That is why DigiClips has been moving towards a hybrid setup where parts remain on-premises, and other parts move to the cloud. By utilizing the hybrid structure, deploying, debugging, and troubleshooting should improve, which will set the groundwork for better scaling in the future.

### Goal
To be exact, the goal is to modernize and deploy portions of DigiClip's codebase onto AWS Lightsail. This isn't meant to be a full revamp but rather a series of improvements to make DigiClips easier to manage and scale. Documentation and guides will need to be written to help future OSU students and team members during their onboarding process. In addition, since this is a massive project with multiple teams from all over working at the same time, it's expected that as team members we will wear multiple hats and help where our sponsors, Bob and Henry, see necessary. In the past, this has included updating the frontend framework from version 17 to version 19. Currently, it has shifted to creating a stronger infrastructure to streamline collaboration through CI, GitHub Workflows, and a better onboarding process.

For this specific term, the key goals are the following:
- Deploying DigiClips with a valid URL, opening it to the public
- Keeping the backend of DigiClips running as a long-running process
- Connecting the deployed frontend and backend with an on-premises database using VPN
- Ensuring data flows between the frontend and the backend
- Writing clear documentation for the future team to use

### Limitations
Like real-world projects, this work has limitations. Since the repo is not ours and many parts of the codebase are private, some systems will be out of our team's control. Issues can arise outside of our scope, such as issues relating to on-premise hardware, which we won't have access to. It is also important to note that we are expected not to share important information or repo info without our sponsors' permission. 

### Who benefits
Several groups benefit from scaling to a hybrid cloud model:
DigiClips internal staff
- Easier deployments
- More predictable behavior
- Better visibility when things break

End users and researchers
More reliable access to the search engine
- Fewer unexpected outages
- Future development teams
- Clearer documentation
- Easier onboarding

### What success looks like
Success will depend on how ready finished work can be passed to other groups. Because our group will not have access to all the on-premise hardware and other codebases, it is possible that a missing piece outside of our control can prevent the entire system from working. Therefore, the project can still be considered successful if the parts that we are responsible for are available and ready to connect to other systems.

This will look like the following:
- Frontend loads from a public AWS URL
- Frontend and Backend are deployed and can communicate with each other 
- Backend is constantly running and receiving requests
- Backend is sending requests to the on-premises database 
- Setup steps, limitations, and important details are clearly documented
- Clear guides and tutorials are written and stored for future teams
- Portions of the frontend that were previously under construction appear in the deployed version (Angular framework)


## Short demo checklist
- [ ] Public DigiClips frontend loads from the AWS Lightsail URL
- [ ] The application renders without mixed-content or HTTPS errors
- [ ] Whitelisted test accounts can log in
- [ ] Users can submit a search query
- [ ] The backend receives and processes search requests
- [ ] Search results (articles / metadata) are returned
- [ ] The deployed backend is running continuously (not just when SSH’d in)
- [ ] The deployed system is documented well enough for the next OSU team to reproduce

