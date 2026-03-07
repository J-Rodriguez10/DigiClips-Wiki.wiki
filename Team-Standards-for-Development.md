_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_ (We are now changing how Teams contribute to the repo!)

# Team Standards for Development

This page describes how our team communicates, how we write code, and what development standards are followed. These standards help keep the team organized in a codebase where multiple teams work on it at the same time.
---

## Team Communication Standards (461 policy summary)

- **Primary channel:** Discord  
  - There is one server where the PrP team communicates
  - There is a second server where all DigiClips' teams communicate

- **Response expectations:**  
  - Text messages on Discord are expected to be responded to by another team member by the second day max 

- **Meeting cadence:**  
  - There are weekly meetings with our sponsors (Bob and Henry) through Google Meetings
  - These meetings are used for updates, questions, and understanding key next steps

- **Decision capture:**  
  - As of now, there are no new architectural decisions made during this sprint.

The sprint focuses on accomplishing the previously agreed plans from the last semester, outlined in the past Development Plan. Any changes will be recorded in a Decision Log. 
---

## Coding Standards

- **Languages & style guides:**  
  - Frontend: Angular (with TypeScript)  
  - Backend: Node.js
  - Database: MySQL
  - Cloud Service: AWS Lightsail - PM2
  - Already existing project conventions should be followed, such as adding clear and concise comments outlining steps

- **Formatting:**  
  - Use the default format style used in the Angular and Node.js frameworks
  - Do not add new formatting rules unless discussed with sponsors beforehand

- **Linting:**  
  - Stick to already preestablished linting rules downloaded in the package.json file
  - Do not add new linting rules unless approved 

- **Commenting & documentation:**  
  - Code should be easy to read  
  - Simple comments will be added during major, complicated steps
  - Be conscious of how people other than yourself will interpret the code

- **Static analysis:**  
  - Not currently used

---

## Testing Plan & How to Run Tests

### What we test

- **Unit tests:**  
  - Limited or none, depending on the existing code

- **Integration tests:**  
  -  Currently, testing is done manually by testing how the frontend and backend work together

- **Manual checks / smoke tests:**  
  - Application starts correctly  
  - Frontend and backend run without errors  
  - Logs and Google Dev Tools are used to check for problems

### Planned test improvements
As the project stabilizes, more test cases should be added to improve reliability.

As of now, basic unit tests will include:
- Basic unit test for backend API routes
- Automated checks for syntax.

Depending on which team you may work with, please ensure to include test cases accounting for the new features you are implementing.


---

### Test data

- **Seed data strategy:**  
  - Uses existing project data when available

- **Fixtures strategy:**  
  - Not used

- **Sensitive data policy:**  
  - Sensitive credentials will not be stored in the code  
  - Access to databases, VPN, repo, and private systems will be  managed by sponsors only
  - If given credentials, do not give to others

---

### How to run tests

```bash
# unit (if available)
npm test

# integration
# Start frontend and backend and verify they work together

# full suite
# Manual testing and log checking
```

---

## Branching & Release

**Branch model:**  
  - Each team works in its own branch created from `main`

**Branch naming:**  
  - The branch needs to have the school name, team name, and year (some combination that is clear)

If confused on how to properly contribute to the main repo, the rules outlined in the `CONTRIBUTING.md` file will give tips on how to do so.

The goal is to keep contributions consistent and reduce confusion, especially when multiple teams are working in the same repo.
**Versioning/tagging:**  
- Uses semantic versioning when applicable (MAJOR.MINOR.PATCH)

**Release checklist:**  
- [ ] Code builds successfully  
- [ ] Changes tested manually  
- [ ] No obvious errors in logs  
- [ ] Demo or documentation updated if needed  
- [ ] Changes reviewed before merging

---

## Coding Review

**PR required:** Yes  

**Required approvals:**  
 - At least one other reviewer (team member)

**Review checklist:**  
- Code works as intended  
- Code is readable  
- Changes don't break previous features

In addition to the above checklist, repos have recently implemented a new PR template, which will make PRs easier.
The template will ask devs:
- What has changed?
- How can the changes be tested?
- And an optional space to include more context and links.

Keeping a consistent template makes team coordination easier. Each PR will now include the basic details needed for other teams to understand what is currently being changed. This will also help with troubleshooting in the future. 

**When pair-programming is used:**  
- Occasionally, when debugging or when extra help is needed

---

## CI/CD

The DigiClip's repository has been transitioning away from a manual setup to a more automatic workflow using CI/CD. The goal is to improve reliability and reduce errors that you would otherwise encounter when doing it manually. 

**Pipeline triggers:**
Through GitHub's robust features, code pushed to the main repository can trigger automated workflows. For instance, when setting a pull request, validation steps may be triggered and must be verified before being able to merge. 

**Life Cycle / Stages:**
The life cycle of this process consists of first building the front end or back end. Then, run validation and checks on the new feature. Finally, if everything passes with no errors, the code will be able to be deployed and reflected onto the AWS Lightsail instance. 


**Environments:**
Currently, there is a shared AWS license that is used as the primary development environment. However, it is recommended and encouraged for contributors to set up their own instance before changing or modifying the shared instance. That way, testing is done in their own playground, rather than the sponsor's shared instance. In the future, teens may want to separate the staging and production environments for a better workflow.

**Ownership:**
The code base and deployment infrastructure are shared between all the teams working on Digi Clips. It is expected that future teams and their respective departments will continue to improve the CI/CD. For instance, the backend department would be responsible for continuing to add to the backend test cases. Finally, teams should continue to document main changes and complicated features so future teams can build off of them.





