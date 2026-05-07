# AgentEda Renovate Config

Shared Renovate presets for AgentEda repositories.

## Usage

Add this to each repository:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>developerinlondon/renovate-config"]
}
```

Renovate loads `default.json` from this repository when that preset is used.
Keep repo-specific exceptions in the consuming repository's `renovate.json`.

## Coverage

The default preset enables Renovate's recommended behavior, dependency
dashboard, semantic dependency commits, and grouping for common AgentEda
dependency surfaces:

- GitHub Actions
- Rust crates through Cargo
- npm packages
- Docker images
- mise-managed toolchains

Install the Renovate GitHub App or run Renovate self-hosted against the target
repositories for this preset to take effect.
