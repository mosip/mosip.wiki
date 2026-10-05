

## Document Control

### Version History

| Version | Date | Author | Reviewer | Comments / Changes |
|---|---|---|---|---|
| 1.0 | Sept 2026 | MOSIP Engineering Team | MOSIP Legal Team | Initial draft |

**Applies to:** All committers, contributors, implementation partners, and interns with access to MOSIP source code, test environments, or any deployment/registry data


## 1. Purpose

This document sets expectations for how contributors to MOSIP (Modular Open Source Identity Platform) use AI coding assistants and other AI tools (e.g., Claude Code, GitHub Copilot, ChatGPT, Cursor). Goals:

- Get the productivity benefits of AI tools without introducing security, licensing, or data-protection risks to a platform that underpins national ID systems
- Give contributors clear defaults so they don't have to guess what's okay
- Keep humans — not AI tools — accountable for everything that is committed, reviewed, or released, in line with MOSIP's existing contribution and code review process

This is guidance for how to use AI tools responsibly on MOSIP; it does not replace the MOSIP Contribution Guide, coding standards, or security review process.


## 2. Why MOSIP Needs Stricter Rules

MOSIP is critical digital public infrastructure: it is deployed by national governments to issue and manage foundational identity (UIN/VID), and it processes demographic and biometric data at population scale.

- **Data sensitivity:** even synthetic-looking test data, log excerpts, or config snippets can resemble or leak patterns tied to real national ID schemas, biometric templates, or partner-country deployment specifics.
- **License integrity:** MOSIP depends on a clean IP chain of custody for every contribution (via the project's CLA/DCO process). AI-suggested code that mirrors incompatibly licensed sources is a direct legal risk to the project, not just to one contributor.
- **Trust of government adopters:** partner countries and implementation vendors evaluate MOSIP's codebase for auditability. Undisclosed or unreviewed AI-generated code undermines that trust even if the code itself is correct.


## 3. Can MOSIP Contributions Include AI-Generated Content?

**Yes, but with disclosure and human accountability.**

- AI-assisted and AI-generated contributions are both permitted, provided a human reviews the content before it is submitted and takes responsibility for it.
- Disclose the tooling used, as a commit-message trailer.
- Identify the licensing of AI-generated material the same way you would for any third-party code.


## 4. Copyright & Licensing

MOSIP's core modules are licensed under Mozilla Public License 2.0 (MPL 2.0); reference modules use the MIT License. Check each repository's own `LICENSE` file before assuming which applies.

### What's actually copyrightable in AI output

Purely AI-generated content is not copyrightable. What can be copyrightable is the human-authored portion — material a contributor creatively selects, arranges, or meaningfully modifies from AI output. Writing the prompt doesn't count as that authorship; only substantive rework does.

### Before submitting AI-assisted code, check three things

1. **The tool's terms of use grant you the rights you need.** Confirm the clause on ownership/use of output actually gives you rights broad enough to contribute the result under MPL 2.0 or MIT — don't assume this, it varies by tool and tier.
2. **No incompatibly licensed material made it into the output**, or if it did, it's used under a license compatible with MOSIP's own and in compliance with that license's terms.

If none of these can be established with confidence, rewrite the block substantially yourself or drop it.


## 5. Data & Security Rules

- **Never paste into any AI tool, approved or not:**
  - Credentials, API keys, HSM/keystore secrets, database connection strings
  - Real or realistic UIN, VID, demographic, or biometric data (fingerprints, iris, face templates) from any environment, including staging/UAT
  - Partner-country-specific configuration, integration details, or deployment topology covered by an NDA or MOU
  - Unreleased security advisories or details of unpatched vulnerabilities
- **Test data:** use only clearly synthetic data (MOSIP's mock identity/biometric generators) — never sample real registration data "just to show the shape."
- **Suspected exposure** (a secret or real PII/biometric sample pasted into a tool): report immediately to [MOSIP security contact / security@mosip.io], rotate any exposed credential first, then follow the project's Security Vulnerability Disclosure Program. Do not wait for confirmation before rotating.


## 6. Code Quality & Review

- AI-generated code goes through the exact same GitHub review and CI process as human-written code.
- The contributor — not the AI tool — is accountable for correctness, security, and maintainability, and is the one certifying the contribution.
- Don't submit code you don't understand. If you can't explain why a line is there, don't proceed.
- Run the full test suite and any module-specific static analysis (e.g., SonarQube gates MOSIP already uses in CI) on AI-generated code exactly as you would on your own. Add tests for AI-generated logic that isn't already covered.


## 7. Using AI to Find and Fix Bugs

1. **Read context first.** Read the relevant module's design docs and MOSIP's contribution/coding-standards docs — don't rely on isolated snippets found by keyword search.
2. **Record provenance.** Note the commit ID/branch the bug was found against.
3. **Verify it's real.** For any non-trivial bug, attempt to build a reproducer before reporting it.
4. **Build and verify.** Confirm the fix works against the reproducer or a full test-suite re-run. Drop any fix that doesn't verifiably work.
5. **Commit with a clear message**, describing the problem, the solution, and a reference to the issue/ticket. Do not let an AI tool add your `Signed-off-by` / DCO certification.
6. **Triage security impact.** If there's any chance it's a vulnerability rather than a routine defect, do not file it as a normal issue — follow MOSIP's security disclosure process. An AI assistant must never file, post, or send a security report on a contributor's behalf.


## 8. Attribution, Sign-off, and the DCO/CLA

- MOSIP requires contributors to certify their contributions (DCO / CLA per the project's current process). AI agents must never be permitted to add sign-off, DCO certification, or CLA acceptance on a human's behalf — only a human contributor can legally certify these.
- The human submitter remains responsible for reviewing all AI-generated code, ensuring licensing compliance, adding their own sign-off, and taking full responsibility for the contribution.
- Disclose substantial AI involvement in the PR/commit description using a trailer:

  ```
  Assisted-by: <tool-name>:<model-version> [analysis-tool-1] [analysis-tool-2]
  ```

  Example:

  ```
  Assisted-by: Claude:claude-sonnet-5 sonarqube spotbugs
  ```

  Basic tools (git, maven/gradle, editors) don't need to be listed. No need to flag minor autocomplete-level suggestions — this is for substantial AI-authored contributions.
- Never attribute an AI tool with `Co-authored-by:` — that trailer is reserved for human co-authors who can actually certify the DCO.
- If you use an AI tool to help draft a design doc or RFC, say so briefly at the top. It's context for reviewers, not a badge of shame.


## 9. Uses That Need Extra Care

- **Security- and crypto-sensitive code** (authentication, encryption/keystore handling, signature verification, biometric matching/liveness logic) — AI can assist, but requires senior/security review before merge, not just standard review.
- **Anything touching the registration, ID-issuance, or biometric-matching pipelines** — treat as security-sensitive by default, even for seemingly minor changes.
- **Production/deployment incident response** — fine for drafting diagnostic scripts against synthetic data; never let an AI tool auto-execute anything against a live or partner-country production environment.
- **Anything customer- or government-partner-facing where factual accuracy matters** — AI can hallucinate confidently; verify against source docs before publishing.


## 10. Not Allowed

- Auto-merging AI-generated code without human review
- Using personal/free-tier AI accounts for MOSIP code or documentation
- Pasting credentials, secrets, or any real identity/biometric data into any AI tool, approved or not
- Letting an AI tool add a `Signed-off-by`, DCO certification, or CLA acceptance, or attributing it with `Co-authored-by:`
- Using AI output to justify skipping tests, code review, or security checks
- Having an AI tool independently file, publish, or send a security disclosure


## References

1. DPI Division AI Usage Policy — <https://docs.google.com/document/d/1zz_gHorufaiaMn2bEOFWAPhvNRGR17c3Cd3Yzi2HRtw/edit?tab=t.0>
2. Apache — <https://www.apache.org/legal/generative-tooling.html>
3. Linux Kernel Project — <https://docs.kernel.org/process/coding-assistants.html>
4. LLVM AI Tool Use Policy — <https://llvm.org/docs/AIToolPolicy.html>
5. NumPy AI Policy — <https://numpy.org/devdocs/dev/ai_policy.html>
