# 独立したUI公開配布

[English](distribution.md)

[npmの @nuxtjp/declarative-ui](https://www.npmjs.com/package/@nuxtjp/declarative-ui) から現行版を導入できます。利用する版のアーカイブと来歴を確認してください。[interaction fixture](https://github.com/nuxtjp/nuxt-interaction-fixture/blob/main/package.json) は、利用側で検証した版を指定しています。

所有元のCIは、候補ごとにテスト・型検証・ビルド・packを実行します。独立したconsumerで実際のTGZを導入し、公開宣言、スナップショット、型、コンポーネントのSSRを確認して`npm-candidate`を保存します。兄弟リポジトリのソースや実アカウントは不要です。public API例はスコープが異なる宣言や実行コードを含む宣言を拒否します。UIはスコープでキャッシュを分離し、認証はホストが担います。

独立したCI consumerは、Nuxtのpeer依存にバックポートを適用・検証するため、`@nuxtjp/dependency-security`を開発依存として使います。業務ハンドラー、ルート認可、永続状態、ネイティブWorkerの配布はホストが担います。

次回以降は[バージョンタグとGitHub OIDCの公開手順](registry-release.md)に従います。Trusted Publisherが `nuxtjp/declarative-ui` の `publish-npm.yml` と `npm-public` に紐づいていることを確認します。stageモードではnpmメンテナーが対象stageを承認します。利用側を更新する前に、レジストリのアーカイブとprovenanceを照合し、新規consumerに導入して検証します。
