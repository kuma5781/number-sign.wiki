## 概要
- 同時編集可能なメモアプリ
- マークダウン記法
- メモの保持者が他者に権限付与(閲覧, 編集)できる
- ディレクトリ構造でメモを管理
- リアルタイム自動保存
- コメントを付けれる
- ログイン機能(Google)
- 編集用ページと閲覧用ページがある
- ゴミ箱機能
- 削除, 復元の権限はメモの保持者のみ
- ゴミ箱に入れて30日で完全消去

## 技術選定
- バックエンド
  - Scala(play)
- フロントエンド
  - React
- インフラ
  - docker
  - AWS
- DB
  - MySQL

## 参考
- マークダウンをHTMLに変換 - https://qiita.com/_carbonara_/items/274b26ae45c7d4372bdf
- PlayFrameworkでGoogleOauth認証 - https://qiita.com/tosametal/items/754f9a2fb01ead9a297e
- フロントReact, バックplay scalaでサイト構築 https://qiita.com/Rino-T/items/7c9b52c5544026a51d1f
- ローカルでgit initからpushまでする方法
  - gitの基本(init~push) - https://qiita.com/hayate242/items/a15f24eb068fb74b2f47
  - GitHubでパスワード認証廃止による認証エラーが出た件 - https://qiita.com/atsymd/items/a1ff5a496b78f47ce80e
  - 個人アクセストークンを使用する - https://docs.github.com/ja/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token
  - GitHubがパスワード認証を廃止するらしいので - https://qiita.com/shiro01/items/e886aa1e4beb404f9038
- How to connect to a MySQL database with Scala and JDBC https://alvinalexander.com/scala/how-to-connect-mysql-database-scala-jdbc-select-query/
- React+Firebaseでログイン認証 - https://reffect.co.jp/react/react-firebase-auth
- フリーアイコンサイト: https://iconmonstr.com/
- Reactディレクトリ構成: https://qiita.com/Sotq_17/items/7c7ab9880597336b3ee5
- dafont使用方法：　https://www.softel.co.jp/blogs/tech/archives/3676