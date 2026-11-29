# Seal Security for Cursor

Find backported security fixes for the open-source package versions your project already uses, without major-version upgrades.

[Seal Security](https://www.seal.security) builds sealed versions: patched builds of the same upstream release with the security fixes backported. This plugin connects Cursor to Seal's MCP server and adds a skill that tells the agent how to use it.

## What you can do

Without a Seal account:

- Check a lockfile or exact package versions for known vulnerabilities and their CVE IDs.
- Find sealed versions and see which vulnerabilities each one fixes.
- Search Seal's documentation for remediation approaches, coverage and setup.

With a Seal account, you can also:

- List your projects and their vulnerable packages.
- Request fixes for eligible versions that have no sealed version yet.
- Manage sealing rules, scan GitHub repositories, open pull requests that pin sealed versions, and create reports.

Supported package managers include npm, PyPI, Maven, NuGet, Go, RubyGems and Composer.

## Try it

- "Check this project's lockfile for vulnerable dependencies and find sealed versions."
- "Our scanner flagged log4j-core 2.14.1 and we can't upgrade before the release. Can we patch it in place?"
- "List my Seal projects and how many vulnerable packages each one has."

## Install

Install **Seal Security** from the Cursor Marketplace, or from **Customize** in Cursor's sidebar.

To try a local copy, copy this repository to `~/.cursor/plugins/local/seal-security` and run **Developer: Reload Window**.

## Signing in

The plugin connects to `https://mcp.sealsecurity.io/mcp/cursor`. Package lookups and documentation search work without signing in. The first time the agent calls a tool that needs your organization's data, Cursor asks you to connect the server and opens Seal's sign-in page. You sign in with the same account you use for the Seal app.

## What's in this plugin

| Path | Purpose |
|---|---|
| `.cursor-plugin/plugin.json` | Plugin manifest |
| `mcp.json` | Seal's MCP server |
| `skills/check-dependencies/SKILL.md` | How the agent checks dependencies, pins sealed versions and requests fixes |
| `assets/logo.svg` | Logo |

## Support

- Documentation: https://docs.sealsecurity.io
- Contact: https://www.seal.security/company/contact
- Privacy policy: https://www.seal.security/privacy-policy
- Terms of use: https://www.seal.security/terms-of-use

## License

[MIT](LICENSE)
