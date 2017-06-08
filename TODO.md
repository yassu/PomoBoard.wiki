## TODO

- [ ] phpのlinterを導入する
- [ ] bootstrap.dev.shを作る
- [ ] HomeのUIをいい感じにする
- [ ] task/exploreのUIをいい感じにする
- [x] migrationファイルを作る (ref: http://qiita.com/shikataka/items/d3fd15f650f85a8ce118)
- [x] Tableの設定を全てmigrationファイルにまとめる
  - [ ]created_date, updated_dateを明示的にphpで与えてやるようにする (defaultをnullにする)
- [x] SignUpできるようにする
  - [ ] プログラム上でUser.nameをUser.user_idに変更する
  - [ ] ユーザーのSignUpに失敗したときの処理を書く
  - [ ] name, passwordなどのインジェクション対策をする
  - [x] 同じ名前のuser_idのときにエラーを返すようにする(フォームバリデーションでユーザー定義のバリデーションが使えるっぽい, http://codeigniter.jp/user_guide/3/libraries/form_validation.html)
- [x] Userテーブルにis_deletedフラグを定義する
- [ ] Loginの遷移が失敗したら, いい感じのところに遷移するようにする(reloginか?)

- [x] Task一覧を表示するようにする
  - [x] 検索項目にキーワードを含めるようにする
  - [ ] updated_dateで検索できるようにする
  - [ ] created_dateで検索できるようにする
  - [x] 日時のフォーマットをいい感じにする
  - [x] Taskを編集できるようにする
    - [ ] Taskの値が取れなかったときのエラー処理
    - [ ] newをeditを使って実装しなおす
  - [x] Taskを削除できるようにする
    - [ ] 削除するのに失敗したときのエラー処理
  - [ ] Controller名をremoveからdeleteに変える
- [ ] 自分のTaskしか見れないようにする
- [ ] Taskの詳細を見れるようにする
- [ ] 自分のTask詳細しか見れないようにする
- [ ] Taskを検索できるようにする

- [ ] validationのフォーマットを設定する

- [x] プロジェクト名をtaskboardからpomoboardにする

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