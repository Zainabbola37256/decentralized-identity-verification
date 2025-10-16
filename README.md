# Decentralized Identity Verification System

A privacy-preserving identity verification system built on Stacks blockchain that enables users to maintain complete control over their personal data while allowing secure verification of credentials.

## Overview

This system consists of two main components:

1. **Credential Vault Manager**: Securely stores encrypted user credentials and enables selective disclosure of specific attributes using zero-knowledge proofs.

2. **Verification Oracle Network**: Coordinates trusted verifiers who validate real-world credentials and issue cryptographic attestations.

## Key Features

- Privacy-preserving credential storage
- Selective attribute disclosure
- Zero-knowledge proof verification
- Decentralized verifier network
- Trust scoring mechanism
- Multiple identity document support

## Architecture

The system uses two main smart contracts:

- `credential-vault-manager.clar`: Handles credential storage and verification
- `verification-oracle-network.clar`: Manages the verifier network and attestations

## Getting Started

```bash
# Install dependencies
npm install

# Run tests
npm test

# Check contracts
clarinet check
```

## Security

All personal data is stored in encrypted form. The system uses zero-knowledge proofs to enable verification without revealing the underlying data.

## License

MIT