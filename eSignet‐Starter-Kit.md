### Before You Start Coding

Curious about the module you are planning to contribute to? Start here!

This section will help you understand **what the module does, the problem it solves, and how it fits into the MOSIP ecosystem**.

Once you have the basics, use the references below to explore its functionality, see it in action, understand its architecture and APIs, and dive deeper into specific features.

---

### 1. About the Module

eSignet is MOSIP's open-source, OIDC/OAuth2-compliant authentication module that lets residents log into relying-party applications (banking portals, e-government services, health/education platforms, etc.) using their national ID, without those applications ever handling raw ID credentials or biometric data themselves.

#### What is it?

A standards-based (OpenID Connect/OAuth2, with FAPI-aligned security profiles) authentication and consent-management layer that sits between a country's ID repository (e.g., a MOSIP ID system) and any relying-party application wanting to verify a resident's identity.

It supports multiple authentication factors, including:

- OTP
- Biometrics
- Wallet-based QR/OpenID4VP login with optional face recognition
- KBA

eSignet issues standard OIDC tokens (ID token, access token) and consented claims, and remains stateless and thin by design. It doesn't store resident data itself, only per-relying-party consent history.

#### Why does it exist?

Countries building a national ID system (via MOSIP) need a secure, standards-compliant way for external applications to authenticate residents against that ID system, without:

- Every application building its own bespoke, insecure integration to the ID repository
- Residents having to share raw biometrics or ID numbers directly with each service
- Residents having to remember separate credentials for each service

eSignet solves the **"prove who I am, once, safely, to any authorized service"** problem, following established OIDC patterns already trusted across the industry rather than inventing a proprietary protocol.

#### Who uses it?

1. **Governments / Countries**  
   Adopt eSignet as the authentication layer for their national digital ID program, plugging it in front of whatever ID repository (typically a MOSIP ID system) they already run, to give residents a standards-based way to log into public and private services.

2. **Residents**  
   Authenticate through eSignet's login and consent screens to access any relying-party service, and control which identity claims get shared with which service through per-service consent.

3. **System Integrators (SIs) / Implementation Partners**  
   Deploy, configure, and integrate eSignet into a country's broader digital ID stack — connecting it to the ID repository, onboarding relying parties, and customizing authentication factors for that country's needs.

4. **Relying Parties**  
   Public or private organizations such as banks, government portals, telecom providers, health and education services, or any other service can integrate as OIDC clients to authenticate residents and receive verified identity tokens and consented claims, without needing to build or maintain their own identity-verification infrastructure.

Essentially, anyone — a government, an SI, or an individual service provider — looking for a fast, standards-based (OIDC/OAuth2), interoperable identity authentication solution can adopt eSignet rather than building a proprietary authentication layer from scratch.

---

### 2. Important Documentation & Reference Links

| Resource | Purpose |
|---|---|
| [Product Documentation](https://docs.esignet.io/) | Understand functionality |
| [Demo Video](https://www.youtube.com/watch?v=etd7bBx0XTM&t=265s) | Demonstration of module/product |
| [Tech Deep Dive](https://www.youtube.com/watch?v=ynSLlXDbTUM&t=1s) | Walkthrough of the internals |
| [Technology Stack](https://docs.esignet.io/readme/technology/technology-stack-j21) | Languages, frameworks and versions in use |
| [Standards](https://docs.esignet.io/readme/standards) | OIDC, OAuth 2.0, FAPI |
| [Architecture](https://docs.esignet.io/esignet-authentication/develop/components) | Understand design |
| [API Documentation](https://github.com/mosip/esignet/blob/master/docs/esignet-openapi.yaml) | Understand interfaces |
| [Postman Collection](https://github.com/mosip/esignet/tree/master/postman-collection) | Try the APIs locally |
| [Releases](https://docs.esignet.io/roadmap-and-releases/versions) | Version history and test reports |
| [Module README](https://github.com/mosip/esignet/blob/master/README.md) | Technical overview |
| [Design Documents](https://github.com/mosip/esignet/tree/master/docs/design) | Understand specific features |
| [FAQ / Troubleshooting](https://docs.esignet.io/general/faq) | Common questions |
| [Local Setup](https://github.com/mosip/esignet/tree/master/docker-compose) | Quick way to set up eSignet on your local machine |
| [Try it Yourself](https://healthservices-mosipid.collab.mosip.net/) | Hands-on with a live deployment, no setup |
| [End User Guides](https://docs.esignet.io/esignet-authentication/test/end-user-guide) | Explore how eSignet enables authentication for end users |