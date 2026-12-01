# Independent public UI distribution

[日本語](distribution.ja.md)

Install the current release of [@nuxtjp/declarative-ui from npm](https://www.npmjs.com/package/@nuxtjp/declarative-ui). Verify the release archive and provenance for the version you install. The [interaction fixture](https://github.com/nuxtjp/nuxt-interaction-fixture/blob/main/package.json) records its own tested version.

Owner CI builds, tests and packs each candidate, installs the actual TGZ with public dependencies in a separate consumer, checks public declarations, snapshots, types and component SSR, and retains `npm-candidate`. It imports no sibling source and uses no real account. The public-import playground rejects a different scope and executable declaration. UI scope provides cache isolation; the host supplies authentication.

The independent CI consumer uses `@nuxtjp/dependency-security` as a development dependency for Nuxt peer backports. Business handlers, route authorization, durable state and native worker distribution remain host responsibilities.

For subsequent releases, follow the [version-tag and GitHub OIDC runbook](registry-release.md). Confirm the Trusted Publisher binding for `nuxtjp/declarative-ui`, `publish-npm.yml`, and `npm-public`. In stage mode, the npm maintainer approves the exact stage. Before updating consumers, verify the registry archive, its provenance, and installation in a fresh consumer.
