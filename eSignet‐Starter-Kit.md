<html><head></head><body><h1>Before You Start Coding</h1><p>Curious about the module you are planning to contribute to? Start here!</p><p>This section will help you understand <strong>what the module does, the problem it solves, and how it fits into the MOSIP ecosystem</strong>.</p><p>Once you have the basics, use the references below to explore its functionality, see it in action, understand its architecture and APIs, and dive deeper into specific features.</p><hr><h2>1. About the Module</h2><h3>What is eSignet?</h3><p><a href="https://docs.esignet.io/">eSignet</a> is MOSIP's open-source, OIDC/OAuth2-compliant authentication module that enables residents to log into relying-party applications—such as banking portals, e-government services, and health or education platforms—using their national ID, without those applications handling raw ID credentials or biometric data directly.</p><p>eSignet is a standards-based <strong>OpenID Connect (OIDC) / OAuth 2.0 authentication and consent-management layer</strong>, with FAPI-aligned security profiles. It sits between a country's ID repository (such as a MOSIP-based ID system) and relying-party applications that need to authenticate residents.</p><p>It supports multiple authentication factors, including:</p><ul><li><p>OTP</p></li><li><p>Biometrics</p></li><li><p>Wallet-based QR / OpenID4VP login, with optional face recognition</p></li><li><p>Knowledge-Based Authentication (KBA)</p></li></ul><p>eSignet issues standard OIDC tokens, including <strong>ID tokens and access tokens</strong>, along with consented identity claims.</p><p>It is designed to remain <strong>stateless and thin</strong> and does not store resident identity data itself. It maintains only the information required for per-relying-party consent history.</p><h3>Why does it exist?</h3><p>Countries building national ID systems through MOSIP need a secure, standards-compliant way for external applications to authenticate residents against the national ID system.</p><p>Without an authentication layer such as eSignet:</p><ul><li><p>Every application may need to build its own integration with the ID repository.</p></li><li><p>Applications could end up handling sensitive identity information directly.</p></li><li><p>Residents may need to share raw biometrics or ID numbers with individual services.</p></li><li><p>Residents may need separate credentials for different services.</p></li><li><p>Integrations can become fragmented and difficult to secure and maintain.</p></li></ul><p>eSignet addresses this by providing a standardized way to <strong>"prove who I am, once, safely, to any authorized service."</strong></p><p>It follows established OIDC and OAuth 2.0 patterns to provide interoperable authentication rather than requiring applications to implement proprietary authentication protocols.</p><h3>Who uses it?</h3><h4>1. Governments / Countries</h4><p>Governments can adopt eSignet as the authentication layer for their national digital ID programs. It can be integrated with the country's ID repository, typically a MOSIP-based ID system, to provide residents with a standards-based way to access public and private services.</p><h4>2. Residents</h4><p>Residents authenticate through eSignet's login and consent screens to access relying-party services. They can control which identity claims are shared with each service through per-service consent.</p><h4>3. System Integrators (SIs) / Implementation Partners</h4><p>System integrators and implementation partners can deploy, configure, and integrate eSignet into a country's broader digital ID ecosystem. This includes connecting eSignet to the ID repository, onboarding relying parties, and configuring authentication factors based on country requirements.</p><h4>4. Relying Parties</h4><p>Public and private service providers—including banks, government portals, telecom providers, healthcare platforms, educational institutions, and other services—can integrate with eSignet as OIDC clients.</p><p>They can authenticate residents and receive verified identity tokens and consented claims without having to build and maintain their own identity-verification infrastructure.</p><h3>In a nutshell</h3><p>eSignet provides a <strong>fast, standards-based, and interoperable authentication solution</strong> for organizations that need to authenticate residents using a national digital identity.</p><p>Instead of every service provider building its own authentication and identity-verification layer, eSignet provides a common authentication layer that can be adopted by governments, system integrators, and individual service providers.</p><hr><h2>2. Important Documentation &amp; Reference Links</h2>
Resource | Purpose | Link
-- | -- | --
Product Documentation | Understand eSignet functionality | eSignet \| Signet
Demo Video | See a demonstration of the module/product | eSignet Overview: Your Key to Trusted Digital Access
Tech Deep Dive | Walk through the internals of eSignet | eSignet \| A Technical Deep Dive
Technology Stack | Understand the languages, frameworks, and versions in use | Technology Stack J21 \| Signet
Standards | Learn about OIDC, OAuth 2.0, and FAPI standards | Standards & Security \| Signet
Architecture | Understand the architecture and major components | Components - eSignet \| Signet
API Documentation | Explore eSignet's APIs and interfaces | esignet-openapi.yaml
Postman Collection | Try eSignet APIs locally | eSignet Postman Collection
Releases | Explore version history and test reports | Releases \| Signet
Module README | Get a technical overview of the module | eSignet README
Design Documents | Understand the design of specific features | eSignet Design Documents
FAQ / Troubleshooting | Find answers to common questions and issues | FAQs \| Signet
Local Setup | Set up and run eSignet on your local machine | eSignet Docker Compose
Try It Yourself | Explore eSignet through a live deployment without local setup | Health Services
End User Guides | Understand how eSignet enables authentication for end users | End User Guide \| Signet

<hr><h2>3. Suggested Learning Path</h2><p>If you are new to eSignet, we recommend going through the resources in the following order:</p><ol><li><p><strong>Understand the product</strong> — Start with the <a href="https://docs.esignet.io/">Product Documentation</a> to understand what eSignet does and the problems it solves.</p></li><li><p><strong>See it in action</strong> — Watch the <a href="https://www.youtube.com/watch?v=etd7bBx0XTM&amp;t=265s">Demo Video</a> to understand the user experience and key capabilities.</p></li><li><p><strong>Understand the standards</strong> — Familiarize yourself with <a href="https://docs.esignet.io/readme/standards">OIDC, OAuth 2.0, and FAPI</a>.</p></li><li><p><strong>Explore the architecture</strong> — Review the <a href="https://docs.esignet.io/esignet-authentication/develop/components">eSignet Components</a> to understand how the module is structured.</p></li><li><p><strong>Explore the APIs</strong> — Review the <a href="https://github.com/mosip/esignet/blob/master/docs/esignet-openapi.yaml">OpenAPI specification</a> and <a href="https://github.com/mosip/esignet/tree/master/postman-collection">Postman Collection</a>.</p></li><li><p><strong>Dive deeper into features</strong> — Explore the <a href="https://github.com/mosip/esignet/tree/master/docs/design">Design Documents</a> for feature-specific implementation details.</p></li><li><p><strong>Set it up locally</strong> — Follow the <a href="https://github.com/mosip/esignet/tree/master/docker-compose">Docker Compose setup</a> to run eSignet locally and experiment with it.</p></li><li><p><strong>Start contributing</strong> — Once you understand the product, architecture, APIs, and development setup, explore the available contribution opportunities and select an area that aligns with your interests and skills.</p></li></ol></body></html># Before You Start Coding

Curious about the module you are planning to contribute to? Start here!

This section will help you understand **what the module does, the problem it solves, and how it fits into the MOSIP ecosystem**.

Once you have the basics, use the references below to explore its functionality, see it in action, understand its architecture and APIs, and dive deeper into specific features.

---

## 1. About the Module

### What is [eSignet](https://docs.esignet.io/)?

[eSignet](https://docs.esignet.io/) is MOSIP's open-source, OIDC/OAuth2-compliant authentication module that enables residents to log into relying-party applications—such as banking portals, e-government services, and health or education platforms—using their national ID, without those applications handling raw ID credentials or biometric data directly.

eSignet is a standards-based **OpenID Connect (OIDC) / OAuth 2.0 authentication and consent-management layer**, with FAPI-aligned security profiles. It sits between a country's ID repository (such as a MOSIP-based ID system) and relying-party applications that need to authenticate residents.

It supports multiple authentication factors, including:

* OTP
* Biometrics
* Wallet-based QR / OpenID4VP login, with optional face recognition
* Knowledge-Based Authentication (KBA)

eSignet issues standard OIDC tokens, including **ID tokens and access tokens**, along with consented identity claims.

It is designed to remain **stateless and thin** and does not store resident identity data itself. It maintains only the information required for per-relying-party consent history.

### Why does it exist?

Countries building national ID systems through MOSIP need a secure, standards-compliant way for external applications to authenticate residents against the national ID system.

Without an authentication layer such as eSignet:

* Every application may need to build its own integration with the ID repository.
* Applications could end up handling sensitive identity information directly.
* Residents may need to share raw biometrics or ID numbers with individual services.
* Residents may need separate credentials for different services.
* Integrations can become fragmented and difficult to secure and maintain.

eSignet addresses this by providing a standardized way to **"prove who I am, once, safely, to any authorized service."**

It follows established OIDC and OAuth 2.0 patterns to provide interoperable authentication rather than requiring applications to implement proprietary authentication protocols.

### Who uses it?

#### 1. Governments / Countries

Governments can adopt eSignet as the authentication layer for their national digital ID programs. It can be integrated with the country's ID repository, typically a MOSIP-based ID system, to provide residents with a standards-based way to access public and private services.

#### 2. Residents

Residents authenticate through eSignet's login and consent screens to access relying-party services. They can control which identity claims are shared with each service through per-service consent.

#### 3. System Integrators (SIs) / Implementation Partners

System integrators and implementation partners can deploy, configure, and integrate eSignet into a country's broader digital ID ecosystem. This includes connecting eSignet to the ID repository, onboarding relying parties, and configuring authentication factors based on country requirements.

#### 4. Relying Parties

Public and private service providers—including banks, government portals, telecom providers, healthcare platforms, educational institutions, and other services—can integrate with eSignet as OIDC clients.

They can authenticate residents and receive verified identity tokens and consented claims without having to build and maintain their own identity-verification infrastructure.

### In a nutshell

eSignet provides a **fast, standards-based, and interoperable authentication solution** for organizations that need to authenticate residents using a national digital identity.

Instead of every service provider building its own authentication and identity-verification layer, eSignet provides a common authentication layer that can be adopted by governments, system integrators, and individual service providers.

---

## 2. Important Documentation & Reference Links

| Resource                  | Purpose                                                       | Link                                                                                                       |
| ------------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Product Documentation** | Understand eSignet functionality                              | [[eSignet | Signet](https://docs.esignet.io/)](https://docs.esignet.io/)                                                               |
| **Demo Video**            | See a demonstration of the module/product                     | [[eSignet Overview: Your Key to Trusted Digital Access](https://www.youtube.com/watch?v=etd7bBx0XTM&t=265s)](https://www.youtube.com/watch?v=etd7bBx0XTM&t=265s) |
| **Tech Deep Dive**        | Walk through the internals of eSignet                         | [[eSignet | A Technical Deep Dive](https://www.youtube.com/watch?v=ynSLlXDbTUM&t=1s)](https://www.youtube.com/watch?v=ynSLlXDbTUM&t=1s)                        |
| **Technology Stack**      | Understand the languages, frameworks, and versions in use     | [[Technology Stack J21 | Signet](https://docs.esignet.io/readme/technology/technology-stack-j21)](https://docs.esignet.io/readme/technology/technology-stack-j21)            |
| **Standards**             | Learn about OIDC, OAuth 2.0, and FAPI standards               | [[Standards & Security | Signet](https://docs.esignet.io/readme/standards)](https://docs.esignet.io/readme/standards)                                  |
| **Architecture**          | Understand the architecture and major components              | [[Components - eSignet | Signet](https://docs.esignet.io/esignet-authentication/develop/components)](https://docs.esignet.io/esignet-authentication/develop/components)         |
| **API Documentation**     | Explore eSignet's APIs and interfaces                         | [[esignet-openapi.yaml](https://github.com/mosip/esignet/blob/master/docs/esignet-openapi.yaml)](https://github.com/mosip/esignet/blob/master/docs/esignet-openapi.yaml)             |
| **Postman Collection**    | Try eSignet APIs locally                                      | [[eSignet Postman Collection](https://github.com/mosip/esignet/tree/master/postman-collection)](https://github.com/mosip/esignet/tree/master/postman-collection)              |
| **Releases**              | Explore version history and test reports                      | [[Releases | Signet](https://docs.esignet.io/roadmap-and-releases/versions)](https://docs.esignet.io/roadmap-and-releases/versions)                                 |
| **Module README**         | Get a technical overview of the module                        | [[eSignet README](https://github.com/mosip/esignet/blob/master/README.md)](https://github.com/mosip/esignet/blob/master/README.md)                                   |
| **Design Documents**      | Understand the design of specific features                    | [[eSignet Design Documents](https://github.com/mosip/esignet/tree/master/docs/design)](https://github.com/mosip/esignet/tree/master/docs/design)                       |
| **FAQ / Troubleshooting** | Find answers to common questions and issues                   | [[FAQs | Signet](https://docs.esignet.io/general/faq)](https://docs.esignet.io/general/faq)                                                       |
| **Local Setup**           | Set up and run eSignet on your local machine                  | [[eSignet Docker Compose](https://github.com/mosip/esignet/tree/master/docker-compose)](https://github.com/mosip/esignet/tree/master/docker-compose)                      |
| **Try It Yourself**       | Explore eSignet through a live deployment without local setup | [[Health Services](https://healthservices-mosipid.collab.mosip.net/)](https://healthservices-mosipid.collab.mosip.net/)                                        |
| **End User Guides**       | Understand how eSignet enables authentication for end users   | [[End User Guide | Signet](https://docs.esignet.io/esignet-authentication/test/end-user-guide)](https://docs.esignet.io/esignet-authentication/test/end-user-guide)              |

---

## 3. Suggested Learning Path

If you are new to eSignet, we recommend going through the resources in the following order:

1. **Understand the product** — Start with the [[Product Documentation](https://docs.esignet.io/)](https://docs.esignet.io/) to understand what eSignet does and the problems it solves.
2. **See it in action** — Watch the [[Demo Video](https://www.youtube.com/watch?v=etd7bBx0XTM&t=265s)](https://www.youtube.com/watch?v=etd7bBx0XTM&t=265s) to understand the user experience and key capabilities.
3. **Understand the standards** — Familiarize yourself with [[OIDC, OAuth 2.0, and FAPI](https://docs.esignet.io/readme/standards)](https://docs.esignet.io/readme/standards).
4. **Explore the architecture** — Review the [[eSignet Components](https://docs.esignet.io/esignet-authentication/develop/components)](https://docs.esignet.io/esignet-authentication/develop/components) to understand how the module is structured.
5. **Explore the APIs** — Review the [[OpenAPI specification](https://github.com/mosip/esignet/blob/master/docs/esignet-openapi.yaml)](https://github.com/mosip/esignet/blob/master/docs/esignet-openapi.yaml) and [[Postman Collection](https://github.com/mosip/esignet/tree/master/postman-collection)](https://github.com/mosip/esignet/tree/master/postman-collection).
6. **Dive deeper into features** — Explore the [[Design Documents](https://github.com/mosip/esignet/tree/master/docs/design)](https://github.com/mosip/esignet/tree/master/docs/design) for feature-specific implementation details.
7. **Set it up locally** — Follow the [[Docker Compose setup](https://github.com/mosip/esignet/tree/master/docker-compose)](https://github.com/mosip/esignet/tree/master/docker-compose) to run eSignet locally and experiment with it.
8. **Start contributing** — Once you understand the product, architecture, APIs, and development setup, explore the available contribution opportunities and select an area that aligns with your interests and skills.