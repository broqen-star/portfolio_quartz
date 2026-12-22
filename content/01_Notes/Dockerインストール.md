---
id: 20251116T16431685
aliases: []
tags: []
created: 2025-11-16T16:43:16
updated: 2026-05-27T16:27:48
---
[Ubuntu で Docker のインストール #docker-compose - Qiita](https://qiita.com/tf63/items/c21549ba44224722f301)
[LinuxにDockerをインストールする #Ubuntu - Qiita](https://qiita.com/yoshiyasu1111/items/f2cab116d68ed1a0ce13)
[Ubuntu 24.04 LTSにDockerをインストールする手順（公式apt・Compose対応）](https://higmasan.com/linux/ubuntu/24-04/install-docker/)

[最も簡単なDockerの公式セットアップ方法(CentOS/Ubuntu) #Docker - Qiita](https://qiita.com/zembutsu/items/bedb18e1061303e217b8)
多分これが一番はやくて楽。
```
# 公式スクリプトDL、実行
wget -O get-docker.sh https://get.docker.com
sudo sh ./get-docker.sh

# 起動確認
sudo systemctl enable --now docker
sudo systemctl status docker
sudo docker run --rm hello-world
```

アンインストールするとき
``` 
# 不要パッケージ削除
sudo apt-get purge docker-ce
sudo rm -rf /var/lib/docker
```


---

## インストール手順
[Ubuntu 24.04 LTSにDockerをインストールする手順（公式apt・Compose対応）](https://higmasan.com/linux/ubuntu/24-04/install-docker/) を参照。

### 既存の競合パッケージを削除

```
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done
```


### GPGキーとリポジトリの準備
必要ツールのインストール。

```
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
```

Dockre公式のGPGキーをダウンロードして保存。

```
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

### apt リポジトリの追加
Ubuntu 24.04 用のリストを作成。CPUアーキテクチャは自動判別される。

```
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

パッケージリストの更新。

```
sudo apt-get update
```

### Docker Engine のインストール
本体、CLIツール、Composeプラグインを一括インストール。

```
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

起動確認。

```
sudo systemctl status docker --no-pager
```

### 一般ユーザーでの実行権限付与
ユーザーにグループを追加。

```
sudo usermod -aG docker $USER
```

設定の反映。

```
newgrp docker
```

動作確認。

```
docker run --rm hello-world
```
