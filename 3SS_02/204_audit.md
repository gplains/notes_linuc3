---
title:204-Linux システムのセキュリティ監査
---

# 204 Linux システムのセキュリティ監査

## auditd

- RHEL8-10 デフォルトで有効
- Ubuntu24.04 別途apt等でインストール必要

## RHEL8-10 の場合

- インストール
  
  標準でインストール済み


## Ubuntuの場合

- インストール

   ```
   sudo apt install auditd
   sudo systemctl restart auditd
   ```

## 一般的な用途

- 監査ルールの一覧

  ```
  sudo auditctl -l
  ```

- ファイル変更の検知

  ```
  # ルールを仕込む(揮発性)
  sudo auditctl -w /etc/passwd -p wa -k passwd_changes
  # w : パス
  # p : WARX = Write Attr Read eXcute 
  # k : ルール名
  
  # ルールを仕込む(揮発ルールを再起動後も有効に)
  sudo auditctl -l  # 揮発ルールの一覧を表示
  sudo cat /etc/audit/rules.d/custom.rules
  sudo sh -c "auditctl -l >> /etc/audit/rules.d/custom.rules"  # sh -c でリダイレクトするのが重要
  sudo cat /etc/audit/rules.d/custom.rules  
  sudo systemctl restart auditd.service
  sudo auditctl -l  # 揮発ルールに反映されたことを確認
  ```

- 検索とレポート

  ```
  # レポート
  sudo aureport 
  
  # 検索
  ausearch  
  ```

## ライフサイクルを想定したコマンド


### 1. 導入とサービス管理 (Installation & Service Management)

監査デーモンを有効にし、システム全体のイベントキャプチャを開始します。

- **パッケージのインストール**:
    - `# dnf install audit` （通常は標準で導入されています）
- **サービスの有効化と起動**:
    - `# systemctl enable --now auditd`
- **現在の状態確認**:
    - `# auditctl -s` : 監査システムのステータス（有効フラグ、ルール数など）を表示します。

### 2. 基本設定 (Basic Configuration)

監査デーモンの動作振る舞い（ログの保存場所やローテーションなど）を設定します。

- **設定ファイルの確認**:
    - `# cat /etc/audit/auditd.conf` : `log_file`、`max_log_file`（最大サイズ）、`max_log_file_action`（サイズ超過時の動作）などを定義します。

### 3. 監査ルールの管理 (Rule Management)

監視対象（システムコール、ファイル、ネットワーク、ユーザー活動）を定義します。

- **ルールの表示**:
    - `# auditctl -l` : 現在適用されている動的なルールを一覧表示します。
- **一時的なルールの追加 (`auditctl`)**:
    - **ファイル監視**: `# auditctl -w /etc/passwd -p wa -k passwd_changes` : 指定したファイルへの書き込み(w)と属性変更(a)を監視し、`passwd_changes` というキーを付与します。
    - **システムコール監視**: `# auditctl -a always,exit -S execve -k proc_exec` : プロセスの実行（execve システムコール）を常に記録します。
- **ルールの永続化 (`augenrules`)**:
    - `/etc/audit/rules.d/*.rules` にルールを記述し、`# augenrules --load` を実行することで、設定ファイルからルールをコンパイルしてカーネルに読み込ませます。

### 4. ログの分析とレポート (Analysis & Reporting)

蓄積された監査ログから不審な動きを特定します。

- **ログの検索 (`ausearch`)**:
    - **キーワード検索**: `# ausearch -k passwd_changes` : 特定のキーが付与されたログを抽出します。
    - **メッセージタイプ検索**: `# ausearch -m AVC -ts recent` : SELinux の拒否ログ（AVC）を直近のものから検索します。
- **レポートの生成 (`aureport`)**:
    - **要約レポート**: `# aureport -s` : システム全体の監査サマリを表示します。
    - **実行ファイル別の統計**: `# aureport -x` : どの実行ファイルがイベントを発生させたかのレポートを生成します。

### 5. 特定のコンポーネントにおける監査 (IdM / SSSD)

LinuC-3SS の範囲には、FreeIPA (IdM) や SSSD の監査も含まれます。

- **IdM API 操作の監査**:
    - `# journalctl -g IPA.API` : IdM API を介して行われた「ユーザー削除」などの操作ログを表示します。
    - `# journalctl -x -g <一意の接続ID>` : 特定の操作の詳細な説明を人間が読める形式で表示します。
- **Directory Server の監査ログ有効化**:
    - `ldapmodify` を使用して `nsslapd-auditlog-logging-enabled: on` を設定し、LDAP 操作の監査証跡を `/var/log/dirsrv/slapd-REALM/audit` に記録させます。
- **SSSD ログの管理**:
    - `# sssctl logs-fetch <出力名>.tar` : トラブルシューティング用に SSSD のデバッグログを一括収集します。
    - `# sssctl logs-remove` : 古いログを削除してデータセットを最小限にします。

### まとめ：受験対策のポイント

試験では、**`auditctl` による一時設定と `/etc/audit/rules.d/` による永続設定の違い**や、**`ausearch`（詳細検索）と `aureport`（要約生成）の使い分け**が問われます。また、SELinux 拒否メッセージの特定に `ausearch -m AVC` が使われる点も重要です。