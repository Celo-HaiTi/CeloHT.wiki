# CLI.md

> Official command-line interface for developers and administrators working with the CeloHT ecosystem.

---

# CeloHT CLI

**Version:** 1.0  
**Status:** Draft

---

# Overview

The CeloHT CLI provides a command-line interface for interacting with the CeloHT ecosystem, automating workflows, and simplifying development tasks.

---

# Installation

Using npm:

```bash
npm install -g @celoht/cli
```

Verify installation:

```bash
celoht --version
```

---

# Help

Display available commands:

```bash
celoht --help
```

---

# Authentication

Login:

```bash
celoht login
```

Logout:

```bash
celoht logout
```

Check current session:

```bash
celoht whoami
```

---

# Configuration

View configuration:

```bash
celoht config list
```

Set network:

```bash
celoht config set network celo-mainnet
```

---

# Wallet Commands

Check wallet balance:

```bash
celoht wallet balance
```

View wallet address:

```bash
celoht wallet address
```

---

# Agent Commands

List agents:

```bash
celoht agent list
```

View an agent:

```bash
celoht agent show <id>
```

---

# Education Commands

List courses:

```bash
celoht education list
```

View learning path:

```bash
celoht education path
```

---

# Reforestation Commands

List projects:

```bash
celoht forest list
```

Show statistics:

```bash
celoht forest stats
```

---

# Metrics

Display ecosystem metrics:

```bash
celoht metrics
```

---

# Update CLI

```bash
celoht update
```

---

# Troubleshooting

Display diagnostic information:

```bash
celoht doctor
```

---

# Best Practices

- Always use the latest CLI version.
- Keep credentials secure.
- Never expose private keys.
- Verify transactions before signing.

---

# Roadmap

Planned features:

- Plugin system
- Project scaffolding
- Smart contract deployment
- Agent management
- Community administration
- Analytics commands

---

# Related Documents

- SDK.md
- API_REFERENCE.md
- DEVELOPER_GUIDE.md
- USER_GUIDE.md
- SECURITY.md