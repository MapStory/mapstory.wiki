### Address tech debt left from 2016
- This needs more detail & definition

### Prevent regressions
- Completing the automated testing suite.
- Establish standard best practices for new development, create a process to support them, and ensure they are followed
- Increase test coverage from 57% to as close to 100% as is possible and practical
- Tests can be added as we do refactor work and touch different areas of the site
- Set benchmarks for areas that won't see new development in the near term
- Create a process for systematically addressing bugs
 - So that bugs are regularly addressed but don't derail new development efforts, define a system of classifying bug severity to help the team better prioritize and address bugs.
- Following clear process of moving code from local environments to demo.mapstory.org, to mapstory.org, and a few weeks following, to storyscapes.geointservices.io

### Get back up to date with core GeoNode
- Needs better definition.

### Prep for Composer Improvements
- StoryTools refactor
- Remove old code

### Infrastructure improvements
- Fix build process to work better with OS-Geo Importer
- StoryScapes Devops work
 - caching at most every level and auto deploying more servers as resources get maxed out
 - Set up Redmine
 - Code in GitLab
 - Building in Jenkins
 - About.yml (in project) compliant with 18F standard
 - “Sidecar” GitLab project for additional .yml files to support automated security artifact generation
 - Jenkins build tied in with:
  - SonarQube
  - HP Fortify (maybe findbugs in the future)
  - OWASP ZAP
  - Ion Channel
  - Nessus/OpenScap
- Manual research for vulnerabilities (especially for code not covered by scanning suite)
 - Remediation identified for any vulnerabilities
 - GEOAXiS Integration (once inside UC)

### Data Model Architecture Mapping
- Evaluate initial gazetteer work done by Rob Atkinson and complete an exercise that clearly maps out a comprehensive data modal for MapStory that can result in detailed User Stories to be pursued in the Data Model Improvements epic
- By having the data model mapping conversation during the technical debt period, we can provide lead time for any issues that need to be addressed with dependencies prior to engaging in the Data Model Improvements epic (i.e. with OS-geo importer or Geogig)
