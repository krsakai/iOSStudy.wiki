Web API へのアクセスを、[jquery-mockjax](https://github.com/jakerella/jquery-mockjax/) を使用して静的な json ファイルでレスポンスできるようになっています。

以下のように API を呼び出すと、
```js
import api from 'common/api';

api('/api/customer/read/').then(data => {
  ...
});
```
デフォルトでは [/assets/api/customer/read/](https://ghe.misosiru.io/restaurant-board/rbd-fe/tree/feature/R003-scheduleView/assets/api/customer/read) にある `index.json` が返却されます。  
Front Matter に [proxy 設定](https://ghe.misosiru.io/restaurant-board/rbd-fe/blob/feature/R003-scheduleView/assets/view/customerList/index.html.ejs#L28-L42)を書くことで、別の json ファイルを返したりするように制御することができます。  


実際の proxy 設定の処理は [/assets/layouts/default.ejs](https://ghe.misosiru.io/restaurant-board/rbd-fe/blob/feature/R003-scheduleView/assets/layouts/default.ejs#L34-L71) で行なっています。