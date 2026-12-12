---
title:601 ネットワークセキュリティ
---

# 601 ネットワークセキュリティ

## ライフサイクルを想定したコマンド
### 1. tcpdump / Wireshark（トラフィック解析）

ネットワークトラフィックをキャプチャし、詳細なパケット解析を行うプロセスです。

- **① 導入 (Installation)**:
    - `# dnf install tcpdump wireshark`
- **② キャプチャ・実行 (Execution)**:
    - **標準キャプチャ**: `# tcpdump -i <インターフェース> -w <ファイル名>.pcap`
    - **XDP を使用したキャプチャ（RHEL 10 新機能）**: `# xdpdump -i <インターフェース> -w <ファイル名>.pcap`
        - 従来のツールでは捉えきれない、カーネルスタック処理前のパケットをキャプチャ可能です。
- **③ フィルタリング・解析 (Analysis)**:
    - **読み込み解析**: `# tcpdump -nn -r <ファイル名>.pcap`
    - **特定のプロトコルで抽出**: `# tcpdump -r file.pcap esp or udp port 500`

---

### 2. Suricata / Snort（NIDS / NIPS）

ネットワーク侵入検知（NIDS）および侵入防止（NIPS）として動作し、ルールベースで不正な通信を検知・遮断します。

- **① 導入 (Installation)**:
    - `# dnf install epel-release`
    - `# dnf install suricata`（または `snort`）
- **② フィルタ（ルール）設定 (Configuration)**:
    - **ルール更新**: `# suricata-update`
    - **設定テスト**: `# suricata -T -c /etc/suricata/suricata.yaml`
- **③ 待ち受け・運用 (Operation)**:
    - **サービス起動**: `# systemctl enable --now suricata`
    - **IPS モード（遮断）での起動**: ネットワーク構成（AF_PACKET 等）に応じて設定し、`nftables` 等と連携させます。
- **④ ログ収集・解析 (Logging & Analysis)**:
    - **アラート確認**: `# tail -f /var/log/suricata/fast.log`
    - **JSON 形式の詳細ログ解析**: `# jq . /var/log/suricata/eve.json | less`

---

### 3. ModSecurity（WAF）

Apache または Nginx のモジュールとして動作し、Web アプリケーション層への攻撃をルールベースで制御します。

- **① 導入 (Installation)**:
    - **Apache 用**: `# dnf install mod_security`
    - **Nginx 用**: `# dnf install nginx-mod-modsecurity`（外部ソース情報）
- **② 設定 (Configuration)**:
    - **ルールセットの有効化**: `/etc/httpd/conf.d/mod_security.conf` 等で `SecRuleEngine On` を設定します。
    - **OWASP CRS（コアルールセット）の適用**: 標準的な攻撃パターンを定義したルールファイルを読み込みます。
- **③ 実行・反映 (Application)**:
    - **設定チェック**: `# apachectl configtest`
    - **再読み込み**: `# systemctl reload httpd`
- **④ ログ解析 (Audit)**:
    - **監査ログの確認**: `# tail -f /var/log/httpd/modsec_audit.log`
        - 攻撃の検知内容、ソース IP、一致したルール ID などを詳細に記録します。

---

### 4. 高性能フィルタリング：XDP / eBPF（補足）

RHEL 10 以降、NIPS 的な遮断機能を非常に高速に実行する手段として **xdp-filter** が活用されます。

- **導入と実行**:
    - **プログラムのロード**: `# xdp-filter load <インターフェース>`
    - **特定ポートの遮断（DDoS対策等）**: `# xdp-filter port 22`
    - **統計情報の確認**: `# xdp-filter status`
        - 1 秒間に数千万パケットを処理可能な高性能な遮断が可能です。

### まとめ：受験対策のポイント

試験では、**Suricata/Snort がルールベースで動作する点** や、**tcpdump でキャプチャした PCAP ファイルを詳細解析する手順**が重要です。また、Web サーバーの要塞化と併せて、**ModSecurity によるアプリケーション層の保護** の仕組みを理解しておく必要があります。