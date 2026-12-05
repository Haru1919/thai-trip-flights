# タイ旅行 2027 飛行機まとめ LP

`index.html` をブラウザで開くと見られる（file:// のままで動く）。

## ファイル
- `index.html` … LP 本体。`data.js` だけを読む
- `data.json` … 元データ（区間・候補の便・おすすめ・注意・出典）
- `miyako.json` … 宮古島へ行く案 A／B／B' の比較
- `returns.json` … 帰りの比べ（那覇泊・東京泊・関西泊 → 3/2 宮古島）。`return.html` が使う
- `stays.json` … 那覇・宮古島の宿（Booking.com、3人1部屋）。`stay.html` が使う
- `data.js` … `build.py` が data.json・miyako.json・history.json から作る（手で直さない）
- `history.json` … 1日1件の値段の記録（グラフに使う）
- `update/prompt.md` … 毎朝 Claude が Chrome で Trip.com を見るときの指示
- `update/build.py` … 取った値段を反映して data.js を作り直す
- `update/update.sh` … 毎朝の本体（Claude → build.py）
- `update/scrapes/日付.json` … その日に取った値段
- `update/logs/` … 実行ログ

## 毎朝の更新
- 毎朝 6:30 に launchd（`~/Library/LaunchAgents/com.kuru.thai-flights.plist`）が `update/update.sh` を動かす。Mac が寝ていたら、起きたときに走る
- Chrome で Trip.com を見るだけ。予約・ログイン・支払いはしない
- 前日より 3,000円以上動いたら、グラフに印が付き、LP に注意が出る
- 失敗したら `Kuru-notes/ToDo.md` に1行足す
- 2027-02-22 を過ぎると自分で止まる

## 手で動かす
```
update/update.sh --force
```

## 止める
```
launchctl bootout gui/$(id -u)/com.kuru.thai-flights
rm ~/Library/LaunchAgents/com.kuru.thai-flights.plist
```
