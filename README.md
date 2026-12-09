# concierge-proto

客室タブレット向け AI コンシェルジュの試作ページ（第1フェーズ）。合同会社在適。
鍵・施設情報・合言葉はこのリポジトリに置かない（Apps Script 側で保持）。

## 開き方

```
https://dsato0228.github.io/concierge-proto/?api=<Apps Script の URL>&room=<部屋ID>&k=<合言葉>&lang=ja
```

- `&debug=1`：試験用の時刻の欄（空欄なら日本時間の今の時刻）と「文字の質問も読み上げる」を出す
- `&voice=device|ai|ai-full`：声の既定（端末の声／AI の声を文ごと／AI の声を全文1回）
- `?api=mock`：AI を呼ばずに画面だけ試す

## キャラクターの絵の差し替え（3枚）

1. 次の3枚を、同じ大きさ（正方形・背景は透明か白）の PNG で用意する
   - `chara/eyes_open.png`：目を開けた絵（待機中・考え中）
   - `chara/eyes_closed.png`：目を閉じた絵（まばたき）
   - `chara/mouth_open.png`：口を開けた絵（読み上げ中。目は開けたまま）
2. このリポジトリの `chara/` フォルダに置いて push する（GitHub Pages に1〜2分で反映）
3. 3枚とも読めると、仮の顔（図形）の代わりに絵が動く。1枚でも欠けると仮の顔のまま
   - ファイル名を変えたいときは `index.html` の `CHARA_IMG` を直す

## キャラクターの名前と口調

Apps Script の `Code.gs` の先頭「① キャラクターの設定」（`CHARACTER`）1か所にある。
「AIあきこ」に替えるときは、そこの名前・あいさつ・口調・声を書き換えてデプロイを同じ URL のまま更新する
（コードを直さずに試すなら、スクリプトのプロパティ `CHARACTER_JSON` に同じ形の JSON を入れる）。
