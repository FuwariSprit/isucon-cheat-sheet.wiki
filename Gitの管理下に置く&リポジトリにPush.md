Gitの設定と鍵を作成 -> 公開鍵をGitHubに登録  
```
git config --global user.name isucon
git config --global user.email isucon@example.com
ssh-keygen -t rsa -b 4096 -C "isucon@example.com"
cat ~/.ssh/id_rsa.pub
```

GitHubにPushする
```
git init
git remote add origin git@github.com:XXX/xxx.git
git add .
git commit -m 'first commit'
git push HEAD
```
