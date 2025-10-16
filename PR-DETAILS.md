# Privacy-Preserving Identity Verification System

Implements core smart contracts for a privacy-focused identity verification platform on Stacks.

## Changes

- Implemented `credential-vault-manager.clar`:
  - Secure credential storage with encryption
  - Selective attribute disclosure
  - Privacy-preserving verification
  - User-controlled data sharing preferences

- Implemented `verification-oracle-network.clar`:
  - Decentralized verifier network
  - Trust scoring mechanism
  - Attestation management
  - Verifier reputation tracking

## Testing

- All contracts pass `clarinet check`
- Comprehensive test suite included
- Zero-knowledge proof verification tested
- Privacy controls validated

## Security

- Encrypted credential storage
- Access control mechanisms
- Trust score validation
- Data minimization principles