# Before You Start Coding

Curious about the module you are planning to contribute to? Start here!

This section will help you understand **what the module does, the problem it solves, and how it fits into the MOSIP ecosystem**.

Once you have the basics, use the references below to explore its functionality, see it in action, understand its architecture and APIs, and dive deeper into specific features.

---

## 1. About the Module

### What is it?

**eSignet** is MOSIP's open-source, OIDC/OAuth2-compliant authentication module that lets residents log into relying-party applications — such as banking portals, e-government services, and health or education platforms — using their national ID, without those applications ever handling raw ID credentials or biometric data themselves.

It is a standards-based **OpenID Connect/OAuth2 authentication and consent-management layer**, with FAPI-aligned security profiles, that sits between a country's ID repository (such as a MOSIP ID system) and relying-party applications that need to verify a resident's identity.

eSignet supports:

- Multiple authentication factors, including:
  - OTP
  - Biometrics
  - Wallet-based QR / OpenID4VP login
  - Optional face recognition
  - Knowledge-Based Authentication (KBA)
- Standard OIDC tokens, including ID tokens and access tokens
- Consent-based identity claims
- Per-relying-party consent history

eSignet remains **stateless and thin by design**. It does not store resident data itself and only maintains per-relying-party consent history.

### Why does it exist?

Countries building a national ID system through MOSIP need a secure, standards-compliant way for external applications to authenticate residents against that ID system.

Without a common authentication layer:

- Every application would need to build its own integration with the ID repository.
- Applications could end up handling raw biometrics or ID numbers.
- Residents would have to share sensitive identity information directly with individual services.
- Residents might need to maintain separate credentials for different services.
- Integrations could become inconsistent, insecure, and difficult to govern.

eSignet solves the **"prove who I am, once, safely, to any authorized service"** problem.

It follows established OIDC and OAuth2 patterns that are already widely used across the industry, rather than introducing a proprietary authentication protocol.

### Who uses it?

1. **Governments / Countries** – Adopt eSignet as the authentication layer for their national digital ID program, connecting it to the ID repository (typically a MOSIP ID system) and enabling residents to log into public and private services through a standards-based authentication experience.

2. **Residents** – Authenticate through eSignet's login and consent screens to access relying-party services and control which identity claims are shared with each service through per-service consent.

3. **System Integrators (SIs) / Implementation Partners** – Deploy, configure, and integrate eSignet into a country's broader digital ID stack by connecting it to the ID repository, onboarding relying parties, and configuring authentication factors based on the country's requirements.

4. **Relying Parties** – Public or private organizations such as banks, government portals, telecom providers, healthcare providers, educational institutions, and other services can integrate with eSignet as OIDC clients to authenticate residents and receive verified identity tokens and consented claims without building or maintaining their own identity-verification infrastructure.

Essentially, **any government, system integrator, or service provider looking for a fast, standards-based (OIDC/OAuth2), interoperable identity authentication solution can adopt eSignet instead of building a proprietary authentication layer from scratch.**

---

## 2. Important Documentation & Reference Links

| Resource | Purpose | Reference Link |
|---|---|---|
| **Product Documentation** | Understand functionality | [Product Documentation](https://docs.esignet.io/) |
| **Demo Video** | Demonstration of the module/product | [Demo Video](https://www.youtube.com/watch?v=etd7bBx0XTM&t=265s) |
| **Tech Deep Dive** | Walkthrough of the internals | [Tech Deep Dive](https://www.youtube.com/watch?v=ynSLlXDbTUM&t=1s) |
| **Technology Stack** | Languages, frameworks, and versions in use | [Technology Stack](https://docs.esignet.io/readme/technology/technology-stack-j21) |
| **Standards** | OIDC, OAuth 2.0, and FAPI | [Standards](https://docs.esignet.io/readme/standards) |
| **Architecture** | Understand design | [Architecture](https://docs.esignet.io/esignet-authentication/develop/components) |
| **API Documentation** | Understand interfaces | [API Documentation](https://github.com/mosip/esignet/blob/master/docs/esignet-openapi.yaml) |
| **Postman Collection** | Try the APIs locally | [Postman Collection](https://github.com/mosip/esignet/tree/master/postman-collection) |
| **Releases** | Version history and test reports | [Releases](https://docs.esignet.io/roadmap-and-releases/versions) |
| **Module README** | Technical overview | [Module README](https://github.com/mosip/esignet/blob/master/README.md) |
| **Design Documents** | Understand specific features | [Design Documents](https://github.com/mosip/esignet/tree/master/docs/design) |
| **FAQ / Troubleshooting** | Common questions | [FAQ / Troubleshooting](https://docs.esignet.io/general/faq) |
| **Local Setup** | Quick way to set up eSignet on your local machine | [Local Setup](https://github.com/mosip/esignet/tree/master/docker-compose) |
| **Try It Yourself** | Hands-on with a live deployment, no setup required | [Try It Yourself](https://healthservices-mosipid.collab.mosip.net/) |
| **End User Guides** | Explore how eSignet enables authentication for end users | [End User Guides](https://docs.esignet.io/esignet-authentication/test/end-user-guide) |