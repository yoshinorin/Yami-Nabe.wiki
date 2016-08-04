
# ファイアウォール
CentOS7から iptablesは使わないらしい

```sh
systemctl status firewalld
systemctl start firewalld
systemctl stop firewalld

//設定確認
firewall-cmd --list-service
```

## 自動起動
```sh
//有効かどうか確認
systemctl is-enabled firewalld
//有効にする
systemctl enable firewalld
//無効にする
systemctl disable firewalld
``` 

## 許可一覧
```sh
firewall-cmd --list-all オプション

public (default, active)
  interfaces: enp0s3
  sources:
  services: dhcpv6-client ssh
  ports: 1234/tcp 12345/tcp
  masquerade: no
  forward-ports:
  icmp-blocks:
  rich rules:

```

```sh
//許可ポート一覧
firewall-cmd --list-ports 
firewall-cmd --list-ports --zone=public --permanent

//許可サービス一覧
firewall-cmd --list-service 
firewall-cmd --list-service --zone=public --permanent

//ポート追加・削除
firewall-cmd --remove-port=1234/tcp --zone=public --permanent
firewall-cmd --add-port=1234/tcp --zone=public --permanent

//サービス
firewall-cmd --add-service=ssh --zone=public --permanent
firewall-cmd --remove-service=ssh --zone=public --permanent

//リロード
firewall-cmd --reload
```