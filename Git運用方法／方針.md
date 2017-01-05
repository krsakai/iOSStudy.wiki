関連:[開発側の運用](https://wiki.misosiru.io/pages/viewpage.action?pageId=57662288)

# Agenda

- [master: 本番ブランチ](#master-本番ブランチ)
- [hotfix/[YYYYMMDD]: 緊急対応ブランチ](#hotfix/YYYYMMDD-緊急対応ブランチ)
- [release/[YYYYMMDD]: リリースブランチ](#release/YYYYMMDD-リリースブランチ)
- [develop: 開発ブランチ](#develop-開発ブランチ)
- [next/[YYYYMM]: 月次ブランチ](#next/YYYYMM-月次ブランチ)
- [feature/[IssueKey]: 案件ブランチ](#feature/IssueKey-案件ブランチ)

## master: 本番ブランチ
## hotfix/[YYYYMMDD]: 緊急対応ブランチ
## release/[YYYYMMDD]: リリースブランチ
## develop: 開発ブランチ
## next/[YYYYMM]: 月次ブランチ
## feature/[IssueKey]: 案件ブランチ


基本的に[開発側の運用](https://wiki.misosiru.io/pages/viewpage.action?pageId=57662288)に合わせますが、
一部、ブランチ名を変更して運用します。

5種類のブランチとリリースタグを使用します。
- 作業ブランチ (work/xxxxx)
- 案件ブランチ (feature/Rxxx-xxxxx)
- develop ブランチ
- master ブランチ
- hotfix ブランチ
- リリースタグ

## 作業ブランチ
何らかの変更を加える際は、まず作業ブランチを作成し、そのブランチに対してコミットを行います。  
案件ブランチや develop、master ブランチに直接コミットを行なう事は禁止です。

作業ブランチは、案件に対する作業をする場合は該当する案件ブランチから、  
緊急リリース対応や環境設定の変更などは hotfix ブランチから分岐して作成します。

ブランチ名は、`work/`の後に何の作業が含まれるものなのかがすぐにわかる**説明的な**名前を付けて下さい。

```
例:
  顧客台帳のデザイン修正 → work/customerList_design
  ボタンのサイズ変更 → work/buttonSize
  ソート機能の実装 → work/sort
  軽微なチケットに対応 → work/CORE-xxxxx
```

作業が終わったらリモートリポジトリに push して、分岐した feature や hotfix ブランチに対してプルリクエストを作成します。
マージしたり、不要になったら速やかに削除して下さい。

最初にリモートに push する際、分岐元のブランチが進んでいれば rebase した上で push しましょう。


## 案件ブランチ
案件毎に作成するブランチです。  
案件に関わる作業ブランチは、このブランチから分岐してマージしていきます。  
開発側のブランチ運用に合わせて、develop ブランチに対してプルリクエストを作成し、マージします。

名前は `feature/` の後に[案件ID](https://wiki.misosiru.io/pages/viewpage.action?pageId=64729537)と内容がわかる**説明的な**名前を付けて下さい。
```
例:
  feature/R003-scheduleView
```

:bulb: **誤って直接操作しないように、ローカルリポジトリからは消しておくと良いです**


## develop ブランチ
次にリリースされる状態のものが管理されているブランチです。  
開発側の運用に合わせて下さい。

:bulb: **誤って直接操作しないように、ローカルリポジトリからは消しておくと良いです**


## master ブランチ
本番にデプロイされるものが管理されているブランチです。  
開発側の運用に合わせて下さい。

:bulb: **誤って直接操作しないように、ローカルリポジトリからは消しておくと良いです**


## hotfix ブランチ
master に対して緊急リリースが必要になった際に利用するブランチです。
開発側の運用に合わせて下さい。


## リリースタグ
本番向けにリリースしたコミットに対して付与するタグです。  
開発側の運用に合わせて下さい。

名前は `release/` の後に日付などを付けます。
