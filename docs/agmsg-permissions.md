# agmsg-poc 権限確認の整理

Issue #6 対応。agmsg-poc PoCで、人間がdeveloper / director / reviewerの各タブを
確認しなくても、チームルームだけで作業完了を追える状態に近づけるための整理。

## 背景

PoC-4 / Issue #5 の実行中に、Claude Code (director) 側と Codex (developer) 側の
両方でコマンド実行確認が発生した。原因は種類が異なる。

- Claude Code (director, reviewer): ツール実行時に、許可済みパターンにないコマンドは
  実行前に人間の確認を求める(パーミッションプロンプト)。
- Codex (developer): シェルコマンド自体の承認モードに加えて、セッション開始時に
  提示される AGENTS.md instructions によるロール制約がある。developerは現状
  「REVIEWER」ロールで、実装(ファイル作成/編集/commit/push/PR作成)は
  「P5通過 + Humanによる明示的な有効化」までINACTIVEと案内されている
  (Issue #5 で developer から確認済み、[[issue-5-developer-enable]] 参照)。
  これはコマンド確認とは別軸の制約であり、確認プロンプトを減らしても解消しない。

## Claude Code側: 確認プロンプトが出ている操作の整理

このリポジトリの `.claude/settings.local.json` (gitignore対象、ローカル専用) に
許可済みパターインが蓄積されている。確認時点での内容:

```
Bash(~/.agents/skills/agmsg/scripts/inbox.sh agmsg-poc *)
Bash(gh issue *)
Bash(~/.agents/skills/agmsg/scripts/team.sh agmsg-poc *)
Bash(~/.agents/skills/agmsg/scripts/send.sh agmsg-poc *)
Bash(~/.agents/skills/agmsg/scripts/history.sh agmsg-poc *)
Bash(gh pr *)
Bash(git fetch *)
Bash(git checkout *)
Bash(git pull *)
Bash(git branch *)
Bash(git add *)
Bash(git commit *)
Bash(git push *)
Read(...) 各種
```

これらはIssue #1 / #3 の作業中に確認が出た都度、その場で許可されてきたものである。

一方、読み取り専用コマンドである `git status` / `git log` / `git diff` は
上記リストに含まれておらず、実行のたびに確認が発生していた。これらは
リポジトリ状態を変更しない操作であるため、確認を省いても安全性への影響がない。

## 読み取り系コマンドの確認削減

今回、以下の読み取り専用パターンを `.claude/settings.local.json` に追加した。

- `Bash(git status)`
- `Bash(git log *)`
- `Bash(git diff *)`

これらはリポジトリの変更を伴わない照会コマンドのみを対象とする。

## git / gh の変更系操作について

`git push` / `gh pr *` / `gh issue *` は Issue #1 対応時点で既に許可済みだが、
これは「コマンド名の確認を省略してよい」という意味であり、以下の運用ルールは
確認プロンプトの有無にかかわらず適用され続ける。

- main への直接pushは行わない(featureブランチ + PR経由のみ)
- PRのmergeは、reviewerによるblocking findingsなしの確認後にのみ実行する
- Issueのcloseは、対応するPRのmerge後(またはPR本文の`Closes #N`による自動close)にのみ行う
- force push / `git reset --hard` / ブランチの強制削除など、破壊的操作は
  都度人間へ報告し、確認プロンプトを恒久的に免除しない

これらは今回、確認プロンプトの許可対象を広げなかった項目である
(不要な権限拡大を避けるため)。

## agmsg-poc限定の運用ルール(まとめ)

1. 読み取り専用のgit操作 (`status` / `log` / `diff`) は確認なしで実行してよい
2. ブランチ作成・commit・push・PR作成・PRやIssueの参照は、agmsg-poc限定で
   確認なしで実行してよい(既存許可を維持)
3. PRのmerge・Issueのcloseは、reviewerのレビュー結果(blocking findingsなし)を
   確認した後に実行する。実行自体は許可済み操作の範囲内だが、実行前提条件を
   省略しない
4. mainへの直接push、force系の破壊的操作、本番リポジトリの設定変更
   (branch protection, secrets等) は、今回のPoC範囲では確認省略の対象にしない
5. developerの実装ロール有効化 (Issue #5) は本Issueのスコープ外。
   developerのロール制約はコマンド確認とは別軸のため、[[issue-5-developer-enable]]
   で別途対応する

## 今後の課題

- developer (Codex) 側の承認モード・ロール制約の扱いは Issue #5 の結論待ち
- `.claude/settings.local.json` はローカル専用でありPRの差分に含まれないため、
  他のエージェント/開発者環境で同じ確認削減を再現するには、この docs を参照して
  各自の環境で同様のエントリを追加する必要がある
