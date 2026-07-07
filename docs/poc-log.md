# agmsg PoC ログ

agmsg Windowsアプリで、director / developer / reviewer の連携により、
チームルームだけを見ていれば作業が完了する流れを検証した記録。

## PoC-1: director / developer / reviewer の疎通確認

director・developer・reviewerの各エージェントがagmsg上でメッセージを送受信できることを確認した。
directorが依頼を出し、developerとreviewerがそれぞれ応答する疎通経路が機能することを確認済み。

## PoC-2: Issue起点でREADME.mdを更新し、PRを作成

Issue #1を起点に、以下の流れを確認した。

- directorがdeveloperへREADME.md更新を依頼
- developerがREADME.mdを更新し、ブランチを作成してcommit
- GitHubへpushし、Pull Requestを作成
- reviewerがPRを確認し、ブロッキング事項なしと報告

## PoC-3: PR merge と Issue close まで完了

reviewer確認後、以下を完了した。

- PR #2をmerge(squash merge、mainへfast-forward)
- Issue #1をclose
- directorがチームルームへ最終報告

## 今後の課題

- 人間が各エージェントタブを確認しなくても進む運用に近づける
- developer(codex)は現状レビュー専任の制約があり、実装Issue対応にはhuman明示の有効化が必要。
  実装担当が不在の場合の代替フロー(director兼任など)を運用として整理する
- push / merge / close などのリスクを伴う操作をどこまで自動で進めてよいか、承認ルールを明確にする
