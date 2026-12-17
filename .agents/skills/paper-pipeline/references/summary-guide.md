# 初学者向け論文要約資料（`要約.pdf`）作成ガイド

論文の LaTeX ソースが入ったディレクトリを受け取り、**その分野に不慣れな学生（学部〜修士1年レベル）でも論文を読むための具体的な足場を得られる要約 PDF** を作成するための手順。

---

## 1. 方針と出力仕様

### 出力ファイル（論文ソースディレクトリの直下に生成）
- `要約.tex`：要約資料の LaTeX ソース
- `要約.pdf`：LuaLaTeX でコンパイル済みの PDF
- 原論文の図は**論文ソース内の画像をそのまま相対パスで `\includegraphics` 参照**する（コピーや変換はしない）。

### 設計原則
- **ゴール**：「この論文が何を示したか」「モデルに何が入って何が出るのか」「どんな実験設定で測ったか」を具体的に理解させる。
- **ページ数上限**：ユーザーから指定があったときだけ守る。指定が無いなら分かりやすさを優先し、ページ数を減らすために内容・図・式を削らない。
- **入れない要素**：
  - 過度な煽り文句や著者経歴の深掘りブロックは入れない。タイトル欄に原題・日本語訳・会議名/年・arXiv ID を簡潔に示すだけでよい。
  - 「読みどころガイド」「独立した用語集」「手法の分類表」は入れない（用語は出た場所で説明する）。

---

## 2. 論文の読み方（必要箇所に絞る）

まずメイン `.tex`（`_ja` ではない原本）の構造と図表を一覧化する。

```bash
MAIN=$(grep -l '\\begin{document}' *.tex | grep -v '_ja' | head -1)
grep -n '\\title\|\\author\|\\begin{abstract}\|\\section\|\\subsection' "$MAIN"
grep -n '\\begin{figure\|\\begin{table\|includegraphics\|\\caption\|\\label{fig\|\\label{tab' "$MAIN"
```

以下の順で読む（関連研究の網羅的な列挙や長大な証明付録は飛ばしてよい）：

1. **`\title`, `\author`, Abstract**：主張の核。
2. **Introduction の冒頭と貢献（Contributions）**：課題設定と要約の背骨。
3. **Figure 1 などの代表図・キャプション**：目玉図の候補。
4. **手法セクションの中心となる式と構造**：主張が凝縮された 1〜2 本の式。
5. **実験セクションと付録のハイパーパラメータ表**：下の「実験設定カード」を埋めるため。
6. **Discussion / Limitations / Conclusions**：著者自身が挙げた含意と限界。

### 公開実装の確認（リンクがある場合）
論文中に GitHub 等の公式実装リンクがあれば、可能なら実装も確認する。論文の定式化と実装で設定（層正規化・残差接続・位置埋め込み方式・隠れ次元など）が食い違うことが多いため、確認できた事実だけを本文に反映する（**確認の経路やコードの変数名・ファイル名は本文に書かない**）。

---

## 3. 実験設定カード（主要実験ごとに特定する）

曖昧な記述は読者の疑問を生むため、主要な実験ごとに次を具体的に特定して書く：

| 項目 | 押さえる内容 |
|---|---|
| **モデル** | 層数・ヘッド数・埋め込み次元・語彙サイズ・文脈長などの実数値 |
| **データ** | 1 サンプルが何か。可能なら**実際の入出力例を 1 本**添える |
| **評価指標の定義** | 全要素一致か要素単位か、分母は何か |
| **出発点** | 事前学習済みモデルからか、ランダム初期化からか |
| **学習対象** | どのパラメータを動かすか |

- **実験設定が切り替わる箇所では必ず明示する**（例：「ここからは別のモデル設定（40 層）の話になる」）。
- **精度が 100% でない場合は、論文が述べている理由**（採点基準・表現力・最適化など）を添える。

---

## 4. `要約.tex` の構成と執筆ルール

### 構成テンプレート

```text
[1ページ目]
 ├ タイトル（英語原題 + 日本語訳 + 会議名/年 + arXiv ID）
 ├ 目玉図（原論文の代表図をページ幅いっぱい）+ 「ここを見る」の一文
 ├ 1. この論文が何を示したか（実験設定つき。核心の式もここ）
 └ 2. 仕組み・何が起きているのか（式の意味・必要に応じて小図）

[2ページ目以降]
 ├ アーキテクチャ／処理フロー図（入力から出力まで具体値で追える図）
 ├ 3. 主要な実験結果（原論文の図・表を引用）
 └ 4. 含意・限界・未解決点
```

### プリアンブル雛形

```latex
\documentclass[a4paper,10pt,twocolumn]{article}
\usepackage[margin=15mm,top=12mm,bottom=13mm]{geometry}
\usepackage{luatexja}
\usepackage{luatexja-fontspec}
\setmainfont{TeX Gyre Termes}
\setsansfont{TeX Gyre Heros}
\setmonofont{TeX Gyre Cursor}
\setmainjfont[UprightFont=*-Regular,BoldFont=*-Bold]{HaranoAjiMincho}
\setsansjfont[UprightFont=*-Medium,BoldFont=*-Bold]{HaranoAjiGothic}
\usepackage{amsmath}
\usepackage{amssymb}
\usepackage{bm}
\usepackage{graphicx}
\usepackage{xcolor}
\usepackage{tcolorbox}
\usepackage{array}
\usepackage{booktabs}
\usepackage{enumitem}
\usepackage[font=small,labelfont=bf]{caption}
\usepackage{titlesec}
\usepackage{tikz}
\usetikzlibrary{arrows.meta,positioning,calc,decorations.pathreplacing}
\usepackage{flushend}
\renewcommand{\figurename}{図}
\renewcommand{\tablename}{表}
```

- `inputenc` / `fontenc` は書かない。日本語の `p{}` 列には `>{\raggedright\arraybackslash}` を付ける。
- HaranoAji が無い環境では `Noto Serif CJK JP` / `Noto Sans CJK JP` に差し替える。

### 文章・用語・数式・出典のルール

- **文体**：常体（「である」調）、句読点は全角「，．」。
- **具体性と簡潔さ**：
  - 根拠のない評価語（「重要である」「不可欠である」「今後の発展が期待される」等）は数字や事実が伴わない限り書かない。
  - 「〜と考えられる」「可能性がある」の多用を避け、論文が示した事実は断定形で書く。
  - 三点並列や「単に〜ではなく」型のテンプレ表現を避け、文の長さに緩急をつける。
- **用語と記号は初出のその場で説明する**：
  - 専門語は初出時に「日本語訳（English）」で併記し、既知扱いして飛ばさない。
  - $L$, $H$, $d_e$ のような 1 文字記号は初出で意味を日本語で添える。
- **数式**：核心の主張は式で示し、直後に「この式のどこを見るか」を 1 文添える。
- **出典の分離（最重要）**：
  - 論文に書かれていることだけを書く。推測や補足を混ぜない（どうしても入れる場合は論文の主張と明確に分ける）。
  - 小規模実験（玩具モデル）から一般論へ広がる箇所は、実験規模を 1 文で明記する。
  - コードの変数名・関数名・ファイル名（`model.py`, `forward` 等）は本文や図に入れない。
  - 置いた図表はすべて本文から `\ref` で参照する。

---

## 5. 図の配置と TikZ の注意点

- **1 ページ目の目玉図**：2 段組で `figure*[t]` を使うと 2 ページ目先頭に押し出されやすい。`\twocolumn[...]` の引数の中に `center` で直接置き、`\captionof{figure}{...}` を使う。直下に「どこを見ればいいか」の一文を添える。
- **アーキテクチャ／処理フロー図（TikZ）**：
  - 一般的な模式図ではなく、**その論文が実際に走らせた設定値**（層数・次元・具体トークン例）で入力から出力までを段階番号つきで描く。
  - 学習時と推論時を 1 枚に混ぜない（片方に統一し、もう片方はキャプションで補足）。
  - 矢印ラベルが線と重なる場合は `fill=white` でマスクする。
- **キャプションに書くこと**：どのモデル設定か・計算のどの時点の量か・軸や対象位置の意味。
- 図が本文から遠く飛んだら `\begin{figure*}` の宣言位置をソース内で前に動かす。

---

## 6. コンパイルと目視確認（必須）

```bash
cd "<論文ディレクトリ>"
perl -CSD -i -pe 's/(\\[a-zA-Z]+)(?=[^\x00-\x7F])/$1\{\}/g' 要約.tex
lualatex -interaction=nonstopmode 要約.tex
lualatex -interaction=nonstopmode 要約.tex
grep -nE "^! " 要約.log
grep -c "Missing character" 要約.log
grep -oE "Output written on .*\([0-9]+ pages" 要約.log
gs -q -dSAFER -dNOPAUSE -dBATCH -sDEVICE=png16m -r95 -sOutputFile=/tmp/summary_p%d.png 要約.pdf
```

生成した PNG を画像として開き、以下を確認する（TikZ 図は必要に応じて拡大切り出しで確認）：

- [ ] 文字化け（□）が無い
- [ ] 目玉図が 1 ページ目に収まっている
- [ ] 図・表が段からはみ出したり、TikZ ラベル同士が重なったりしていない
- [ ] すべての記号・用語が初出で説明され、コード識別子が混入していない
- [ ] 論文の主張と独自解釈が混ざっていない

崩れがあれば修正して再コンパイルし、再度画像で確認してから完了とする。
