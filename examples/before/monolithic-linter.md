# Example: Monolithic Skill (Before)

This is an example of a monolithic skill — the pattern we are moving away from.

Note how it:
- Has no routing metadata
- Mixes setup, execution, and error handling in one file
- Includes bash scripts that get re-read on every invocation
- Has no concept of progressive disclosure

---

## lint-and-format

Before you begin, ensure your environment is set up:

```bash
# Check Node version
node --version
# Should be >= 18. If not, run:
nvm install 18 && nvm use 18

# Install deps if needed
npm install

# Ensure eslint is available
npx eslint --version || npm install --save-dev eslint
```

Now configure the linter. Check for `.eslintrc.js`, `.eslintrc.json`, or `eslint.config.js` in the project root. If none exists, create a default config:

```bash
cat > .eslintrc.json << 'EOF'
{
  "extends": ["eslint:recommended"],
  "env": { "node": true, "es2022": true },
  "parserOptions": { "ecmaVersion": 2022, "sourceType": "module" }
}
EOF
```

Run the linter:

```bash
npx eslint . --ext .js,.ts --format stylish
```

If errors are found:
- Check for `no-unused-vars`: remove or prefix with `_`
- Check for `no-undef`: add missing imports or declare globals
- Check for `semi`: add missing semicolons
- If `parsing error`: check your `parserOptions.ecmaVersion` matches your syntax

If warnings are found:
- Review each warning manually
- Suppress intentional warnings with `// eslint-disable-next-line rule-name`

After fixing, run again to confirm clean:

```bash
npx eslint . --ext .js,.ts --format stylish
echo "Exit code: $?"
```

To auto-fix safe issues:

```bash
npx eslint . --ext .js,.ts --fix
```

Upgrade eslint if needed:

```bash
npm install --save-dev eslint@latest
```

Always commit the lock file after any install or upgrade.
