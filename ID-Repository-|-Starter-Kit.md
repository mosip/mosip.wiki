# Before You Start Coding

Curious about the module you are planning to contribute to? Start here!

This section will help you understand **what the module does, the problem it solves, and how it fits into the MOSIP ecosystem**.

Once you have the basics, use the references below to explore its functionality, see it in action, understand its architecture and APIs, and dive deeper into specific features.

---

## 1. About the Module

### What is it?

**ID Repository (ID Repo)** is the MOSIP component that securely stores and manages the identity information of registered residents.

It maintains the resident's **demographic and biometric data** associated with their **Unique Identification Number (UIN)** and provides this information to authorised MOSIP services when required.

### Why does it exist?

It provides a **central, secure source of truth for resident identity data after registration**.

It enables MOSIP to:

- Retrieve identity information.
- Update identity information.
- Manage identity information throughout the identity lifecycle.
- Support secure access to identity data.
- Maintain data integrity.
- Ensure auditability of identity-related operations.

### Who uses it?

- **MOSIP Components** – Registration Processor, Authentication, ID Lifecycle, and other authorised services retrieve or update identity information through ID Repo.
- **Residents** – Their identity information is maintained in ID Repo and updated through authorised identity lifecycle processes.
- **Registration Processes** – Use ID Repo to store the final identity record after successful registration and processing.
- **Authorised Partners/Services** – Can access identity information through approved MOSIP interfaces and workflows, subject to the required permissions and policies.

---

## 2. Important Documentation & Reference Links

| Resource | Purpose | Reference Link |
|---|---|---|
| **Product Documentation** | Understand the functionality of ID Repository. | [ID Repository \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/id-lifecycle-management/identity-issuance/id-repository) |
| **End User Guide** | Demonstration and overview of the module/product. | [ID Repository \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/id-lifecycle-management/identity-issuance/id-repository) |
| **API Documentation** | Understand the interfaces and APIs exposed by ID Repository and related services. | [Credential Request Generator](https://mosip.github.io/documentation/1.2.0/credential-request-generator.html#tag/Credential-Request-Generator) <br><br> [ID Repository Identity Service](https://mosip.stoplight.io/docs/id-repository-identity-service/58be2dc1a24f0-id-repository-identity-service) <br><br> [Credential Store](https://mosip.github.io/documentation/1.2.0/credential-service.html#tag/Credential-Store) <br><br> [Data Share Service API Documentation](https://mosip.github.io/documentation/1.2.0/data-share-service.html) <br><br> [ID Repository Identity Service](https://mosip.github.io/documentation/1.2.0/identity-service.html) |
| **Module README** | Get a technical overview of the module and its components. | [GitHub - mosip/id-repository](https://github.com/mosip/id-repository#id-repository) |
| **Design Documents** | Understand specific features, designs, and technical flows. | [ID Repository Design Documents](https://github.com/mosip/id-repository/tree/master/docs/design) |
| **Local Deployment Guide** | Set up, test, and work on the module in a local environment. | [ID Repository - Local Setup](https://github.com/mosip/id-repository/tree/master#local-setup-for-development-or-contribution) |
| **Try It Out** | Explore the product/module in the MOSIP sandbox or collaborative environment. | NA |
| **Source Code** | Quickly view the source code and fork it to an individual GitHub account. | [GitHub - mosip/id-repository](https://github.com/mosip/id-repository/tree/master) |
| **Releases** | Understand the changes and features introduced across releases. | [Releases \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/roadmap-and-releases/releases) |
| **Release Versioning** | Understand the **release versioning approach followed by MOSIP after the v1.2.0 release**, including how versions are structured and maintained across different components. | [Versioning Policy \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/roadmap-and-releases/releases/versioning-policy) |
| **Roadmap** | Understand upcoming features and identify potential items for contribution. | [Roadmap \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/roadmap-and-releases/roadmap) |
| **Community** | Understand the MOSIP community space and learn about the guidelines to follow while contributing. | [Community \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/community) |
| **FAQ / Troubleshooting** | Ask questions, clarify doubts, and find solutions to common issues. You can also search for similar issues or previously discussed problems to troubleshoot and resolve issues faster. | [All things MOSIP](https://community.mosip.io/) |