`$ git init`

`$ git config --global user.name [名前]`

`$ git config --global user.email [メールアドレス]`

`$ ssh-keygen -t rsa -C [メールアドレス]`

//三回エンターキー

//.ssh/id_rsa.pubをgithubに登録(隠しフォルダの中)

`$ ssh -T git@github,com`

`git add [プッシュしたいファイル]`

`git commit -m [コミットメッセージ]`

`git remote add origin https://github.com/[ユーザー名]/[リポジトリ名].git`

`git push -u origin master`