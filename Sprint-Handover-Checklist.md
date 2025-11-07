We operate on a two-week sprint cycle with clearly defined deliverables for each iteration. Contributors are expected to demonstrate measurable progress in their respective areas of commitment during each sprint. A sprint shall be considered complete only upon successful completion and verification of all items specified in this checklist.

## 📝 Sprint Handover Checklist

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
| Has **Annexure-2 (Sonar Scan Images)** been updated? | | | |
| If the following conditions are observed: "Code coverage < 80%", "Reliability, Security, or Maintainability rating > 1, or" "Code duplication > 3%", then has a corresponding **bug** been created and planned for the next sprint? | | | |
| If any **open-source libraries, files, or APIs** are used, has license compatibility been verified as per the MOSIP License Compliance Guidelines? | | | <DSD here> |
| When moving code to the release branch, has the **Helm chart version** been updated to remain synchronized with code changes (as detailed in Confluence)? | | | <Bug Link> |
| Have any **breaking changes** been communicated to the mentor to ensure dependent modules are updated accordingly? | | | <Task link> |
