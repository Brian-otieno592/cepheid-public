# Day 2 — Evidence Register: Existing Security Architectures

| ID | Claim | Classification | Primary source | Limitation |
|---|---|---|---|---|
| D2-001 | X.509 certificates and CRLs define a standard Internet PKI profile | IETF standard | [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280) | Certificate validation does not prove subject safety or correctness |
| D2-002 | NIST SP 800-63-4 covers identity proofing, authentication and federation | Published government guidance | [NIST SP 800-63-4](https://csrc.nist.gov/pubs/sp/800/63/4/final) | Focused on digital identity services; not general system trustworthiness |
| D2-003 | OAuth 2.0 security best current practice is documented in RFC 9700 | IETF BCP | [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) | OAuth is authorisation; not a general agent safety mechanism |
| D2-004 | NIST SP 800-207 defines a resource-focused zero-trust architecture | Published government guidance | [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) | Does not establish physical safety or data correctness |
| D2-005 | TPM specifications support hardware-based key and platform security capabilities | Industry specification | [TCG TPM 2.0](https://www.trustedcomputinggroup.org/resources/documents/tpm-library-specification) | TPM evidence is bounded by platform integration and measurement coverage |
| D2-006 | NIST SP 800-193 organises firmware resiliency around protection, detection and recovery | Published government guidance | [NIST SP 800-193](https://csrc.nist.gov/pubs/sp/800/193/final) | Firmware-focused; does not prove whole-application correctness |
| D2-007 | RFC 9334 defines RATS roles and an architecture for appraisal of attestation evidence | IETF RFC | [RFC 9334](https://www.rfc-editor.org/rfc/rfc9334) | Appraisal depends on evidence quality and verifier policy |
| D2-008 | W3C VC Data Model 2.0 specifies issuer-holder-verifier credential data model | W3C Recommendation, 15 May 2025 | [W3C VC DM 2.0](https://www.w3.org/TR/2025/REC-vc-data-model-2.0-20250515/) | Credential validity does not prove truth of the underlying claim |
| D2-009 | SLSA defines levels and requirements for software supply-chain assurance | Published technical specification | [SLSA](https://slsa.dev/spec/) | Build provenance does not establish absence of vulnerabilities |
| D2-010 | CISA SBOM guidance defines minimum elements and update expectations | Government guidance | [CISA SBOM resources](https://www.cisa.gov/sbom) | Inventory completeness and operational response remain difficult |
| D2-011 | SPDX 3.0 is published as ISO/IEC 5962:2026 | International standard | [IEC Webstore](https://webstore.iec.ch/en/publication/118344) | A BOM schema is not an assurance certificate |
| D2-012 | CycloneDX is an Ecma standard (ECMA-424) supporting multiple BOM types | Technical standard | [CycloneDX specification](https://github.com/CycloneDX/specification) | Schema support does not guarantee complete or accurate inventories |
| D2-013 | NIST AI 100-2 provides a taxonomy of adversarial ML attacks and mitigations | Government technical report, Jan 2024 | [NIST AI 100-2](https://csrc.nist.gov/pubs/ai/100/2/e2023/final) | Taxonomy is not a complete assurance or governance regime |
| D2-014 | NIST identifies ZKPs, MPC and FHE as privacy-enhancing cryptographic tools | Government technical reference | [NIST PEC](https://csrc.nist.gov/projects/pec) | Guarantees depend on protocol and threat model |
| D2-015 | NIST published FIPS 203, 204 and 205 on 13 August 2024 | Federal standards | [NIST PQC](https://csrc.nist.gov/projects/post-quantum-cryptography) | Does not establish that implementations are free of defects |
| D2-016 | IEC 62443 addresses IACS security across lifecycle and stakeholder roles | International standards series | [ISA/IEC 62443](https://www.isa.org/standards/isa-62443-series-of-standards) | Domain-specific; not a universal safety framework |
| H2-001 | Cross-domain assurance claims may not compose cleanly across current standards | Cepheid hypothesis | Day 2 synthesis | Must be tested in concrete workflows |
| H2-002 | Trust-anchor concentration may persist in nominally distributed systems | Cepheid hypothesis | Day 2 synthesis | Requires governance and dependency mapping |
| H2-003 | A universal trust score may obscure incompatible domain semantics | Cepheid hypothesis | Day 2 synthesis | Requires comparative empirical evaluation |

## Source verification rules

- Use the current normative edition, not an old draft.
- Record the exact version of evolving specifications.
- Separate official standards from vendor implementation guides.
- Do not treat an official standard as evidence of universal adoption.
- Do not treat vendor claims as independent validation.
- Update this register when a claim is revised, narrowed or withdrawn.
