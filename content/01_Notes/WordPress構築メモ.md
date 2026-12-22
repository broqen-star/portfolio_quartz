---
id: 20260731T10141450
aliases: []
tags: []
created: ""
updated: ""
---
[[WordPress]]を[[Docker]]で構築する

---


```bash
mkdir ~/wordpress-docker && cd ~/wordpress-docker
```

docker-compose.yaml
``` yaml
services:
  db:
    image: mysql:8.0
    container_name: wordpress_db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword_change_me
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wp_user
      MYSQL_PASSWORD: wp_password_change_me
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - wp_network

  wordpress:
    image: wordpress:latest
    container_name: wordpress_app
    depends_on:
      - db
    restart: always
    ports:
      - "8080:80" # ポートがかぶらないよう調整
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: wp_user
      WORDPRESS_DB_PASSWORD: wp_password_change_me
    volumes:
      - wp_data:/var/www/html
    networks:
      - wp_network

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: wordpress_phpmyadmin
    depends_on:
      - db
    restart: always
    ports:
      - "8081:80" # ポートがかぶらないよう調整
    environment:
      PMA_HOST: db
    networks:
      - wp_network

volumes:
  db_data:
  wp_data:

networks:
  wp_network:
```


```bash
docker compose up -d
```


管理画面は `http://[IPアドレス]:[ポート番号]/wp_admin` からアクセスする。


---

from [[2026-09-02]]
チャッピーに作らせたHTMLをテーマとしてまるごとアップロードしようとしたら、サイズ制限で引っかかった。デフォルトは2MBになっている。

サイズ制限の設定ファイルを追加。
とりあえず512に設定
``` uploads.ini
file_uploads = On
upload_max_filesize = 256M
post_max_size = 256M
memory_limit = 512M
max_execution_time = 600
max_input_time = 600
```


ボリュームに追記。
``` docker-compose.yaml
    volumes:
      - wp_data:/var/www/html
      - ./uploads.ini:/usr/local/etc/php/conf.d/uploads.ini:ro
```

