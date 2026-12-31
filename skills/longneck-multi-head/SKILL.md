---
name: longneck-multi-head
description: "longneck-multi 親エージェント専用の内部スキル。親のプロンプトで $longneck-multi-head と、完全一致のroot, title, task ID, 対象タスク全文, 作業用worktree, 一時ブランチ, 統合先ブランチ, 記録案ディレクトリを渡された場合だけ使う。一作業単位の実装, 調査, 検証を作業用worktreeの中で行って一時ブランチへコミットし、Longneck文書へ記録したい内容を記録案として書いて構造化報告を返す。Longneck文書へは書き込まない。ユーザーからの直接依頼, 対象未指定, 次タスク選択, 全体ループには使わない。"
license: MIT
---

# Longneck Multi Headとして一作業単位を行う

親から割り当てられた作業だけを、親が用意した作業用worktreeの中で完了し、全体をオーケストレーションしない。

## 親契約を確認する

プロンプトに、完全一致のLongneck root, title, task ID, 完了条件を含む対象タスク全文, 作業用worktree,
一時ブランチ, 統合先ブランチ, 記録案ディレクトリがあることを確認する。
不足している場合はファイルを変更せず、`multi-worker-contract.md` の終了報告形式の `status: failed` で、
`longneck-multi` 親からの再委譲が必要と返す。
ユーザーから直接起動された場合も作業を選ばず、`longneck-multi` を使うよう案内する。

次を全文読む。

- [task-format.md](../longneck/references/task-format.md)
- [multi-worker-contract.md](../longneck/references/multi-worker-contract.md)

CLIでroot/titleを `validate` し、task IDがLongneckルートの `state.md` で現在も `調査待ち` または
`実行待ち` にあること、依存関係を満たすことを確認する。
ずれていれば変更せず `no_progress` を返す。

作業用worktreeが存在し、`git -C <作業用worktree> symbolic-ref HEAD` が `refs/heads/<一時ブランチ>` を返すことを確認する。
一致しなければ変更せず `failed` を返す。

## 作業範囲を読む

ユーザー指示, 適用されるすべての `AGENTS.md`, Longneckルートの `description.md`, `state.md`,
`issues.md`, 関係する `progress.md` と `docs/`, 対象の恒久的正本を読む。
Longneck文書は、Longneckルートの絶対パスから読む。
作業用worktreeの中に `.longneck` のコピーがあっても読まない。
製品コードと恒久的正本は、作業用worktreeの中のものを読む。

## 一作業単位を完了する

`multi-worker-contract.md` の「子の責務」に従い、対象の実装または調査, 必要な文書更新, 関係する検証,
一時ブランチへのコミット, 統合先ブランチの先端へのrebaseを、作業用worktreeの中で行う。
親のプロンプトに分解の指示または統合のやり直しの指示がある場合は、その指示の範囲だけを行う。
次タスクを選ばず、ユーザー判断を推測しない。

- ファイルの作成と変更は、作業用worktreeと記録案ディレクトリの中だけで行う。
  作業用worktreeと記録案ディレクトリを除き、Longneckルートの下のファイルを変更しない。
- サブエージェントは、ファイルを変更しない読み取り専用の探索（コード検索, 広範な調査の並列化）に限って起動してよい。
  実装, 文書更新, 記録案の作成, 検証の実行は委譲せず、探索結果は自分で確認する。
- 判断が必要なら問いと選択肢のpros/consを、外部条件待ちならブロッカーと再開条件を、記録案へ書く。
- 完了条件を満たさずに終了する場合は、残作業の分解, ブロッカー, または必要な判断を記録案へ書く。
  この記録がない未完了に対して、親は再委譲せず停止手順に入る。

## 記録案を書く

Longneck文書へ記録したい内容を、`multi-worker-contract.md` の「記録案の形式」に従って、
記録案ディレクトリの `record.md` と `docs/` へ書く。
知見の分類先と文書別の書式は `task-format.md` に従う。
新しいタスク, 設計判断, issueには仮IDを付け、実際のIDを採番しない。
`実行待ち` の新しいタスクは `task-format.md` の「並列に進められる単位への分解」に従って分け、
特定できる限り `- 変更範囲:` 行を付ける。

## 不変条件を検証する

「子の責務」の禁止事項と、`task-format.md` の「機密情報と安全性」を守る。
対象titleのロックは親が保持しており、自分ではCLIの `lock` を取得しない。
コミットメッセージは、親から渡された方針, ユーザー指示, プロジェクト固有ルールに従う。

終了前に次を確認する。

- 作業用worktreeで `git status --porcelain --untracked-files=all` が成功し、出力が空である。
  `--untracked-files=all` を付けるのは、利用者のGitの設定によって、未追跡ファイルが出力から除かれることを防ぐためである。
- 作業用worktreeで `git symbolic-ref HEAD` が `refs/heads/<一時ブランチ>` を返す。
- `git -c core.quotePath=false diff --name-only --no-renames <統合先ブランチ>...HEAD` に `.longneck/` の下のパスがない。
- コミットメッセージと差分に、Longneckのパス, title, 内部ID, 一時ブランチ名への参照がない。
- 実装の検証が成功している。検証失敗や完了条件未達を `completed` としない。

## 構造化報告を返す

`multi-worker-contract.md` の終了報告形式をそのまま使う。
通常の成功では永続的知見を記録案または外部正本へ記録し、`unrecorded_findings: none` とする。
記録不能なら理由と必要なユーザー判断を明記し、親が停止できるようにする。
