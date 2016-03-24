[Babel](http://babeljs.io/) を使用している為、次期 JS の仕様である ECMAScript 6 (ES6) で追加される構文を利用する事ができます。

## アロー関数
コールバック関数などを簡易に記述することができる構文です。  
https://babeljs.io/docs/learn-es6/#arrows
```js
$('...').on('click', function (e) {
  console.log(e);
}
```
↓
```js
$('...').on('click', e => console.log(e));
```


## テンプレート文字列
文字列結合を、テンプレートエンジンのような形で記述できる構文です。  
https://babeljs.io/docs/learn-es6/#template-strings
```js
var foo = 2;
var bar = "abc";

console.log(`${bar}: ${foo + 1}`); // -> abc: 3
```


## 引数デフォルト
関数の引数が指定されていないかった場合のデフォルト値を指定できます。  
https://babeljs.io/docs/learn-es6/#default-rest-spread
```js
function foo(a, b = 5) {
  return a + b;
}

console.log(foo(3)); // -> 7
```

## クラス
prototype での継承を、Java のようなクラス構文で記述できます。  
https://babeljs.io/docs/learn-es6/#classes
```js
class Hello {
  say(name) {
    return `Hello ${name}!`;
  }
}

var hello = new Hello();
console.log(hello.say('foo')); // -> Hello foo!
```
