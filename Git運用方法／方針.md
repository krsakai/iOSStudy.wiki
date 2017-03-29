関連:[サーバサイド側の運用フロー](https://wiki.misosiru.io/pages/viewpage.action?pageId=144231520)

# Agenda

- [master: 本番ブランチ](#master-本番ブランチ)
- [hotfix/[YYYYMMDD]: 緊急対応ブランチ](#hotfixyyyymmdd-緊急対応ブランチ)
- [release/[YYYYMMDD]: リリースブランチ](#releaseyyyymmdd-リリースブランチ)
- [develop: 開発ブランチ](#develop-開発ブランチ)
- [next/[YYYYMMDD]: 月次ブランチ](#nextyyyymmdd-月次ブランチ)
- [feature/[IssueKey]: 案件ブランチ](#featureissuekey-案件ブランチ)
    - [大玉案件ブランチ](#大玉案件ブランチ)

　

## master: 本番ブランチ

本番にデプロイされるものが管理されているブランチです。

:bulb: **誤って直接操作しないように、ローカルリポジトリからは消しておくと良いです**

リリース後にリリースタグ release/[YYYYMMDD] を追加します。

詳しくは [[リリースフロー]] を参照してください。

　

## hotfix/[YYYYMMDD]: 緊急対応ブランチ

本番デプロイ済のmasterに対して、緊急対応が必要になった際に利用するブランチです。

- checkout 元 : upstream/master
- merge 先    : upstream/master, upstream/develop

　

## release/[YYYYMMDD]: リリースブランチ

リリース準備用のブランチです。ここでCHANGELOG等を確認します。変更がなければ upstream/master にしか merge されません。

- checkout 元 : upstream/develop
- merge 先 : upstream/master, upstream/develop

　

## develop: 開発ブランチ

いつでもリリース出来る状態のものを管理するブランチです。

:bulb: **誤って直接操作しないように、ローカルリポジトリからは消しておくと良いです**

　

## next/[YYYYMMDD]: 月次ブランチ

月次リリース物を管理するブランチです。

- checkout 元 : upstream/develop
- merge 先 : upstream/develop

upstream/develop に変更が発生し、追従が必要になった時は差分を取り込んでPRしてください。

```
git merge upstream/develop
```
<!--
通常の `merge` コマンドの場合はマージコミットが作成されますが、分岐が複雑になり履歴が辿りにくくなるため、 `merge --squash` で取り込む方法もあります。
```
git merge --squash upstream/develop
```
-->
　

## feature/[IssueKey]: 案件ブランチ

機能追加や改善の開発を行うブランチです。各担当者がforkしたリポジトリで作成してください。

- checkout 元 : upstream/develop, upstream/next/[YYYYMMDD]
- merge 先 : upstream/develop, upstream/next/[YYYYMMDD]

checkout 元のブランチを常に追従させてください。

月次ブランチ同様でも良いですが、origin にあるはずなので `pull --rebase` で checkout 元を付け替えると良いです。

```
git pull --rebase upstream develop
```

PRレビューが終了したら、 `rebase -i` でコミットを1つにまとめてから merge してください。

```
git fetch -p upstream
git rebase -i upstream/develop
git push -f origin feature/[IssueKey]
```

　

### 大玉案件ブランチ

複数のPRを集めるため、 `feature/[IssueKey]` を `upstream` 上に一時的に作成することがあります。

大玉案件ブランチ を 月次ブランチ に merge したい時は、 `git diff` と `patch` で origin に まとめてから PR するようにしてください。

```
git checkout feature/[IssueKey]
git merge --squash next/[YYYYMMDD]
git diff next/[YYYYMMDD] > diff.path
git checkout next/[YYYYMMDD]
patch -p1 < diff.patch
rm diff.path
git add .
git commit
git checkout -b feature/[IssueKey]
git push origin feature/[IssueKey]
```

コンフリクト解決済 && コードレビュー済 && コミットが1つだけ の `feature/[IssueKey]` が origin に作成されます。

これを `next/[YYYYMMDD]` に PRすれば、大量のマージコミットログでの CHANGELOG の汚染を防ぐことが出来ます。