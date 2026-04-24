---
skill: lint-project
version: 1.0.0
tier: focused
capability: Run the project linter and return a summary of errors and warnings
inputs: [project_root]
outputs: [lint_summary, error_count, warning_count]
tokens: ~420
tags: [linting, code-quality, javascript, typescript]
deps: [check-node-env, configure-linter]
disclosure: examples/after/lint-project-extended.md
---

## lint-project

Assume the environment is ready (deps have been resolved). Your task:

1. Run the linter against `project_root` for `.js` and `.ts` files
2. Collect all errors and warnings
3. Return `lint_summary` as a concise grouped list (errors first, then warnings)
4. Return `error_count` and `warning_count` as integers

Do not attempt to fix errors. Do not re-run setup. If the linter is not found, return `error_count: -1` and note the missing tool in `lint_summary`.
