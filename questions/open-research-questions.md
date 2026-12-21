# Cepheid — Open Research Questions after Day 2

These questions are unresolved. They are not claims that existing standards are deficient.

## Architecture composition
1. How should a relying party combine identity assertions, device attestation, software provenance and domain-specific safety evidence?
2. Can evidence from different issuers be normalised without losing its original semantics or assurance level?
3. How should stale, incomplete, conflicting or revoked evidence affect a decision?
4. Which decisions must remain local to the domain rather than be delegated to a common verifier?

## Authority and autonomy
5. How should agent authority be scoped to a task, tool, resource, time window and operational context?
6. How can authority be attenuated during delegation and revoked across a multi-agent workflow?
7. What evidence is required to distinguish a legitimate autonomous action from a compromised or misdirected one?

## Attestation and integrity
8. What does a meaningful attestation claim look like for a model, dataset, robot, medical device, biological instrument or BCI?
9. How can attestation cover the full relevant system without creating an unmanageably large trusted computing base?
10. How should a verifier's reference values and appraisal policies be governed and audited?

## Privacy and provenance
11. How can a verifier validate a sensitive claim without collecting the underlying personal, neural or genomic data?
12. How can provenance be preserved through transformations, derived datasets and model training?
13. What forms of metadata leakage arise from credential and attestation exchanges?

## Governance and resilience
14. Where are effective trust anchors concentrated even in systems marketed as decentralised?
15. How can revocation, incident response and recovery operate when systems are offline, safety-critical or physically inaccessible?
16. What happens when a common issuer, identity provider, cloud provider or update service is compromised?

## Falsification
17. Which cross-domain workflows can be secured adequately by composing existing standards without a new common layer?
18. What empirical evidence would justify the creation of new shared infrastructure rather than better implementation and integration of existing systems?
