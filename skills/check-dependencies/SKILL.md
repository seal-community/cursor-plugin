---
name: check-dependencies
description: Find and apply backported security fixes (sealed versions) for open-source dependencies with Seal. Use when the user asks about CVEs or vulnerabilities in the project's dependencies, a scanner or AI security tool flagged a package, an upgrade is blocked or would break the application, or legacy, end-of-life or transitive dependencies need a fix. Covers checking a lockfile or exact package versions, pinning sealed versions, and requesting fixes. Not for bugs in the project's own application code.
---

# Remediate dependencies with Seal

Seal provides backported security patches for the package versions a project already uses. These patched builds, called sealed versions, fix vulnerabilities without a major-version upgrade. They cover direct and transitive dependencies, including supported legacy and end-of-life packages. Coverage depends on the package and version.

## Check the project's dependencies

1. Find the lockfile in the workspace (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `poetry.lock`, `requirements.txt`, `pom.xml`, `gradle.lockfile`, `packages.lock.json`, `go.sum`, `Gemfile.lock`, `composer.lock` and so on). Take every exact `name@version` it resolves, not the version ranges in the manifest. If there is no lockfile, ask for the exact installed versions; do not guess them from a framework or runtime name.
2. Call `check_package_versions` once per package manager, with up to 500 entries per call. It works without signing in.
3. For the CVE IDs of a version, call `get_package_details` with the `version_id` or `recommended_version_id` that `check_package_versions` returned.
4. Report each vulnerable package with its open vulnerability count and highest score. A `recommended_version` is a sealed version of the same upstream release. Check the recommended version's remaining findings before saying what it fixes, and do not imply that every vulnerability is fixed or that testing can be skipped.
5. `found=false` means Seal does not know the version. Do not report it as free of vulnerabilities.

## Apply sealed versions

Only edit dependency files when the user asks you to.

1. Read Seal's editing page for the package manager with `docs_getPage`, starting from https://docs.sealsecurity.io/using-platform/working-with-seal-apps/artifact-server, and follow it. Installing sealed versions needs the project to resolve packages from Seal's artifact server.
2. Pin the exact sealed version Seal recommends. Sealed version strings do not sort like ordinary releases, so a version range may not select them.
3. Keep the existing lockfile. Do not delete it to force dependencies to resolve again; update it with the package manager.

## When there is no sealed version

If a known version has open vulnerabilities but no recommended version, say so. Offer a fix request only if the user wants one, and only for an eligible version: check `get_package_details` first and do not request one for `patch_stage=unfixable`. Requesting a fix needs sign-in and `create_generate_fix_request` with the version ID. A request does not guarantee a completed fix or a completion time.

## Signing in

Package lookups and documentation search work without an account. Tools for the user's organization (projects, vulnerable packages across projects, sealing rules, GitHub repositories, reports and fix requests) need the user to sign in to Seal; the first such call makes Cursor ask them to connect. Call those tools only when the user asks about their organization's data.

For general questions about remediation approaches, coverage or integration, search Seal's documentation with `docs_searchDocumentation` and cite it.
