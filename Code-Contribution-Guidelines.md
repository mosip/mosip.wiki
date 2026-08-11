## About
This document outlines the **best practices for contributing** to MOSIP open source projects — including how to report bugs, submit code (pull requests), and participate in discussions.  

These guidelines apply broadly across all MOSIP repositories, regardless of the programming language or topic. In some cases, individual projects may specify additional requirements or conventions. Please refer to their respective documentation when contributing.

---

## Sources
This guide is adapted from [contribution-guide.org](https://www.contribution-guide.org). Over time, we will continue improving it with inputs from our experience and other large-scale open-source communities.  

---

## Version Control & Branching
MOSIP repositories follow a structured **Branching Strategy**.  
Refer to the [MOSIP Branching Strategy document](https://github.com/mosip/mosip/wiki/Branching-Strategy) for details.  

---

## Submitting Bugs

### Before You Report
Please perform these basic checks first:
- **Update to the latest version.** The issue may already be fixed.  
- **Try older versions.** If you are already on the latest, check if the problem appeared recently.  
- **Check dependencies.** Some issues arise from mismatched library versions.  
- **Search existing issues.** Your problem might already be reported or discussed.  
- **Engage the community.** If uncertain, post on [MOSIP Community](https://community.mosip.io) for clarification.  

---

### What to Include in a Bug Report
Help developers reproduce and fix the issue quickly. Please include:
- **Environment details:** OS (and version), Java version/distribution, Linux distro, etc.  
- **MOSIP version(s):** Mention all versions you’ve tested with.  
- **Logs:** Include relevant logs for the affected service(s).  
- **Steps to reproduce:** Provide commands, input, and output where possible.  
- **Minimal reproducible example:** If applicable, share a pared-down version of your code that still triggers the issue.  

> The more context you provide, the faster we can resolve it!

---

## Contributing Code or Documentation

### Licensing
All contributions to MOSIP repositories are governed by the repository’s **top-level LICENSE file**.  
By contributing, you agree that your work will be licensed under the same terms.  

Please note:
- Avoid adding personal copyright headers to new files unless required by the project license.  
- Submitted content (code, docs, etc.) may be distributed in binary form without source.  

---

### Working with Branches
- Always **fork** the MOSIP repository before making changes.  
- Always **create a new branch** for each feature or fix — even small ones.  
- Keep changes focused: **One branch / pull request per feature or fix.** Don’t bundle unrelated work together.  
- If your pull request sits idle for a while, **rebase or merge** with the latest `master` or `develop` to stay up to date.  

---

### Code Formatting & Style
- Follow the style you see used in the primary repository. Consistency with the rest of the project always takes priority over individual preferences. It doesn't matter if you have your own style or if the rest of the code breaks with the greater community - just follow along.

- **Java projects** usually follow [Google’s Java Style Guide](https://google.github.io/styleguide/javaguide.html), though some repositories may have minor deviations depending on the lead maintainers' preferences.  
- Use project-specific formatting configurations if provided (e.g., `.editorconfig`, `checkstyle.xml`).  

---

### Documentation _(Non-Negotiable!)_
All contributions must include relevant documentation.  
Submissions without proper documentation will be returned for revision.  

For example:
- Update or create **Swagger / API-doc comments** for all public APIs.  
- Verify your new REST endpoints using their Swagger URLs.  
- For new features, update **[docs.mosip.io](https://docs.mosip.io)** with examples and explanations.  
- Add a **CHANGELOG** entry crediting yourself or contributors who helped identify the issue.  

---

### Testing _(Also Non-Negotiable!)_
Every bug fix or new feature must include tests:  
- **Bug fixes:** Include a test demonstrating the bug and verifying the fix.  
- **Features:** Include functional and edge-case tests.  
- Maintain or improve existing **Sonar code coverage** (target: ≥80%).  
- We encourage **test-first development** — it improves design and catches bugs early.  

---

For a sample workflow, [click here](https://github.com/mosip/mosip/wiki/Example-Workflow-for-a-Project).

---

> Following these practices ensures that MOSIP’s open-source projects remain stable, reliable, and welcoming for contributors worldwide.
