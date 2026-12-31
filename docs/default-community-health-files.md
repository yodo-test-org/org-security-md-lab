# Default Community Health Files

GitHub では、Organization 配下の public `.github` リポジトリを使って、Organization 共通の default community health files を提供できます。

`yodo-test-org` では、次のリポジトリがその役割を持ちます。

https://github.com/yodo-test-org/.github

## 現在 Organization が提供しているファイル

- `SECURITY.md`
- `CONTRIBUTING.md`
- `CODE_OF_CONDUCT.md`
- `SUPPORT.md`
- `PULL_REQUEST_TEMPLATE.md`
- [`.github/ISSUE_TEMPLATE/config.yml`](https://github.com/yodo-test-org/.github/blob/main/.github/ISSUE_TEMPLATE/config.yml)

上記は提供元リポジトリのルートからのパスです。`profile/README.md` は Organization のプロフィールに表示するファイルで、各リポジトリの README には継承されません。

## 重要なルール

### セキュリティポリシー

- 対象リポジトリに `SECURITY.md` がない場合、Organization 共通の `SECURITY.md` が使われる。
- 対象リポジトリに独自の `SECURITY.md` がある場合、そのリポジトリのファイルが使われる。

### Issue のテンプレートと設定

GitHub は利用側の既定ブランチの `.github/ISSUE_TEMPLATE/` を確認します。ここに有効なテンプレートまたは設定があると、共通フォルダの内容はすべて対象外になります。ファイル名が異なるテンプレートも含みます。

| 利用側にあるもの | 共通フォルダの扱い |
| --- | --- |
| 有効なテンプレートも設定もない | 共通のテンプレートと設定を利用する |
| 有効なテンプレートだけがある | 共通の `config.yml` も含めて利用しない |
| 有効な `config.yml` だけがある | 共通のテンプレートも含めて利用しない |

既定ブランチで利用側の配置と提供元の設定を調べ、利用側の **Issues → New issue** で案内を確認します。確認だけなら Issue の送信もファイルの追加も不要です。独自のテンプレートを使う場合は、引き続き必要な案内を利用側の設定にも用意します。

詳しくは [GitHub の共通ファイルの規則](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)と [Issue テンプレートの設定手順](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository)を参照してください。

## 実務上の使いどころ

Organization default は、次のような場面で役立ちます。

- 新規リポジトリに最低限の security policy を自動的に持たせたい。
- issue や pull request の案内を Organization 全体で揃えたい。
- contribution や support の期待値を共通化したい。

リポジトリ固有ファイルは、次のような場面で使います。

- プロジェクトごとに support 方針が違う。
- 脆弱性報告の窓口や手順が違う。
- contribution workflow をより厳密に定義したい。
