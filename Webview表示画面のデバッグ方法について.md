## 概要
* RBでは一部の画面で通常Web表示とは別にネイティブアプリ内のWebviewで表示するレイアウトを持った画面がある
* モックの場合「アプリ表示」のモックで擬似的に確認できる
* 検品や、本番などでWebview表示のデバッグなどをしたい場合の方法を記す

## 手順
* 画面アクセス時、GETパラメータに`?apptype=restaurantboard`と付与してください。
* cookieに`X-RESTAURANTBOARD-APP : "1"` が追加されてレスポンス返ってくるため、Webview表示をエミュレートできます。
* PCブラウザ表示に戻す場合は`?apptype=browser`と付与してください。

## 参考リンク
[[RB][web] クッキー/HTTPヘッダ一覧](https://wiki.misosiru.io/pages/viewpage.action?pageId=41483516)