# Architecture

## Overview

CeloHT consists of multiple interoperating components rather than a single application.

## Main Components

### User Interface

The CeloHT dApp provides the primary user interface.

### Wallet Layer

Wallet connectivity enables users to interact with the Celo ecosystem.

### Blockchain Layer

Celo provides the underlying blockchain infrastructure.

### Smart Contracts

CeloHT smart contracts provide on-chain functionality where required.

### Backend

Backend services provide off-chain functionality required by the ecosystem.

### Indexer

The indexer processes blockchain activity for applications that require structured historical or event data.

### Database

Database infrastructure stores appropriate off-chain application data.

### Education

Education services provide structured learning content.

### Agent Network

The Agent Network provides community-level support and financial access infrastructure.

### Reforestation

Reforestation systems connect participation with environmental programs and reporting.

## Design Principles

CeloHT architecture should prioritize:

- Security
- Fail-closed behavior
- Explicit network configuration
- No hardcoded secrets
- Auditable transactions
- Clear separation between on-chain and off-chain state
- Observable infrastructure
- Reliable failure handling
- Accessible user experiences

## Production Status

A component should only be considered production-ready after its required external dependencies, deployment configuration, testing, monitoring, and security requirements have been verified.

Documentation alone does not establish production readiness.

## Canonical Source

Detailed architecture documentation is maintained at:

https://github.com/Celo-HaiTi/celoht-docs