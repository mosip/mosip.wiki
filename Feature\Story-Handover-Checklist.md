# Community Checklists

## 🧑‍💻 Checklist for Contributor

| Task | Status | Date | Reference/Comments |
| :--- | :--- | :--- | :--- |
| Ensure that all open pull requests (PRs) in the current release branch are reviewed and merged. |   |   |   |
| "Code freeze in effect for the release branch, created from the develop branch. No further code changes until release completion."  |   |   |   |
| "Ensure that during release branch creation, updating the helm chart version for all service images is also mentioned in the DSD or inform the DevOps team." |   |   |   |
| Update Artifactory with required artifact versions for scheduled releases. |   |   |   |
| Remove SNAPSHOT references: Review POM files: check main version and dependencies, remove SNAPSHOT references for non-release dependencies. After this activity is completed, we have to cross check all the pom file with SNAPSHOT dependency and make sure the repository belonging to that is in the release repo list. Review Readme file for any SNAPSHOT references  |  |   |   |
| DB scripts and upgrade script are ready. File names must include correct SQL 'From' and 'To' versions. |   |   |   |
| "If table structure or schema is changed, update the same for data archival."  |   |   |   |
| Inform DevSecOps team for any change in the deployment script and make sure the script is updated before the sprint handover  |   |   |   |
| Confirm default values in configuration files on the release branch.  |   |   |   |
| Confirm debug log is disabled. |   |   |   |
| Update Repos & Sonar Reports  |   |   |   |
| Update POM versions  |   |   |   |
| Create branch from mosip-config master branch and include the config changes for the release + config changes for latest released dependent modules (referring the the release notes of the released dependent module.  |   |   |   |
| Check all the internal dependency library versions in the POM file and compare with the latest release confluence page and update with the latest release version.  |  |   |   |
| Check the builds of all the repositories and ensure all the necessary artifacts are published to nexus / npm and all the builds are successful |   |   |   |
| Compare the artifactory release branch with master and ensure only the changes relevant to this release is available as delta change. |   |   |   |
| Check and update the JDK/JRE images in docker file for repo and sub repos. The images should be referred from mosipid or from official docker images.  |   |   |   |

---

## 🧠 Checklist for Mentor

| Task | Status | Date | Reference/Comments |
| :--- | :--- | :--- | :--- |
| Define high-level design guide for the development. |   |   |   |
| "Conduct a thorough review of the default values for all configuration changes, encompassing properties, JSON files in the config server, templates, policies, default DML, and other relevant settings to ensure accuracy and consistency."  |  |   |   |
| "Review Artifactory (e.g. i18, All dependent Jar version, plugins, ICU4J, HSM client, etc)."  |   |   |   |
| "Confirm DB upgrade script is added, verified, and properly named with correct 'From' and 'To' versions."  |   |   |   |
| Review critical code and confirm compliance with MOSIP standards. |   |   |   |
| Review API docs in Stoplight for detailed descriptions upto the fields level and the same is exported and moved into the document folder of the repositories.  |   |   |   |
| Verify repo list for the release).  |  |   |   |