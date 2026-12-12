---
title:202_パケットフィルタリングの実装
---
# 202 パケットフィルタリングの実装

## nftables


### Ubuntuの場合

- インストール
  ```
  sudo apt install nftables
  sudo ufw status # ufwが停止していることを確認
  ```

### CentOS8の場合

- インストール
  
  標準でインストール済み

### 設定ファイル


- Ubuntu
  
  /etc/nftables.conf

- RHEL

  /etc/sysconfig/nftables.conf 


```
  # 基本
  flush ruleset # テーブル初期化
  table inet filter # inet テーブルのフィルタ
  chain input # フィルタ本体

  # nftablesのフック
  Prerouting Input Formard Output Postrouting  

  # ルール例
  tcp dport 22 ct stat new accept # 22/tcpを開放
```

### コマンド類

```
# 現在の設定を表示
sudo nft list tables
# 定義済みルールの表示
sudo nft list ruleset 


# 設定ファイルの検証

sufo nft --check -f /etc/nftables.conf

# 設定をファイルからよみこむ
sudo nft -f /etc/nftables.conf 

# inet区が変更されたことを表示
sudo nft list table inet filter
```

## ライフサイクルを想定したコマンド


nftables は従来の iptables を置き換えるフレームワークであり、テーブル、チェーン、ルールという構造でトラフィックを制御します。

### 1. 導入・環境準備 (Installation & Service Management)

システム起動時にフィルタリングを有効にするための操作です。

- **サービスの有効化と起動**:
    - `# systemctl enable --now nftables`
    - これにより、起動時に設定ファイルの内容がカーネルにロードされます。
- **現在のルールセットの全消去**:
    - `# nft flush ruleset`
    - 既存のルールをすべてクリアして、クリーンな状態で設定を開始します。

### 2. 構成の作成と管理 (Configuration - Tables, Chains, Rules)

トラフィックを分類するための構造（名前空間）を定義し、個別の許可・拒否ルールを追加します。

- **テーブルの作成**:
    - `# nft add table inet my_table`
    - `inet` ファミリーを指定することで、IPv4 と IPv6 の両方を 1 つのテーブルで処理できます。
- **ベースチェーンの作成**:
    - `# nft add chain inet my_table INPUT { type filter hook input priority 0 \; policy drop \; }`
    - パケットの入口となるフック（input）と、デフォルトポリシー（dropなど）を指定します。
- **ルールの追加**:
    - `# nft add rule inet my_table INPUT tcp dport 22 accept`
    - SSH（ポート 22）の通信を許可するルールを追加します。
- **ハンドルの表示（削除・挿入用）**:
    - `# nft -a list ruleset`
    - 各ルールに割り当てられた一意の番号（ハンドル）を表示します。ルールの削除や特定位置への挿入にはこの番号が必要です。

### 3. 永続化とアトミックな更新 (Operations - Atomic Updates)

設定をファイルに保存し、エラーなく一括で適用するための操作です。

- **設定ファイルの内容確認**:
    - `# cat /etc/nftables.conf`（または `/etc/sysconfig/nftables.conf`）
- **ファイルからのルール読み込み（アトミック更新）**:
    - `# nft -f /etc/nftables.conf`
    - スクリプト全体が一度に適用されるか、エラーがあれば一切適用されない「アトミック性」を確保します。

### 4. 運用管理とトラブルシューティング (Monitoring & Debugging)

動作状況の確認や、パケットがどのルールに一致しているかをリアルタイムで追跡します。

- **現在のルールセットとカウンターの表示**:
    - `# nft list ruleset`
    - ルールに `counter` 引数を付けておくと、一致したパケット数やバイト数を確認できます。
- **パケットトレースの有効化**:
    - `# nft add rule inet my_table INPUT tcp dport 22 meta nftrace set 1`
    - 特定のルールに一致するパケットの追跡フラグを立てます。
- **トレースイベントの監視**:
    - `# nft monitor`
    - `nftrace` がセットされたパケットが、どのチェーンのどのルールを通過したかをリアルタイムで表示します。

### 5. バックアップと復元 (Backup & Restore)

現在の動作設定をファイルに保存、またはファイルから復旧します。

- **ファイルへのバックアップ**:
    - `# nft list ruleset > backup.nft`
- **バックアップからの復元**:
    - `# nft -f backup.nft`

**LinuC-3SS 受験上の注意**: 試験では、**`inet` ファミリーによる IPv4/IPv6 の統合管理**、**`handle` を用いたルールの操作**、および **`nft monitor` によるパケットトレースの仕組み** が問われやすいため、これらのコマンドの役割を正確に把握しておくことが重要です。