# SWEDesign 2月イベント 調査レポート

> 調査日: 2026-03-03

---

## 登壇者・関係者

### ビーグル (Beagle)

- フリーランスのフルスタックエンジニア
- [Zenn](https://zenn.dev/beagle) で Claude Code や Vibe Coding に関する記事を執筆
- 代表記事: [Claude Code on the webを触ってみた](https://zenn.dev/beagle/articles/bc6ef88dd68615)
- 本人曰く「当時書いた内容はもう変わっている、反省」とのこと
- claude.md を init で作るという提案をしていたが、現在は init 自体が削除済み

### サージカルシックス

- [Algomatic](https://algomatic.jp/) 所属エンジニア
- Algomatic は DMMグループから独立した生成AI企業。受託と自社R&Dを展開
- 専門: コンテキスト設計、ハーネスエンジニアリング
- 参考: [AIエージェントを支える技術: コンテキストエンジニアリングの現在地](https://tech.algomatic.jp/entry/2025/10/15/172110)
- 参考: [コンテキストエンジニアリングの歴史](https://tech.algomatic.jp/entry/2026/01/28/190559)

### ryopipi (ryoppippi)

- [ccusage](https://github.com/ryoppippi/ccusage) の作者
- ccusage: Claude Code/Codex CLI の使用量をローカル JSONL から分析する CLI ツール
  - プライバシーファースト(ゼロアップロード)
  - `npx ccusage@latest` で実行可能
  - [公式サイト](https://ccusage.com/) / [npm](https://www.npmjs.com/package/ccusage)
- ガードレール関連の活動でも知られる

### ボリス (Boris Tane)

- [Cloudflare](https://www.cloudflare.com/) 所属
- Baselime(サーバーレス可観測性プラットフォーム)の創業者。Cloudflare に買収後、同社で活動
- [ブログ: How I Use Claude Code](https://boristane.com/blog/how-i-use-claude-code/)
- AIにコードを書かせる前に必ずアーキテクチャプランをレビュー・承認するワークフローを提唱
- Research → Planning → Annotation → Boring Implementation の流れ

---

## トピック詳細

---

### 1. 直近3ヶ月のアップデート: Skills のセキュリティ

#### OpenClaw → ClawHub

- メモの「openCraw => CrawHub」は **OpenClaw → ClawHub** のこと
- [ClawHub](https://github.com/openclaw/clawhub) は OpenClaw の公開スキルレジストリ
- 2026年2月時点で **13,729個** のコミュニティスキルをホスト
- ベクトル検索(embeddings)による検索、CLI でのインストール・バージョン管理が可能
- npm で install する人も増加
- 参考: [awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills)

#### セキュリティの実態

- [Snyk 調査](https://qiita.com/pythonista0328/items/2fecac6aa11577657370): **無料スキルの約3つに1つにセキュリティ問題**
- スキル公開に必要なのは1週間以上の GitHub アカウントだけ
- コードレビュー・セキュリティ審査・署名機構が存在しない
- Skills からのプロンプトインジェクション攻撃が増加中

#### 重大な脆弱性

- **CVE-2025-59536 / CVE-2026-21852**: [Check Point Research の報告](https://rocket-boys.co.jp/security-measures-lab/claude-code-config-flaw-rce-api-key-theft-cve-2025-59536-cve-2026-21852/)
- 不審なリポジトリをクローンするだけで RCE(任意コマンド実行)や API キー窃取が可能に
- [Anthropic の対応: Claude Code Security](https://uravation.com/media/claude-code-security/) — 本番コードから高深刻度の脆弱性を500件以上発見

#### 教訓

- 野良スキルは本当に気をつける
- Vercel の Next.js skills も含め、中身を確認すべき
- 参考: [CLAUDE.mdのセキュリティ設計](https://qiita.com/pythonista0328/items/595b4998faede905dd6c)

---

### 2. ハーネスエンジニアリング

#### 概念

AIエージェントが正しく動ける環境(ハーネス)を設計すること。モデルはCPU、ハーネスはOSのような関係。

- [npaka: ハーネスエンジニアリング解説](https://note.com/npaka/n/nb4c5488e82fd)
- [SmartScope: What Is Harness Engineering](https://smartscope.blog/en/blog/harness-engineering-overview/)
- [AIエージェントの性能差のキー](https://note.com/timakin/n/nc85957a9f710)

#### 5つの教訓

1. **環境設計 > モデル能力** — 進捗が遅い原因はAIではなく環境の未整備
2. **コンテキストは希少資源** — プログレッシブに読み込む
3. **人間がステアリング、エージェントが実行**
4. **AIに自己レビューループを実装させる**
5. **ドキュメントをコードの一部として扱う**

#### イベントでの議論ポイント

- 並列性が高まった(git worktree 等)
- 長時間回す運用が増えた
- モデルの高速化(GPT-5.3, Opus fast)
- 人間の負荷は増えたが AI の自律性が上がった
- いかに最短で目的地に行けるかが重要
- ガードレールの重要性が増大
- 参考: [Claude Code を10並列で回す事例](https://note.com/jujunjun110/n/n66306cab294a)

---

### 3. GPT-5.3 と Opus fast

#### GPT-5 / GPT-5.3-Codex

- **GPT-5**: 2025年8月7日リリース ([公式](https://openai.com/index/introducing-gpt-5/))
- **GPT-5.3-Codex**: [2026年2月2日リリース](https://openai.com/index/introducing-gpt-5-3-codex/)
  - GPT-5.2-Codex のコーディング性能 + GPT-5.2 の推論能力を統合
  - 25%高速化
  - 最も強力なエージェント型コーディングモデル

#### Claude Opus 4.5 / 4.6

- **Opus 4.5**: 価格が Opus 4.1 の約1/3($5/M入力, $25/M出力)
- **Opus 4.6 Fast モード**: [解説](https://claudefa.st/blog/guide/performance/fast-mode)
  - 同じモデルを高速サービングパスで提供、**約2.5倍の速度**
  - Anthropic 内部調査: 半数が **生産性100%以上向上**、平均 **220%改善**
- 「Opus が出たからコードを見る人がかなり減った」= この劇的な性能向上を指す
- 参考: [Opus 4.6 動作速度の評判調査](https://zenn.dev/rhythmcan/articles/4f424c9a054f23)

---

### 4. CLAUDE.md のベストプラクティス

#### 核心: 少ない方がいい

- [公式ベストプラクティス](https://code.claude.com/docs/ja/best-practices)
- 各行について「これを削除すると Claude が間違いを犯すか？」→ No なら削除
- **300行以内** が最大目安。SaaS レベルでも **100行程度** で収まる
- LLM が安定して扱えるルール数には限界がある
- 参考: [CLAUDE.md運用の7つの原則](https://zenn.dev/imohuke/articles/claude-code-best-practices-2026)

#### 書くべきもの / 書かなくていいもの

| 書くべき | 書かなくていい |
|---------|-------------|
| 社内政治・意思決定の背景(WHY) | ディレクトリ構造の説明(読めばわかる) |
| プロジェクト固有の制約・ルール | 一般的なベストプラクティス(Claude は知っている) |
| テスト・ビルド・デプロイのコマンド | ライブラリの使い方(ドキュメントがある) |
| 過去に失敗したアプローチ | コードベースから読み取れる情報 |

#### init の削除

- 以前は `claude init` で CLAUDE.md を自動生成できた
- 自動生成は冗長でノイズが多くなるため削除された
- 手動で意図的に書く方が品質が高い

#### 派閥

- **書かない派**: 「docs 見てね」だけ。コンテキスト設計で代替
- **最小限派**: sub ディレクトリには「この skills 読め」程度
- **コード内コメント派**: ソースコードのコメントとして書く方が効果的

#### コメントの書き方

- **関数の中に**コメントを書く（外だと Claude が読まない時がある）
- ファイル名に意図を込める（Claude が見つけやすいように）
- 「LLM にとって気持ちいいのは人間にも気持ちいい」

---

### 5. 仕様駆動開発 (Spec-Driven Development)

#### 12月 vs 現在の変化

| 観点 | 2024年12月 | 2026年現在 |
|------|-----------|-----------|
| モデル | 弱い(Sonnet 4.0) | 強い、コモディティ化 |
| 仕様の役割 | ハーネス・ガードレール | 意思決定の記録・方向性 |
| 仕様の詳細度 | 極めて詳細に | WHY と WHAT に集中 |
| HOW | 仕様で規定 | モデルに委ねる |

- 弱いモデルのハーネス強化のための仕様駆動 → モデル強化によりコモディティ化
- plan mode を精密にして一発で終わらせるのが現代の spec driving
- 参考: [Algomatic: 仕様書がコードを生む時代](https://tech.algomatic.jp/entry/2025/09/22/143931)
- 参考: [Spec Kit](https://azukiazusa.dev/blog/spec-driven-development-with-spec-kit/)

#### ラルフループ

仕様 → ストーリー選択 → 長時間実行を繰り返すサイクル:

1. 仕様を決める(md 等)
2. ストーリーを選択する
3. 長時間バックグラウンド実行
4. 結果を仕様にフィードバック → 1に戻る

#### plan.md の運用

- plan.md が数千行あっても、コンテキスト圧縮後に「true(正)」として参照される
- plan.md は「人間が考えた compact」
- plan を何回も作る → レビュー → 一気に実装
- **プロンプトエンジニアリングを人間が諦めて LLM にやらせるのが plan mode**

#### 中間ファイルレビュー

- 最近はコードよりも中間ファイル(plan, spec)のレビューに集中
- 別の LLM を呼び出してレビューすることもある

---

### 6. 評価駆動開発 (Eval-Driven Development)

#### 概要

- [Vercel: Eval-Driven Development](https://vercel.com/blog/eval-driven-development-build-better-ai-faster)
- コードベースのグレーディング + 人間のフィードバック + LLM ベースの評価を組み合わせる
- [Test-Driven Agent Development](https://fireworks.ai/blog/test-driven-agent-development)

#### フィードバックループを閉じる

- OpenClaw の Peter のブログで提唱
- 評価がないとフィードバックループが閉じられない
- よくあるのは Unit test を書いておく(md で書いてあってもいい)
- TDD 的だが、LLM は「揺らぎがあるもの」(フロントエンド等)が得意
- 仕様がないもの、答えがないものは本当に難しい

#### 言語化の重要性

- 制約条件を言語化して sub agent に評価させる
- 「そこはまだ人間の介在余地があるところ」
- どういう評価をするべきかの設計自体が価値

---

### 7. ボリス (Boris Tane) の開発手法

- Cloudflare 所属 (Baselime 買収後)
- [ブログ](https://boristane.com/blog/how-i-use-claude-code/)で Claude Code のワークフローを公開
- SWE サイクルを回す手法を提唱

#### コンテキストをクリアしない手法

- 実装時にコンテキストをクリアしない
- 圧縮されるよりも一貫した方がいいという説
- その前に plan を何回もやる → そのあと一気にやる

#### なぜ一気にやるのか

- plan.md が数千行あっても、コンテキスト圧縮後に plan.md が true とされる
- plan.md は人間が考えた compact な情報源
- 圧縮されても plan.md が正として残るから問題ない

---

### 8. Skills の運用と管理

#### プロジェクトごとの Skills

- 1プロジェクトで大量に作る
- **汎用性がないスキルをあえて作る** = プロジェクト完全固有にする
- 書き方・プロジェクトルール込みで特化させる

#### Skills の種類

| カテゴリ | 例 |
|---------|-----|
| リサーチ系 | deep research の再現、ベンチマーク評価 |
| 定型作業 | dev server 起動、コミット作成、PR作成 |
| コード品質 | React の useEffect 撲滅 skills |
| 個人生活 | ニュース収集、アイデンティティ skills、ツイート生成 |
| レビュー系 | 仕様駆動開発の review 自動化 |

#### useEffect 撲滅 skills

- useEffect の上に「ごめんなさい」と書かせる
- React のベストプラクティスを強制する仕組み

#### SaaS is Dead

- ツールが欲しいことを skills でできるようになった
- 専用 SaaS を使わずに skills で代替できるケースが増加

---

### 9. MCP vs CLI vs Skills の使い分け

#### 比較表

| 手段 | 適したケース | 注意点 |
|------|------------|--------|
| **MCP** | 認証が必要、dynamic データ、REST API、裏側にビッグデータ、sentry 等 | コンテキスト汚染(5サーバー≒55,000トークン) |
| **CLI** | スピード重視、I/O固定、SQL実行、gh コマンド | 汚染なし、高速 |
| **Skills** | プロジェクト固有の定型作業、お手製のもの | プログレッシブ開示で100+でもOK |

#### MCP の使い方ガイドライン

- **使うべき**: 認証が必要、dynamic データ、REST API パラダイム、sentry 等
- **使うべきでない**: static な情報(shadcn 等)、md で済むもの
- MCPの偉大なところ: 認証と schema の description が required されている点
- 裏側にビッグデータがあるやつはMCP
- ローカル MCP は基本不要

#### CLI の活用

- 出力が決まっているもの
- SQL 叩いてとってくるようなもの
- `gh` は非常に便利
- I/O が決まっているもの

#### Skills + MCP の組み合わせ

- お手製でやりたいもの → Skills
- 面倒なもの → sub agent + MCP
- この分割が重要

#### MCP 否定派 → 肯定派への変化

- プログレッシブに読み込むのが改善された
- 初心者が MCP 入れまくってコンテキストが崩壊するケースは依然ある
- 最近はマシになったが、考えて使うべき
- 参考: [Skills vs Dynamic MCP Loadouts (Armin Ronacher)](https://lucumr.pocoo.org/2025/12/13/skills-vs-mcp/)
- 参考: [The MCP vs CLI Debate Is the Wrong Fight](https://medium.com/@tobias_pfuetze/the-mcp-vs-cli-debate-is-the-wrong-fight-a87f1b4c8006)

---

### 10. 複数エージェント / Codex レビュー

#### Claude Code から他 AI を呼び出す

- Claude Code から Codex CLI / Gemini CLI を並列呼び出し


#### セカンドオピニオン

- Codex で plan の review → md に出力
- その md をリファインするかどうかをさらに review
- 「関所は Codex、Claude Code を Codex に review させる」
- ヒューマンインザループの簡素化

#### 三体合議レビュー

- [AI三体合議コードレビュー](https://qiita.com/hideto/items/eb1480479b7b9c61eead): Claude Code + Codex CLI + Gemini CLI を並列実行して PR をレビュー
- [Claude Code Orchestra](https://zenn.dev/mkj/articles/claude-code-orchestra_20260120)
- 2026年は「マルチエージェントの年」

#### Codex Sparks

- Codex Sparks は速い
- 複数エージェントの活用が主流に
- 去年は Codex vs Claude だったが、今は協調利用

---

### 11. Hooks とガードレール

#### 基本方針

- LLM の自主性を信じたい(LLM性善説)(これはビーグルさんの主観だから注意)
- claude.md + skills でも守らない時に hooks をガードレールとして使う
- 決まりごとを hooks で書きたくないが、最後の砦として使用

#### テスト保護

- [Claude Code の「すぐルール忘れる問題」を Hooks で解決](https://zenn.dev/kazuph/articles/483d6cf5f3798c)
- テストの書き換えを禁止 → 書き換えるなら理由が必要、ユーザーに問い合わせ必須
- 本来は hooks でテストの書き換えを禁止するべき

#### ガードレール設計

- [既存コードを安全に直すためのガードレール7選](https://qiita.com/jin112343/items/91798cd9b061d874339f)
- 変更可能ファイルの限定
- 最大 diff サイズの制限
- 既存の命名・構造の維持
- 確認チェックリスト
- 参考: [Claude Code セキュリティ詳解](https://zenn.dev/mimimi193/articles/claude-code-guardrails-best-practices-20260301)

---

### 12. 組織での Vibe Coding 導入

#### LayerX の事例

- [Claude Max 導入の舞台裏](https://tech.layerx.co.jp/entry/2025/06/05/161631)
- 希望エンジニアに Claude Max アカウントを提供、ヘビーユーザーは1日$200相当
- [AI Coding Meetup](https://tech.layerx.co.jp/entry/2025/06/16/114735) を定期開催して知見共有
- [Claude Agent SDK への移行](https://tech.layerx.co.jp/entry/migrate-to-claude-agent-sdk)
- PM含め全職種が AI エージェントを活用する文化を構築
- オンボーディングが体系的で高く評価されている

#### 組織導入の課題

- team 単位までは導入できるが、全社展開が難しい
- コードの生産性が上がっても利益に直結しない → 目的設定が難しい
- オンボーディングが重要
- 簡単に引き出せるセット(テンプレート等)を貯めていくのがいい
- お題を決めてやると面白い
- ベストプラクティス探しはみんな同じ課題

---

## 参考リンク一覧

### 公式ドキュメント

- [Claude Code ベストプラクティス](https://code.claude.com/docs/ja/best-practices)
- [Claude Code セキュリティ](https://code.claude.com/docs/ja/security)
- [Claude Code Hooks リファレンス](https://code.claude.com/docs/ja/hooks)
- [GPT-5.3-Codex 公式](https://openai.com/index/introducing-gpt-5-3-codex/)

### ブログ・記事

- [Boris Tane: How I Use Claude Code](https://boristane.com/blog/how-i-use-claude-code/)
- [Algomatic: 仕様書がコードを生む時代](https://tech.algomatic.jp/entry/2025/09/22/143931)
- [Vercel: Eval-Driven Development](https://vercel.com/blog/eval-driven-development-build-better-ai-faster)
- [Armin Ronacher: Skills vs Dynamic MCP Loadouts](https://lucumr.pocoo.org/2025/12/13/skills-vs-mcp/)
- [npaka: ハーネスエンジニアリング](https://note.com/npaka/n/nb4c5488e82fd)

### ツール

- [ccusage (GitHub)](https://github.com/ryoppippi/ccusage)
- [ClawHub (GitHub)](https://github.com/openclaw/clawhub)
- [Spec Kit](https://azukiazusa.dev/blog/spec-driven-development-with-spec-kit/)

### セキュリティ

- [Snyk: 無料Skills の3つに1つにセキュリティ問題](https://qiita.com/pythonista0328/items/2fecac6aa11577657370)
- [CVE-2025-59536 / CVE-2026-21852](https://rocket-boys.co.jp/security-measures-lab/claude-code-config-flaw-rce-api-key-theft-cve-2025-59536-cve-2026-21852/)
