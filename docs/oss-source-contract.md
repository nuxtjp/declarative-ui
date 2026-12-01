# Source and acceptance

This Nuxt module renders declared interfaces and reports typed interaction results.
The host owns authentication, authorization, execution, and durable state.

- Use published dependencies and the committed lockfile. Source checks must work without sibling checkouts, private registries, or live accounts.
- Keep public interfaces, examples, and tests aligned. Keep CI cases that cover a distinct supported behavior; replace superseded runtime baselines unless a separate compatibility commitment requires them.
- Product CI checks the built tarball in a fresh consumer using the Nuxt version in [package.json](../package.json). This catches package export, type, and SSR failures that source tests cannot.
- Keep current commands in [README](../README.md), [CI](../.github/workflows/ci.yml), and the [release runbook](registry-release.md). The [source map](oss-source-map.json) lists entrypoints; workflows define the jobs.

A source pass does not establish registry publication or production acceptance.
Keep exact results with their CI runs and releases. Preserve licenses and attribution.
