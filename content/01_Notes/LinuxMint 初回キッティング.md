---
id: 20260702T11132789
aliases: []
tags:
  - linux
created: ""
updated: ""
---


GuestAddition 入れる
[LinuxにVirtualBox Guest Additionsを入れる方法まとめ【Ubuntu・Mint・Debian・CentOS・Fedora】 \| LFI](https://linuxfan.info/virtualbox-guest-additions)

```
＃ ki
sudo apt purge 'virtualbox-guest-*'

sudo apt update
sudo apt install -y dkms
sudo apt upgrade -y

# 再起動
# Virtual Boxのメニューから「デバイス」→「Guest Additions CDイメージの挿入…」

sudo /media/`whoami`/VBOXADDITIONS_*/VBoxLinuxAdditions.run
```

mozcが入ってなかったので入れた
- [Linux Mint Cinnamon 21.3 - 日本語入力設定 メモ｜ma33](https://note.com/ma3a3anote/n/ne77d42305ee0)
- 入力方法 > 日本語 > インストール
- 入力方式をFcitxに変更
- サインアウトして再度サインイン

ホスト <-> ゲスト間の共有フォルダ
    [VirtualBoxの共有フォルダを一般ユーザーで使う #CentOS - Qiita](https://qiita.com/kame_hitoshi/items/ae9a7bf8ae9cb6303c6c)

インストール
- git
- Obsidian
- VSCode


