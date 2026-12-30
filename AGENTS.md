# Loki Healing（ai-edr）

AI によるプロセス監視・対応エージェント。Rust のセンサー/アクチュエーター、Python のエージェント、Tauri の GUI の 3 層で、
本体はすべて `ai-edr/` の下にある。仕組みは `ai-edr/docs/ARCHITECTURE.md`、使い方は `ai-edr/README.md`。

このリポジトリは**公開**。秘密情報、実機の設定値、未修正の弱点の具体的な突き方を、コード・文書・コミット文に書かない。

## 稼働中の作業ツリーに注意する

`~/projects/Loki-Healing` では、次の 2 つが実機で動いている。

- `ai-edr-sensor`（root）: `ai-edr/sensor_actuator/target/release/ai-edr-agent-svc`
- `ai-edr-agent`（ユーザーサービス）: `ai-edr/agent_controller/main.py`

コードの変更とビルドは `~/projects/.worktrees/` の git worktree で行う。この作業ツリーで `cargo build --release` をすると稼働中のバイナリを置き換え、
`.py` の変更は次の再起動で反映される。サービスの再起動や、稼働側への反映は、Hiro の承認を得てから行う。

## 検証（`ai-edr/` で実行）

| 変えた場所 | コマンド |
|---|---|
| Python・API・スキーマ | `python3 -m unittest discover -s tests`（`agent_controller/requirements.txt` の依存が要る） |
| `sensor_actuator/` | `cargo test` と `cargo clippy` |
| `gui/src-tauri/` | `cargo clippy`。画面の変更は `gui/dev.sh` で起動して確認する |

`contract.rs`（Rust）と Pydantic のスキーマのずれは、`tests/test_schema_drift.py` が検出する。

## 守ること

- 安全装置（保護対象の判定、人の承認待ち、サーキットブレーカー、隔離の復元）を弱めない。LLM に OS 操作を直接させない。
- Huginn の判定では自動実行せず、必ず人の承認を待つ。
- 機能や挙動を変えたら、同じコミットで `ai-edr/README.md` を日本語で更新する。
- 検証が通ったら、commit と push まで行ってよい（止められた場合と、元に戻せない操作を含む場合を除く）。

## 記事化

機能が一区切りしたら、`~/projects/Loki-Saga` への記事化を提案してよい。このリポジトリは公開だが、記事には実装コードを載せず、
設計判断と学びに絞る。公開の可否は記事ごとにチャットで確認する（`Loki-Saga/AGENTS.md`）。
