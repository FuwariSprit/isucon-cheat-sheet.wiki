ユーザーを追加して、sudo権限を与えて、各メンバーの公開鍵を登録する
```
useradd -c '名前' --groups users --create-home --no-user-group -p '$6$pgl3rqDK$FDAuCWt/Wn9kVeMxcWDeornIHhg3PkpqeTV22.YCDhmP/521F7IMXgNHbvYrfOzn/V4x9n95DeU/07Rn2QpNI/' 名前

echo '名前 ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/名前

su -l 名前 -c '
mkdir -m 0700 .ssh
echo "公開鍵の中身" > .ssh/authorized_keys
chmod 700 .ssh/authorized_keys'
```