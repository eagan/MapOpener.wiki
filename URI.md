# 地図への URI

全体として以下を参考にしています。
* [Wikipedia:地図サイト一覧](https://ja.wikipedia.org/wiki/Wikipedia:%E5%9C%B0%E5%9B%B3%E3%82%B5%E3%82%A4%E3%83%88%E4%B8%80%E8%A6%A7)
* [人力検索はてな: 日本国内の地図サイトのサイト名とURLを皇居付近が表示されるようにしてどんどん挙げてください。](http://q.hatena.ne.jp/1152443193)

## Google Maps
* 文法
 * `http://maps.google.co.jp/maps?ll=緯度,経度&spn=縮尺&t=地図種類&q=緯度,経度 (ラベル)&lci=レイヤー`
* 例
 * http://maps.google.co.jp/maps?ll=35.658611,139.745556&spn=0.002,0.002&t=h&q=35.658611,139.745556%20(東京タワー)&lci=org.wikipedia.ja
* パラメータ
 * 緯度,経度 - WGS84、10進表記、カンマ区切り
 * 縮尺 - 
 * 地図種類 - m:普通の地図 k:衛星写真 h:地名入り衛星写真 p:地形図
* 参考資料
 * [Wikipedia:地図サイト一覧](https://ja.wikipedia.org/wiki/Wikipedia:%E5%9C%B0%E5%9B%B3%E3%82%B5%E3%82%A4%E3%83%88%E4%B8%80%E8%A6%A7)

## Yahoo!地図
* 文法
 * `http://map.yahoo.co.jp/pl?type=scroll&lat=緯度&lon=経度&z=縮尺&mode=地図種類&p=検索ボックス内部テキスト&pointer=off&datum=測地系`
* 例
 * http://map.yahoo.co.jp/pl?type=scroll&lat=35.658619279712&lon=139.74553000746&z=18&mode=map&p=東京タワー&pointer=off&datum=wgs
* パラメータ
 * 緯度,経度 - datumパラメータで測地系を指定、10進表記
 * 地図種類 - map:普通の地図 aero:航空写真 b1:地下 hybrid:地名入り航空写真 topographic:地形図
 * 検索ボックス内部テキスト - 文字コード要調査
* 参考資料
 * [Wikipedia:地図サイト一覧](https://ja.wikipedia.org/wiki/Wikipedia:%E5%9C%B0%E5%9B%B3%E3%82%B5%E3%82%A4%E3%83%88%E4%B8%80%E8%A6%A7)

## NAVITIME index.jsp
* 文法
 * `http://www.navitime.co.jp/map/index.jsp?datum=1&unit=0&lon=%2b経度&lat=%2b緯度&nam=名称&tel=電話番号&note=コメント&address=住所&name=名称`
* 例
 * http://www.navitime.co.jp/map/index.jsp?datum=1&unit=0&lon=%2b139.44.55.90&lat=%2b35.39.19.76&nam=%93%8c%8b%9e%83%5e%83%8f%81%5b&tel=0334335111&note=%83R%83%81%83%93%83g&address=%93%8c%8b%9e%93s%8d%60%8b%e6%8e%c5%8c%f6%89%80%82S%92%9a%96%da&name=%93%8c%8b%9e%83%5e%83%8f%81%5b
* パラメータ
 * 緯度,経度 - 日本測地系、60進表記
 * 名称 - Shift_JIS （nam と name の違いは不明）
 * 電話番号 - 半角数字 （ハイフン等は入れない）
 * コメント - Shift_JIS
 * 住所 - Shift_JIS
* 参考資料
 * リンク先「詳細設定」
