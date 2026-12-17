---
name: paper-pipeline
description: >-
  Search papers on arXiv from URLs, title lists, emails, or topic queries;
  download and extract LaTeX source archives into papers/ with clean naming;
  generate full Japanese LaTeX translations (*_ja.pdf) using LuaLaTeX; and
  optionally build beginner-friendly Japanese summary PDFs (要約.pdf). Use when
  the user asks to collect, download, translate, or summarize academic papers
  or survey related work locally.
---

# Paper Pipeline Skill（論文検索・取得・和訳・要約）

さまざまな形式で与えられた論文（URL リスト、タイトル・著者だけのメモ、先行研究調査の依頼、既存のローカル論文ディレクトリ）から、arXiv の LaTeX ソースを取得・整理して `papers/` に蓄積し、**全文和訳 PDF（`*_ja.pdf`）**および**初学者向け要約 PDF（`要約.pdf`）**を一貫して作成するスキル。

> **独立実行の原則**：ユーザーの依頼が「取得だけ」「和訳だけ」「要約だけ」「全部」のどれかを最初に判断し、必要なステップだけを実行する。プリアンブル修正・コンパイル・エラー修復までエージェントが一貫して完遂する。

---

## リファレンス（必要なフェーズで読み込む）

- [lualatex-pitfalls.md](./references/lualatex-pitfalls.md) — 日本語プリアンブル定義、LuaLaTeX 非互換の回避集（`luatex85`・`\mc`衝突・`\mathbf{\greek}`・`minted`等）、`\macro日本語` の `{}` 修正。**和訳・コンパイル時に必読。**
- [translation-rules.md](./references/translation-rules.md) — 和訳対象/非対象、文体、専門用語併記、並列和訳の分割方針、チェックリスト。**和訳時に必読。**
- [summary-guide.md](./references/summary-guide.md) — 初学者向け要約資料（`要約.tex` → `要約.pdf`）の構成・実験設定カード・図の扱い・目視確認。**要約作成時に必読。**

---

## Step 0：前提ツール確認

作業開始時に必要なコマンドとフォントの有無を確認する。

```bash
which lualatex bibtex biber tar curl perl python3 gs
luaotfload-tool --find="HaranoAjiMincho" || luaotfload-tool --find="Noto Serif CJK JP"
kpsewhich texgyretermes-regular.otf
```

- `lualatex` や日本語フォントが未導入の場合、ユーザーへ確認のうえインストールするか、環境構築コマンドを案内する。
- HaranoAji が無い場合は `Noto Serif CJK JP` 等の利用可能な日本語フォントに差し替える。

---

## Step 1：入力の解決と arXiv ID の特定

以下のどの入力形式にも対応する。

| 入力パターン | 解決方法 |
|---|---|
| **arXiv URL / ID**（単体またはテキストファイル） | `arxiv.org/(abs\|pdf\|e-print)/<ID>` から `<ID>` を抽出（末尾の `vN` は除去）。 |
| **タイトル・著者だけのメモ／メール貼付**（学会リスト等） | 論文タイトルで arXiv API（下記）または Web 検索を行い、著者・タイトルが一致する arXiv ID を特定する。 |
| **先行研究・トピック調査の依頼**（「〇〇の先行研究を調べて」） | arXiv API / Semantic Scholar API / Web 検索で主要論文をリストアップし、arXiv 版があるものを取得対象にする。本数が多い場合は対象リストを提示して確認してから大量和訳に進む。 |
| **既存のローカル論文ディレクトリ** | Step 1〜2 を飛ばして Step 3 以降へ進む。 |

### arXiv API によるタイトル検索の例

```bash
python3 -c '
import urllib.request, urllib.parse, xml.etree.ElementTree as ET
q = urllib.parse.quote("ti:\"論文タイトル\"")
url = f"https://export.arxiv.org/api/query?search_query={q}&max_results=3"
xml = urllib.request.urlopen(url).read()
ns = {"a": "http://www.w3.org/2005/Atom"}
for e in ET.fromstring(xml).findall("a:entry", ns):
    print(e.find("a:id", ns).text, "|", " ".join(e.find("a:title", ns).text.split()))
'
```

- **arXiv にソースが存在しない論文**（OpenReview / 学会 Open Access の PDF のみ等）は、LaTeX 和訳の対象外としてスキップし、完了報告に理由付きで明記する（PDF 自体の取得・参照を求められた場合のみ別途対応）。

---

## Step 2：保存先の決定・重複確認・ソース取得・展開

### 保存先と命名規則

- **デフォルト保存先**：リポジトリ直下の `papers/`（トピック単位でまとめる依頼なら `papers/<topic>/`、ユーザー指定パスがあればそちらを優先）。
- **重複チェック（必須）**：ダウンロード前に `papers/` 配下を探索し、`*_<arXivID>` に一致するディレクトリが既にあれば**再ダウンロードせず既存ディレクトリを再利用**する。
- **命名規則**：
  ```text
  <2桁連番>_<短縮名>_<arXiv ID>
  ```
  - **連番**：対象ディレクトリ内の既存最大番号の次から 2 桁ゼロ埋め（`01`, `02`, …）。取得できた論文のみ採番する。
  - **短縮名**：論文の手法名・略称（ハイフン可、例：`SwitchTransformer`, `ViLa-MIL`, `2DMamba`）。手法名が無ければタイトル由来の PascalCase。空白・スラッシュは使わない。
  - **arXiv ID**：`vN` なし（例：`2502.14143`）。
  - 同名のアーカイブ（`<NAME>.tar.gz`）も保存しておく。

### 取得・展開コマンド

```bash
ROOT="<保存先ディレクトリ>"   # デフォルト: ./papers
mkdir -p "$ROOT" && cd "$ROOT"

ID="2502.14143"
NAME="01_MultiAgentRisks_${ID}"
curl -sL -A "Mozilla/5.0" -o "${NAME}.tar.gz" "https://arxiv.org/e-print/${ID}" \
  -w "HTTP %{http_code} size=%{size_download}\n"
file "${NAME}.tar.gz"
mkdir -p "${NAME}"
tar -xzf "${NAME}.tar.gz" -C "${NAME}"
```

- まれに単一 `.tex` の gzip 圧縮や無圧縮 `.tar`、あるいは PDF のみ（ソース非公開）が返る。`file` の出力を確認し、gzip 単体なら `gunzip -c "${NAME}.tar.gz" > "${NAME}/main.tex"`、PDF ならソース非公開としてスキップする。
- 複数本連続取得する場合は arXiv への負荷配慮としてリクエスト間に 1〜3 秒あける。

### メイン・サブ `.tex` の特定

```bash
find "$NAME" -name "*.tex" | sort
grep -lE '\\documentclass' "$NAME"/*.tex "$NAME"/**/*.tex 2>/dev/null
grep -nE '\\(input|include)\{' "$NAME/<main>.tex"
find "$NAME" -name "*.bbl" -o -name "*.bib"
```

---

## Step 3：原本ベースライン確認 → `_ja` 複製・プリアンブル整備

詳細は必ず [references/lualatex-pitfalls.md](./references/lualatex-pitfalls.md) を参照する。

1. **原本ベースライン確認**：和訳前に原本 `<main>.tex` がそのままコンパイルできるか確認し、図欠落やパッケージ不足を切り分ける。
2. **`_ja.tex` の複製**（**原本は絶対に編集しない**）：
   - メインファイルおよび翻訳対象サブファイルを `元名_ja.tex` として複製する。
   - マクロ定義専用ファイル（`math_commands.tex` 等）は原則複製不要（ただし `minted` の `frozencache` 解除が必要な場合のみ `_ja` 複製する）。
   - `.bbl` が同梱されている場合は `<main>.bbl` を `<main>_ja.bbl` に複製する。
3. **日本語プリアンブル挿入・競合解消**：
   - `\begin{document}` の**直前**をアンカーにして日本語プリアンブルを挿入する（`%%%%` 等のコメント行をアンカーにしない）。
   - `times`・`inputenc`・`fontenc`・`\pdfoutput=1` などの競合と LuaLaTeX 非互換（`luatex85`, `\mc`/`\gt`, `\mathbf{\greek}`, `\fnum@figure` 等）を解消する。
   - メインおよびサブファイル内の `\input{...}` 参照を `_ja` 版へ張り替える。
4. **骨組みコンパイル**：英語のまま `<main>_ja.tex` を `lualatex` でコンパイルし、プリアンブル・フォント設定が通ることを先に確認する。

---

## Step 4：本文の和訳（並列処理推奨）

詳細は必ず [references/translation-rules.md](./references/translation-rules.md) を参照する。

- 複数ファイルに分かれている場合、並列サブエージェントが使える環境では **1 ファイル 1 サブエージェント**で並列に和訳する（**同一ファイルを複数エージェントで同時編集しない**）。
- 単一の長大ファイルは 1 エージェント内で章・節ごとに区切って都度ファイルを書き換える。
- タイトル・著者・所属・参考文献・数式・変数名・`\cite`/`\ref`/`\label`・マクロは原文保持。本文・要旨・見出し・キャプション・脚注を自然な「である」調で和訳する。
- 引数なしマクロの直後に日本語を直付けしない（`\macro{}日本語` にする）。

---

## Step 5：`{}` 一括修正・コンパイル検証・目視確認

1. **マクロ＋日本語の `{}` 一括修正**（LuaLaTeX 特有の未定義制御綴エラー防止）：
   ```bash
   files=$(find "$ROOT/$NAME" -name "*_ja.tex")
   perl -CSD -i -pe 's/(\\[a-zA-Z]+)(?=[^\x00-\x7F])/$1\{\}/g' $files
   grep -oP '\\[a-zA-Z]+(?=[^\x00-\x7F])' $files | sort | uniq -c   # 0件を確認
   ```
2. **コンパイル**（`minted` 使用論文は毎回 `-shell-escape` を付与）：
   ```bash
   cd "$ROOT/$NAME"
   lualatex -interaction=nonstopmode <main>_ja.tex
   # .bib のみの場合は: bibtex <main>_ja (または biber <main>_ja)
   lualatex -interaction=nonstopmode <main>_ja.tex
   lualatex -interaction=nonstopmode <main>_ja.tex
   ```
3. **ログ検証**：
   ```bash
   grep -nE "^! " <main>_ja.log               # 0件が目標
   grep -c "Missing character" <main>_ja.log  # 0 が目標
   grep -oE "Output written on .*\([0-9]+ pages" <main>_ja.log
   ```
   エラーや文字欠落が残る場合は [references/lualatex-pitfalls.md](./references/lualatex-pitfalls.md) を参照して解消するまで修正・再コンパイルを繰り返す。
4. **目視確認**：`gs` で先頭ページ・末尾付近を PNG 化し、画像として開いて豆腐（□）・レイアウト崩れ・未訳の取り残しがないか確認する。
   ```bash
   gs -q -dSAFER -dBATCH -dNOPAUSE -sDEVICE=png16m -r90 -dFirstPage=1 -dLastPage=1 \
      -sOutputFile=/tmp/check_p1.png <main>_ja.pdf
   ```

---

## Step 6：初学者向け要約資料（`要約.pdf`）の作成（依頼された場合）

詳細は必ず [references/summary-guide.md](./references/summary-guide.md) を参照する。

- 出力先：各論文ディレクトリの直下（`<ROOT>/<NAME>/要約.tex` と `要約.pdf`）。原論文の図は相対パスでそのまま `\includegraphics` 参照する。
- 和訳版 `_ja.tex` が無くても、英語原本から独立して作成できる。
- ページ数上限はユーザー指定がある場合のみ守る（指定が無ければ分かりやすさ優先）。
- コンパイル後に `gs` で全ページを PNG 化して目視確認し、図・TikZ ラベルの重なりやレイアウト崩れを直してから完了とする。

---

## Step 7：完了報告

以下を簡潔に報告する：

- 保存先ディレクトリと採用した命名（`NN_<短縮名>_<arXivID>`）の一覧
- 生成した `*_ja.pdf` および `要約.pdf` のパス・ページ数・エラー 0 件であること
- スキップした論文（ソース非公開等）とその理由
- 既存ディレクトリを再利用した論文があればその旨
- 論文の定式化と公開実装に差分が見つかった場合はその要点（要約作成時）
