## ActiveAdminは強力なのでassetsを削除する

以下2つのファイルは削除してもAdmin画面では有効になるはずです。

- app/assets/stylesheets にある active_admin.scss

- app/assets/javascriptsにある active_admin.js.coffee

## もしくは読み込まないように修正する

以下の2つのファイルを修正して読み込まないようにする。

- app/assets/stylesheets/application.css

```
(-) *= require_tree .        # この行を削除して代わりに以下を追加
(+) *= require event         # event.scss を読み込む
(+) *= require customer      # customer.scss を読み込む
(+) *= require reservation   # reservation.scss を読み込む

*= require_self
```


- app/assets/javascripts/application.js

```
(-) //= require_tree .      # この行を削除して代わりに以下を追加
(+) //= require event       # event.js.coffee を読み込む
                            # 以下scssと同じ要領で。
```