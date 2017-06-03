## TODO

- [x] header, footerを別ファイルに分ける
- [x] タイトルの内容をリソース毎に分けられるようにする
- [c] ホームのコントローラ名をTask/taskboard.phpにする
- [ ] phpのlinterを導入する
- [ ] bootstrap.dev.shを作る
- [ ] HomeのUIをいい感じにする
- [ ] task/exploreのUIをいい感じにする
- [x] ヘッダからHomeに移動できるようにする
- [x] ヘッダの"タスク"という文字列を"Task"にする
- [x] database接続できることを確認する
- [ ] migrationファイルを作る (ref: http://qiita.com/shikataka/items/d3fd15f650f85a8ce118)
- [x] SignUpできるようにする
  - [ ] プログラム上でUser.nameをUser.user_idに変更する
  - [ ] ユーザーのSignUpに失敗したときの処理を書く
  - [ ] name, passwordなどのインジェクション対策をする
  - [ ] 同じ名前のuser_idのときにエラーを返すようにする
- [ ] Userテーブルにis_deletedフラグを定義する
- [x] Userモデルを定義する
- [ ] Loginの遷移が失敗したら, いい感じのところに遷移するようにする(reloginか?)
- [x] LoginのタイトルからUser/Loginに遷移できるようにする
- [x] タスクの画面を認証されていないと見れないようにする
- [x] ヘッダーのログインからログイン画面に遷移できるようにする
- [x] SignInのViewを書く
    - [x] SignInという名前をLogInに変更する
- [x] SignInできるようにする
- [x] 全てのページからheaderが見れるようにする

- [x] LogOutできるようにする

- [x] Taskを作成できるようにする
  - [x] Task modelを作成する
  - [x] Task.insertを定義する
  - [x] mysqlのdatetimeの設定
- [x] Task一覧を表示するようにする
  - [x] 検索項目にキーワードを含めるようにする
  - [ ] updated_dateで検索できるようにする
  - [ ] created_dateで検索できるようにする
  - [ ] 日時のフォーマットをいい感じにする
  - [ ] Taskを削除できるようにする
- [ ] 自分のTaskしか見れないようにする
- [ ] Taskの詳細を見れるようにする
- [ ] 自分のTask詳細しか見れないようにする
- [ ] Taskを検索できるようにする

- [ ] プロジェクト名をtaskboardからpomoboardにする

- [ ] データを追加, 変更したときに遷移先でメッセージを表示するようにする

- [ ] CodeIgniterでurlにindex.phpを表示させないようにする (ref: http://unsolublesugar.com/20140906/151747/)
- [ ] SSL化する (http://hamamuratakuo.blog61.fc2.com/blog-entry-284.html)

- [ ] faviconを表示できるようにする

- [ ] Ankenを作成できるようにする
- [ ] Ankenの詳細を見れるようにする
- [ ] Ankenを検索できるようにする
- [ ] TaskにAnkenを紐付ける
- [ ] TaskでAnkenを表示するようにする

- [ ] 設定で, sqlとcsvを同期できるようにする