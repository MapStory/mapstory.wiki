### Tests
- Completing the automated testing suite and increase test coverage from 57% to as close to 100% as is possible and practical.
- Enforce test passage before deploying code
- Deploy health check service and tie to notifications so users know if services should be down
- Audit current error messages and improve to ease user frustration and confusion.

### Github Management
- Create a process and roles/responsibilities for systematically addressing user identified bugs in Github so that bugs are regularly addressed but don't derail new development efforts. Define a system of classifying bug severity to help the team better prioritize and address bugs.
- Finalize and commit to issue management and reporting/labelling conventions as specified in this Wiki in order to make it easy for new developers to engage with our project

### Infrastructure Improvements
- Get back up to core GeoNode
- Get back up to latest on OS-Geo Importer
- Fix build process to work better with OS-Geo Importer
- Transition to Docker based deployments
  - This will make testing various deployment scenarios easier (e.g. exact clone of Production)
  - GeoNode and other dependencies are starting to use Docker, so it'll be easier if we follow
  - Minimize differences between Prod and Test environments
  - Long term, splitting up all of the components into separate containers will ease horizontal scaling

### Data Migration Completion
- Brief product owners on performance implications of having legacy data and stories on mapstory.org to enable decision making
- Complete basic triage using list of priority "power user" accounts: 1) fix what we can fix 2) Delete what never worked 3) Give work back to users that they can do
- Ensure only working layers and stories are published

