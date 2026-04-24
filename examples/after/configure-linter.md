---
skill: configure-linter
version: 1.0.0
tier: nano
capability: Verify or create a project linter config file
inputs: [project_root, default_config]
outputs: [config_path, config_created]
tokens: ~210
tags: [linting, configuration, eslint]
deps: []
---

## configure-linter

Check `project_root` for an existing linter config (`.eslintrc.js`, `.eslintrc.json`, `eslint.config.js`).

- If found: return `config_path` and set `config_created: false`
- If not found: create a config at `project_root/.eslintrc.json` using `default_config`, return the path, set `config_created: true`

Do not modify an existing config. Do not install packages.
