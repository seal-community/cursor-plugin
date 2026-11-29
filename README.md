# Seal Security for Cursor

**Trusted open source for the AI era.** Open source. Signed, sealed, delivered.

[Seal Security](https://www.seal.security) fixes the exact open-source versions you run. A sealed version is your exact version plus the security patch: the upstream fix, backported to your version and verified against it. No migration, no code changes, no engineering time. Fix vulnerabilities now, and upgrade whenever it fits your roadmap.

AI coding agents struggle with breaking upgrades. With this plugin, Cursor's agent gets the sealed version instead of bumping dependencies and breaking builds. The plugin connects Cursor to Seal's MCP server and adds a skill and a command that tell the agent how to use it.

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

Run **/seal-check-dependencies** to check the open project's lockfiles, or ask the agent:

- "Our scanner flagged log4j-core 2.14.1, but we can't risk a major-version upgrade before our change freeze. Can we patch it in place?"
- "Find security fixes for requests==2.25.1, urllib3==1.26.4 and jinja2==2.11.2 without disruptive upgrades."
- "We're stuck on AngularJS 1.8.3, which is end of life. What are our options besides rewriting the front end?"
- "Find backported security fixes for the legacy and transitive dependencies in this lockfile."
- "How has our open-source vulnerability backlog in Seal changed over the last 30 days?" (needs sign-in)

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
| `commands/seal-check-dependencies.md` | The `/seal-check-dependencies` command |
| `assets/logo.svg` | Logo |

## Support

- Documentation: https://docs.sealsecurity.io
- Contact: https://www.seal.security/company/contact
- Privacy policy: https://www.seal.security/privacy-policy
- Terms of use: https://www.seal.security/terms-of-use

## License

[MIT](LICENSE)
