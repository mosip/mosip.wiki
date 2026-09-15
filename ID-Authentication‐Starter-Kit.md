# Before You Start Coding

Curious about the module you are planning to contribute to? Start here!

This section will help you understand **what the module does, the problem it solves, and how it fits into the MOSIP ecosystem**.

Once you have the basics, use the references below to explore its functionality, see it in action, understand its architecture and APIs, and dive deeper into specific features.

---

## 1. About the Module

### What is it?

**ID Authentication** is a MOSIP service that verifies an individual's identity using different authentication methods configured by the country.

It supports multiple authentication types, including:

- **Yes/No Authentication:** Verifies whether the provided identity details match the records in the MOSIP ID Repository and returns a yes/no response.
- **KYA (Know Your Applicant) Authentication:** Provides verified identity attributes based on the authentication request and configured policies.
- **Biometric Authentication:** Uses biometrics such as fingerprint, iris, or face for identity verification.
- **Demographic Authentication:** Verifies identity using demographic attributes such as name, date of birth, gender, address, etc.
- **OTP-based Authentication:** Uses a one-time password sent to a registered contact method to verify the resident.
- **Password-based Authentication:** Uses a password as an authentication factor where configured.
- **Multi-Factor Authentication (MFA):** Combines two or more authentication factors, such as biometric + OTP or demographic + OTP, to provide stronger identity verification.

### Why does it exist?

It enables trusted identity verification without exposing an individual's complete identity data.

It helps applications and services confirm that a person is the rightful holder of a MOSIP-issued identity, supporting use cases such as:

- Service access
- Identity verification
- Authentication workflows

### Who uses it?

- **Residents** – Use ID Authentication to prove their identity when accessing services.
- **Partner Applications** – Use the authentication service to verify a resident’s identity as part of their business or service workflows.
- **Other MOSIP Components** – Integrate with ID Authentication to perform identity verification as part of authentication or service flows.
- **Administrators** – Configure and manage authentication-related policies and settings.

---

## 2. Important Documentation & Reference Links

| Resource | Purpose | Reference Link |
|---|---|---|
| **Product Documentation** | Understand functionality | [ID Authentication \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/id-lifecycle-management/identity-verification/id-authentication) |
| **Demo / Functional Overview** | Demonstration of the module/product | [ID Authentication Services \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/id-lifecycle-management/identity-verification/id-authentication-services) |
| **API Documentation - Internal Service** | Understand interfaces | [ID Authentication Internal Service](https://mosip.github.io/documentation/1.2.0/authentication-internal-service.html) |
| **API Documentation - OTP Service** | Understand interfaces | [ID Authentication OTP Service](https://mosip.github.io/documentation/1.2.0/authentication-otp-service.html) |
| **API Documentation - Authentication Service** | Understand interfaces | [ID Authentication Service](https://mosip.github.io/documentation/1.2.0/authentication-service.html) |
| **Module README** | Technical overview | [GitHub - mosip/id-authentication](https://github.com/mosip/id-authentication#id-authentication) |
| **Design Documents** | Understand specific features | N/A |
| **Local Deployment Guide** | Deploy the module locally and set up, test, and work on it in a local environment | 1. [ID Authentication Service Developer Guide](https://docs.mosip.io/1.2.0/modules/id-authentication-services/id-authentication-service-developer-guide)<br>2. [ID Authentication OTP Service Developer Guide](https://docs.mosip.io/1.2.0/modules/id-authentication-services/id-authentication-otp-service-developer-guide)<br>3. [ID Authentication Internal Service Developer Guide](https://docs.mosip.io/1.2.0/modules/id-authentication-services/id-authentication-internal-service-developer-guide) |
| **Try It Out** | Sandbox / collaboration environment to experience the product/module | N/A |
| **Source Code** | Quick reference to view, clone, and fork the repository | [GitHub - mosip/id-authentication](https://github.com/mosip/id-authentication) |
| **Releases** | Understand changes and features introduced in each release | [Releases \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/roadmap-and-releases/releases) |
| **Release Versioning** | Understand the release versioning approach followed by MOSIP after v1.2.0 | [Versioning Policy \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/roadmap-and-releases/releases/versioning-policy) |
| **Roadmap** | Understand upcoming features and identify contribution opportunities | [Roadmap \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/roadmap-and-releases/roadmap) |
| **Community** | Understand the MOSIP community and contribution guidelines | [Community \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/community) |
| **FAQ / Troubleshooting** | Ask questions, clarify doubts, and find solutions to common issues | [All Things MOSIP](https://community.mosip.io/) |