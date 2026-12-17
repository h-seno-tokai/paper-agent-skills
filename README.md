# paper-agent-skills

論文調査・arXiv ソース取得・LaTeX 全文和訳・初学者向け要約・対話型注記を AI エージェント（**Claude Code / Antigravity / Gemini CLI / Codex**）で一貫実行するための Agent Skills リポジトリです。

## 収録スキル

| スキル名 | パス | できること |
|---|---|---|
| **`paper-pipeline`** | `.agents/skills/paper-pipeline/` | URL リスト・論文タイトル一覧・トピック調査から arXiv の TeX ソースを検索・取得し、`papers/` に整理して展開。日本語プリアンブル整備・全文和訳 PDF（`*_ja.pdf`）・初学者向け要約 PDF（`要約.pdf`）を作成。 |
| **`paper-annotate`** | `.agents/skills/paper-annotate/` | 和訳済み TeX（`*_ja.tex`）をユーザーと一緒に読み、**質問されたことだけに**短く正確に回答。依頼された箇所だけ赤字注記（`\note{}`）とハイライト（`\hl{}` / `\hlp{}`）を別ファイル（`*_ja_note.tex`）に記録して再コンパイル。 |

---

## 使い方（2パターン）

### パターン A：このリポジトリを論文調査の作業場として使う

```bash
git clone https://github.com/h-seno-tokai/paper-agent-skills.git
cd paper-agent-skills
```

- **Antigravity / Codex / Gemini CLI**：`.agents/skills/` を自動で認識するため、そのまま使えます。
- **Claude Code**：`.claude/skills/` へコピーしてから起動してください。
  ```bash
  mkdir -p .claude/skills
  cp -r .agents/skills/* .claude/skills/
  ```
- 取得した論文ソース・和訳 PDF・要約 PDF はデフォルトで `papers/` 配下に保存されます（`.gitignore` 済みなのでローカルに安心して貯められます）。

### パターン B：自分の既存プロジェクトやグローバル環境にスキルだけ入れる

#### コマンドで導入（`npx skills`）

```bash
npx skills add h-seno-tokai/paper-agent-skills
```

#### 手動コピー

`.agents/skills/paper-pipeline` と `.agents/skills/paper-annotate` を、お使いのツールのスキル配置先へコピーしてください。

| ツール | プロジェクト単位 | グローバル（全プロジェクト共通） |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Antigravity | `.agents/skills/` | `~/.gemini/config/skills/` |
| Gemini CLI | `.agents/skills/` または `.gemini/skills/` | `~/.agents/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |

---

## 依頼の例

### 1. URL リストやテキストファイルからまとめて和訳・要約
> `reading_list.txt` にある論文を arXiv から取ってきて、和訳と要約を作って

### 2. メールや学会リスト（タイトル＋著者のみ）をそのまま貼る
> 以下の論文を arXiv で探して `papers/` に保存して、和訳 PDF を作って
> （メール本文や Open Access ページのコピペをそのまま貼る）

### 3. 先行研究の検索からローカル保存まで
> 〇〇に関する主要な先行研究を 5 本調べて、`papers/topic_name/` にソースを取ってきて要約を作って

### 4. 和訳だけ / 要約だけ
> `papers/01_Example_2501.00001` の要約 PDF だけ作って
> https://arxiv.org/abs/2501.00001 を和訳だけして

### 5. 和訳 PDF を読みながら質問・注記（`paper-annotate`）
> `papers/01_Example_2501.00001/main_ja.tex` を一緒に読みたい。注記の準備をして
> （準備完了後、疑問点を質問し、残したい箇所だけ「この段落の末尾に〇〇と注記して」「この文をハイライトして」と指示）

---

## 前提環境（LaTeX など）

和訳 PDF・要約 PDF・注記 PDF のコンパイルには以下が必要です。

- **LuaLaTeX**（TeX Live 推奨：`lualatex`, `bibtex` / `biber`）
- **日本語フォント**（`HaranoAji` または `Noto Serif CJK JP`）＋欧文フォント（`TeX Gyre`）
- **基本 CLI**：`curl`, `tar`, `perl`, `python3`
- **Ghostscript**（`gs`：生成した PDF を画像化して目視確認するために使用）

未導入の場合は、まず AI エージェントに以下のように依頼して環境を整えてください。

> このマシンで LuaLaTeX と日本語フォント（HaranoAji または Noto Serif CJK JP）、Ghostscript を使えるようにインストールして確認して

---

## ディレクトリ構成

```text
.
├── README.md
├── AGENTS.md
├── .gitignore
├── papers/
│   └── .gitkeep
└── .agents/
    └── skills/
        ├── paper-pipeline/
        │   ├── SKILL.md
        │   └── references/
        │       ├── lualatex-pitfalls.md
        │       ├── translation-rules.md
        │       └── summary-guide.md
        └── paper-annotate/
            └── SKILL.md
```
