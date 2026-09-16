```
# Before You Start Coding

Curious about the module you are planning to contribute to? Start here!

This section will help you understand what the module does, the problem it solves, and how it fits into the MOSIP ecosystem.

Once you have the basics, use the references below to explore its functionality, see it in action, understand its architecture and APIs, and dive deeper into specific features.

## 1. About the Module

### What is eSignet?

[eSignet](https://www.esignet.io/) is MOSIP's open-source, OIDC/OAuth2-compliant authentication module that lets residents log into relying-party applications (banking portals, e-government services, health/education platforms, etc.) using their national ID, without those applications ever handling raw ID credentials or biometric data themselves.

It is a standards-based (OpenID Connect/OAuth2, with FAPI-aligned security profiles) authentication and consent-management layer that sits between a country's ID repository (e.g., a MOSIP ID system) and any relying-party application wanting to verify a resident's identity.

It supports multiple authentication factors:

- OTP
- Biometrics
- Wallet-based QR/OpenID4VP login with optional face recognition
- KBA

eSignet issues standard OIDC tokens, including:

- ID token
- Access token
- Consented claims

It remains stateless and thin by design. It does not store resident data itself, only per-relying-party consent history.

### Why does it exist?

Countries building a national ID system (via MOSIP) need a secure, standards-compliant way for external applications to authenticate residents against that ID system.

This allows applications to:

- Avoid building bespoke and potentially insecure integrations with the ID repository.
- Avoid requiring residents to share raw biometrics or ID numbers directly with each service.
- Avoid requiring residents to remember separate credentials for each service.

eSignet solves the **"prove who I am, once, safely, to any authorized service"** problem by following established OIDC patterns already trusted across the industry rather than inventing a proprietary protocol.

### Who Uses It?

#### Governments / Countries

Governments and countries can adopt eSignet as the authentication layer for their national digital ID program. It can be plugged in front of an existing ID repository, typically a MOSIP ID system, to provide residents with a standards-based way to log into public and private services.

#### Residents

Residents authenticate through eSignet's login and consent screens to access relying-party services. They can control which identity claims are shared with each service through per-service consent.

#### System Integrators (SIs) / Implementation Partners

System integrators and implementation partners can deploy, configure, and integrate eSignet into a country's broader digital ID stack.

This includes:

- Connecting eSignet to the ID repository.
- Onboarding relying parties.
- Customizing authentication factors according to the country's requirements.

#### Relying Parties

Public or private relying parties — including banks, government portals, telecom providers, healthcare platforms, education platforms, and other services — can integrate with eSignet as OIDC clients.

They can authenticate residents and receive verified identity tokens and consented claims without needing to build or maintain their own identity-verification infrastructure.

### In Summary

Anyone — a government, system integrator, or individual service provider — looking for a fast, standards-based (OIDC/OAuth2), interoperable identity authentication solution can adopt eSignet rather than building a proprietary authentication layer from scratch.

---

## 2. Important Documentation & Reference Links

| Resource | Purpose | Reference |
|---|---|---|
| **Product Documentation** | Understand functionality | [eSignet \| Signet](https://docs.esignet.io/) |
| **Demo Video** | Demonstration of module/product | [eSignet Overview: Your Key to Trusted Digital Access](https://www.youtube.com/) |
| **Tech Deep Dive** | Walkthrough of the internals | [eSignet \| A Technical Deep Dive](https://www.youtube.com/) |
| **Technology Stack** | Languages, frameworks and versions in use | [Technology Stack J21 \| Signet](https://docs.esignet.io/) |
| **Standards** | OIDC, OAuth 2.0, FAPI | [Standards & Security \| Signet](https://docs.esignet.io/) |
| **Architecture** | Understand design | [Components - eSignet \| Signet](https://docs.esignet.io/) |
| **API Documentation** | Understand interfaces | [esignet-openapi.yaml](https://github.com/mosip/esignet/blob/master/docs/esignet-openapi.yaml) |
| **Postman Collection** | Try the APIs locally | [esignet/postman-collection](https://github.com/mosip/esignet/tree/master/postman-collection) |
| **Releases** | Version history and test reports | [Releases \| Signet](https://github.com/mosip/esignet/releases) |
| **Module README** | Technical overview | [esignet/README.md](https://github.com/mosip/esignet/blob/master/README.md) |
| **Design Documents** | Understand specific features | [esignet/docs/design](https://github.com/mosip/esignet/tree/master/docs/design) |
| **FAQ / Troubleshooting** | Common questions | [FAQs \| Signet](https://docs.esignet.io/) |
| **Local Setup** | Quick way to set up eSignet on your local machine | [esignet/docker-compose](https://github.com/mosip/esignet/tree/master/docker-compose) |
| **Try It Yourself** | Hands-on with a live deployment, no setup | [Health Services](https://healthservices.mosip.net/) |
| **End User Guides** | Explore how eSignet enables authentication for end users | [End User Guide \| Signet](https://docs.esignet.io/) |

---

## 3. Recommended Reading Order

If you are planning to contribute code to eSignet, the following order is recommended:

1. **Product Documentation** — Understand the overall functionality.
2. **Demo Video** — See eSignet in action.
3. **Tech Deep Dive** — Learn how the module works internally.
4. **Technology Stack** — Understand the languages, frameworks, and versions used.
5. **Standards & Security** — Review OIDC, OAuth 2.0, and FAPI requirements.
6. **Architecture** — Understand the major components and their interactions.
7. **API Documentation** — Explore the available interfaces.
8. **Postman Collection** — Try the APIs locally.
9. **Module README** — Review the technical overview.
10. **Design Documents** — Dive into specific features and design decisions.
11. **Local Setup** — Set up eSignet locally and start experimenting.
12. **Releases** — Review version history, changes, and test reports.
13. **FAQ / Troubleshooting** — Refer to common issues and solutions.
```