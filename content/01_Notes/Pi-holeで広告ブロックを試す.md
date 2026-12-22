---
id: 20260828T15181824
aliases: []
tags: []
created: ""
updated: ""
---
いつもの如く[[Docker]]で構築する。

---

`docker-compose.yml` を作る
```
version: "3"
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "80:80/tcp"
    environment:
      TZ: 'Asia/Tokyo'
      FTLCONF_webserver_api_password: 'お好きな管理パスワード'
    volumes:
      - './etc-pihole:/etc/pihole'
      - './etc-dnsmasq.d:/etc/dnsmasq.d'
    restart: unless-stopped
```


[[Ubuntu]]環境だと `systemd-resolved` がポートを専有してるので、確認
```
sudo lsof -i :53
```

systemd-resolvedのconfigを開く
```
sudo nano /etc/systemd/resolved.conf
```

`DNSStubListener=no`に変更
```
[Resolve]
DNSStubListener=no
```

シンボリックリンクを修正してサービスの再起動
```
sudo rm /etc/resolv.conf
sudo ln -s /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
```


ポート53と80を塞いでたら、ufwの調整。

端末もしくは[[DHCP]]配布しているルーターの[[DNS]]設定を、コンテナホストのIPに設定する。
代替DNSは
- 基本的には入れない
- ブロックの安定性と耐障害性を求めるなら、サブで[[Pi-hole]]を立てて、それを指定
- どうしても接続を確実なものにしたい場合は [[よく使うパブリックDNS]] でも可
    - 非推奨


ブラウザの[[DNS over HTTPS]]が標準で有効になっているので、これを回避する。
- Chrome/Edgeの場合:
    - 設定 → プライバシーとセキュリティ → セキュリティ
    - 「セキュアDNSを使用する」を オフ にする
- Firefoxの場合:
    - 設定 → プライバシーとセキュリティ → 一番下「DNS over HTTPS」
    - 「オフ」または「標準保護」に設定


この状態で `nslookup google.com` を実行する。
名前解決時のサーバーがDNSサーバーのアドレスになっていれば成功。

この状態でブラウザで広告が表示されるかを確認する。

