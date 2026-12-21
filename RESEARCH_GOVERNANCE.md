# Cepheid Research Governance

## Purpose

This document defines how Cepheid organises research material and handles evidence, collaboration and sensitive information. It is a working policy and may be revised as the programme matures.

## Research integrity

- Cite identifiable sources for material technical and scientific claims.
- Prefer primary sources and record publication dates.
- Distinguish findings, deployed practices, published proposals, hypotheses, assumptions and open questions.
- Preserve uncertainty and competing interpretations.
- Correct errors transparently through version history and documented revisions.
- Do not claim novelty before reviewing prior art and related standards.

## Information tiers

### Public — `cepheid`

Suitable for public literature reviews, research questions, non-sensitive analysis, published findings, methodology and collaboration-facing material.

Do not publish personal data, confidential third-party information, credentials, unpublished vulnerability details that create material risk, or sensitive biological/medical information.

### Restricted — `cepheid-restricted`

For working notes, draft analyses, preliminary architecture explorations, unpublished hypotheses and collaboration material that should not yet be public.

Access should be limited to named collaborators who need it. Restricted does not automatically mean legally confidential; use explicit agreements where required.

### Private / protected — `cepheid-private`

For genuinely sensitive project strategy, proprietary implementation details, security-sensitive technical material and information whose disclosure could create harm.

Do not store passwords, API keys or access tokens in Git. Use approved secret-management mechanisms. Do not use this repository as a place to store dangerous biological protocols or personal health data.

## Collaboration

Potential collaborators should contact the project maintainer before submitting substantial contributions or sensitive information. Contact details and a formal contributor process will be added by the maintainer.

Before sharing confidential work, agree in writing on:
- Background intellectual property each party brings.
- Ownership and licensing of new contributions.
- Publication and attribution expectations.
- Confidentiality and permitted use.
- Review and disclosure procedures.

Public disclosure can affect patent rights in some jurisdictions. Seek qualified IP advice before publicly disclosing a potentially patentable invention.

## Versioning

Use dated, versioned research documents. Each substantial revision should state what changed, why, and whether earlier conclusions were withdrawn or superseded.

## Review checklist

- [ ] Claims are traceable to sources.
- [ ] Evidence category is explicit.
- [ ] Speculation is labelled.
- [ ] Scope and limitations are stated.
- [ ] Privacy and safety implications have been considered.
- [ ] Sensitive information is placed in the appropriate tier.
- [ ] No secrets or credentials are committed.
