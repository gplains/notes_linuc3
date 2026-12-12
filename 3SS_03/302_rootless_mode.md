---
title:302_Rootless モード
---

# 302 Rootless モード

## ライフサイクルを想定したコマンド

Rootless モードの核心は、**User Namespace（ユーザー名前空間）**を利用した権限分離にあります。

### 1. 環境準備とパッケージ導入 (Installation)

Rootレス環境を構築するために必要なツール一式を導入します。

- **コンテナツールのインストール**:
    - `# dnf install container-tools`
    - Podman、Buildah、および ID マッピングに必要な `shadow-utils`（`newuidmap`, `newgidmap` 等）が導入されます。
- **API 利用のための準備（任意）**:
    - `# dnf install podman-remote`

### 2. UID/GID マッピングの設定 (Configuration)

ホストの一般ユーザーに、コンテナ内で利用するための仮想的な UID/GID 範囲を割り当てます。

- **設定ファイルの確認**:
    - `$ cat /etc/subuid`
    - `$ cat /etc/subgid`
    - `ユーザー名:開始ID:範囲` の形式で記述されているか確認します（例: `user1:100000:65536`）。
- **マッピングの適用・更新**:
    - `$ podman system migrate`
    - `/etc/subuid` などを手動で変更した後に、新しい変更を適用するために実行します。
- **IdM（Identity Management）環境での SubID 管理**:
    - `# ipa subid-generate --owner=<ユーザー名>` : IdM サーバー側で SubID 範囲を生成し、ユーザーに割り当てます。
    - `$ getsubids <ユーザー名>` : ユーザーに割り当てられている SubID 範囲を一覧表示します。

### 3. 持続性とサービスの管理 (Persistence & systemd)

一般ユーザーがログアウトした後もコンテナを動かし続けるための設定です。

- **リンガー（Linger）の有効化**:
    - `# loginctl enable-linger <ユーザー名>`
    - これにより、ユーザーがログインしていなくても、そのユーザーの systemd マネージャーが起動し、サービスが維持されます。
- **ユーザーサービスの管理**:
    - `$ systemctl --user daemon-reload` : 設定の再読み込み。
    - `$ systemctl --user enable --now <サービス名>` : ユーザー権限でのサービス自動起動。
- **環境変数の確認**:
    - `$ echo $XDG_RUNTIME_DIR`
    - Rootless コンテナの通信ソケットなどが配置されるランタイムディレクトリのパスを確認します。

### 4. ネットワークと特権ポートの制御 (Network Operations)

Rootless モードでは、デフォルトで 1024 未満のポート（特権ポート）にバインドできません。

- **特権ポートの開放**:
    - `# sysctl net.ipv4.ip_unprivileged_port_start=80`
    - 一般ユーザーがポート 80 などの特権ポートを使用できるようにカーネルパラメータを変更します。
- **ネットワークモードの指定**:
    - `$ podman run --network=slirp4netns ...`
    - Rootless の標準的なユーザースタックネットワークを使用します（Podman 4.4 以降では、より高性能な `pasta` も利用可能です）。

### 5. 動作確認とトラブルシューティング (Diagnostics)

現在の Rootless 状態やエラーの特定を行います。

- **システム情報の表示**:
    - `$ podman info`
    - 出力結果の `security` セクションで `rootless: true` となっているか、および `idMappings`（UID/GID マッピングの状態）を確認します。
- **API ソケットの有効化（ユーザー権限）**:
    - `$ systemctl --user enable --now podman.socket`
    - `$ export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/podman/podman.sock`
    - Docker API 互換のツールを Rootless で動かすために必要です。
- **ログの確認**:
    - `$ journalctl --user -u <サービス名>` : ユーザー権限で実行されているサービスのログを確認します。

これらのコマンドを順に実行することで、**「非特権ユーザーによる安全なコンテナ実行（Rootless）」**のライフサイクルを管理できます。

