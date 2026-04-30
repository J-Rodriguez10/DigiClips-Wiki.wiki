_Owner: Jesus Rodriguez, Pramit Patel, Humberto Pineda | Last updated: 2026-03-07 | Status: Draft_

# Decision Log (short design notes)

> Small entries with: the question, options, the choice, and why (date + owner). Prevents re-hashing old debates and shows your reasoning to graders.

## Decision entries
Use short entries so decisions are easy to audit and do not require re-hashing.

### Template
- **Date:** YYYY-MM-DD
- **Owner:** @name
- **Question:** TBD
- **Options considered:** A) TBD, B) TBD, C) TBD
- **Decision:** TBD
- **Why:** TBD
- **Consequences:** TBD

---

## Entries

### Entry 1
- **Date:** 2026-01-20
- **Owner:** Humberto Pineda
- **Question:** How should the frontend communicate with the backend service while using AWS Lightsail? 
- **Options considered:**  
  A) Should we just expose the backend port directly to the internet  
  B) Use Apache reverse proxy routing  
  C) Combine frontend and backend into a single instance
- **Decision:** Use Apache reverse proxy routing.
- **Why:** While having an exposed backend port would be the easiest, it's not the safest. Ultimately, since Apache was already included in the Bitnami Lightsail instance, Apache would just need to be configured to keep the backend internal but the frontend public. 
- **Consequences:** API requests will be routed through Apache, and then internally sent to the backend. Configuring the Apache ports will take some trial and error, but the benefits are that it improves security and makes request handling more consistent.

---

### Entry 2
- **Date:** 2026-01-20
- **Owner:** Humberto Pineda
- **Question:** What service should be used to keep the Node.js backend instance running?
- **Options considered:**  
  A) Run the backend manually using Node
  B) Use PM2  
  C) Keep the current structure 
- **Decision:** Use PM2 as the backend process manager.
- **Why:** The current structure isn't optimized correctly, and isn't using the AWS features to their full potential. PM2 is a more modern way to keep the backend process running, and it already comes with the AWS instance.  PM2 keeps the Node.js process alive and automatically restarts it if it crashes or the server restarts. In addition, it also gives a clean slate to properly document the setup.
- **Consequences:** The backend now runs as a persistent service and uses modern technology with better scalability. 

---

### Entry 3
- **Date:** 2026-01-25
- **Owner:** Pramit Patel
- **Question:** What would be the best way to test the infrastructure without interrupting other teams' work since it's a shared AWS project? 
- **Options considered:**  
  A) Create separate AWS instances for testing  
  B) Test only locally
- **Decision:** Use separate AWS instances when testing infrastructure changes.
- **Why:** Testing on main was never an option, we knew we were going to change the infrastrcuture but we werent sure.to what extent. While we initially started testing changes locally, that was unsustainable as changes impacted other systems. So, ultimately, forking the repo along with creating a personal AWS instance was picked.
- **Consequences:** While it was more expensive and more work, experimentation became safe, and mistakes made would not impact other teams. 
---

### Entry 4
- **Date:** 2026-01-28
- **Owner:** Pramit Patel
- **Question:** How should future deployment automation be approached?
- **Options considered:**  
  A) Continue fully manual deployment  
  B) Investigate CI/CD workflows gradually  
- **Decision:** Begin exploring CI/CD improvements while keeping manual deployment as the current approach.
- **Why:** The infrastructure was still being stabilized, so gradual experimentation with automation allowed improvements without disrupting the working environment.
- **Consequences:** Future teams will be able to extend automation once the infrastructure becomes more stable.

---

### Entry 5
- **Date:** 2026-02-08
- **Owner:** Jesus Rodriguez
- **Question:** Is simply having documentation enough to streamline onboarding? 
- **Options considered:**  
  A) Only include written-up docs
  B) Incorporate videos/tutorials 
- **Decision:** Incorporate videos/tutorials 
- **Why:** While creating/editing videos takes more time, since there is a steep learning curve for this project, it made sense to dedicate more time to finding and creating tutorials to attach to the project. In addition, others learn better visually. 
- **Consequences:** Future contributors will now have access to written and visual resources to better learn the material.

---

### Entry 6
- **Date:** 2026-02-12
- **Owner:** Jesus Rodriguez
- **Question:** How detailed should the pull request and issue templates be?
- **Options considered:**  
  A) Detailed templates breaking down what is expected (with examples)
  B) Minimal templates with a small example
- **Decision:** Minimal templates with a small example
- **Why:** Initially, the templates included multiple examples, but that was scrapped after receiving peer feedback. Instead, we opted for a concise template with a few clear examples.
- **Consequences:** The templates now have enough details to give structure and avoid unnecessary bureaucracy that slows progress. 


--- 
### Entry 7
 **Date:** 2026-02-26
- **Owner:** Pramit Patel
- **Question:** How should we run automated testing/health checks on services? 
- **Options considered:**  
  A) A full-system-wide health check is run daily
  B) Targeted health checks
- **Decision:** Targeted 
- **Why:** Running full health checks daily is resource-heavy and would slow the CI/CD pipelines, and on-demand checks are missing early warnings.
- **Consequences:** Reduce resource usage and faster pipeline runs; testing reveals lots of legacy code vulnerabilities. 


---

### Entry 8
- **Date:** 2026-04-30
- **Owner:** Pramit Patel
- **Question:** How should the tunnel recovery script handle failed restart attempts?
- **Options considered:**  
  A) Single restart attempt with no logging  
  B) Retry loop with persistent logging  
- **Decision:** Retry loop with persistent logging to `/var/log/vpn-healthcheck.log`.
- **Why:** One attempt was too fragile — if the tunnel didn't come back up immediately, the script would just quit with no record of what happened. Adding a retry loop and timestamped logs made failures actually diagnosable.
- **Consequences:** Script now retries up to 5 times before giving up, and every attempt is logged, making it easier to debug when things go wrong.

---

### Entry 9
- **Date:** 2026-04-30
- **Owner:** Pramit Patel
- **Question:** Should the k6 load test just collect data or actually enforce performance standards?
- **Options considered:**  
  A) Run the test and check results manually  
  B) Add thresholds that fail the pipeline if not met  
- **Decision:** Add thresholds that fail the pipeline.
- **Why:** Just running the test and eyeballing results meant performance regressions could slip through unnoticed. Thresholds make the CI pipeline do the work instead.
- **Consequences:** Pipeline now automatically fails if the deployment doesn't hold up under 2,000 VUs, so degraded performance gets caught before anything merges.
