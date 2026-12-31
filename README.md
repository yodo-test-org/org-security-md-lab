# GitHub Organization Features Lab

このリポジトリは、`yodo-test-org` で GitHub Organization の機能を学ぶための実験用リポジトリです。

最初のテーマは `SECURITY.md` と、Organization 共通の default community health files です。

## このリポジトリで確認すること

- `SECURITY.md` を持たないリポジトリに、`yodo-test-org/.github/SECURITY.md` が継承されるか。
- GitHub の画面上で security policy がどこに表示されるか。
- リポジトリ固有の `SECURITY.md` を追加すると、表示がどう変わるか。
- Organization 共通ファイルとリポジトリ固有ファイルの優先順位。

## 重要な設計

このリポジトリの初期状態では、`.github/SECURITY.md`、ルートの `SECURITY.md`、`docs/SECURITY.md` のいずれも置いていません。

理由は、最初の実験で Organization 共通の security policy が継承されることを確認するためです。

継承元:

https://github.com/yodo-test-org/.github/blob/main/SECURITY.md

あとでこのリポジトリに固有の `SECURITY.md` を追加すると、Organization 共通の policy よりもリポジトリ固有の policy が優先されるはずです。

## 実験手順

観察対象は GitHub 上の `yodo-test-org/org-security-md-lab` です。**Code** で既定ブランチ（現在は `main`）を選び、次の各段階でファイルと **Security → Policy** の表示を照合します。ローカルの commit や作業ブランチへの push だけでは、既定ブランチは変わりません。

1. **継承を確認する。** 既定ブランチの上記 3 か所がすべて空なら、表示内容を上の共通ポリシーと照合します。既存ファイルがあれば実験を中止し、移動・削除しません。
2. **上書きを確認する。** 実験の許可を得たら作業ブランチで[サンプル](examples/repository-SECURITY.md)をルートの `SECURITY.md` にコピーし、この追加だけを PR にします。マージ後、既定ブランチで追加を確認し、表示の見出しが `Repository Security Policy` に変わったことを確かめます。
3. **継承に戻す。** [復元前の確認](docs/security-md-behavior.md)に従い、実験で追加したままのファイルだけを別の PR で取り除きます。マージ後、既定ブランチの 3 か所に固有ファイルがなく、表示が共通ポリシーに戻ったところまで確認します。

必要に応じて新規 Issue の作成画面でポリシーへのリンク先も確認し、送信せずに閉じます。

## ファイル構成

- `docs/security-md-behavior.md`: `SECURITY.md` の挙動メモ。
- `docs/security-reporting-guide.md`: GitHub で Security 報告する手順。
- `docs/default-community-health-files.md`: Organization 共通ファイルの挙動メモ。
- `examples/repository-SECURITY.md`: リポジトリ固有 `SECURITY.md` のサンプル。

## 参考資料

- GitHub Docs: Creating a default community health file
  https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file
- GitHub Docs: Adding a security policy to your repository
  https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/add-security-policy
