# Getting Started with OldWest

Welcome to OldWest development! This guide gets you from zero to running locally in 15 minutes.

## Prerequisites

- Node.js 22 LTS
- Docker Desktop
- Git
- GitHub account

## Installation

```bash
# Clone core repositories
git clone https://github.com/oldwest/oldwest-web.git
git clone https://github.com/oldwest/oldwest-api.git

# Install CLI
npm install -g @oldwest/cli

# Login
oldwest login

# Start development stack
oldwest dev start
```

## Verify Installation

- Web: [http://localhost:3000](http://localhost:3000)
- API: [http://localhost:4000/health](http://localhost:4000/health)
- API Docs: [http://localhost:4000/docs](http://localhost:4000/docs)

## Link Your Wallet

```bash
oldwest wallet link
```

This connects your EtherBranch wallet for contributor rewards.

## First Contribution

1. Find a [good first issue](https://github.com/oldwest/oldwest-web/labels/good%20first%20issue)
2. Fork and branch
3. Make your change
4. Open a PR with the PR template
5. Request review

Accepted contributions may earn rewards via EtherBranch!

## Next Steps

- [Architecture Overview](/architecture/platform)
- [Contributing Guide](/contributing/guide)
- [CLI Reference](/cli/commands)
