This section defines the required documentation structure for submitting **Pull Requests (PRs)** to any repository under the organization.  

The purpose is to ensure consistency, traceability, and clarity across all code changes, thereby maintaining high-quality standards and smooth collaboration between contributors and reviewers.

Head below to see the **suggested PR template** along with an **example** for reference.

---

## Summary
Provide a brief description of the purpose of this PR and the issue it addresses.


## Issue Reference
Mention the related issue ID or JIRA reference.  
Example: Fixes: MOSIP-42357


## Type of Change
Mention one or more of the following options as applicable:
- Feature  
- Bug Fix  
- Refactor  
- Documentation Update  


## Description of Changes
Provide a concise summary of the code or configuration changes introduced in this PR.

## Developer Certificate of Origin (DCO) Signoff
 **Every commit** in a pull request must include a `Signed-off-by:` line with a name and email address that matches the commit author. This is **enforced automatically** as a required GitHub check. Pull requests with unsigned commits will be blocked from merging until every commit in the PR is signed off. This applies to all contributions — code, configuration, scripts, and documentation — regardless of whether the change is large or small, and regardless of whether an AI coding tool assisted in producing it. 

## Testing Details
Describe how this change was tested. Include:
- Unit or integration tests performed  
- Manual test results or screenshots (if applicable)  

---

## Example

### Summary
Added retry logic to handle network timeouts during credential issuance.

### Issue Reference 
Fixes: MOSIP-42781


### Type of Change
Bug Fix

### Description of Changes
- Introduced a retry mechanism in the credential issuance service.  
- Added configuration parameters for retry count and delay.  
- Updated corresponding unit tests to cover new logic.  

### Developer Certificate of Origin (DCO) Signoff
- Signed-off-by: Your Name <your.email@example.com>

### Testing Details
- Verified retries with simulated network failures.  
- All existing test cases passed successfully in CI.  

---

## Checklist
Ensure the following items are completed before submitting the PR:
- Code follows MOSIP’s coding and branching standards  
- Relevant tests have been added or updated  
- Documentation is updated (if applicable)  
- The PR has been reviewed and approved by the module owner or maintainer  

