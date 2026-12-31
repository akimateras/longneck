---
name: longneck-multi
description: "既存のLongneckタスク（.longneck/TITLE/）を、複数の子エージェントで並列に進める親オーケストレーター。互いに干渉しない実行可能なタスクを、タスクごとのGit worktreeで別々の子へ同時に委譲し、子が終了するたびに成果を1件ずつ統合しながら、完了するか、残件が判断待ち, ブロック中（とその解消を待つ依存タスク）だけになるか、進捗が得られなくなるまで進める。ユーザーが $longneck-multi を指定した場合や、Longneckタスクの並列での継続, 再開, 残件消化を依頼した場合に使う。Gitリポジトリでだけ使え、開始時に追跡ファイルの未コミット変更がないことと、子によるローカルコミットを前提とする。並列の指定がない継続, 再開には longneck を使う。Longneck形式でない STATE / PROGRESS には使わず、状態確認, 新規作成, 定義改訂, 形式修復, 永続化, スリム化, 削除は各専用スキルに委ねる。"
license: MIT
---

# Longneckを並列に進める

選択したLongneckタスクの全体管理, 複数の子への同時委譲, 成果の統合, 終了判定を行う。
親自身は一作業単位の実装担当にならない。
`.longneck/<title>/` へ書き込むのは親だけであり、子は作業用worktreeの中で作業して記録案を返す。

## 必須契約を読む

作業前に次をすべて読む。

- [task-format.md](../longneck/references/task-format.md): ルート, 文書形式, 分類, 変更範囲, 不変条件
- [operations.md](../longneck/references/operations.md): スリム化の運用, Git管理の中立性, 同時変更の検出と排他
- [targeting.md](../longneck/references/targeting.md): ルートとtitleの共通確定手順
- [orchestration.md](../longneck/references/orchestration.md): 対象の選択, ロック, 待機, 終了判定の共通部分
- [worker-contract.md](../longneck/references/worker-contract.md): 子のモデルの決め方, ユーザー判断とブロッカー解除
- [multi-orchestration.md](../longneck/references/multi-orchestration.md): 前提条件, タスクの選択, 統合, 停止
- [multi-worker-contract.md](../longneck/references/multi-worker-contract.md): 並列の親子の作業契約, 記録案, 照合

スキル群の構成と一括配置の前提は [suite.md](../longneck/references/suite.md) に定める。
資源の不足を疑う場合に参照すればよい。
同梱CLI `../longneck/scripts/longneckctl.py` を、ルート特定, 一覧, 検証, fingerprint, ロック,
作業用worktreeの作成と除去, タスク完了の反映に使う。
参照文書, 同梱CLI, または依存する `longneck-multi-head` スキルが見つからない場合は、独自契約で代用せず停止する。

## 契約を実行する

[multi-orchestration.md](../longneck/references/multi-orchestration.md) の契約を、対象の選択から最終報告まで、そのまま実行する。
同契約が適用を指示する [orchestration.md](../longneck/references/orchestration.md) の節は、そのまま実行する。

- 同時実行数は、`multi-orchestration.md` の「同時実行数と配置先」に従って決める。
- 前提条件を満たさない場合は、何も変更せずに停止し、`longneck` で進められることを伝える。
  前提条件を満たすために、ユーザーの未コミット変更のコミット, 退避, 破棄を行わない。
- 以前の実行が残した作業用worktreeは、統合しない。ユーザーの承認なしに破棄しない。
- 子への委譲, 記録案の反映, 照合, 無進捗の扱いは
  [multi-worker-contract.md](../longneck/references/multi-worker-contract.md) に従う。
- 子の成果は、fast-forwardだけで統合先ブランチへ取り込む。
  リモートリポジトリに影響する操作を行わない。
- ロックの競合、または自分の管理編集に帰属しない基準fingerprintとの不一致（第三者による同時変更）を
  検出した場合は、対象を変更せずに停止する。
  自分の編集後は基準を取り直し、正当な変更を同時変更と誤認しない。
