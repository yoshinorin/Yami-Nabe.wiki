エイリアスファイル作成

p_aliases

```sh
user1: server1
user2: server1
user3: server1
user4: server1
・・・
```

```sh
/etc/postfix/main.cf

#下記の位置を確認
alias_maps = hash:/etc/postfix/p_aliases
alias_database = hash:/etc/postfix/p_aliases
```

postalias コマンド実行
```sh
postalias /etc/postfix/p_aliases
```

postfixに通知
```sh
newaliases
```