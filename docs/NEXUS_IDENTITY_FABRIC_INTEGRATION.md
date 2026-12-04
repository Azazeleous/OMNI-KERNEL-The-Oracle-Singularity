# NEXUS Identity Fabric — System Integration Pointer

Canonical lifecycle architecture: Azazeleous/CRYPTIC, docs/NEXUS_IDENTITY_FABRIC_V1.md.

Owning components:
- CRYPTIC: provider-neutral identity policy, threat model and adapter contract.
- Golden Atlas Forge: discovery, provenance, licensing and compatibility review.
- NEXUS-SENTINEL-LEDGER: append-only redacted receipts and verification states.
- nexus-repo-sync: allowlisted approved workflow dispatch and status aggregation.
- playwright-mcp: isolated browser-flow tests without production credentials.

Do not enable account mutation until provider support, scopes, recovery paths, sandbox behavior, rollback limits and independent verification are documented. Passkey private keys remain on authenticators. BLE is presence telemetry, not a standalone authenticator. Never store secrets in Git.

Five planned builds: Identity Control Plane; Hardware Key Enrollment Station; Device Attestation & Trust Registry; Credential Exposure Sentinel; Identity Recovery & Continuity Vault.

This pointer is a proposal; it does not claim runtime integrations are implemented or production-verified.

 
## PHASE X — GOD-governed, ADAM-gated integration boundary

OMNI-KERNEL may wire only non-destructive identity enhancements in Phase X. No live credential rotation, password reset, session termination, token invalidation, passkey or authenticator revocation, recovery-factor change, account lockout, production enrollment or device de-registration is permitted. Do not expose or implement a Phase X command path that performs these operations.

Required chain:
GOD active policy -> APEX VALIDATOR -> ADAM Observe -> Propose -> Validate -> Promote -> GCF finality -> HCCGN proof -> justice -> EVE independent verification/dissent -> append-only Ledger.

Implementation rules:
1. Default all identity adapters to read-only capability. Mutation methods must be absent from the Phase X runtime surface, not merely hidden behind a UI toggle.
2. Separate observation, proposal, validation and promotion permissions. A proposal digest binds exact repository, commit, scope, policy version, dependencies and evidence.
3. APEX validates active GOD policy, authority, signatures, source provenance, security, justice and evidence; it may reject but cannot manufacture a pass.
4. ADAM promotes only when GOD authority AND APEX approval AND GCF finality AND HCCGN proof AND justice all pass. Missing or unknown means HOLD/DENY.
5. EVE is an independent verifier; preserve dissent and failed checks. No self-approval or bypass.
6. Keep GOD policy private. Record only verified policy reference/version/digest and signature reference; amendments are authenticated, future-activated, sequenced and predecessor-linked.
7. Every gate emits a redacted append-only receipt. Ledger failure blocks promotion.
8. Synthetic test identities only. No production credentials, real provider accounts or secret material in fixtures.
9. Emergency stop halts queued enhancement work; it must not trigger credential revocation or cleanup.

This is an integration contract only. It does not assert runtime deployment, gate completion or production changes.
