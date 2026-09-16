### Before You Start Coding

Curious about the module you are planning to contribute to? Start here!

This section will help you understand **what the module does, the problem it solves, and how it fits into the MOSIP ecosystem**.

Once you have the basics, use the references below to explore its functionality, see it in action, understand its architecture and APIs, and dive deeper into specific features.

---

### 1. About the Module

The Partner Management System (PMS) is the module in MOSIP that onboards, manages, and governs the lifecycle of external and internal partners who integrate with the platform, handling registration, policy mapping, certificate management, and access configuration for each partner type.

**What is it?**

PMS is a web-based application and set of backend services that lets partner organizations register with a MOSIP deployment and lets Partner Admins configure, approve, and manage what those partners are allowed to do — such as which policies, credential types, or biometric extractors they are mapped to.

**Why does it exist?**

MOSIP deployments rely on an ecosystem of external partners (Auth Partners, Credential Partners, Online Verification Partners, Manual Adjudication Partners, etc.) who need controlled, auditable access to identity services. PMS exists to standardize and secure that onboarding — enforcing policy-based access, certificate validation, and approval workflows — instead of ad-hoc or manual partner setup, which would be error-prone and hard to govern at scale.

**Who uses it?**

- **Partner Admins** — Approve/reject policy requests, configure biometric extractors, manage certificates, and deactivate partners.
- **Partners** (Auth, Credential, Online Verification, Manual Adjudication, etc.) — Self-register, request policies, upload certificates, and map credential types/extractors.
- **Other MOSIP modules** (IDA, DataShare, Key Manager, eSignet, etc.) — Consume partner-policy mappings and certificates managed by PMS to validate requests at runtime.
- **Adopting country governments and their local implementation teams** — MOSIP has had 31 country engagements to date across Asia Pacific, Africa, and Latin America/the Caribbean, including live deployments in the Philippines, Ethiopia (Fayda ID), and Zambia, where PMS underpins partner onboarding for national ID and G2P programs.
- **System Integrators (SIs)** implementing MOSIP for these countries — Notable names from the MOSIP Marketplace include Tata Consultancy Services, Infosys, LTIMindtree, Deloitte, EY, Thales, In Groupe, Protean eGOV Technologies, Zetes, Veridos GmbH, and RailTel, among others.

---

### 2. Important Documentation & Reference Links

| Resource | Purpose |
| --- | --- |
| [Product Documentation](https://docs.mosip.io/1.2.0/id-lifecycle-management/support-systems/partner-management-services) | Understand functionality |
| [Technology Stack](https://docs.mosip.io/1.2.0/id-lifecycle-management/support-systems/partner-management-services/develop/technology-stack) | Languages, frameworks, and versions in use |
| [Architecture](https://docs.mosip.io/1.2.0/id-lifecycle-management/support-systems/partner-management-services/develop/architecture) | Understand design |
| [API Documentation](https://mosip.stoplight.io/docs/partner-management-portal-revamp/9gocrsuokwriu-policy-manager-services-api-documentation) | Understand interfaces |
| [Postman Collection](https://github.com/mosip/mosip-onboarding/blob/master/onboarding.postman_collection.json) | Try the APIs locally |
| [Releases](https://docs.mosip.io/1.2.0/roadmap-and-releases/releases) | Version history and test reports |
| [Module README](https://github.com/mosip/partner-management-services/blob/v1.3.0-beta.5/README.md) | Technical overview |
| [Design Documents](https://github.com/mosip/partner-management-services/tree/v1.3.0-beta.5/docs) | Understand specific features |
| [Try it Yourself](https://pmp.collab.mosip.net/#/pmp/home) | Hands-on with a live deployment, no setup |
| [End User Guides](https://docs.mosip.io/1.2.0/id-lifecycle-management/support-systems/partner-management-services/functional-overview) | Explore the user journeys |