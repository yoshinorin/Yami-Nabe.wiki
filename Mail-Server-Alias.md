```sh
/etc/postfix/main.cf

#下記の位置を確認
alias_maps = hash:/etc/aliases
alias_database = hash:/etc/aliases
```

postalias コマンド実行
```sh
postalias /etc/aliases
```

postfixに通知
```sh
newaliases
```