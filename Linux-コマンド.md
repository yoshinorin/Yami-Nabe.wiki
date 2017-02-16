ファイル出力
```sh
コマンド > 出力ファイル名
```
#ディレクトリ関連
---
## ディレクトリ数
```sh
find ディレクトリ名 -type d | wc -l
```
## ディレクトリのファイル数
```sh
ls | wc -w
```
## ディレクトリの容量
```sh
du -shx *
```

## ファイル検索
```sh
find ディレクトリ名 -name 'ファイル名'
```

## ファイル数
```sh
find ディレクトリのパス -name "ファイル名" | wc -l
```

## 特定の文字列を含む特定のファイルを取得する
```sh
find ディレクトリのパス -type f -name "ファイル名" | xargs grep "ファイル名に含まれる文字"
```

## さらにファイル数だけ
```sh
find ディレクトリのパス -type f -name "ファイル名" | xargs grep "ファイル名に含まれる文字" | wc -l
```

## ファイル数
```sh
ls ディレクトリパス | wc -w
```

## ディレクトリ内のファイル全部消す
```sh
echo *|xargs rm
```

# targz
---

```sh
tar cvzf targzのファイル名 ディレクトリ
```
## 中身見る

```sh
less targzファイル
```

# ポート
```sh
//Listen一覧
ss -t -l -n

//特定使用中プロセス
lsof -i:80
```

# パフォマ
```sh
top
ps auxww
```

# ユーザー関連
---

## 一覧
```sh
cat /etc/passwd|sed -e 's/:.*//g'
```

# SSH

```sh
ssh -i キー ホスト名
```