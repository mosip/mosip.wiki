We operate on a two-week sprint cycle with clearly defined deliverables for each iteration. Contributors are expected to demonstrate measurable progress in their respective areas of commitment during each sprint. A sprint shall be considered complete only upon successful completion and verification of all items specified in this checklist.

## 📝1. Checklist for Code Contributors

| Task | Status | Date | Reference/Comments |
| :--- | :--- | :--- | :--- |
| Has the design been reviewed and approved by the mentor? | | | |
| Is the feature or sub-feature fully implemented and verified? | | | |
| Have all relevant unit test cases been added and executed successfully? | | | |
| Has the **Design Document** been updated to reflect the latest changes? | | | |
| Has the **Feature Document** been updated with current implementation details? | | | |
| If any new APIs were added, have the corresponding API test cases been created and their results verified? | | | |
| If UI elements were modified, have the related UI test cases been added and validated successfully? | | | |
| If deployment scripts were modified, has verification been performed for: Deployed component images, Artifactory contents, Configuration updates | | | |
| Have the test automation cron jobs been executed from the mosipid image, and have the reports been compared with the benchmark numbers? | | | |
| Has the related GitHub issue been updated to **“Fixed”** status? | | | |
| Is the **traceID** logged in both access and application logs, ensuring end-to-end traceability across dependent services? | | | |
| Does the **Stoplight API documentation** provide comprehensive field-level details and explanations? | | | |
| Have you verified the Stoplight documentation for completeness and exported it to the documents folder within the relevant repository? | | | |
| Is the **Swagger documentation** complete and synchronized with Stoplight? | | | |
| Is a corresponding **Postman collection** maintained in GitHub for the implemented APIs? | | | |
| If table structures or database schemas were modified, has the **data archival process** been reviewed and updated accordingly? | | | |
| Have any newly added properties been reviewed and approved by the mentor? | | | |
| If deployment scripts were modified, has the **DevSecOps team** been notified, and the updated scripts reviewed before the sprint handover? | | | |
| Has Sonar Scan reports been updated? | | | |
| If the following conditions are observed: "Code coverage < 80%", "Reliability, Security, or Maintainability rating > 1, or" "Code duplication > 3%", then has a corresponding **bug** been created and planned for the next sprint? | | | |
| If any **open-source libraries, files, or APIs** are used, has license compatibility been verified as per the MOSIP License Compliance Guidelines? | | | <DSD here> |
| When moving code to the release branch, has the **Helm chart version** been updated to remain synchronized with code changes (as detailed in Confluence)? | | | <Bug Link> |
| Have any **breaking changes** been communicated to the mentor to ensure dependent modules are updated accordingly? | | | <Task link> |


## 📝 2. Checklist for Test Automation Contributors

| Checklist Item | Notes/Details |
| :--- | :--- |
| [cite_start]Has the **module or feature design** been reviewed and approved by the **mentor**?  | |
| [cite_start]At sprint handover to QA, do **automated tests** for the relevant track or affected modules show **zero failures** when run from the **mosipdev2 image** in the staging environment?  | |
| [cite_start]Have all **test failures**, if any, been logged as bugs and **resolved** before the next sprint handover?  | |
| [cite_start]Have all **open-source libraries, code, files, or APIs** used been reviewed for **license compliance**?  [cite_start]| https://mosip.atlassian.net/wiki/spaces/ENGG/pages/1527250945  |
| [cite_start]Have all **Dependabot pull requests** for version or security updates been reviewed?  | [cite_start]Have the necessary updates been merged, and tasks created for pending updates in the upcoming sprint?  |
| Dependabot may create pull requests for version and security updates. [cite_start]Please plan to review, merge, and create tasks for these in the upcoming sprint  | |
| **Update Annexure-1. (Test Automation Results)[cite_start]**  | |


## 📝 2.checklists for Manual Testing Contributions 

| Checklist Item | Notes/Details |
| :--- | :--- |
| [cite_start]Have all **relevant test cases** for the affected modules or track been **created and reviewed**?  | |
| [cite_start]Do the test cases cover all **critical workflows, edge cases, and negative scenarios**?  | |
| [cite_start]Have you documented the **configuration, database changes, and database updates** needed for the test cases?  | |
| [cite_start]Are **test data and test accounts** prepared and validated for use?  | |