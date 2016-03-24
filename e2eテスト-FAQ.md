### Unable to locate element: "#hogehoge" using: css selector
非同期処理などでまだdomが生成されていない可能性あり。  
wait系のメソッドを使って表示されていることを確認するとよい。  
[waitForElementPresent](http://nightwatchjs.org/api/waitForElementPresent.html), [waitForElementVisible](http://nightwatchjs.org/api/waitForElementVisible.html)
### Assertion failed: (end <= source_len), function SliceOnto, file ../src/smalloc.cc, line 280.
使ってるnode.jsのバージョンが悪い可能性。確認方法：`node -v`  
バージョンが 0.12.0, 0.12.1 だとダメ。バージョンを 0.12.2 以上にしてあげてください。
[参考](https://github.com/beatfactor/nightwatch/issues/397)
### undefined is not a function
[Assertions系のメソッド](http://nightwatchjs.org/api#assertions)を使ってるのに`.assert`or`.verify`を挟んでいない。