# Before You Start Coding

Curious about the module you are planning to contribute to? Start here!

This section will help you understand **what the module does, the problem it solves, and how it fits into the MOSIP ecosystem**.

Once you have the basics, use the references below to explore its functionality, see it in action, understand its architecture and APIs, and dive deeper into specific features.

---

## 1. About the Module

eSignet is MOSIP's open-source, OIDC/OAuth2-compliant authentication module that lets residents log into relying-party applications (banking portals, e-government services, health/education platforms, etc.) using their national ID, without those applications ever handling raw ID credentials or biometric data themselves.

### What is it?

A standards-based (OpenID Connect/OAuth2, with FAPI-aligned security profiles) authentication and consent-management layer that sits between a country's ID repository (e.g., a MOSIP ID system) and any relying-party application wanting to verify a resident's identity.

It supports multiple authentication factors (OTP, biometrics, wallet-based QR/OpenID4VP login with optional face recognition, KBA), issues standard OIDC tokens (ID token, access token) and consented claims, and remains stateless and thin by design — it doesn't store resident data itself, only per-relying-party consent history.

### Why does it exist?

Countries building a national ID system (via MOSIP) need a secure, standards-compliant way for external applications to authenticate residents against that ID system, without every application building its own bespoke, insecure integration to the ID repository, without residents having to share raw biometrics or ID numbers directly with each service, and without residents having to remember separate credentials per service.

eSignet solves the "prove who I am, once, safely, to any authorized service" problem, following established OIDC patterns already trusted across the industry rather than inventing a proprietary protocol.

### Who uses it?

1. **Governments / Countries** – Adopt eSignet as the authentication layer for their national digital ID program, plugging it in front of whatever ID repository (typically a MOSIP ID system) they already run, to give residents a standards-based way to log into public and private services.

2. **Residents** – Authenticate through eSignet's login/consent screens to access any relying-party service, and control which identity claims get shared with which service, through per-service consent.

3. **System Integrators (SIs) / Implementation Partners** – Deploy, configure, and integrate eSignet into a country's broader digital ID stack — connecting it to the ID repository, onboarding relying parties, and customizing authentication factors for that country's needs.

4. **Relying Parties** – Public or private organisations such as banks, government portals, telecom, health, education, or any other service can integrate as OIDC clients to authenticate residents and receive verified identity tokens and consented claims, without needing to build or maintain their own identity-verification infrastructure.

Essentially, anyone — a government, an SI, or an individual service provider — looking for a fast, standards-based (OIDC/OAuth2), interoperable identity authentication solution can adopt eSignet rather than building a proprietary authentication layer from scratch.

---

## 2. Important Documentation & Reference Links

| Resource | Purpose | Reference Link |
|---|---|---|
| **Product Documentation** | Understand functionality | [eSignet Documentation](https://docs.esignet.io/) |
| **Demo Video** | Demonstration of module/product | [eSignet Overview: Your Key to Trusted Digital Access](https://www.youtube.com/watch?v=etd7bBx0XTM&t=265s) |
| **Tech Deep Dive** | Walkthrough of the internals | [eSignet \| A Technical Deep Dive](https://www.youtube.com/watch?v=ynSLlXDbTUM&t=1s) |
| **Technology Stack** | Languages, frameworks and versions in use | [Technology Stack J21](https://docs.esignet.io/readme/technology/technology-stack-j21) |
| **Standards** | OIDC, OAuth 2.0, FAPI | [Standards & Security](https://docs.esignet.io/readme/standards) |
| **Architecture** | Understand design | [Components - eSignet](https://docs.esignet.io/esignet-authentication/develop/components) |
| **API Documentation** | Understand interfaces | [eSignet OpenAPI Specification](https://github.com/mosip/esignet/blob/master/docs/esignet-openapi.yaml) |
| **Postman Collection** | Try the APIs locally | [eSignet Postman Collection](https://github.com/mosip/esignet/tree/master/postman-collection) |
| **Releases** | Version history and test reports | [Releases](https://docs.esignet.io/roadmap-and-releases/versions) |
| **Module README** | Technical overview | [eSignet README](https://github.com/mosip/esignet/blob/master/README.md) |
| **Design Documents** | Understand specific features | [eSignet Design Documents](https://github.com/mosip/esignet/tree/master/docs/design) |
| **FAQ / Troubleshooting** | Common questions | [FAQs](https://docs.esignet.io/general/faq) |
| **Local Setup** | Quick way to set up eSignet on your local machine | [eSignet Docker Compose](https://github.com/mosip/esignet/tree/master/docker-compose) |
| **Try It Yourself** | Hands-on with a live deployment, no setup | [Health Services](https://healthservices-mosipid.collab.mosip.net/) |
| **End User Guides** | Explore how eSignet enables authentication for end users | [End User Guide](https://docs.esignet.io/esignet-authentication/test/end-user-guide) |