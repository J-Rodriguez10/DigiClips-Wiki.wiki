Owner: Jesus Rodriguez, Pramit Patel, Humberto Pineda | Last updated: 2026-03-10 | Status: Draft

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

### Additional Tests Implemented 
To improve reliability and monitoring, several automated tests and system checks were implemented using GitHub Actions workflow (.yml) files. These workflows run automatically in the CI/CD pipeline and periodically monitor system health.



---

### 1. Continuous Integration Pipeline (`PrP CI Pipeline`)

This workflow automatically runs when code is **pushed** or when a **pull request is created** for the `main` or `develop` branches.

The pipeline contains two main jobs:

#### Backend Tests & Security Checks
- Installs backend dependencies using `npm install`
- Runs backend **linting** with `npm run lint` to detect syntax and style issues
- Executes backend **unit tests** with `npm test`
- Performs **security vulnerability scanning** using  
  `npm audit --audit-level=high`

These tests ensure that backend code remains stable, secure, and free of major dependency vulnerabilities.

#### Frontend Tests & Linting
- Installs frontend dependencies using `npm install`
- Runs **frontend linting** using `npm run lint`
- Executes **frontend tests** using `npm test`

This verifies that the Angular frontend compiles correctly and that no syntax errors or failing tests exist before changes are merged.

---

#### Performance Testing
- Runs after backend and frontend jobs pass
- Executes the k6 load test (`testing/ks.js`) with **2,000 virtual users** over 30 seconds
- Fails the pipeline if any of the following thresholds are exceeded:
  - 95th percentile response time exceeds **500ms**
  - 99th percentile response time exceeds **1000ms**
  - Error rate exceeds **1%**

### 2. Automated Site Health Monitoring (`Health & VPN Check`)

This workflow runs **every 15 minutes** and can also be triggered manually using `workflow_dispatch`.

It performs several automated system checks:

- **Website Availability Test**
  - Uses `curl` to verify that `https://ipzzystvdy.com` returns an HTTP `200` response.
  - Ensures the public site is accessible.

- **Database / VPN Connectivity Check**
  - Sends a request to the API endpoint `/api/getCompanyName`.
  - Detects failures such as HTTP `000`, `502`, or `503`, which may indicate:
    - backend service failure
    - database connection issues
    - VPN tunnel disruption

- **Frontend Server Verification**
  - Confirms Apache is correctly serving the frontend application.
  - Ensures that the web interface remains reachable.

If any of these checks fail, the workflow exits with an error and alerts developers that the system may be down or partially unavailable.

---

### 3. Daily Backup Verification (`Daily Backup Verification`)

This scheduled workflow runs one per day.

Its purpose is to verify that the site is operational during the scheduled backup window.

The workflow:
- Sends a `curl` request to project URL.
- Confirms the site returns an HTTP `200` response
- Fails if the site is unavailable during the backup period

This ensures that backups occur when the system is reachable and functioning correctly.


---

### 4. k6 Performance Load Test (`PrP CI Pipeline – Performance Job`)

Runs automatically after the backend and frontend jobs pass in the CI pipeline.

- Simulates **2,000 virtual users** over 30 seconds against the live deployment
- Validates performance against defined thresholds:
  - 95th percentile response time must be under **500ms**
  - 99th percentile response time must be under **1000ms**
  - Error rate must stay below **1%**
- Uses `check()` assertions to validate HTTP 200 responses per request
- Pipeline fails automatically if any threshold is not met

---

### 5. Hardened VPN Tunnel Recovery (`testing/healthcheck.sh`)

A hardened tunnel recovery script that monitors and restores the VPN connection with retry logic and persistent logging.

- Checks if the `tun0` interface is active
- If the tunnel is down, attempts to restart OpenVPN up to **5 times** before giving up
- Each attempt is logged with a timestamp to `/var/log/vpn-healthcheck.log`
- Exits with an error code if all retries fail, indicating manual intervention is required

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


### Automated Testing (GitHub Actions)

This repository includes **GitHub Actions workflows** that automatically run tests and system checks.

Workflows are triggered when:

- Code is **pushed** to `main` or `develop`
- A **pull request** is opened
- A workflow is **manually triggered**
- Scheduled health checks run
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





