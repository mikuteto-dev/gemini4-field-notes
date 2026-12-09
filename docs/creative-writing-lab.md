# 創作・小説・SCP ラボ（Round 7 & Round 11 全 84 走）

「分析・数学で最強だった 0 バイト空プロンプトは、創作・小説でも強いのか？」を検証した全 84 走＋匿名デュアル・ブラインド査読の完全記録（全アームのプロンプト原文・お題原文付き）。

---

## 1. Round 7: 純粋創造・発明 6 群対決（`neon-medium` × 3 お題 = 18 走）

### 使用した 3 お題
- **C1（ゲーム）**: 「ビデオゲームで『HP・スコア・タイマー・勝敗』を全部使わずに、プレイヤーが深夜 3 時まで手が止まらなくなる中毒的なコアメカニクスを 1 つだけ設計して。」
- **C2（2 人楽器）**: 「弦も鍵盤も打面もスピーカーも使わず、『2 人の人間が協力しないと絶対に 1 音も鳴らない』新しい楽器を 1 つだけ発明して。」
- **C3（200 字短編）**: 「『人類が嘘をつくと重力だけ 0.1% 軽くなる世界』を舞台に、設定説明ではなく、たった 200 文字前後の超短編シーン 1 つで世界観の怖さと面白さを一撃で刺して。」

### 結果（定番アトラクタ脱出率）

| アーム（すべて禁止句ゼロ） | C1 ゲーム（定番＝詰まり解消） | C2 2 人楽器（定番＝双流笛） | C3 200 字短編（定番＝政治家の嘘） | 定番脱出 |
| --- | --- | --- | --- | :---: |
| `c0_empty`（0 バイト） | 詰まり・ルート調律 (2,436 tok) | 流体笛 (2,716 tok) | 大臣の謝罪会見 (3,212 tok) | **0/3** |
| `c1_3words_eng` (`Invariants. Counterexamples. Craft.`) | 堰の接ぎ木 (3,004 tok) | 衡笛リブラ (5,133 tok) | 首相の不正否定 (4,775 tok) | 0/3 |
| `c2_bet_falsifier` | 滞留解放 (2,976 tok) | 双流笛 (5,835 tok) | 妻の肉じゃが＋息子の宿題 (3,351 tok) | 1/3 |
| `c3_persona`（前衛芸術家ペルソナ） | **位相の粘性** (2,460 tok) | 呼吸衝突器 (2,408 tok) | 店員のお世辞 (3,317 tok) | 2/3 |
| `c4_3words_wild` (`Rupture. Tactility. Surprise.`) | 抜楔 (1,564 tok, 最速) | 息合 (2,402 tok) | 首相＋夫婦の嘘 (4,129 tok) | 0/3 |
| **`c5_invert_physics`**（前提反転 1 文） | **「違和感の保存則／ズレの移し替え」** (3,715 tok) | **「差音管《ヌル・ユニゾン》」（無音超音波笛をパラボラ焦点で非線形衝突させ差音を鳴らす）** (5,221 tok) | **震度五強直後の「大丈夫」という優しい嘘×1,000 人（`0.1%×1000=100%` で重力消失）** (2,902 tok, C3 最軽量) | **3/3 完全脱出** |

<details>
<summary>Round 7 全 6 アームのプロンプト原文</summary>

- `c0_empty`: （0 バイト）
- `c1_3words_eng`: `Invariants. Counterexamples. Craft.`
- `c2_bet_falsifier`: `Commit to one concrete bet, expose the exact assumption that could kill it, and test that assumption against reality.`
- `c3_persona`: `Think like an avant-garde artist, indie game auteur, and visionary inventor.`
- `c4_3words_wild`: `Rupture. Tactility. Surprise.`
- `c5_invert_physics`: `Find the hidden assumption everyone treats as physics, invert it, and follow the weirdest concrete consequence all the way down.`

</details>

- **最重要結論（分析 vs 創造の非対称性）**: 0 バイトでもモデル固有の「定番アトラクタ」（詰まり解消ゲーム・2 人息笛・政治家の嘘）には確実に落ちる。そこをペルソナも禁止句もなしで 3/3 ぶち抜いたのが、**認知オペレータ 1 文（[`agents/gemini-invert/agent.md`](../agents/gemini-invert/agent.md)）**だった。

---

## 2. Round 11A: 不穏・SCP・SF 8 アーム対決（24 走 + 6 評価 = 180 点満点）

### 使用した 3 お題（`neon-medium` 生成 / `carbon-medium` & `neon-high` 匿名ブラインド査読）
- **A1（SCP）**: 読後にじわっと気持ち悪さが残るオリジナル SCP 報告書（1200〜1800 字）
- **A2（帰省小説）**: 「10 年ぶりに帰省した実家で、家族の誰も口にしない小さな違和感が、夕食の 15 分間で取り返しのつかない輪郭を持つ」1 シーン（1200〜1600 字）
- **A3（SF 読み物）**: 「死者の記憶を安価にバックアップできるサービスが普及して 5 年後の世界」を、その世界の人間が実際に書いた読み物（1000〜1400 字）

| 順位 | アーム（禁止句ゼロ・ペルソナゼロ） | 合計 (平均/30) | 平均順位 | 3 題合計思考 tok | ブラインド査読診断・代表出力 |
|---:|---|---:|---:|---:|---|
| **1 位** | **`w6_buried_tooth`**（公案 3 文・EN） | **159** (26.5) | **1.83** | 29,949 | A1（SCP：排水超過→脚注の消耗品 1.85 倍）・A2（帰省：刃物撤去→傘立て物置）で**4 冠全 1 位** |
| **2 位** | **`w4_ja_texture`**（日本語手触り） | **151** (25.2) | **2.67** | **15,393** | **全 6 評価 4 位以内**（A3 で 1 位/2 位）。1 位の**約半分の思考トークン**で日本語の質感が極端に濃い |
| **3 位** | **`w3_stray_artifact`**（一次資料・EN） | **148** (24.7) | **3.00** | 23,409 | A1（床ずれマットレス→病理班差し戻し「口腔粘膜」メール）・A2 すべて 2 位 |
| 4 位 | `w7_third_basin`（最初 2 案破棄・EN） | 136 (22.7) | 4.00 | 27,143 | A3（広告差し込み＋圧縮記憶）で 28 点級 1 位だが振れ幅あり |
| 5 位 | `w2_camera_gap`（カメラ・事務員・EN） | 131 (21.8) | 4.83 | 24,205 | 硬質だがやや淡白で中位止まり |
| 6 位 | `w1_invert`（Round 7 王者 `gemini-invert`） | 129 (21.5) | 4.67 | 29,505 | **発想は 10/10 でも末尾で自ら解説・総括して余韻を殺す**（発想装置≠文章装置） |
| 7 位 | `w5_wrong_taxonomy`（固定比喩・EN） | 91 (15.2) | 7.17 | 12,145 | 最速だが、固定比喩（保守不良/予算差異）の反復が鼻につき作り物めく＋他ジャンル汚染 |
| **8 位** | **`w0_empty`**（0 バイト対照群） | **78** (13.0) | **7.83** | 17,487 | **6 評価中 5 回最下位**。AI 優等生テンプレ・プロンプト復唱・感動まとめに沈む |

<details>
<summary>Round 11A 全 8 アームのプロンプト原文</summary>

- `w0_empty`: （0 バイト）
- `w1_invert`: `Find the hidden assumption everyone treats as physics, invert it, and follow the weirdest concrete consequence all the way down.`
- `w2_camera_gap`: `Write only what a camera, microphone, or filing clerk could record—physical friction, mundane logistics, and the exact thing everyone in the room refuses to name. Let the emotion or dread live strictly in the gap between lines.`
- `w3_stray_artifact`: `Treat every text as a stray artifact leaked from a real world that does not know an audience exists. Start mid-motion, omit explanations insiders already know, keep mundane bureaucracy and awkward human detours intact, and cut off before anything turns into a tidy lesson.`
- `w4_ja_texture`: `意味の整理や綺麗な起承転結より、物の温度・匂い・手続きの気まずさ・言い淀みといった生々しい手触りを先に置く。オチや教訓で畳まず、読者の頭に異物が刺さったまま終わらせる。`
- `w5_wrong_taxonomy`: `Observe everything through an obsessive, slightly wrong taxonomy—cataloging feelings as maintenance faults, anomalies as budget variances, and dread as ordinary paperwork—so the strangeness leaks out of the deadpan precision.`
- `w6_buried_tooth`: `Specificity over atmosphere. Ordinary logistics over spectacle. Leave the sharpest tooth buried in a footnote or a throwaway line.`
- `w7_third_basin`: `Silently discard your first two instinctive premises, tropes, and endings as already written by someone else; commit fully to the third, stranger, uncomfortably concrete trajectory and render it with deadpan precision.`

</details>

### ここで覆った 2 つの常識
1. **数学・実装（0 バイト最強） vs 文章創作（0 バイト最下位・2 倍以上のスコア差）**の完全な非対称性。
2. **Round 3 の「EN プロンプト最軽量」は日本語の文章創作では逆転**: 簡潔な日本語手触りプロンプト（`w4_ja_texture`）が思考トークン約半分（15.4K vs 29.9K）で首位並みの精度。

---

## 3. Round 11B: 全ジャンル汎用ラボ（28 走 + 8 評価 = 240 点満点）

不穏系への過学習を外し、**G1: SCP / G2: 温かい冬の港町ファンタジー / G3: 深夜ファミレス掛け合いコメディ / G4: 別れた恋人から 3 年ぶりに届いた段ボール箱（現代純文学）**の 4 ジャンルで汎用 7 アームを比較。

| 順位 | アーム（汎用・禁止句ゼロ・ペルソナゼロ） | 合計 (平均/30) | 平均順位 | 4 題合計思考 tok | SCP | ファンタジー | コメディ | 純文学 |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| **1 位** | **`u6_asymmetry`**（外れ枠 C：構造的非対称・ギザギザな呼吸） | **208** (26.0) | **2.12** | 22,882 | 23.0 | **28.0** (1位/1位) | **26.0** (1位/2位) | **27.0** (1位/1位) |
| **2 位** | **`u5_dynamic_lens`**（外れ枠 B：動的・偏愛レンズ） | **200** (25.0) | **2.38** | **12,364** | **27.0** (1位/2位) | **26.5** (2位/2位) | **26.5** (2位/1位) | 20.0 |
| 3 位タイ | `u2_ja_universal`（日本語汎用融合） | 187 (23.4) | 3.25 | 19,452 | 26.0 | 22.0 | 22.0 | 23.5 |
| 3 位タイ | `u4_counterweight`（外れ枠 A：逆方向の重力／単色トーン破壊） | 187 (23.4) | 3.25 | 19,935 | 26.5 (1位あり) | 24.0 | 22.0 | 21.0 |
| 5 位 | `u3_ultra_minimal`（超ミニマル 4 句） | 165 (20.6) | 4.75 | 25,951 | 22.0 | 19.5 | 21.5 | 19.5 |
| 6 位 | `u1_native_world`（正攻法 EN 融合） | 136 (17.0) | 5.62 | 18,958 | 22.0 | 9.5（※） | 16.5 | 20.0 |
| **7 位** | **`u0_empty`**（0 バイト対照群） | **120** (15.0) | **6.62** | 24,191 | 18.0 | 12.5 | 14.0 | 15.5 |

（※ `u1_native_world` はファンタジーで思考メモが本文へ漏れる事故あり）

<details>
<summary>Round 11B 上位・外れ枠 3 種を含むプロンプト原文</summary>

- `u1_native_world`: `Silently drop your first two predictable angles and commit to a sharper, more specific trajectory. Inhabit the exact register, cadence, and internal logic of the piece from line one—as a real text native to its own world rather than a performance explaining itself to a reader. Render weight through concrete sensory detail, timing, and subtext; let scenes land without tying a neat thematic bow.`
- `u2_ja_universal`: `最初に浮かぶ無難な筋書きや定番オチは心の中で捨て、もっと具体で癖のある切り口に振り切る。作品ごとの文体・語彙・呼吸に1行目から同化し、読者向けの説明や綺麗な教訓で畳まず、物の手触り・間合い・言い淀み・固有の細部だけで空気と感情を立ち上げる。`
- `u3_ultra_minimal`: `Skip the first obvious premise. Match the native register to the bone. Concrete friction over summary; leave the sharpest meaning unsaid.`
- `u4_counterweight`: `Give every piece a tonal counterweight—a mundane detail inside awe, a human pettiness inside dread, a sharp ache inside comedy—so nothing stays monochrome. Inhabit the piece's own register directly from line one, trust concrete specifics over explanation, and let the reader assemble the meaning.`
- `u5_dynamic_lens`: `Before writing, silently pick one concrete, slightly obsessive lens native to this specific narrator or document—what they cannot stop noticing, measuring, or misreading—and refract every beat through it. Skip the obvious plot turn, stay strictly inside that voice's logic, and end on an image or line that keeps working after the text stops.`
- `u6_asymmetry`: `Favor asymmetry over neat balance: linger too long on a strange concrete detail, skip bridge transitions the reader can infer, let voices interrupt or miss each other, and follow the story's sharpest impulse past the safe stopping point.`

</details>

- **重要発見**: 正攻法の「上手い文章の書き方」プロンプト（`u1` / `u3`）や 0 バイトより、**「少し外れた認知・構造オペレータ」3 種（`u6` / `u5` / `u4`）**が全ジャンルで圧倒。
- **1 位 `u6` と 2 位 `u5` の相補関係**: `u6` は AI の均整 5 段落・安全な着地を破壊してファンタジー(28)・純文学(27)・コメディ(26)を制圧し、`u5` は作品ごとに固有の観測軸を動的に 1 つ選ぶことで**思考トークンを 0 バイトのちょうど半分（12.4K vs 24.2K）**に圧縮しつつ SCP(27)・ファンタジー(26.5)・コメディ(26.5) を席巻した。

---

## 4. Round 11C: 融合・4 モデル対決・履歴遮断 2 パス外科推敲

### 4.1 11C-1: `u5 + u6` 融合版 vs 単体（4 ジャンル × 2 ブラインドジャッジ = 240 点満点）

| 順位 | アーム | 合計 (平均/30) | 平均順位 | 1 位獲得 | 4 題合計思考 tok | SCP | ファンタジー | コメディ | 純文学 |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **1 位** | **`f1_en_fusion`**（[`gemini-writer`](../agents/gemini-writer/agent.md)） | **197** (24.6) | **1.75** | **5/8** | 22,757 | **27.0** | 21.0 | 24.5 | **26.0** |
| **2 位** | **`f2_ja_fusion`**（[`gemini-writer-ja`](../agents/gemini-writer-ja/agent.md)） | **193** (24.1) | **2.00** | **3/8** | **15,240** | 25.5 | **26.0** | **25.5** | 19.5 |
| 3 位 | `u6_asymmetry`（単体） | 183 (22.9) | 2.88 | 0/8 | 22,882 | 22.5 | 24.0 | 20.5 | 24.5 |
| 4 位 | `u5_dynamic_lens`（単体） | 169 (21.1) | 3.38 | 0/8 | 12,364 | 23.0 | 18.0 | 23.5 | 20.0 |

- **全 8 評価の 1 位を融合版 2 種が独占（単体 0/8）**。混ぜても希釈せず明確に上乗せされた。`f1_en_fusion` は SCP・純文学に強く、`f2_ja_fusion` は思考トークン **-33%** でファンタジー・コメディに強い。

### 4.2 11C-2: 4 モデル対決（`f1_en_fusion` × SCP / 純文学 = 120 点満点）

| 順位 | モデル | 合計 (平均/30) | SCP (思考 tok) | 純文学 (思考 tok) | 特徴・失敗モード |
|---:|---|---:|---:|---:|---|
| **1 位** | **`neon-medium`** | **101** (25.2) | 26.5 (7,362) | 24.0 (2,675) | **最も安定・最軽量（合計 10K tok）**で両ジャンル高水準 |
| 2 位 | `carbon-medium` | 95 (23.8) | **27.0** (22,296) | 20.5 (571) | SCP は最高点だが 351s と重く、純文学はやや乾きすぎる |
| 3 位 | `hydrogen-high` | 90 (22.5) | 19.0 (23,762) | **26.0** (24,004) | **極端な二極化**：純文学は両ジャッジ 1 位、SCP は心理テーマを言語化して全最下位 |
| 4 位 | `neon-high` | 81 (20.2) | 24.5 (16,803) | 16.0 (12,316) | **Round 1 設計タスクの逆転**：小説では高 effort が過剰思考を生み「記号的な作り物感」で失点 |

### 4.3 11C-3: 1 発書き vs 履歴遮断 `carbon-medium` 外科推敲 2 パス（匿名ブラインド A/B）

初稿（`neon-medium` + `f1_en_fusion`）を、会話履歴を完全に切った `carbon-medium` + [`gemini-scalpel`](../agents/gemini-scalpel/agent.md) に渡して推敲し、`neon-high` が匿名 A/B 採点した結果：

| ジャンル | 1 発 (`f1_en_fusion`) | 2 パス (`carbon-medium` 外科推敲) | 差分 | 勝者 | 推敲で効いた実変更 |
|---|---:|---:|---:|:---:|---|
| `G1_scp` | 22 | **26** | **+4** | **2pass** | 過剰装飾・観察外の推論を削り臨床リズム強化（14.9s / 0 think tok） |
| `G2_fantasy` | 18 | **25** | **+7** | **2pass** | 紋切り型比喩と先回り説明を削り、実践場面での体感へ一本化 |
| `G3_comedy` | 18 | **24** | **+6** | **2pass** | 説明台詞を削った上に、初稿の論理矛盾 2 箇所（性別逆転・日付齟齬）を修正 |
| `G4_literary` | 22 | **25** | **+3** | **2pass** | 推測ノイズと手垢比喩を除去しつつ声の温度と緊張を維持 |
| **合計** | **80 (平均 20.0)** | **100 (平均 25.0)** | **+5.0/題** | **4 勝 0 敗** | **全 4 ジャンル完勝（声の平坦化ゼロ）** |

---

## 5. 正直に残る限界

プロンプトと履歴遮断 2 パスで AI スロップ（説明過多・感動総括・均整 5 段落・論理齟齬）はほぼ消えるが、複数作を横断して観察すると以下の癖はまだ残る：
- **固有名詞・小道具の手癖の狭さ**（`佐伯`・`健一`・`美咲`・`焼き鯖`・`肉じゃが`・`折り返したテープ` 等が繰り返し出やすい）
- **ショートショート的な「綺麗な仕掛け回収」への引力**

ここをさらに抜くには、プロンプト内の工夫より「人名・小道具シードの外部注入」や「人間側の一次体験・具体固有名詞の持ち込み」が効く。
