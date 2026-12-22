---
id: 20260408T09350591
aliases: []
tags: []
created: 2026-04-08T09:35:07
updated: 2026-04-15T18:24:59
---
[[Zabbix]]をLinuxサーバー上に構築する手順メモ。
OS : Rocky Linux 10
DB : PostgreSQL
Web : Nginx
Zabbix : Zabbix 7.0 LTS
参照 -> [Rocky Linux 10にZabbixサーバーをインストール - IT技術ブログ](https://kkspecial.hatenablog.com/entry/2026/04/11/164232)

---

SELinuxの無効化やファイアウォールの穴あけ
```
# Zabbixフロントエンドとサーバー間の通信がSELinuxでブロックされないようにする
setsebool -P httpd_can_connect_zabbix on

# Zabbixフロントエンドとデータベース間の通信がSELinuxでブロックされないようにする。
setsebool -P httpd_can_network_connect_db on

# HTTP通信ができるようにfirewalldのポート開放をする。
firewall-cmd --add-service=http --permanent

# Zabbix Agentからサーバーに通信ができるようにfirewalldのポート開放する。
firewall-cmd --add-port=10051/tcp --permanent

# firewalldの設定を再読み込みさせ、設定を反映させる。
firewall-cmd --reload

# firewalldの設定を確認する。
firewall-cmd --list-all
# 「services:」に「http」と「ports:」に「10051/tcp」があれば、OKです。

```
 

Zabbix のインストール
 ```
 # Zabbix リポジトリのインストール
 rpm -Uvh https://repo.zabbix.com/zabbix/7.0/rocky/10/x86_64/zabbix-release-latest-7.0.el10.noarch.rpm
 
 # キャッシュのクリア
 dnf clean all
 
# Server、Frontend、Agentなどをインストール
dnf -y install zabbix-server-pgsql zabbix-web-pgsql zabbix-nginx-conf zabbix-sql-scripts zabbix-selinux-policy zabbix-agent 
 ```


Postgre のインストール
```
# PostgreSQLをインストール
dnf install -y postgresql-server

# 初期化
postgresql-setup --initdb

# サービスを自動起動させる
systemctl enable --now postgresql

# サービスのステータス確認
systemctl status postgresql
# Loaded: enabled になっていること、Active: active(running) になっていることを確認

# PostgreSQLのユーザー及びパスワードの設定
sudo -u postgres createuser --pwprompt zabbix
# DBログイン用パスワードになるので、覚えておく

# データベースを作成
sudo -u postgres createdb -O zabbix zabbix

# 初期スキーマとデータをインポート
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix

# パスワードでZabbixがPostgreSQLにアクセスできるように設定
vi /var/lib/pgsql/data/pg_hba.conf
# local all all の METHOD 部分を全てmd5にして保存

# PostgreSQLを再起動
systemctl restart postgresql 

# PostgreSQLのステータスを確認
systemctl status postgresql

# Zabbixの設定にデータベースのパスワードを設定
vi /etc/zabbix/zabbix_server.conf
# DBPassword=の部分のコメントアウト解除、さっき設定したパスワードを入れる

# 各種サービス再起動
systemctl restart zabbix-server zabbix-agent nginx php-fpm
# サービスの自動起動
systemctl enable zabbix-server zabbix-agent nginx php-fpm 

# 各種サービスのステータスを確認
systemctl status zabbix-server.service
systemctl status nginx
systemctl status php-fpm.service
```

IP設定
```
# 確認
ip a

# 設定
sudo nmcli connection modify ens160 ipv4.addresses 192.168.255.11/24
sudo nmcli connection modify ens160 ipv4.gateway 192.168.255.254
# sudo nmcli connection modify ens160 ipv4.dns 8.8.8.8
sudo nmcli connection modify ens160 ipv4.method manual

# 再接続
sudo nmcli connection down ens160
sudo nmcli connection up ens160

# 確認
ip a
nmcli connection show ens160
```


---

自動インストールスクリプト
``` install_zabbix.sh

#!/bin/bash
set -e

echo "=== 自動セットアップ開始 ==="

DBPASS="rockyzabbix"

echo "=== SELinux設定 ==="
setsebool -P httpd_can_connect_zabbix on
setsebool -P httpd_can_network_connect_db on

echo "=== firewalld設定 ==="
firewall-cmd --add-service=http --permanent
firewall-cmd --add-port=10051/tcp --permanent
firewall-cmd --reload

echo "=== Zabbixリポジトリ追加 ==="
rpm -Uvh https://repo.zabbix.com/zabbix/7.0/rocky/10/x86_64/zabbix-release-latest-7.0.el10.noarch.rpm
dnf clean all

echo "=== Zabbix Server / Frontend / Agent インストール ==="
dnf -y install zabbix-server-pgsql zabbix-web-pgsql zabbix-nginx-conf \
               zabbix-sql-scripts zabbix-selinux-policy zabbix-agent

echo "=== PostgreSQL インストール ==="
dnf install -y postgresql-server

echo "=== PostgreSQL 初期化 ==="
postgresql-setup --initdb
systemctl enable --now postgresql

echo "=== PostgreSQL ユーザー作成 ==="
sudo -u postgres psql -c "CREATE USER zabbix WITH PASSWORD '${DBPASS}';"

echo "=== データベース作成 ==="
sudo -u postgres createdb -O zabbix zabbix

echo "=== 初期スキーマ投入 ==="
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix

echo "=== pg_hba.conf 自動設定 ==="
PG_HBA="/var/lib/pgsql/data/pg_hba.conf"
sed -i 's/^local\s\+all\s\+all\s\+.*/local   all             all                                     md5/' $PG_HBA
sed -i 's/^host\s\+all\s\+all\s\+127.0.0.1\/32\s\+.*/host    all             all             127.0.0.1\/32            md5/' $PG_HBA
sed -i 's/^host\s\+all\s\+all\s\+::1\/128\s\+.*/host    all             all             ::1\/128                 md5/' $PG_HBA

systemctl restart postgresql

echo "=== zabbix_server.conf 自動設定 ==="
ZBX_CONF="/etc/zabbix/zabbix_server.conf"
sed -i "s/# DBPassword=.*/DBPassword=${DBPASS}/" $ZBX_CONF

echo "=== Zabbix / Nginx / PHP-FPM 再起動 ==="
systemctl restart zabbix-server zabbix-agent nginx php-fpm
systemctl enable zabbix-server zabbix-agent nginx php-fpm

echo "=== 完了！ ==="
echo "Zabbix の DB パスワードは以下です："
echo "----------------------------------------"
echo "DBPassword: ${DBPASS}"
echo "----------------------------------------"
echo "ブラウザでアクセス： http://<サーバーIP>/zabbix"

```

スクリプトがそのまま動かないときは権限を変える。
```
chmod +x install_zabbix.sh
sudo ./install_zabbix.sh
```

IPの変更
```
sudo nmcli connection modify eno1 ipv4.method manual ipv4.addresses "192.168.255.11/24" ipv4.gateway "192.168.255.254"
sudo nmcli connection down eno1
sudo nmcli connection up eno1
```


