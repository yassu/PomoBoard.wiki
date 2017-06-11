## TODO

- [ ] phpのlinterを導入する
- [ ] bootstrap.dev.shを作る
- [ ] HomeのUIをいい感じにする
- [ ] task/exploreのUIをいい感じにする
- [x] SignUpできるようにする
  - [ ] プログラム上でUser.nameをUser.user_idに変更する
  - [x] ユーザーのSignUpに失敗したときの処理を書く
  - [ ] name, passwordなどのインジェクション対策をする
- [ ] Loginの遷移が失敗したら, いい感じのところに遷移するようにする(reloginか?)

- [x] タイトルをheader.phpで出力するようにする

- [x] Task一覧を表示するようにする
  - [ ] updated_dateで検索できるようにする
  - [ ] created_dateで検索できるようにする
  - [x] Taskを編集できるようにする
    - [ ] Taskの値が取れなかったときのエラー処理
    - [x] newをeditを使って実装しなおす
  - [x] Taskを削除できるようにする
    - [ ] 削除するのに失敗したときのエラー処理
  - [ ] Controller名をremoveからdeleteに変える

- [x] validationのフォーマットを設定する

- [x] データを追加, 変更したときに遷移先でメッセージを表示するようにする
  - [x] sign upが成功したタイミング
  - [x] sign inが成功したタイミング
  - [x] sign inが失敗したタイミング
  - [x] Taskを作成した後のタイミング
  - [x] Taskを編集した後のタイミング
  - [x] Taskを削除した後のタイミング
  - [x] Projectを作成した後のタイミング
  - [x] Projectを編集した後のタイミング
  - [x] Projectを削除した後のタイミング

- [x] CodeIgniterでurlにindex.phpを表示させないようにする (ref: http://unsolublesugar.com/20140906/151747/)
- [ ] SSL化する (http://hamamuratakuo.blog61.fc2.com/blog-entry-284.html)

- [x] 凡庸的なModel, helperなどをautoloadするようにする

- [ ] Taskを削除するときにconfirmationが出るようにする
- [ ] Projectを削除するときにconfirmationが出るようにする

- [ ] faviconを表示できるようにする

- [ ] Exploreで 要素の検索に order by updated_date desc する

- [x] Ankenを検索できるようにする
  - [ ] Created Date, Updated Dateで検索できるようにする
- [ ] TaskにAnkenを紐付ける
- [ ] Task.project_idにnull制約を付ける
- [ ] TaskでAnkenを表示するようにする

- [ ] 設定で, sqlとcsvを同期できるようにする