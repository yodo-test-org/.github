# .github

このリポジトリは、`yodo-test-org` の Organization 共通 GitHub 設定を管理するためのリポジトリです。

## 役割

- GitHub Organization のプロフィール表示
- Organization 共通の community health files
- Organization 共通の issue / pull request 案内
- Organization 共通の security policy

## ファイル一覧

- `profile/README.md`: Organization トップページに表示されるプロフィール
- `SECURITY.md`: 脆弱性報告ポリシー
- `CONTRIBUTING.md`: コントリビューション方針
- `CODE_OF_CONDUCT.md`: 行動規範
- `SUPPORT.md`: サポート方針
- `PULL_REQUEST_TEMPLATE.md`: pull request テンプレート
- [`.github/ISSUE_TEMPLATE/config.yml`](.github/ISSUE_TEMPLATE/config.yml): Issue 作成時の案内

## 優先順位

各リポジトリに同じ種類のファイルが存在する場合は、リポジトリ側のファイルが優先されます。

たとえば、あるリポジトリに `SECURITY.md` がある場合、そのリポジトリではこの Organization 共通の `SECURITY.md` ではなく、リポジトリ固有の `SECURITY.md` が使われます。

### Issue 作成画面での確認

リポジトリ名が `.github` でも、その中に `.github/ISSUE_TEMPLATE/` ディレクトリが必要です。利用先の同じパスに有効なテンプレートまたは設定ファイルが 1 つでもあれば、共通のテンプレートと設定はすべて適用されません。共通の連絡先も必要な場合は、利用先の設定にも記載します。

1. このリポジトリの既定ブランチに設定が反映された後、独自テンプレート・設定がない組織内のリポジトリで **Issues → New issue** を開きます。
2. 「セキュリティ報告」を選び、[共通の報告手順](SECURITY.md) が開くことを確認します。
3. 選択画面に戻り、**Blank issue** から空の入力画面を開けることを確認します。検証では何も送信せずに閉じます。

参考にした GitHub Docs は[共通ファイルの優先順位](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)と[テンプレート選択画面の設定](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository#configuring-the-template-chooser)です。

## 検証用リポジトリ

`SECURITY.md` の継承や上書き挙動は、次の学習用リポジトリで確認できます。

https://github.com/yodo-test-org/org-security-md-lab

## 運用資料

企業向けの `.github` リポジトリ運用方針は、次の資料にまとめています。

https://github.com/yodo-test-org/.github/blob/main/docs/github-repository-operations.md
