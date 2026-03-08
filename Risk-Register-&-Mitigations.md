_Owner: Jesus Rodriguez, Pramit Patel, Humberto Pineda | Last updated: 2026-03-07 | Status: Draft_

# Risk Register & Mitigations

## Purpose
Track risks explicitly so the team can mitigate early and demonstrate awareness to graders.

## Risk register

| Risk | Probability | Impact | Trigger | Mitigation | Owner | Status |
|------|-------------|--------|---------|------------|-------|--------|
| VPN connection failure preventing database access | M | H | Backend cannot retrieve data from database | Verify VPN configuration and confirm connection before testing deployments | Team | Open |
| Limited access to sponsor infrastructure | M | H | Database or network issues cannot be fixed by the team | Coordinate with sponsors before making infrastructure changes | Team | Open |
| Misconfiguration of AWS instance | M | M | Frontend or backend fails to start after deployment | Use documented deployment steps and replicate the environment before making changes | Team | Open |
| Multiple teams modifying the same repository | M | M | Merge conflicts or unclear changes | Use pull request templates and follow contribution guidelines | Team | Open |
| Limited automated testing | H | M | Bugs introduced during updates | Perform manual checks and encourage future teams to add automated test cases | Team | Open |
| Unexpected AWS costs | L | M | Incorrect instance configuration or excessive resource use | Monitor AWS usage and avoid unnecessary instances | Team | Open |