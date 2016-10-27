Web API へのアクセスを、[jquery-mockjax](https://github.com/jakerella/jquery-mockjax/) を使用して静的な json ファイルでレスポンスできるようになっています。

以下のように API を呼び出すと、
```js
import api from 'common/api';

api('/api/customer/read/').then(data => {
  ...
});
```
デフォルトで [/assets/api/customer/read/](https://ghe.misosiru.io/restaurant-board/rbd-fe/tree/feature/R003-scheduleView/assets/api/customer/read) にある `index.json` が返却されます。


どのように返却するかは [/assets/layouts/default.ejs](https://ghe.misosiru.io/restaurant-board/rbd-fe/blob/feature/R003-scheduleView/assets/layouts/default.ejs#L34-L71) 内に記述されています。