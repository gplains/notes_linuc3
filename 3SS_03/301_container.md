---
title:301_コンテナのアクセス制御と権限制御
---

# 301 コンテナのアクセス制御と権限制御

## ライフサイクルを想定したコマンド


### 1. 導入と環境準備 (Installation)

コンテナ管理ツールおよびセキュリティ分析ツールをインストールします。

- **コンテナツールのインストール**:
    - `# dnf install container-tools`
    - Podman、Buildah、Skopeo などの主要ツールが一括で導入されます。
- **セキュリティプロファイル生成ツールのインストール**:
    - `# dnf install udica`
    - コンテナ専用の SELinux ポリシーを生成するために使用します。

### 2. イメージの構築 (Build)

イメージ作成段階から最小権限の原則を適用します。

- **Buildah による構築**:
    - `$ buildah bud -t <image_name> .`
    - Docker デーモンを使用せず、標準ユーザー権限でセキュアにビルド可能です。
- **コンプライアンススキャン**:
    - `# oscap-podman <image_id> xccdf eval --profile <profile_id> /usr/share/xml/scap/ssg/content/ssg-rhel10-ds.xml`
    - コンテナイメージが PCI-DSS や STIG などのセキュリティ基準に準拠しているか検証します。

### 3. 実行時のアクセス制御と権限制御 (Runtime Control)

`podman run` コマンドのオプションを使用して、コンテナの権限を制限します。

- **Linux Capabilities の制御**:
    - `# podman run --cap-drop ALL --cap-add <CAP_NAME> <image>`
    - **すべての権限を一旦剥奪（`--cap-drop ALL`）**し、必要なものだけを最小限追加する手法が推奨されます。
    - 例: 時刻同期が必要な場合のみ `CAP_SYS_TIME` を追加します。
- **リソース制限（cgroup）**:
    - `# podman run --memory <limit> --cpu-shares <value> <image>`
    - メモリ使用量や CPU 割り当てを制限し、リソース枯渇攻撃を防ぎます。
- **ファイルシステムの制限**:
    - `# podman run --read-only <image>` (ソース外)
    - コンテナのルートファイルシステムを読み取り専用に設定し、改ざんを防止します。

### 4. 強制アクセス制御 (MAC: SELinux/Seccomp)

SELinux や seccomp を活用して、コンテナをホストや他のコンテナから隔離します。

- **カスタム SELinux ポリシーの生成 (udica)**:
    1. コンテナの検査情報を JSON で出力: `$ podman inspect <container_id> > container.json`
    2. ポリシーを生成: `$ udica -j container.json my_container`
    3. ポリシーをロード: `# semodule -i my_container.cil /usr/share/udica/templates/*.cil`
- **ポリシーの適用**:
    - `# podman run --security-opt label=type:my_container.process <image>`
    - 生成したカスタムタイプを指定してコンテナを起動し、特定のファイルやポートのみへのアクセスを許可します。

### 5. 運用監視と監査 (Auditing)

実行中のコンテナの挙動を監視します。

- **コンテナ情報の検証**:
    - `$ podman inspect <container_id>`
    - 適用されている Capabilities や SELinux ラベル、ネットワーク設定を確認します。
- **イベントの監視**:
    - `$ podman events`
    - コンテナの作成、起動、終了などのイベントをリアルタイムで追跡します。
- **監査ログへの詳細出力設定**:
    - `containers.conf` で `events_container_create_inspect_data=true` を設定すると、詳細な構成情報が監査ログ（journald）に記録されます。

これらのコマンドを適切に使用することで、シラバスが求める**「堅牢なコンテナ設計」**および**「適切なアクセス制御の実装」**が可能になります。