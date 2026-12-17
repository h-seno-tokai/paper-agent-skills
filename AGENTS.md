# Workspace Guidelines

このリポジトリは論文調査・和訳・要約・読解注記のためのワークスペースです。

- **論文のデフォルト保存先**: `papers/`（トピック別フォルダが指定された場合は `papers/<topic>/`）。すでに同じ arXiv ID のディレクトリが存在する場合は再ダウンロードせずローカルを再利用する。
- **収録スキル**:
  - `.agents/skills/paper-pipeline/SKILL.md`: 論文検索・arXiv ソース取得・`_ja.tex` 和訳・初学者向け `要約.pdf` の作成。
  - `.agents/skills/paper-annotate/SKILL.md`: 和訳済み論文の対話型読解サポート・赤字注記・ハイライト。
- **原本保護**: 英語版の `.tex` ファイル（`_ja` なし）および和訳版の `_ja.tex`（注記作業時）は直接編集せず、必ず複製側を編集する。
