# SECURITY.md の挙動メモ

このメモは、このリポジトリで確認したい `SECURITY.md` の挙動をまとめたものです。

## `SECURITY.md` の役割

`SECURITY.md` は、利用者や外部の報告者に対して「脆弱性をどのように報告すればよいか」を伝えるためのファイルです。

GitHub では、リポジトリの **Security** 領域から security policy として表示されます。また、issue 作成時にも security policy へのリンクが表示されます。

## 認識される配置場所

GitHub はリポジトリ固有の `SECURITY.md` を次の順で探します。

1. `.github/SECURITY.md`
2. リポジトリのルートの `SECURITY.md`
3. `docs/SECURITY.md`

## Organization 共通の policy

Organization では、`.github` という名前の public リポジトリを作り、そこに `SECURITY.md` を置くことで、Organization 共通の security policy を提供できます。

この Organization の共通 policy:

https://github.com/yodo-test-org/.github/blob/main/SECURITY.md

GitHub は、対象リポジトリに同種のファイルが存在しない場合だけ、この default file を使用します。

## 優先順位の実験

GitHub 上の `yodo-test-org/org-security-md-lab` を開き、**Code** で既定ブランチ（現在は `main`）を選びます。各段階で、既定ブランチのコミット SHA、上記 3 か所のファイルの有無、**Security → Policy** の見出しと本文を照合します。

| 段階 | 既定ブランチでの確認 | 期待する表示 |
| --- | --- | --- |
| 実験前 | 3 か所とも固有ファイルなし | 上記の共通ポリシーと内容が一致する |
| 追加 PR のマージ後 | ルートの `SECURITY.md` だけがあり、[サンプル](../examples/repository-SECURITY.md)と同じ内容 | `Repository Security Policy` の見出しと実験用の説明がある |
| 復元 PR のマージ後 | 3 か所とも固有ファイルなし。元のサンプルは残る | 共通ポリシーの表示に戻る |

### 追加前の確認

実験前からファイルがある場合や表示が想定と異なる場合は、作業を止めます。既存ファイルを上書きしたり、実験のために削除したりしません。

実験が許可されたら、最新の既定ブランチから作業ブランチを作り、サンプルをルートの `SECURITY.md` としてコピーします。commit、push の後、この 1 ファイルの追加だけを既定ブランチ宛ての PR にします。作業ブランチに保存した時点で共通の表示が残っていても、上書きの成否は判定できません。マージ後に追加されたファイルとコミット SHA を記録し、表の 2 段目と照合します。

### 復元前の確認

1. 最新の既定ブランチでルートの `SECURITY.md` の履歴と内容を確認します。追加時から変更されている場合、別の場所に固有ファイルができた場合、実験で追加したファイルと確認できない場合は削除せず管理者に相談します。
2. 最新の既定ブランチから別の作業ブランチを作り、今回追加したルートの `SECURITY.md` だけを取り除く PR を作成します。マージ直前にも変更履歴と差分を確認します。`examples/repository-SECURITY.md` は残します。
3. マージ後に GitHub で既定ブランチを開き直し、表の最終行と照合します。ファイルと表示が一致しなければ、既定ブランチの名前・SHA と共通ポリシーの現行版を再確認し、結果を未確認として残します。

詳しくは GitHub Docs の[既定ファイルの適用順](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)と[セキュリティポリシーの追加方法](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/add-security-policy)を参照してください。

## 観察ポイント

- **Security** タブで有効な policy が確認できるか。
- issue 作成画面に、有効な security policy へのリンクが表示されるか。
- リポジトリ固有ファイルが Organization 共通ファイルより優先されるか。
- public リポジトリに default community health files を適用するには、Organization の `.github` リポジトリも public である必要がある。
