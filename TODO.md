## TODO

- [ ] phpのlinterを導入する
- [ ] bootstrap.dev.shを作る
- [ ] HomeのUIをいい感じにする
- [ ] task/exploreのUIをいい感じにする
- [x] SignUpできるようにする
  - [ ] プログラム上でUser.nameをUser.user_idに変更する
  - [ ] ユーザーのSignUpに失敗したときの処理を書く
  - [ ] name, passwordなどのインジェクション対策をする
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

- [ ] validationのフォーマットを設定する

- [ ] データを追加, 変更したときに遷移先でメッセージを表示するようにする

- [ ] CodeIgniterでurlにindex.phpを表示させないようにする (ref: http://unsolublesugar.com/20140906/151747/)
- [ ] SSL化する (http://hamamuratakuo.blog61.fc2.com/blog-entry-284.html)

- [ ] faviconを表示できるようにする

- [x] Ankenを作成できるようにする
- [ ] Taskを作成, 編集するときにAnkenを要請するようにする (form_dropdown を使うとよさそう)
- [x] Ankenを編集できるようにする
- [x] Ankenを削除できるようにする
- [x] Ankenを検索できるようにする
  - [ ] Created Date, Updated Dateで検索できるようにする
- [ ] TaskにAnkenを紐付ける
- [ ] Task.project_idにnull制約を付ける
- [ ] TaskでAnkenを表示するようにする

- [ ] 設定で, sqlとcsvを同期できるようにする