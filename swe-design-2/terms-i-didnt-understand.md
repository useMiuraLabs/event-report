# わからなかった言葉

---

## 1. ハーネスエンジニアリング（Harness Engineering）

### 一言でいうと

**AIエージェントが正しく動ける「環境」を設計する技術。**

### 背景

2026年に入り「AIの性能差を生んでいるのはモデルそのものではなく、モデルを包む周辺インフラだ」という認識が広まった。OpenAI が公開したレポートでは、3人のエンジニアが5ヶ月で約100万行・1,500PR をマージし、手作業比で約10倍の開発速度を達成したと報告されている。その鍵は「モデルの賢さ」ではなく「モデルが迷わず動ける環境整備」だった。

### 核心

Phil Schmid のアナロジーがわかりやすい。

> モデルは **CPU**、ハーネスは **OS**。

具体的には以下のような設計が含まれる。

- **リポジトリの構造化** ── エージェントが迷わないディレクトリ設計・命名規則
- **コンテキストの地図** ── CLAUDE.md / AGENTS.md などエージェント向けのドキュメント整備
- **ガードレール** ── Lintルール、テスト、CIパイプラインによる自動検証
- **フィードバックループ** ── エージェントの出力を自動で評価し再試行させる仕組み

モデルの能力向上を待つよりも、**環境設計に投資したほうが即効性がある**というのが実務上の教訓。

### 参考

- [OpenAI - Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
- [Martin Fowler - Harness Engineering](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)
- [SmartScope - What Is Harness Engineering](https://smartscope.blog/en/blog/harness-engineering-overview/)

---

## 2. Claude Code と "On the Loop"

### 一言でいうと

**エンジニアの立ち位置が「コードを書く人」から「AIを監視・介入する人」へ変わった。**

### 背景

Claude Code の開発者 Boris Cherny は「2025年11月以降、自分では1行もコードを手動で編集していない」と発言し話題になった。GitHubコミットの約4%が Claude Code 経由という調査もある。

### "On the Loop" とは

AIとの関わり方には段階がある。

| 段階 | 人間の役割 | 状態 |
|------|----------|------|
| **In the Loop** | 1つ1つの操作を人間が承認 | 従来型 |
| **On the Loop** | 自律動作を監視し、必要時に介入 | **← 今ここ** |
| **Out of the Loop** | 結果だけ確認、完全自律 | 未来 |

Claude Code を使った並列開発では、複数のエージェントが同時にタスクを進め、エンジニアは「レビュワー兼オーケストレーター」として振る舞う。コードを書く速度ではなく、**正しい指示を出し・正しく検証する能力**が問われる時代になった。

### 参考

- [AI駆動開発の本音 〜Claude Code並列開発で見えたエンジニアの新しい役割〜](https://speakerdeck.com/hisuzuya/aiqu-dong-kai-fa-noben-yin-claude-codebing-lie-kai-fa-dejian-etaenzinianoxin-siiyi-ge)
- [Bloomberg - Claude Code and the Great Productivity Panic of 2026](https://www.bloomberg.com/news/articles/2026-02-26/ai-coding-agents-like-claude-code-are-fueling-a-productivity-panic-in-tech)
- [AIがコードを書く時代、エンジニアに求められる4つの役割](https://atmarkit.itmedia.co.jp/ait/articles/2601/06/news007.html)

---

## 3. 仕様駆動開発（Spec-Driven Development / SDD）

### 一言でいうと

**「コードより先に仕様を書く。仕様が唯一の正（Single Source of Truth）」という開発手法。**

### 背景

AI がコードを爆速で生成できるようになった結果、逆説的に**「何を作るか」の定義**がボトルネックになった。曖昧な指示 → AI が推測で実装 → 意図と違う → やり直し、というループを断ち切るために、「まず仕様を書き、それに基づいてコード・テスト・ドキュメントを生成する」という流れが注目されている。

### 仕組み

```
仕様書（Markdown / YAML）
    ↓ AI が解釈
コード生成 → テスト生成 → ドキュメント生成
    ↓ 差分があれば
仕様書を更新（Living Document）
```

仕様書は静的なドキュメントではなく、プロジェクトと一緒に更新され続ける**「生きたドキュメント」**として扱う。

### ツール・エコシステム

- **GitHub Spec Kit** ── GitHub公式のオープンソースツールキット
- **AWS Kiro** ── AI対話で仕様を作成・更新できるIDE（2025年発表）
- **cc-sdd** ── 日本語仕様記述に対応したOSSツール

2026年3月には日経BPから『仕様駆動開発 実践入門』が出版予定。

### 参考

- [仕様駆動開発（Spec-driven development）とは？](https://atmarkit.itmedia.co.jp/ait/articles/2510/07/news022.html)
- [GitHub Spec Kitで始める仕様駆動開発](https://blog.serverworks.co.jp/github-spec-kit-guide)
- [仕様書がコードを生む時代 - Algomatic Tech Blog](https://tech.algomatic.jp/entry/2025/09/22/143931)

---

## 4. ラルフループ（Ralph Wiggum Loop）

### 一言でいうと

**「愚直にループを回し続ければ、AIは最終的にタスクを完了する」という開発手法。**

### 背景

名前の由来はシンプソンズのキャラクター、ラルフ・ウィガム。「I'm in danger」のミームで知られる彼のように、**素朴な粘り強さが洗練された複雑さに勝つ**というのがこのアプローチの哲学。Geoffrey Huntley が提唱し、2026年初頭に爆発的に広まった。

### 仕組み

```
while (タスク未完了) {
    1. PRD / 仕様をプロンプトとして渡す
    2. AIエージェントがコード生成・修正
    3. テスト実行で進捗を検証
    4. 失敗したら差分をコンテキストに含めて再試行
}
```

ポイントは、進捗が**LLMのコンテキストウィンドウではなく、ファイルとgit履歴に蓄積**されること。各イテレーションでエージェントは自分の出力を見て、間違いに向き合い、成功するまで試行を続ける。

### 向いているケース

- 再現可能なテストケースがあるバグ修正
- 明確なゴール状態があるフレームワーク移行
- 進捗が計測可能なテストカバレッジ拡充
- 詳細な仕様書に裏打ちされたグリーンフィールド開発

### 注意点

コードは「動く」が、**構造的な一貫性に欠ける**傾向がある。アーキテクチャが「意図的な設計」ではなく「エージェントが解にたどり着いた経路」を反映してしまうため、リファクタリングとの併用が推奨される。

### 参考

- [GitHub - snarktank/ralph](https://github.com/snarktank/ralph)
- [2026 - The year of the Ralph Loop Agent](https://dev.to/alexandergekov/2026-the-year-of-the-ralph-loop-agent-1gkj)
- [Ralph Wiggum AI Agents: The Coding Loop of 2026](https://www.leanware.co/insights/ralph-wiggum-ai-coding)
- [寝ている間にAIがコードを書いてくれるralph loopを簡単に試せるようにした](https://zenn.dev/syuya2036/articles/ralph-agent-loop)

---

## これらのキーワードの関係性

これらの概念は独立しているようで、実は一つの大きな流れの中にある。

```
仕様駆動開発（SDD）で「何を作るか」を定義
        ↓
ハーネスエンジニアリングで「AIが動ける環境」を整備
        ↓
ラルフループで「自律的にタスクを完了」させる
        ↓
エンジニアは On the Loop で「監視・介入・検証」に専念
```

2026年のエンジニアに求められているのは、もはや「コードを速く書く力」ではなく、**「AIに正しく仕事をさせる力」**── 仕様定義力・環境設計力・検証力 ── だということが、これらのキーワードから浮かび上がってくる。
