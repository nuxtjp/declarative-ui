# Independent public UI distribution

[日本語](distribution.ja.md)

Install the current release of [@nuxtjp/declarative-ui from npm](https://www.npmjs.com/package/@nuxtjp/declarative-ui). Verify the release archive and provenance for the version you install. The [interaction fixture](https://github.com/nuxtjp/nuxt-interaction-fixture/blob/main/package.json) records its own tested version.

Owner CI builds, tests and packs each candidate, installs the actual TGZ with public dependencies in a separate consumer, checks public declarations, snapshots, types and component SSR, and retains `npm-candidate`. It imports no sibling source and uses no real account. The public-import playground rejects a different scope and executable declaration. UI scope provides cache isolation; the host supplies authentication.

The independent CI consumer uses `@nuxtjp/dependency-security` as a development dependency for Nuxt peer backports. Business handlers, route authorization, durable state and native worker distribution remain host responsibilities.

## Cloud verification and acceptance of the published package

- **Cloud, before publication:** Install the `npm-candidate` TGZ built from the exact source commit into a fresh consumer without sibling source checkouts. Use the existing PR CI for the declaration, type and SSR checks above. Keep the source commit and candidate archive identifiable in the PR results.
- **After npm publication:** Download the exact npm version you intend to adopt and verify the published archive's integrity and provenance against the release record. Install that archive in a fresh consumer and record the result in the release record, rather than substituting the earlier candidate or rebuilding from source. This check can run in the cloud when it has no device-specific requirements.
- **Device acceptance:** Require the consuming project to download and test that same published version on the actual PC only when it targets a specific OS, browser environment, native worker or another device-specific integration. Library releases do not require a blanket PC acceptance check. Do not mark unrun device checks as accepted.

For subsequent releases, follow the [version-tag and GitHub OIDC runbook](registry-release.md). Confirm the Trusted Publisher binding for `nuxtjp/declarative-ui`, `publish-npm.yml`, and `npm-public`. In stage mode, the npm maintainer approves the exact stage. Before updating consumers, verify the registry archive, its provenance, and installation in a fresh consumer.
