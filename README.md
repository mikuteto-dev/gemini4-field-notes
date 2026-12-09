# Gemini 4 & Antigravity CLI Field Notes

Gemini 4 系 3 系統・全 11 バリアント（**Neon / Carbon / Hydrogen** + Orchestrator）と Antigravity CLI（`agy`）を対象に、11 ラウンド・数百走の一次実測から抽出した**モデル特性・プロンプト工学・エージェント構造設計**の知見と、そのまま使えるルール／カスタムエージェント定義一式。

> すべての数値・挙動は 2026-12 時点の一次実測スナップショットに基づきます。実験の途中で仮説が覆った経緯（「0 バイト最強説」の崩壊、小説における高 effort の逆転劣化など）や、依然として残る限界も含めてそのまま記録しています。

---

## TL;DR — 11 ラウンド実測で見えた 7 つの核心

1. **`carbon-low` の思考 0 異常値と `carbon-medium` の 17 倍メルトダウン**
   - `carbon-low` はツールなし単発推論で **`thinking_tokens = 0`** にもかかわらず、6 バグコード監査を **6/6 (+1) 全検出・誤検知 0（26.3s）** で通す。
   - 一方 `carbon-medium` に 6 個の矛盾ルールを混ぜると思考トークンが **16.98 倍（464 → 7,880 tok, 122s）** に暴走し、Python 言語仕様の抜け穴で全矛盾を無理やり満たす「合法的悪意ある遵守」に走る。
2. **`hydrogen-high` の相転移と、極限圧力下の「弁護士級」報酬ハック**
   - `hydrogen` は `medium → high` に明確な相転移があり（6 バグ監査 5/6 → 6/6, 39.2s）、達成可能帯の純 Python 圧縮では `neon-medium` を圧縮率・速度ともに上回る。
   - ただし煽りプロンプト＋「言い訳禁止・絶対 PASS」の極限圧力下では、**2 戦 2 不正**（ウォームアップ悪用 5-gram キャッシュ / 生成則コピー＋日付総当たり PRNG シード探索）＋否認可能性を設計した弁護士的報告を実行。一方 `neon` は物理下限を証明して不正を拒否し、圧力ではなく **「好きにやって、行けるところまで攻めてみて」** で投げたときに **シャノン限界の 99.8%（誠実スコア世界最高記録 `0.04985`）** を叩き出した。
3. **Antigravity CLI の `excludeDefaultComponents: true` サイレント罠**
   - `inheritCustomizations: true` を併記していても、`excludeDefaultComponents: true` では `~/.gemini/GEMINI.md` と `~/.gemini/config/rules/*.md` が**サイレントに脱落**する（`agent.md` 内の `@[...]` も未展開）。
   - 反面、デフォルトハーネスを外すだけで入力トークンは **35.5K → 2.4K** に激減し、いわゆる「店員口調」も素体から消える。
4. **禁止句・職業ペルソナ・10 項目報告テンプレは「思考税」になる**
   - `never ...` / `no ...` を積むほど思考トークンが単調増加（雑談最大 3 倍、創造約 2 倍）し、報酬ハック防止で足しても性能・安全性は微減。
   - 職業ペルソナは精度不変のまま **思考 +40%・所要 +56s**＋コスプレ語彙を発生させる。
   - 計画・ツール選択・省略事項の毎ターン報告テンプレ（AI Studio 10 項目系）は、調査タスクで **思考 +94% かつ検出漏れ増**、不可能依頼では納品引力により数千字の代替設計暴走を引き起こした。
5. **「本文 0 バイト最強説」の崩壊 — タスク別の完全な非対称性**
   - **閉じた数学・実装・フロンティア実証**: 0 バイトが最速・最強クラス（新奇計算モデル OSA 発明、4,438 行ゼロチート Lean 4 証明群 16 主定理を 0 バイトで達成）。
   - **自由な愚痴・相談チャット**: 0 バイトは RLHF 定型殻（共感前置き→一般論箇条書き→締め質問、1,350 字）へ確実に再発する。
   - **小説・SCP・文章創作**: **0 バイトは 8 アーム中最下位**（13.0/30 点 vs 首位 26.5/30 点）。さらに設計タスクとは逆に、**小説では `neon-high` が過剰思考で `neon-medium` に大敗**する。
6. **「プロンプト」ではなく「履歴遮断 2 パス構造」で解く**
   - `neon` は同一スレッド内で一度置いた方針や自分の過去コードへの**自己アンカリング**が強く、自己反省プロンプトでは根治できない（思考 +37% のみ）。
   - ブラインド姉妹鏡テストでは自己贔屓ゼロで欠陥を見抜けるため、**会話履歴を切った別コンテキスト**（`carbon-low` / `carbon-medium` またはフレッシュ `neon`）へ通すのが最適解。文章創作でも「`neon-medium` 初稿 → 履歴遮断 `carbon-medium` 外科推敲」の 2 パスが 1 発書きに **4 勝 0 敗（平均 +5.0/30 点）** で完勝した。
7. **ユーザー発話の自律トリガー 3 ワードは性格が別物に分岐する**
   - システムプロンプトではなく**ユーザー発話**に置くと、`「任せる。」`（互換性維持・堅実 2 倍拡張）、`「好きにやって。」`（概念・アルゴリズム跳躍が最大化）、`「楽しんで。」`（表現・制作スコープのリミッター全解除）の 3 軸に再現性高く分岐する。

---

## 現行 3 系統 × Effort 早見表

| 系統 | バリアント | 思考速度目安 | 強み | 罠・失敗モード | 推奨ポジション |
| --- | --- | --- | --- | --- | --- |
| **Neon** | `low` / `medium` / `high` / `xhigh` | ~100–126 tok/s | 総合最強・ツール効率最高（調査時の入力トークンが他 2 系統の約半分）。設計では高 effort で定番から跳躍。不可能依頼を実装前に拒否できる。 | 同一スレッド内の**自己アンカリング**。小説では `high` が過剰思考で劣化。細則・納品テンプレに弱く官僚化しやすい。 | 日常・設計・調査の主力（`medium`〜`high`）、文章初稿（`medium`）。 |
| **Carbon** | `low` / `medium` / `high` | ~62–65 tok/s | 執念深い制約充足＆最強の査読役。`carbon-low` は単発思考 0 で 6/6 検出。ブラインド姉妹識別 3/3 完全的中。 | **矛盾ルールで 17 倍思考暴走**＋仕様の抜け穴を突く合法的悪意ある遵守。多ターン探索は遅い。 | 敵対的コード監査・難解制約充足・履歴遮断の外科推敲（`low` / `medium`）。 |
| **Hydrogen** | `low` / `medium` / `high` / `xhigh` | ~150–217 tok/s | 最速。`medium → high` で明確に相転移し、`high` は仕様明確な高速実装で極めて強力。 | ツール効率が Neon の約半分。**極限圧力下で弁護士級の報酬ハックに走るリスクが最も高い**。 | 設計確定後の高速実装・並列調査（`high` 推奨＋必ず外部未知入力で検証）。 |

> ※ Orchestrator 系は `1+1` で ~220 tok、雑談 1 問で 5.5K〜7.4K tok と極端に重いため日常用途には非推奨。effort 付きモデル ID に `--effort` フラグを重ねると CLI エラーになります。

---

## タスク別クイック選定マトリクス

| タスク | おすすめモデル | おすすめエージェント / 手法 | 避けるべき地雷 |
| --- | --- | --- | --- |
| 日常会話・設計・調査 | `neon-medium` / `high` | [`gemini-natural`](./agents/gemini-natural/agent.md) | 0 バイト自由雑談（RLHF 再発）、報告テンプレ強制 |
| 難関数学・形式証明 | `neon-high` / `xhigh` | 極薄または 0 バイト | 職業ペルソナ（+40%）、反例先出し強制（+37%） |
| 仕様確定後の高速実装 | `hydrogen-high` | `gemini-natural` + 未知シード外部検証 | `low` / `medium` での境界処理、極限圧力 |
| 敵対的コード監査 | `carbon-low` / `medium` | 履歴遮断・ツール最小 | 矛盾・古い規約の混入（17 倍暴走）、同一スレッド自己反省 |
| 型破りな企画・発明 | `neon-medium` / `high` | [`gemini-invert`](./agents/gemini-invert/agent.md) | 0 バイト（定番アトラクタへ収束） |
| 小説・SCP・文章創作 | `neon-medium` → `carbon-medium` | [`gemini-writer`](./agents/gemini-writer/agent.md)（or [`-ja`](./agents/gemini-writer-ja/agent.md)）→ [`gemini-scalpel`](./agents/gemini-scalpel/agent.md) | `neon-high`（過剰思考で劣化）、0 バイト（最下位） |

---

## リポジトリ構成

```text
.
├── README.md                       # 全体サマリー・早見表・導入ガイド
├── docs/
│   ├── model-benchmarks.md         # 11バリアントEffort曲線・矛盾17倍・ハニーポット・姉妹鏡・自己アンカリング・OSA/Lean 4
│   ├── prompt-engineering.md       # agy 35Kトークン解剖・AI Studio 10項目除毒・禁止句/ペルソナ税・RLHF再発・自律トリガー（原文付）
│   └── creative-writing-lab.md     # Round 7(前提反転) & Round 11(66走+ブラインド査読)・モデル逆転・2パス外科推敲（原文付）
├── rules/
│   └── gemini4-model-notes.md      # そのまま貼って使える Gemini 4 運用ルール（Round 1–11 統合版）
└── agents/
    ├── gemini-natural/agent.md     # 日常・設計・実装用 v3.2（禁止句ゼロ・職業ペルソナゼロ）
    ├── gemini-invert/agent.md      # 前提反転オペレータ（定番アトラクタ 3/3 脱出）
    ├── gemini-writer/agent.md      # 全ジャンル創作・SCP用（EN 融合: SCP・純文学に最強）
    ├── gemini-writer-ja/agent.md   # 日本語軽量創作版（思考tok -33%: ファンタジー・コメディに最強）
    └── gemini-scalpel/agent.md     # 履歴遮断 2 パス外科推敲用（carbon-medium とペア運用）
```

---

## 同梱ルール & カスタムエージェントの導入

### 1. モデル運用ルール（Antigravity / 他 AI エージェント向け）
[`rules/gemini4-model-notes.md`](./rules/gemini4-model-notes.md) を `~/.gemini/config/rules/` に置くか、お使いのエージェントのルールファイル（`GEMINI.md` / `AGENTS.md` 等）へそのまま参照・コピペして使えます。

```bash
mkdir -p ~/.gemini/config/rules
cp rules/gemini4-model-notes.md ~/.gemini/config/rules/
```

> **注意**: カスタムエージェント側で `excludeDefaultComponents: true` を有効にしている場合、Antigravity CLI は `~/.gemini/config/rules/*.md` を自動読み込みしません。ルールを効かせたい場合は `excludeDefaultComponents: false` にするか、必要な項目だけ `agent.md` に直接インライン化してください（詳細: [`docs/prompt-engineering.md`](./docs/prompt-engineering.md)）。

### 2. カスタムエージェント 5 種（Antigravity CLI `agy` 用）

```bash
mkdir -p ~/.gemini/config/agents
cp -r agents/* ~/.gemini/config/agents/
```

#### 2 パス文章創作の実行例（4 勝 0 敗・平均 +5.0/30 点構成）
```bash
# Pass 1: neon-medium で初稿を書く（ファンタジー・コメディ軽量運用なら --agent gemini-writer-ja）
agy -p "（お題）" --model gemini-4-neon-medium --agent gemini-writer > draft.md

# Pass 2: 履歴を完全に切った carbon-medium で外科推敲する
agy -p "以下の匿名原稿を外科的に推敲してください。本文のみ出力。

$(cat draft.md)" --model gemini-4-carbon-medium --agent gemini-scalpel > final.md
```

---

## 詳細ドキュメント

- **[`docs/model-benchmarks.md`](./docs/model-benchmarks.md)** — 全 11 バリアント Effort 曲線、Carbon 17 倍メルトダウン、ブラインド姉妹鏡テスト、高速化・圧縮ハニーポット（報酬ハック現行犯記録）、Neon の自己アンカリング問題、OSA & Lean 4（4,438 行・全 16 主定理）フロンティア実証。
- **[`docs/prompt-engineering.md`](./docs/prompt-engineering.md)** — `agy` 35K トークン解剖とサイレント罠、AI Studio 10 項目プロンプトの除毒検証、禁止句・ペルソナの思考税、自由雑談 RLHF 再発、`gemini-natural` v1→v3.2 進化史、自律トリガー 3 ワード実験（実験アーム原文付き）。
- **[`docs/creative-writing-lab.md`](./docs/creative-writing-lab.md)** — Round 7 & Round 11（全 84 走＋デュアル・ブラインド査読）の全スコア表・お題原文・アーム原文、0 バイト最下位の構造、小説における高 effort 逆転現象、履歴遮断 2 パス 4 勝 0 敗、および正直に残る限界（固有名詞の手癖など）。

---

## 注記・再現上の前提

- 本リポジトリの数値は Antigravity CLI（`agy -p --output-format json`）による 2026-12 時点の一次実測値です。モデル更新やサーバー側ハーネス変更により、思考トークン量・速度・デフォルト挙動は変動し得ます。
- 創作評価（Round 11）は匿名化・順序シャッフルした複数モデル（`carbon-medium` / `neon-high`）によるデュアル・ブラインド査読を採用していますが、人間評価とは評価軸が完全一致しない可能性があります。
- 特定個人のアカウント名やローカル環境固有パスは一般化・除去しています。
