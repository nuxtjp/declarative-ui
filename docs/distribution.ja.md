# 独立したUI公開配布

[English](distribution.md)

[npmの @nuxtjp/declarative-ui](https://www.npmjs.com/package/@nuxtjp/declarative-ui) から現行版を導入できます。利用する版のアーカイブと来歴を確認してください。[interaction fixture](https://github.com/nuxtjp/nuxt-interaction-fixture/blob/main/package.json) は、利用側で検証した版を指定しています。

所有元のCIは、候補ごとにテスト・型検証・ビルド・packを実行します。独立したconsumerで実際のTGZを導入し、公開宣言、スナップショット、型、コンポーネントのSSRを確認して`npm-candidate`を保存します。兄弟リポジトリのソースや実アカウントは不要です。public API例はスコープが異なる宣言や実行コードを含む宣言を拒否します。UIはスコープでキャッシュを分離し、認証はホストが担います。

独立したCI consumerは、Nuxtのpeer依存にバックポートを適用・検証するため、`@nuxtjp/dependency-security`を開発依存として使います。業務ハンドラー、ルート認可、永続状態、ネイティブWorkerの配布はホストが担います。

## クラウド検証と配布版の受入

- **クラウド・公開前**：固定したソースコミットから生成した `npm-candidate` のTGZを、兄弟リポジトリのソースを使わない新規consumerに導入します。上記の宣言・型・SSRの結果はPRの既存CIに残し、対象コミットと候補アーカイブを特定できるようにします。
- **npm公開後**：採用する正確なバージョンをnpmから取得し、配布アーカイブの整合性と来歴を公開記録と照合します。候補のパックやソースの再ビルドでは代用せず、そのアーカイブを新規consumerに導入して結果をリリース記録に残します。これは端末固有の条件がなければクラウドで実行できます。
- **PCでの実機受入**：利用側が固有のOS・ブラウザ環境・ネイティブWorkerなどを対象にする場合だけ、利用側が同じ配布版を取得して該当環境で確認します。ライブラリ単体のリリースに一律のPC受入は追加しません。未実施の実機確認を完了扱いにしません。

次回以降は[バージョンタグとGitHub OIDCの公開手順](registry-release.md)に従います。Trusted Publisherが `nuxtjp/declarative-ui` の `publish-npm.yml` と `npm-public` に紐づいていることを確認します。stageモードではnpmメンテナーが対象stageを承認します。利用側を更新する前に、レジストリのアーカイブとprovenanceを照合し、新規consumerに導入して検証します。
