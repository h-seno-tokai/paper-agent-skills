# LuaLaTeX 日本語化プリアンブル & 非互換対策集

arXiv の英語 LaTeX ソース（多くは pdfLaTeX 前提）を LuaLaTeX で日本語コンパイルする際に発生する既知の非互換と対処手順。

---

## 1. 標準の日本語対応プリアンブル

メインの `*_ja.tex` において、**`\begin{document}` の直前**に以下を挿入する。

```latex
%%%%% 日本語対応プリアンブル（和訳版）%%%%%
\usepackage{luatexja}
\ltjsetparameter{jacharrange={-2}}
\usepackage{luatexja-fontspec}
\setmainfont{TeX Gyre Termes}
\setsansfont{TeX Gyre Heros}
\setmonofont{TeX Gyre Cursor}
\setmainjfont[UprightFont=*-Regular,BoldFont=*-Bold]{HaranoAjiMincho}
\setsansjfont[UprightFont=*-Medium,BoldFont=*-Bold]{HaranoAjiGothic}
\usepackage{indentfirst}
\setlength{\parindent}{10pt}
\setlength{\parskip}{10pt}
\renewcommand{\baselinestretch}{1.3}
\renewcommand{\figurename}{図}
\renewcommand{\tablename}{表}
\makeatletter
\@ifundefined{fnum@figure}{}{\def\fnum@figure{図\thefigure}}
\@ifundefined{fnum@table}{}{\def\fnum@table{表\thetable}}
\makeatother
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
```

- `book` クラス等でレイアウトが大きく崩れる場合は `indentfirst` / `parskip` / `baselinestretch` を省いてよい。
- HaranoAji が未導入の環境では `HaranoAjiMincho` / `HaranoAjiGothic` を `Noto Serif CJK JP` / `Noto Sans CJK JP` 等のシステムフォントに差し替える。

---

## 2. 既存プリアンブルとの競合解消（`_ja` 側のみ変更）

原本は触らず、`_ja` 側で以下をコメントアウト／除去する：

- **`times`（3パターンすべて潰す）**：
  1. `\usepackage{times}`
  2. `\usepackage{iclr2020_conference,times}` のように複数パッケージ列挙に混ざっている `times`
  3. `\usepackage[...,times,...]{...}` のオプション指定
- **`inputenc` / `fontenc`**：`\usepackage[utf8]{inputenc}`・`\usepackage[T1]{fontenc}` は LuaLaTeX では不要・競合源。
- **既存の日本語パッケージ・`\setmainfont`**：`CJK` / `xeCJK` 等があればコメントアウトし、本プリアンブルを優先する。
- **`\pdfoutput=1`**：行頭インデント付きも含めて（`^[ \t]*\\pdfoutput`）コメントアウトする。

---

## 3. LuaLaTeX 化で頻発する非互換（実測ベース）

和訳前の「骨組みコンパイル」段階で以下をすべて潰しておく。

### (a) pdfTeX 専用プリミティブ

`\documentclass` より**前**に以下を置くことで、`cvpr.sty` / `llncs.cls` / `icml*.sty` 等の pdfTeX 依存プリミティブを復活させる。

```latex
\RequirePackage{luatex85}
\providecommand{\pdfoptionpdfminorversion}{\pdfminorversion}
```

- **症状**：`! Undefined control sequence.` → `! LaTeX Error: Missing \begin{document}.` が起き、**PDF 1 ページ目が「=1」「=6」だけの空白ページになる**。
- `\ifx\pdfoutput\undefined` 型の分岐は消すと `\pdfpagewidth` 等が壊れるため、消さずに `luatex85` で復活させる。

### (b) `luatexja` による `\mc` / `\gt` の上書き

`luatexja` は `\mc`（明朝）・`\gt`（ゴシック）を和文フォント切替として定義する。論文側が `\mc` を `\mathcal` の短縮等に定義していると数式が全滅する。

- **事前検出**（`_ja` 複製直後に実行）：
  ```bash
  grep -rnE '\\(new|renew|provide)command\s*\{?\\(mc|gt)\b' *.sty *.tex
  ```
- **症状**：`! Missing \endcsname inserted.` ＋ `<to be read again> \@elt`。
- **対処**：日本語プリアンブルの**直後**で論文側の定義を復元する（例：`\def\mc#1{\mathcal{#1}}`）。

### (c) `\mathbf{\ギリシャ文字}` が無言で消える

fontspec で欧文フォントを TeX Gyre Termes に替えると、`\mathbf{\mu}` 等が該当スロットにグリフを持たず**エラーなしで消滅する**。

- **症状（`.log`）**：`Missing character: There is no ^^F (U+0006) in font "...Termes/B..."`。
- **検出**：
  ```bash
  grep -rnoP '\\mathbf\{\\(alpha|beta|gamma|delta|epsilon|zeta|eta|theta|iota|kappa|lambda|mu|nu|xi|pi|rho|sigma|tau|upsilon|phi|chi|psi|omega|Gamma|Delta|Theta|Lambda|Xi|Pi|Sigma|Upsilon|Phi|Psi|Omega)\}' --include='*_ja.tex' .
  ```
- **対処**：`\boldsymbol{\mu}` に置換する（`amsmath` が必要）。
- **位置特定**：通常の `Missing character` には行番号が出ないため、`\begin{document}` 直前に一時的に `\tracinglostchars=3` を置いて原因行を特定する。

### (d) `minted` 使用論文（3 点セット）

1. コンパイルは**毎回** `lualatex -shell-escape` で実行する。
2. `minted` v3 は `pygmentize` ではなく `latexminted` を要求する（未導入なら `pip install latexminted`）。
3. `\usepackage[frozencache,...]{minted}` はキャッシュ不在だと必ず失敗するため、該当マクロファイルの `_ja` 複製を作って `frozencache` を外し、メイン側の `\input` を張り替える。

### (e) クラスによる `Figure`/`Table` ハードコード

`icml*.sty` や `acl*.sty` 等は `\fnum@figure` を直接定義しているため `\renewcommand{\figurename}{図}` が効かない。セクション 1 のプリアンブル末尾にある `\def\fnum@figure{図\thefigure}` / `\def\fnum@table{表\thetable}` で上書きする。

### (f) `\abstractname` と `\theHalgorithm`

- `\renewcommand{\abstractname}{概要}` はクラス未定義だと落ちるため、`\providecommand{\abstractname}{Abstract}` を先に噛ませる。
- 論文側の `\newcommand{\theHalgorithm}` が `hyperref` と衝突する場合は `_ja` 側で `\providecommand` に変える。

---

## 4. 自動挿入・一括置換で壊さないための 2 原則

1. **挿入アンカーは必ず `\begin{document}` にする**。`%%%%...` のようなバナー行をアンカーにすると、論文冒頭のコメント行と誤一致して `\documentclass` より前に挿入されてしまう。
2. **`\makeatletter` / `\makeatother` をファイル全体で無条件削除しない**。論文固有の内部マクロ定義が壊れる。削除が必要な場合は `\documentclass` より前など範囲を厳密に限定する。

和訳前とコンパイル前に、原本と `_ja` の構造量（`\makeatletter` の増分、`&` の数、`\begin`/`\end` の対応、`\label` の集合）に不自然な崩れがないか検算しておくと安全。

---

## 5. マクロ＋日本語の `{}` 一括修正（最重要）

LuaLaTeX では日本語文字の catcode が 11（英字扱い）のため、引数なしマクロの直後に日本語を置くと制御綴が日本語を巻き込む（例：`\dinoの` → 未定義制御綴 `\dinoの`）。

和訳完了後・コンパイル直前に全 `*_ja.tex`（および `要約.tex`）へ以下を実行する：

```bash
files=$(find . -name "*_ja.tex")
perl -CSD -i -pe 's/(\\[a-zA-Z]+)(?=[^\x00-\x7F])/$1\{\}/g' $files
grep -oP '\\[a-zA-Z]+(?=[^\x00-\x7F])' $files | sort | uniq -c   # 0件を確認
```

- `\macro{...}`（引数が `{` で始まるもの）や `\\`・`\%` などの制御記号は対象外なので安全。

---

## 6. エラー早見表

| 症状 | 主な原因 | 対処 |
|---|---|---|
| `! Undefined control sequence.`（直後に日本語） | `\macro日本語` の巻き込み | §5 の `perl` 一括 `{}` 挿入を実行 |
| 参考文献がすべて `[?]` | `_ja.bbl` 未複製 or `bibtex` 未実行 | `.bbl` を `_ja.bbl` に複製、または `bibtex <main>_ja` を実行 |
| `! Package fontspec Error` | HaranoAji / TeX Gyre 未導入 | `Noto Serif CJK JP` 等へ置換 or フォント導入 |
| `! LaTeX Error: Option clash` | `times` / `inputenc` / `fontenc` 残存 | `_ja` 側でコメントアウト |
| `Missing \endcsname inserted.` ＋ `\@elt` | `luatexja` による `\mc` / `\gt` 上書き | プリアンブル後に論文側定義を復元（§3b） |
| `Missing character: ... Termes/B` | `\mathbf{\ギリシャ文字}` | `\boldsymbol` に置換、`\tracinglostchars=3` で特定（§3c） |
| PDF 1 ページ目が「=1」「=6」だけの空白 | pdfTeX プリミティブ不足 | `\RequirePackage{luatex85}` 等を `\documentclass` 前に追加（§3a） |
| `! Missing $ inserted.` | 和訳時の `_`・`&` エスケープ漏れ | `\_`・`\&` に修正 |
| 図番号・参照が `??` のまま | コンパイル回数不足 | `lualatex` を 2〜3 回連続実行 |
