# stdd

> [!WARNING]
> **stdd は退役した (2026-12-05)。このリポジトリは archive する。新しく使い始めないこと。**
> 代わりに、aidd の `test-perspectives` の導出表 (stdd の手法の選び方と導出表の規則を取り込んだ) と `issue-implement` の mutation testing の段、trailofbits の `mutation-testing` skill を使う。経緯は chun-mura/aidd#362。
> 以下は退役前の説明で、今後は更新しない。

科学的根拠に基づいたテスト設計手法カタログ・手法選択ガイド・テストスイート品質評価を提供するプラグイン。Claude Code・Codex・Cursor で使える。

**棲み分け**: process は superpowers、汎用 task (test-perspectives 等) は aidd、テスト設計手法 (ケース導出・スイート品質評価) が stdd。UI ドメイン特化は uidd。

## 導入

```bash
# Claude Code
/plugin marketplace add chun-mura/stdd
/plugin install stdd@stdd

# Codex CLI
codex plugin marketplace add chun-mura/stdd
codex plugin add stdd@stdd

# Cursor agent CLI (ローカルの clone を読み込む)
cursor-agent --plugin-dir <stdd を clone したパス>

# 併用推奨: superpowers + aidd + property-based-testing@trailofbits（手順は「併用推奨」参照）
```

Cursor は、Claude Code に入れたプラグインの skill も読み込む。Claude Code に stdd を入れてあれば、Cursor 側で別に入れなくても使える。

### 呼び出し方

| | Claude Code | Codex | Cursor |
|---|---|---|---|
| テストケースの導出 | `/stdd:test-design <対象>` | `$stdd:test-design <対象>` | `/test-design <対象>` |
| mutation の突き合わせ | `/stdd:mutation-check <対象>` | `$stdd:mutation-check <対象>` | `/mutation-check <対象>` |
| 設計書と実装の同期 | `/stdd:test-design-sync <設計書>` | `$stdd:test-design-sync <設計書>` | `/test-design-sync <設計書>` |

## インデックス

### Skills (利用者が呼ぶ。モデルからは自動起動しない)

| Skill | 用途 |
|---|---|
| `test-design` | 対象コードとテスト観点から適用手法を選択し、具体テストケース一覧を導出して `docs/test-design/` に保存する |
| `mutation-check` | mutation testing を実行し、生存 mutant を `docs/test-design/` のケース一覧と突き合わせて不足ケースを提案する |
| `test-design-sync` | experimental: D-ID 付き設計書と実テストコードの乖離を検知する（結果は要確認） |

### Skills (自動トリガする知見)

| Skill | いつ発動するか |
|---|---|
| `test-design-methods` | テストケースを書く前。入力の範囲・閾値・条件組合せ・状態遷移から、同値分割・境界値分析・デシジョンテーブル・状態遷移テスト・ペアワイズ等で具体ケースを導出する |
| `test-suite-evaluation` | 既存テストスイートの十分性を判断するとき。green を信頼してリファクタする前、カバレッジ数値が品質の根拠として持ち出されたとき |

**2 skill の連携**: `test-design-methods` は「書く前」、`test-suite-evaluation` は「揃った後」に発動する。`test-suite-evaluation` が見つけた生き残り mutant・未実行分岐は、`test-design-methods` の手法選択フローへの入力として使う (ケース追加の起点)。

## 併用推奨

- **superpowers**: TDD プロセス規律 (Red-Green-Refactor サイクルの実行) は superpowers に委譲する
- **aidd**: test-perspectives の観点出力を stdd の各手法への入力として使う
- **trailofbits-property-based-testing**: PBT (property-based testing) の実行方法は同スキルに委譲する

```bash
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace

/plugin marketplace add chun-mura/aidd
/plugin install aidd@aidd

/plugin marketplace add trailofbits/skills
/plugin install property-based-testing@trailofbits
```

## 運用ルール

1. 1ファイル1関心事 (冒頭に「いつ使うか」を書く)
2. 2回ルール (2回以上使ったプロンプトのみ資産に昇格)
3. 資産変更時は README インデックス + CHANGELOG + plugin.json version を同時更新
4. 重複禁止 (superpowers/aidd/trailofbits と重複する機能は作らずポインタのみ)
5. 受動ドキュメント禁止 (知見は skills=自動トリガ か hooks=強制 に置く)
6. 出典必須 (手法追加時は `docs/evidence.md` に検証済み出典を登録する。通常の reference は導出規則だけを持つ)
7. 設計書最小化 (導出表を正本にし、ケース表は導出行 ID を参照して入力・期待結果を重複させない)
8. ローカルの絶対パスを書かない (コミットするファイルにローカルの絶対パス (`/Users/<名前>/` など) を書かない。公開リポジトリで開発者のユーザー名が公開されるため。CI が `scripts/check-local-paths.sh` で検査する (手元でも `bash scripts/check-local-paths.sh` で実行できる))

> ⚠️ このプラグインは実プロジェクトでの検証が未実施である。
