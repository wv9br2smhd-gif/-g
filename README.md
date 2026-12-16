# カブリ禁止

みんなでスマホから遊ぶ、同時にカードを選ぶゲーム。かぶらなければカードがもらえる。

- 遊ぶ: GitHub Pages で公開したURLを開く
- ホストが「部屋を作って招待コードを出す」→ 招待リンクかコードを送る
- 部屋を作る人は、最初の1回だけゲーム画面の「オンライン対戦の準備」でFirebaseのデータベースURLを入れる。参加する人は招待リンクを開くだけ（登録不要）
- ホストの画面が進行役なので、ゲーム中はホストがページを開いたままにする
- 「1台で遊ぶ」なら通信なしでスマホを回して遊べる

## ファイル

- `index.html` … ゲーム本体
- `firebase-app-compat.js` / `firebase-database-compat.js` … Firebase JavaScript SDK（Apache License 2.0）
- `config.js` … Firebaseの設定を直接書く場合に使う（空でも、ゲーム画面から設定できる）
