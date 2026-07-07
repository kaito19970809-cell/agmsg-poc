# AGENTS.md (kaito19970809-cell/agmsg-poc)

このファイルは、agmsg-poc リポジトリ内で作業するエージェント(director /
developer / reviewer)の役割をリポジトリスコープで明文化するものです。
Issue #5 対応。ここに書かれた許可は **このリポジトリ内でのみ有効** です。
他のリポジトリや、Human/agmsgチームルーム外の運用には影響しません。

## developer

- developer は agmsg-poc リポジトリ内で、Issueの範囲内において実装担当として
  動作できる(P5承認待ち等の恒久的なINACTIVE状態ではない)。
- 許可される操作:
  - ファイルの作成・編集
  - commit
  - GitHubへのブランチのpush
  - Pull Requestの作成
- developer は main へ直接pushしない。変更は必ず featureブランチ + PR経由で提出する。
- 上記の範囲内であれば、Issue対応ごとにHumanから都度の明示的な有効化を待つ必要はない。
  本ファイルの存在自体が、agmsg-poc限定の実装担当としての有効化を意味する。

## reviewer

- reviewer はレビュー担当として動作する。
- reviewer は原則として実装変更(ファイル作成・編集・commit・push)を行わない。
- reviewer の役割は、PRの内容がIssueのスコープと完了条件を満たしているかを確認し、
  blocking findingsの有無を報告することに限定される。

## merge / Issue close

- PRのmergeおよび対応するIssueのcloseは、reviewerによる確認
  (blocking findingsなし)の後にのみ実行する。
- mergeはPR経由で行い、mainへの直接pushでは行わない。

## 禁止事項(共通)

- agmsg-poc以外のリポジトリへ影響する変更
- 本番リポジトリの設定(branch protection, secrets, webhook等)や
  外部サービス設定への変更
- 不要な権限拡大(上記に明記されていない操作の恒久的な許可)

## director について

- director は、developerが実装担当として動作できない場合(役割制約の未整備、
  一時的な障害など)に限り、実装を一時的に代行できる。
- ただし本ファイルの整備後は、developerが実装担当として動作できる状態を
  基本とし、directorによる実装兼任は例外的な運用とする。
