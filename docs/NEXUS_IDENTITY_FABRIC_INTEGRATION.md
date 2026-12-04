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
