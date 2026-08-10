# CeloHT Authentication Architecture

## Overview

CeloHT uses a security-first authentication architecture designed to protect users, community members, agents, administrators, developers, and platform services.

Authentication is the process of verifying the identity of an actor before granting access to protected CeloHT resources.

CeloHT separates:

- User authentication
- Wallet authentication
- Administrative authentication
- Service-to-service authentication
- Developer authentication
- Session management

The architecture is designed to support Web3-native authentication while maintaining compatibility with conventional application authentication mechanisms.

---

## 1. Authentication Principles

CeloHT follows these principles:

1. Never trust an unauthenticated request.
2. Never expose private keys or authentication secrets.
3. Minimize authentication data collection.
4. Prefer cryptographic wallet verification for blockchain-related operations.
5. Separate authentication from authorization.
6. Use short-lived credentials whenever practical.
7. Require stronger authentication for privileged operations.
8. Log security-relevant authentication events without storing sensitive credentials.
9. Apply rate limiting and abuse protection.
10. Design authentication mechanisms for future scalability.

---

## 2. Authentication Domains

CeloHT may operate across multiple authentication domains.

### 2.1 Public Users

Public users may access:

- Public website pages
- Educational resources
- Public documentation
- Public impact information
- Public blockchain information

These resources generally do not require authentication.

### 2.2 Registered Users

Authenticated users may access protected services such as:

- Personal profiles
- Training progress
- Community services
- Transaction history
- Agent-related services
- Personalized platform features

### 2.3 Wallet Users

Blockchain operations may require wallet-based authentication.

Supported wallet interactions may include:

- Valora
- MiniPay
- WalletConnect-compatible wallets
- Other compatible Celo wallets

Wallet authentication must never require CeloHT to receive or store a user's private key or seed phrase.

### 2.4 Administrators

Administrative accounts require stronger authentication controls.

Administrative privileges may include:

- Platform configuration
- User management
- Agent management
- Content management
- Treasury-related interfaces
- Security operations
- Infrastructure management

Administrative authentication should use multi-factor authentication whenever supported.

---

## 3. Wallet Authentication

CeloHT's Web3 authentication model is based on cryptographic ownership verification.

The platform may issue an authentication challenge containing:

- Random nonce
- Timestamp
- Domain
- Intended application
- Expiration time
- Requested wallet address

The user signs the challenge using their wallet.

The backend verifies the cryptographic signature.

If verification succeeds, the wallet address becomes authenticated for the current session.

### Important Security Rule

CeloHT must never request:

- Seed phrases
- Private keys
- Wallet recovery phrases
- Private signing keys

Users should sign authentication messages directly through their wallet.

---

## 4. Authentication Flow

A typical wallet authentication flow is:

```text
User
  |
  v
CeloHT Application
  |
  | Request authentication challenge
  v
Authentication Service
  |
  | Generate nonce
  v
User Wallet
  |
  | Sign challenge
  v
Authentication Service
  |
  | Verify signature
  v
Session Service
  |
  | Create authenticated session
  v
CeloHT Application