http://qiita.com/emudome/items/cb5f3f72f4cb35ff2e80

http://docs.mattermost.com/deployment/sso-gitlab.html

http://stackoverflow.com/questions/35458595/how-to-use-gitlab-and-gitlab-mattermost-on-one-machine

http://docs.mattermost.com/install/prod-ubuntu.html

sudo apt-get install postgresql postgresql-contrib

//ユーザーポスグレにチェンジ
sudo -i -u postgres

//ポスグレコマンドプロンプト
psql

//DB作成
CREATE DATABASE mattermost;
//パスワード設定
CREATE USER mmuser WITH PASSWORD 'mmuser_password';
//権限設定
GRANT ALL PRIVILEGES ON DATABASE mattermost to mmuser;

//コマンドプロンプトexit
\q

//元のユーザーに戻る
exit

//バージョンによって違う
vi /etc/postgresql/9.5/main/postgresql.conf

//ポスグレ再起動
sudo /etc/init.d/postgresql reload

peer認証をmd5

//
psql --host=10.10.10.1 --dbname=mattermost --username=mmuser --password

マッターモストサーバー
ダウンロード
wget https://releases.mattermost.com/3.1.0/mattermost-team-3.1.0-linux-amd64.tar.gz
解答
tar -xvzf mattermost-team-X.X.X-linux-amd64.tar.gz

/home/vagrant/mattermost ができてる

sudo chown -R vagrant /mattermost

config.json変更
DriverName": "postgres
DataSource: postgres://mmuser:mmuser_password@10.10.10.1:5432/mattermost?sslmode=disable&connect_timeout=10