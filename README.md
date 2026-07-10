# OldWest Developer Portal

The official documentation site for OldWest — [docs.oldwest.dev](https://docs.oldwest.dev).

## Sections

| Section | Description |
|---------|-------------|
| Getting Started | Quick start, installation, first contribution |
| Architecture | Platform architecture, service map |
| API Reference | REST/GraphQL API documentation |
| Contributing | Contribution guide, rewards, governance |
| EtherBranch | Wallet linking, rewards, treasury |
| CLI | Command-line tool reference |
| Deployment | Docker, Kubernetes, Terraform guides |
| Style Guides | Language-specific coding standards |

## Local Development

```bash
git clone https://github.com/oldwest/oldwest-docs.git
cd oldwest-docs
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

## Stack

- [VitePress](https://vitepress.dev/) — Documentation framework
- TypeScript
- Mermaid diagrams
- OpenAPI integration from oldwest-openapi

## Structure

```
docs/
├── getting-started/
│   ├── index.md
│   ├── installation.md
│   └── first-contribution.md
├── architecture/
│   ├── platform.md
│   ├── services.md
│   └── data-model.md
├── api/
│   └── reference.md
├── contributing/
│   ├── guide.md
│   ├── rewards.md
│   └── governance.md
├── etherbranch/
│   ├── wallet-linking.md
│   └── treasury.md
├── deployment/
│   ├── docker.md
│   ├── kubernetes.md
│   └── terraform.md
└── index.md
```

## Publishing

Documentation publishes automatically on push to `main` via GitHub Actions (GitHub Pages).

## Contributing

Documentation contributions earn rewards! Tag PRs with `contrib/docs`.
