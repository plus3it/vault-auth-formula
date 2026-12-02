# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

This formula authenticates an EC2 instance to an existing Hashicorp Vault cluster. The `vault-auth` state includes `vault-auth.install` and `vault-auth.authenticate`. The `install` state pip-installs `hvac`. The `authenticate` state runs the custom `vault_auth.authenticated` state. It reads the Vault URL, role, auth type, and mount point from the `vault:lookup` pillar. CI tests the `vault-auth` state on Linux with OS versions 8 and 9 and on the `windows-2019` and `windows-2022` runners.

### Formula-specific files

- `_modules/vault_auth.py`: execution module with `authenticate` and `read_secret`. It loads only when `hvac` is importable.
- `_states/vault_auth.py`: the `vault_auth.authenticated` state. It calls `vault_auth.authenticate` when the Vault client is not yet authenticated.
- `_utils/vault_auth.py`: helper functions used by the module (`__utils__["vault_auth.*"]`). They read EC2 metadata, store the token and nonce on disk, and build the `hvac` client. `_utils/` is not in the profile layout.
- `requirements/test.txt`: pins `hvac` for the test jobs. `test.yml` passes it as `salt-python-requirements-files`.
