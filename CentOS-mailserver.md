https://atlas.hashicorp.com/bento/boxes/centos-7.2

```sh
vagrant init bento/centos-7.2
```

```sh
vagrant up --provider virtualb
```

```sh
sudu yum update
```

```sh
/etc/ssh/sshd_config

Port *****
```
## ファイアーウォール

```sh
systemctl status firewalld
systemctl start firewalld
systemctl stop firewalld

//設定確認
firewall-cmd --list-service
```