---
skill: check-node-env
version: 1.0.0
tier: nano
capability: Verify Node.js is installed and meets the minimum version requirement
inputs: [min_version]
outputs: [node_version, meets_requirement]
tokens: ~180
tags: [environment, node, setup]
deps: []
---

## check-node-env

Check if Node.js is available and meets `min_version`.

Return:
- `node_version`: the installed version string, or `"not found"` if absent
- `meets_requirement`: `true` if installed version >= `min_version`, else `false`

Do not install Node. Do not suggest upgrades. Report only.
