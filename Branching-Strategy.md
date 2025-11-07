# MOSIP Branching and Release Management Policy

## 1. Purpose
This document defines the standard branching and release management process followed within the MOSIP ecosystem.  

The goal is to ensure:  
- Controlled and traceable development cycles  
- Stable, production-ready releases  
- Clear versioning and maintenance practices across all repositories  

---

## 2. Scope
This policy applies to all repositories under the **MOSIP organization** and to all contributors — internal teams, partners, and community members — participating in MOSIP’s software development lifecycle.  

---

## 3. Branching Overview
MOSIP follows a multi-tier branching model supported by short-lived feature branches. The primary branches are:  

- **master** – Production-ready branch containing the latest stable release version  
- **develop** – Active development branch where ongoing work is integrated  
- **release-<version>** – Release branch created prior to each production release (e.g., `release-1.3.x`)  
- **feature/<issue-id>** – Temporary branch for specific features or enhancements (e.g., `feature/MOSIP-42357`)  

MOSIP adheres to the **Semantic Versioning (SemVer 2.0)** pattern for versioning, where the release branch uses the `x` notation at the patch level (e.g., `release-1.3.x`).  

---

## 4. Branch Descriptions

### 4.1 Master Branch
The master branch always reflects production-ready code
- Represents the latest production-ready code and acts as a pointer to the most recent stable release.  
- Official release commits/tags are created on the corresponding release branch.  
- After a release tag is created, master is updated to point to that tagged commit (i.e., master is repointed to the release).
- Direct development or feature merges into master are discouraged. Instead, completed work is merged into develop and then promoted through the release branch process.
- Builds from master should be deployable to production environments (since master points to a tagged release).

---

### 4.2 Develop Branch
The develop branch serves as the main branch for ongoing development.
- Developers work in private forks or feature branches and submit **Pull Requests (PRs)** to the develop branch.  
- All PRs are reviewed and merged by designated maintainers following the contribution guidelines.  
- **Continuous Integration (CI)** pipelines automatically trigger builds, run automated tests, and generate build artifacts for validation.  
- Code and corresponding tests must be merged together to maintain overall stability, consistency, and test coverage.
- The develop branch always contains the latest integrated development version and serves as the foundation for creating new release-<version> branches. 

---

### 4.3 Release Branch
A `release-<version>` branch (e.g., `release-1.3.x`) is created once the codebase reaches feature freeze, and enters the stabilization & testing phase. 
- Only approved bug fixes, documentation updates, and release-specific changes are merged.  
- Unplanned or unrelated PRs are not accepted at this stage to ensure stability and predictable release quality.
- CI pipelines automatically generate builds, execute regression and validation tests, and verify overall release readiness. 
- Once testing and validation are complete:  
  - A **Git tag** (e.g., `v1.3.0`) is created to mark the official release version.  
  - The master branch is then repointed to this release tag to reflect the latest stable release.
  - The release branch is merged back into **develop** to synchronize any final fixes or version changes.  

**Note:**  
- The branch name (e.g., `release-1.3.x`) may differ from the final release tag (`v1.3.0`). The Git tag (e.g., v1.3.0) uniquely identifies the released version and is used for generating Docker images and Helm charts corresponding to that release.
- The same release branch can be reused for patch releases (e.g., `v1.3.1`, `v1.3.2`) to accommodate critical bug fixes without reopening the entire release cycle.

---

### 4.4 Feature Branch
Feature branches are used for isolated development of new functionalities or significant enhancements.
- Typically named `feature/<issue-id>` or just the issue ID itself (e.g., `feature/MOSIP-42357` or `MOSIP-42357`).
- Created from **develop** and used for major or long-running changes that require focused development and testing.
- Developers work independently in these branches to avoid impacting the stability of the main development branch.
- PRs are reviewed and approved by feature owners or designated maintainers before merging into **develop**.  
- Once merged, feature branches are deleted to maintain repository hygiene and keep the branch list clean.
- In some cases, feature development may occur in external repositories (for example, by partner teams or contributors). Once the implementation is ready, the owning team can raise a PR to merge changes into MOSIP’s develop branch for review and integration.

---

## 5. Versioning Policy
MOSIP follows **Semantic Versioning (SemVer 2.0)** with a three-part version format:  

<major>.<minor>.<patch>

**Example:** `1.3.0`  

- A new release branch (e.g., `release-1.3.x`) is created from **develop** when the codebase is ready for stabilization and release preparation.
- All **POM** versions in that release branch are updated to the corresponding snapshot version, e.g., `1.3.0-SNAPSHOT`.  
- Active development continues in the **develop** branch using the next snapshot version, e.g., `1.4.0-SNAPSHOT`.  
- POM versions across all modules within a repository remain consistent to ensure dependency alignment and predictable build behavior.

**Note:**  
The previously used `<build>` identifier (e.g., `1.2.0.1`) is deprecated in favor of the SemVer 2.0 three-part format for better compatibility and clarity.  

---

## 6. Tagging and Build Artifacts
- All official releases are identified using **Git tags** that follow the convention: v<release_version> (e.g., v1.3.0) 
- Tags are created from the corresponding release branch once the release is finalized and validated. 
- **Docker images** and **Helm charts** are built and published using the same release tag to ensure version alignment across all deployable components.
- Build artifacts generated through CI/CD pipelines (e.g., JARs, Docker images, Helm charts) must carry consistent version identifiers across all modules and services. 
- This ensures reliable traceability between source code, container images, and deployed environments.

---

## 7. Governance
- Branch creation and deletion rights are managed by repository maintainers.  
- Merges to **master** or **release** branches require at least one maintainer review and successful CI validation.  
- Tag creation for official releases is handled by the **release management team**.  

