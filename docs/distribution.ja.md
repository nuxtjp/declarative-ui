# 独立したUI公開配布

[English](distribution.md)

[0.10.0はnpmで公開済みです](https://www.npmjs.com/package/@nuxtjp/declarative-ui/v/0.10.0)。レジストリのprovenanceは[所有元の初回公開Workflow](https://github.com/nuxtjp/declarative-ui/actions/runs/38316188264)を参照しています。[interaction fixture](https://github.com/nuxtjp/nuxt-interaction-fixture/blob/main/package.json)はnpmの同バージョンを指定しています。

所有元のCIは、候補ごとにテスト・型検証・ビルド・packを実行します。独立したconsumerで実際のTGZを導入し、公開宣言、スナップショット、型、コンポーネントのSSRを確認して`npm-candidate`を保存します。兄弟リポジトリのソースや実アカウントは不要です。public API例はスコープが異なる宣言や実行コードを含む宣言を拒否します。UIはスコープでキャッシュを分離し、認証はホストが担います。

別consumerのNuxt peer依存回帰は、正式配布localized-site 0.1.4のsecurity toolを開発時だけ再利用します。UIのruntime依存にはしません。業務handler・route認可・永続state・native worker配布はhostが所有します。

次回以降は[バージョンタグとGitHub OIDCの公開手順](registry-release.md)に従います。Trusted Publisherが `nuxtjp/declarative-ui` の `publish-npm.yml` と `npm-public` に紐づいていることを確認します。stageモードではnpmメンテナーが対象stageを承認します。利用側を更新する前に、レジストリのアーカイブとprovenanceを照合し、新規consumerに導入して検証します。
