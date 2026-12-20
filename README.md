# アプリショーケース

https://tajimaru1209.github.io/app-showcase-site/

毎日 6:17（日本時間）に GitHub Actions が App Store の公開情報を取り込み、ページを作り直して公開する。名前・価格・アイコン・スクショの変更、新作の追加、配信終了の反映は自動。

## 手で直すところ（tools/）
- `apps.txt` … カテゴリと紹介文。新作は App Store のジャンルと説明文で仮に載るので、ここに1行足すと正式な分類と紹介文になる。カテゴリは書いた順に並び、先頭のカテゴリは冒頭のすぐ下に出る
- `picks.txt` … 前面に出す順番。上にあるほど優先。「人気」欄と各カテゴリの大きな枠が決まる。`@work 番号 番号 番号` の行で、カテゴリの大きな枠を固定できる
- `links.txt` … SNSなどのリンク
- `template.html` … デザインと冒頭のコピー

直したら `python3 tools/fetch.py && python3 tools/build.py` を実行して push する。先に `git pull` すること（自動更新のコミットがあるため）。

`?lang=ja|en` で言語、`?for=jp|en` で日本向け・海外向けを指定して開ける。
