# ZYP Platform - Apps Orchestration Repository

This repository orchestrates the ZYP Platform feature apps using **pnpm workspaces**. It provides unified dependency management and scripts across all individual app repositories.

## Quick Start

### Prerequisites

- Node.js >= 20.1.0
- pnpm 9.12.0

### Initial Setup

```bash
# Create workspace directory
mkdir zyp-workspace && cd zyp-workspace

# Clone apps orchestration repo
git clone https://github.com/Zyp-Platform/apps.git

# Clone individual app repositories (as siblings)
git clone https://github.com/Zyp-Platform/hello-world.git
git clone https://github.com/Zyp-Platform/nfl-games.git
git clone https://github.com/Zyp-Platform/nfl-squares.git
git clone https://github.com/Zyp-Platform/user-chat.git
git clone https://github.com/Zyp-Platform/billing-core.git

# Install dependencies (from apps repo)
cd apps && pnpm install
```

Your directory structure should look like:

```
zyp-workspace/
├── apps/                    (This repo)
├── hello-world/             (Individual app repo)
├── nfl-games/               (Individual app repo)
├── nfl-squares/             (Individual app repo)
├── user-chat/               (Individual app repo)
└── billing-core/            (Individual app repo)
```

## Development

### Run All Apps

```bash
# Start all apps in development mode (parallel)
pnpm dev

# Run tests for all apps
pnpm test

# Lint all apps
pnpm lint

# Type check all apps
pnpm type-check

# Build all apps
pnpm build
```

### Work on Specific App

```bash
# Navigate to app directory
cd ../nfl-games

# Run tests for this app only
pnpm test

# Start development servers
pnpm dev
```

## Apps

| App | Description | Repository |
|-----|-------------|------------|
| **hello-world** | Minimal SPA for Shell-V1 validation | `Zyp-Platform/hello-world` |
| **nfl-games** | NFL schedules, scores, standings | `Zyp-Platform/nfl-games` |
| **nfl-squares** | Pick-em and squares betting | `Zyp-Platform/nfl-squares` |
| **user-chat** | Real-time messaging, threads | `Zyp-Platform/user-chat` |
| **billing-core** | Billing and subscriptions | `Zyp-Platform/billing-core` |

## Architecture

### Multi-Repo Design

```
Apps Orchestration (apps) ← You are here
├── pnpm-workspace.yaml (references sibling repos)
├── package.json (common scripts)
└── README.md

Individual Apps (separate repos, cloned as siblings)
├── hello-world/
├── nfl-games/
├── nfl-squares/
├── user-chat/
└── billing-core/
```

### Key Benefits

- **Independence** - Each app can be developed, tested, deployed independently
- **Unified Development** - pnpm workspace ties them together locally
- **Shared Standards** - Frozen versions via workspace overrides
- **Scalability** - Easy to add new apps without modifying existing repos

## Version Locking

All versions are **frozen** (no `^` or `~` allowed):

```yaml
# From pnpm-workspace.yaml overrides
react: 19.2.0
vitest: 3.2.4
typescript: 5.4.0
```

---

**Version:** 1.0.0
**Package Manager:** pnpm 9.12.0
**Node Version:** >= 20.1.0
