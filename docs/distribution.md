# Independent public UI distribution

[日本語](distribution.ja.md)

Version [0.10.0 is published on npm](https://www.npmjs.com/package/@nuxtjp/declarative-ui/v/0.10.0). Its registry provenance identifies the [owner's initial publication workflow run](https://github.com/nuxtjp/declarative-ui/actions/runs/38316188264). The [interaction fixture](https://github.com/nuxtjp/nuxt-interaction-fixture/blob/main/package.json) declares the registry version.

Owner CI builds, tests and packs each candidate, installs the actual TGZ with public dependencies in a separate consumer, checks public declarations, snapshots, types and component SSR, and retains `npm-candidate`. It imports no sibling source and uses no real account. The public-import playground rejects a different scope and executable declaration. UI scope provides cache isolation; the host supplies authentication.

The fresh development consumer reuses the published localized-site 0.1.4 dependency-security tooling for Nuxt peer backports. That tooling is not a runtime dependency of the UI module. Business handlers, route authorization, durable state and native worker distribution remain host responsibilities.

For subsequent releases, follow the [version-tag and GitHub OIDC runbook](registry-release.md). Confirm the Trusted Publisher binding for `nuxtjp/declarative-ui`, `publish-npm.yml`, and `npm-public`. In stage mode, the npm maintainer approves the exact stage. Before updating consumers, verify the registry archive, its provenance, and installation in a fresh consumer.
