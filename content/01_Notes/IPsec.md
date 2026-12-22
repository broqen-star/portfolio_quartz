---
id: 20260805T11183761
aliases: []
tags: []
created: ""
updated: ""
---
ネットワーク層で動作する[[インターネットVPN]]の[[プロトコルスイート]]。


[IPsec - Wikipedia](https://ja.wikipedia.org/wiki/IPsec)


主なプロトコル
- **IKE**:鍵交換のためのプロトコル
    - IKEv1
        - 共通鍵を持っている端末なら接続可能
        - メーカーごとに実装が曖昧で、VPN接続できない可能性がある
    - IKEv2
        - 認証フェーズにEAPが組み込まれ、IDとパスワードによる認証が可能
- **ESP**:データの暗号化と認証を行う


[【図解/IPsec】IKEv1とIKEv2の違いと仕組み～シーケンス,フォーマット,isakmp,DH group,PFSについて～ \| SEの道標](https://milestone-of-se.nesuke.com/nw-basic/ipsec/ike-v1-v2-comparison/)
[FortiGate IPsecVPN（IKEv2）設定手順 - LDAPユーザ認証と無償版FortiClient VPNで構築するリモートアクセス -｜技術ブログ｜C&S ENGINEER VOICE](https://licensecounter.jp/engineer-voice/blog/articles/20260331_fortigate_ipsec_vpnikev2_-_ldapforticlient_vpn_-.html)

