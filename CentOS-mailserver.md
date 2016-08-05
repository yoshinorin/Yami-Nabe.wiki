# ローカルメールサーバー
---

セキュリティを考慮しない閉じた環境でのメールサーバー構築

[参考サイト1](http://wiasth.hatenablog.com/entry/2014/12/27/013921)
[参考サイト2](http://sakanade.asablo.jp/blog/2012/11/01/6620467)

# 環境
---
* VirtualBox 5.0.20
* Vagrant 1.8.4
* CentOS 7.2

* Postfix 2.10.1
* Dovecot 2.2.10

# Vagrant
---

ポートフォワーディングはウェルノウンポートの関係でホスト側の10000番以降くらいをつかう

* メモリ512MB
* 1コア

|設定|内容|
|---|---|
|ドメイン|config.vm.hostname = "local.mail"|
|ポートフォワーディング|config.vm.network "forwarded_port", guest: 25, host: 10025|
|ポートフォワーディング|config.vm.network "forwarded_port", guest: 143, host: 10143|

# ゲストOS
---

Vagrant上にCentOS7で構築する。

[CentOS7のBox](https://atlas.hashicorp.com/bento/boxes/centos-7.2)

```sh
vagrant init bento/centos-7.2
```

```sh
vagrant up --provider virtualb
```

# CnetOS設定
---

## システムのアップデート

```sh
yum -y update
```

## SELinux無効

```sh
vi /etc/selinux/config

SELINUXTYPE=disabled
```

## ファイアウォール設定

* SMTPを許可
* IMAP用の143ポートを許可
* POP3は使用しない

```sh
//smtp許可
firewall-cmd --add-service=smtp --zone=public --permanent

//imap用のポート許可 143
firewall-cmd --add-port=143/tcp --zone=public --permanent
firewall-cmd --add-port=143/udp --zone=public --permanent

//リロード
firewall-cmd --reload

//確認
firewall-cmd --list-all --zone=public --permanent

//結果
public (default)
  interfaces:
  sources:
  services: dhcpv6-client smtp ssh
  ports: 143/tcp 143/udp
  masquerade: no
  forward-ports:
  icmp-blocks:
  rich rules:
```

```sh
//Listenポート確認
ss -t -l -n
```

# Postfix
---
ようするにネットワーク上でメールを転送・配送するソフトの一つ。
SMTPサーバー

## インストール
```sh
sudo yum -y install postfix

//起動
service postfix start

//postfixのバージョン確認
postconf | grep mail_version

//自動起動
chkconfig postfix on
```

## 設定変更（ローカル向け）

初めにローカル内でテスト実施するために、一旦ローカル向けの設定を行う。

```sh
vi /etc/postfix/main.cf
```

以下の各項目を設定変更する（その他の項目は省略）

```sh
//自身のドメイン設定
mydomain = local.mail
myorigin = $mydomain

//ローカルホスト以外からも受け付ける
inet_interfaces = all

//ipv4しか使用しないため
inet_protocols = ipv4

//宛先ドメインに自身のドメインを追加
mydestination = $myhostname, localhost.$mydomain, localhost, local.mail

//初めはローカルホストで動かすため
mynetworks = localhost

//メールボックスの形式設定
home_mailbox = Maildir/
```

## 再起動する
```sh
service postfix restart　
```

# アカウント作成
---

テスト用のアカウントを2つ作成する。

```sh
//user1というアカウントを作成する。
useradd user1 -s /sbin/nologin
//任意のパスワード入力
passwd **** 

//server1というアカウントを作成する。
useradd server1 -s /sbin/nologin
//任意のパスワード入力
passwd **** 
```

## ディレクトリの書き込み権限

user1とserver1が書き込みできるようにする

```sh
chmod 777 /var/spool/mail
```

# ローカル内でテスト実施
---
仮想マシン内でメールのやり取りができるか確認する。
telnetを使用する。

## telnetインストール

```sh
yum -y install telnet
```

## テスト

```sh
//ローカルホストの25番ポートに接続
telnet localhost 25

//出力
220 localhost.localdomain ESMTP Postfix

//入力
helo localhost 

//出力
250 localhost.localdomain

//入力:送信元アドレス
mail from: user1@local.mail

//出力
250 2.1.0 Ok

//入力:宛先アドレス
rcpt to: user1@local.mail

//出力
250 2.1.5 Ok

//入力:メールの本文かきますコマンド
data

//出力
354 End data with <CR><LF>.<CR><LF>

//入力:メール本文
helo postfix
//入力:本文書き終えましたコマンド
.

//出力
250 2.0.0 Ok: queued as ・・・

//入力:telnet終了
quit

//出力
221 2.0.0 Bye
```

`/home/user1/Maildir` ディレクトリが存在することを確認する。

# Dovecot
---
POP3,IMAPサーバー
今回はIMAPのみ使用する。

## インストール

```sh
yum -y install dovecot

service dovecot start

chkconfig dovecot on
```

## 設定

dovecot.confの以下の各項目を設定変更する（その他の項目は省略）

```sh
vi /etc/dovecot/dovecot.conf

//使用するプロトコル列挙
protocols = imap pop3 lmtp

//IPv4のみ使用。v6へのバインドを行わない
listen = *
```

10-mail.confの以下の各項目を設定変更する（その他の項目は省略）

```sh
vi /etc/dovecot/conf.d/10-mail.conf

//ファイルの場所を指定
mail_location = maildir:~/Maildir
```

10-auth.confの以下の各項目を設定変更する（その他の項目は省略）

```sh
vi /etc/dovecot/conf.d/10-auth.conf

//平文認証の許可
disable_plaintext_auth = no

auth_mechanisms = plain login
```

10-ssl.confの以下の各項目を設定変更する（その他の項目は省略）

```sh
vi /etc/dovecot/conf.d/10-ssl.conf

ssl = no
```

## 再起動

```sh
service dovecot restart
```


```sh
vi /etc/dovecot/conf.d
```


# ローカル内でテスト実施
---
仮想マシン内でメールのやり取りができるか確認する。
telnetを使用する。

```sh
telnet localhost 143
```

入力時は数字も入力すること

```sh
//出力
Connected to localhost.

//入力:user1でログイン
1 login user1 パスワード

//出力
Logged in

//入力:ホームディレクトリの一覧を見る
2 list "" *

//出力
* List () "." "INBOX"
2 OK List completed.

//入力:INBOXの中身を見る
3 select INBOX

//出力
1 EXISTS　　←１通のメールがある
1 RECENT　　←最新のメールは１通
3 OK Select completed.

//入力:1通目のメールを見る。送信時のテストのものが見れる。
4 fetch 1 body[]

//出力
From: user1@local.mail
To: undisclosed-recipients:;

helo postfix
)
4 OK Fetch completed.

//入力:終了
5 logout

//出力
5 OK logout completed.
```

# ネットワーク設定変更
---
同一ネットワーク内で閲覧可能にする。

## Postfix
---

```sh
vi /etc/postfix/main.cf

//Vagrantに割り当てているネットワークを追記
mynetworks = localhost, 192.168.33.0/24

//再起動
service postfix restart
```

## Dovecot
---
```sh
vi /etc/dovecot/dovecot.conf

//Vagrantに割り当てているネットワークを記述
login_trusted_networks = 192.168.33.0/24

//再起動
service dovecot restart
```

# つながらないとき

puttyとかでtelnetでポート指定して試してみる