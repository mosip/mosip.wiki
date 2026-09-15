# Before You Start Coding

Curious about the module you are planning to contribute to? Start here!

This section will help you understand **what the module does, the problem it solves, and how it fits into the MOSIP ecosystem**.

Once you have the basics, use the references below to explore its functionality, see it in action, understand its architecture and APIs, and dive deeper into specific features.

---

## 1. About the Module

### What is it?

The **Admin module** is MOSIP’s administrative control centre. It provides a web-based portal and APIs that allow authorised administrators to manage the resources and configuration needed to operate the MOSIP platform.

This includes:

- Registration centres
- Devices
- Machines
- Users
- Master data
- Selected registration operations such as:
  - Checking packet status
  - Retrieving lost RIDs
  - Resuming paused registration packets

### Why does it exist?

It provides a central and controlled way to configure and operate MOSIP.

Instead of managing resources and system data directly in the database, authorised administrators can manage them through defined roles and permissions.

The Admin module also supports:

- Country-specific master data
- Resource mapping
- Key-related operations
- Registration administration
- Role-based access and permissions

This helps ensure that the platform is configured and operated **consistently, securely, and in a controlled manner**.

### Who uses it?

- **Global Administrators** – Manage resources and configurations across the wider MOSIP deployment.
- **Zonal Administrators** – Manage resources within their assigned administrative zones.
- **Registration Administrators** – Perform registration-related administration such as checking packet status, retrieving lost RIDs, and managing paused registration processing.
- **Master Data Administrators** – Manage country-specific master data such as locations, documents, machine types, and other configuration data.
- **Key Makers / Security Administrators** – Perform authorised key and certificate-related operations through the Admin portal.
- **Registration Officers / Supervisors and other MOSIP users** – Their users, zones, centres, machines, and devices can be managed and mapped through the Admin module.
- **MOSIP Platform** – Uses the master data and resource configurations maintained through the Admin module to support identity registration and lifecycle operations.

---

## 2. Important Documentation & Reference Links

| Resource | Purpose | Reference Link |
|---|---|---|
| **Product Documentation** | Understand functionality | [Administration \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/id-lifecycle-management/support-systems/administration) |
| **Demo Video / End User Guide** | Demonstration of the module/product | [Admin Portal User Guide](https://docs.mosip.io/1.2.0/id-lifecycle-management/support-systems/administration/test/admin-portal-user-guide) |
| **Architecture** | Understand design | [Architecture \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/readme/technology/architecture) |
| **API Documentation** | Understand interfaces | [Admin Service](https://mosip.github.io/documentation/1.2.0/admin-service.html) |
| **Module README** | Technical overview | [GitHub - mosip/admin-services](https://github.com/mosip/admin-services#mosip-admin-services) |
| **Design Documents** | Understand specific features | N/A |
| **Local Deployment Guide** | Deploy the Admin module locally, enabling developers to set up, test, and work on the module in their local environment | [Admin Services Developer Guide](https://docs.mosip.io/1.2.0/modules/administration/admin-services-developers-guide) |
| **Try It Out** | Sandbox / collaboration environment to experience the product/module | [Admin Portal](https://admin.collab.mosip.net/) |
| **Releases** | Understand the changes and features introduced in each release | [Releases \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/roadmap-and-releases/releases) |
| **Release Versioning** | Understand the release versioning approach followed by MOSIP after the v1.2.0 release, including how versions are structured and maintained across different components | [Versioning Policy \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/roadmap-and-releases/releases/versioning-policy) |
| **Roadmap** | Understand upcoming features and identify potential contribution opportunities | [Roadmap \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/roadmap-and-releases/roadmap) |
| **Community** | Understand the MOSIP community and learn the guidelines to follow while contributing | [Community \| MOSIP Docs 1.2.0](https://docs.mosip.io/1.2.0/community) |
| **FAQ / Troubleshooting** | Ask questions, clarify doubts, and find solutions to common issues. You can also check for similar issues or previously discussed problems to troubleshoot and resolve issues faster. | [All Things MOSIP](https://community.mosip.io/) |