## 画面作成手順

1. [[assets/view/画面名/index.html.ejs を作成する|画面定義ファイル]]
2. [[src/js/画面名.js を作成する|画面名.js]]
3. [[src/js/view/画面名/main.ejs を作成する|テンプレート]]
4. [[assets/css/画面名.css.less を作成する|画面名.css.less]]

## [[開発環境説明|開発環境説明]]

## e2eテスト

- [[nightwatch API|nightwatch-API]]
- [[困った時は|e2e-faq]]

##branch管理の留意点
###master
commit「7f27e1c」にて、Appleリリース用ブランチをmasterに変更しています。  
また、Appleリリースに不要な画面を削除しています。
#####Appleリリース対象
	トップ画面 (top)
	初期設定画面 (tutorialStert, tutorialEnd)
	カテゴリ設定画面 (settingCategory)
	レシート設定画面 (settingReceipt)
	商品設定画面 (settingMenu)
	テーブル設定画面 (settingTbl)
	支払い方法設定画面 (settingPaymentMethod)

###feature-BO
削除した画面(レジチェック、レジ設定、割引割増)を復元し、以前のマスターのコミットを復元しています。

###reference-BO-other
削除した画面(レジチェック、レジ設定、割引割増)以外を復元し、以前のマスターのコミットを復元しています。  
新たな機能を開発するときは、新しくブランチをdevelopから切り、reference-BO-otherから必要なファイルをコピりましょう（あくまで参照用ブランチです）。