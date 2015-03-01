Welcome to the Misskey wiki!

- **src** : メイン
  - **api** : API関係。APIを開発する時以外は用はないと思われる。
    - **rest** : REST APIたち。
    - **socketio** : Socket.IOによるStreaming関係。
  - **models** : Modelたち。あまり訪れる機会はないと思われる。
  - **web** : 公式Webクライアント(https://misskey.xyz)。
    - **controllers** : Web コントローラー。リクエストをルーターから受け取り、ビューに渡すデータを用意し、ビューを表示する。
    - **resources** : クライアントスクリプトとかスタイルシートとか画像とか動画とか音声とか。
    - **routes** : Web ルーター。リクエストの振り分けを行う。
    - **views** : Web ビュー。
