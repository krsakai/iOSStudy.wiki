# 本家
http://nightwatchjs.org/api
# How to

### 表示されてる?/ちゃんと消えてる?
* [elementPresent](http://nightwatchjs.org/api#assert-elementPresent)
* [elementNotPresent](http://nightwatchjs.org/api#assert-elementNotPresent)
* [visible](http://nightwatchjs.org/api#assert-visible)
* [hidden](http://nightwatchjs.org/api#assert-hidden)

### 表示されるまで待ちたい/消えるまで待ちたい
* [waitForElementPresent](http://nightwatchjs.org/api/waitForElementPresent.html)
* [waitForElementNotPresent](http://nightwatchjs.org/api/waitForElementNotPresent.html)
* [waitForElementVisible](http://nightwatchjs.org/api/waitForElementVisible.html)
* [waitForElementNotVisible](http://nightwatchjs.org/api/waitForElementNotVisible.html)

### ブラウザのアラートを操作したい
* [acceptAlert](http://nightwatchjs.org/api/acceptAlert.html)
* [dismissAlert](http://nightwatchjs.org/api/dismissAlert.html)
* [getAlertText](http://nightwatchjs.org/api/getAlertText.html)
* [setAlertText](http://nightwatchjs.org/api/setAlertText.html)

### 非同期で確認したい
同時にいろんなことが起こるんだ。。。そんな時に。
* [perform](http://nightwatchjs.org/api/perform.html)

### 別タブでページ開いたとき
* [switchWindow](http://nightwatchjs.org/api/switchWindow.html)

### 要素をクリックしたい
* [click](http://nightwatchjs.org/api/click.html)

### どこかしらをクリックしたい(モーダル背景タップとか)
* [moveToElement](http://nightwatchjs.org/api/moveToElement.html)
* [mouseButtonDown](http://nightwatchjs.org/api/mouseButtonDown.html)
* [mouseButtonUp](http://nightwatchjs.org/api/mouseButtonUp.html)
```
.moveToElement('body', 0, 0).mouseButtonDown().mouseButtonUp()
```