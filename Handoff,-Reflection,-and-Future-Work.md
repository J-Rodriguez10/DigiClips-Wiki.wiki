_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# Handoff, Reflection, and Future Work

> Limits of the current build, “if we had two more weeks,” and tips for the next team. Shows thoughtful reflection and sets up continuity.

## Limits of the current build
The current DigiClips setup has a working AWS front and back end, along with a database. However, some parts of the system are still out of the team's control. For example, if there is an issue with the hardware or if there is a power outage, contributors will not be able to fix and troubleshoot these things directly. Another main limitation is the testing process and bug reporting. All the bugs have been found manually. While the deployment setup is now clearer and the project is reaching a more stable state, there is still room for improving bug reporting and automation, so issues can be caught earlier. 

Another limitation of the current build is the reliance on AWS Lightsail for hosting the application. Although Lightsail makes it easy to deploy a server, it provides limited control over infrastructure configuration, networking, and scaling. As opposed to other AWS services like EC2, which can scale faster, have greater flexibility, and have better system performance, managing the frontend and backend gets easier as the project grows. 

## If we had two more weeks
If the team had more time, the next step would be to include more test cases and automation processes. One drawback with these test cases was that, because the code base is old and has lots of legacy code, simple automation like enforced syntax caused a whole array of issues since other files did not follow that syntax convention. Therefore, our team would spend more time fixing the tech debt to update old legacy files. In addition, more test cases relating to the front end or back end are always appreciated to ensure that features don't accidentally regress the project. We would spend more time diving into the back end and front end, or ask those related departments to contribute more test cases, since they understand it better. Finally, another point of Interest would be to continue to find other processes that can be automated away so that we won't have to rely on manual checkups. 

Moreover, if the team had additional time, the main priorities would be addressing the technical debt presented in the existing codebase. Since much of the project requires older legacy code that needs proper cleaning, standardization, and refactoring. As the team has worked on processes for better workflows, automation, health checks, and automated testing. Expanding these test cases to legacy code is inconsistent due to structure and formatting. Enforcing linting and other automated checks will often expose more vulnerabilities and issues across the older files instead. As a result of this, another major improvement that could be done is refactoring and moving the project infrastructure from AWS Lightsail to EC2. EC2 provides greater control over system configuration, monitoring, and scaling, which makes it better suited for long-term maintenance and debugging as the project evolves. So with more time, the transition from Lightsail to EC2 could occur while refactoring legacy components and expanding the automated test for both frontend and backend reducing reliance on manual testing. 

## Tips for the next team
Some tips for future teams are that they should immediately spend time reading the main wiki pages to try to get a feel for what this project is about. A big hurdle for our team was the fact that it took a long time to get oriented. Due to the fact that we needed to set several meetings with our sponsors to get access to the correct things, read the various onboarding documents, and ways to coordinate with other teams, it was a hassle to get the ball rolling to the point where you can finally start contributing. So, with the documentation that we've done over the span of the project, we hope that future teams will be able to contribute and have access to resources we wish we had when we started.

- Start with: [Home](<Home>) and [Developer Setup & Project Conventions](<Developer Setup & Project Conventions>)
- Review: [Decision Log (short design notes)](<Decision Log (short design notes)>) and [Risk Register & Mitigations](<Risk Register & Mitigations>)
- Use: [Demo Scripts](<Demo Scripts>) as acceptance checks

