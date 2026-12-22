---
id: 20251125T19500232
aliases: []
tags: []
created: 2025-11-25T19:50:03
updated: 2026-05-11T13:52:20
---
**チートシート**
```
# docker-compose.yml のイメージを一括で保存したい場合
docker save $(docker compose config --images) -o all_images.tar

# tarからイメージを復元
docker load -i all_images.tar
```

---

## オンライン環境ですること

### ビルドする
```
docker build -t myapp:latest .
```

### イメージを圧縮
```
docker save -o myapp.tar myapp:latest
```

## オフライン環境ですること

### イメージの読み込み
```
docker load -i myapp.tar
```