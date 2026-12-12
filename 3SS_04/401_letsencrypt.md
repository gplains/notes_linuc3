---
title:401
---

# 401

## ライフサイクルを想定したコマンド

### 1. 導入 (Installation)

AlmaLinux 9/10 環境において、Certbot および Web サーバー用プラグインを導入します。

- **パッケージのインストール（外部ソース情報）**:
    - Apache 用: `# dnf install certbot python3-certbot-apache`
    - Nginx 用: `# dnf install certbot python3-certbot-nginx`

### 2. 証明書の取得と Web サーバーの設定 (Obtain & Configure)

ソースに基づき、**HTTP-01**（Web サーバー経由）および **DNS-01**（DNS レコード経由）の 2 つの認証方式を使い分けます。

#### HTTP-01 チャレンジ (Web サーバーとの統合)

Web サーバーの設定を自動で行い、HTTPS 化を完了させます。

- **Apache の場合**: `# certbot --apache -d example.com`
- **Nginx の場合**: `# certbot --nginx -d example.com`
- **設定を変更せず証明書のみ取得する場合**: `# certbot certonly --nginx -d example.com`（外部ソース情報）

#### DNS-01 チャレンジ (ワイルドカード証明書等)

DNS サーバーに特定の TXT レコードを追加して認証します。

- **手動による取得（外部ソース情報）**: `# certbot certonly --manual --preferred-challenges dns -d "*.example.com"`
    - 画面の指示に従い DNS レコードを登録した後、Enter を押して完了させます。

### 3. 証明書の状態確認 (Read/Verify)

現在管理されている証明書の有効期限やパスを確認します。

- **確認コマンド（外部ソース情報）**: `# certbot certificates`

### 4. 自動更新の実装 (Auto-Renewal)

Let's Encrypt の証明書は有効期限が短いため、自動更新が必須です。ソースでは **Cron** または **systemd Timer** による実装が想定されています。

- **更新テスト (ドライラン)**: `# certbot renew --dry-run`
    - 実際に更新を行わずに、自動更新のプロセスが正しく動作するか検証します。
- **自動更新の実行**: `# certbot renew`
    - 通常、RHEL 10 互換環境ではパッケージインストール時に `certbot-renew.timer` が設定され、定期的にこのコマンドが実行されます。

### 5. 証明書の失効 (Revoke)

秘密鍵の漏洩時などに証明書を無効化します。

- **失効コマンド（外部ソース情報）**: `# certbot revoke --cert-path /etc/letsencrypt/live/example.com/cert.pem`

### 6. トラブルシューティング

認証の失敗や更新エラーが発生した場合は、ログを確認します。

- **ログファイルの確認**: `# tail -f /var/log/letsencrypt/letsencrypt.log`

---

### まとめ：LinuC-3SS 試験対策のポイント

- **ACME プロトコル**: Let's Encrypt が証明書の自動発行・管理に使用する通信規約です。
- **認証方式の使い分け**: ポート 80 が使用可能な場合は **HTTP-01**、ワイルドカード証明書が必要な場合や Web サーバーへの直接アクセスを避けたい場合は **DNS-01** を選択します,。
- **自動更新**: `certbot renew` コマンドを **systemd Timer** 等で定期実行する仕組みが問われます。