# 運用セット

正本はこのディレクトリへ集約する。strict・autonomousの各フォルダにconfig.toml.template（Codex）、claude-settings.json.template（Claude Code）、policy.md、commonにworkflow.mdを置く。

Codex・Claude Codeの権限テンプレートは書式が異なるため、片方から自動変換しない。秘密ファイル・環境変数の拒否が両者で一致することを単体テストで確認する。保護対象を変える場合は両方を同時に更新する。

## 選択と適用

親管理フォルダで実行する。既定は確認のみ。未選択時はstrict、以後は.project-policy.tomlに保存した選択を自動使用する。

```sh
python3 scripts/setup-project.py --policy autonomous
python3 scripts/setup-project.py --policy autonomous --apply
```

設定は.codex/config.tomlと.claude/settings.json、方針は.codex/guides/project-policy.md、共通手順は.codex/guides/project-workflow.mdへコピー生成する。Markdownも生成対象であり、テンプレートの直接参照にはしない。

Claude Codeは.claude/settings.jsonをサンドボックス内から書き込めない保護対象として扱う。--applyは利用者が実行するか、承認を得てサンドボックス外で実行する。

## 案件固有の設定

--preserve-configを選んだ場合、.codex/config.tomlと.claude/settings.jsonはどちらも手動管理とし、テンプレートの更新は手で反映する。Claude Codeの拒否（deny）はどの設定階層でも優先され、.claude/settings.local.jsonの許可では打ち消せない。保護対象内の例外は、.claude/settings.json内で否定パターン（例：`Edit(!/_shared/common/data-seiri/**)`）として書く。拒否と衝突しない個人用の読み取り許可は.claude/settings.local.json（Git管理外）に置く。

## Claude Codeの権限モード

厳格版はCodexの`default_subagent_model`に合わせ、`CLAUDE_CODE_SUBAGENT_MODEL`でサブエージェントの既定モデルをSonnetにする。組み込みのExploreはこの指定より自身のモデル設定が優先されるため、`.claude/agents/explore.md`で上書きする（Git管理・方針によらず共通）。

自動承認（auto）はプロジェクト設定では有効にならない。厳格運用ではアプリの権限モードを「手動」、自律運用では「自動」を選ぶ。全プロジェクトに及ぶため、~/.claude/settings.jsonには書かない。

## 製品側

製品のAGENTS.mdへ.codex/guides/project-policy.mdの参照を追加し、承認・Git操作・委任にその方針を適用する。未生成時は従来の厳格運用を維持する。仕様・掲載内容・検証規約は維持する。

```sh
python3 scripts/setup-project.py --worktree git-worktree/docs-example --apply
```

製品側では選択方針と共通手順を.codex/guides/project-policy.mdへコピー生成する。新規worktreeもAGENTS.mdが対応済みなら共通作成スクリプトが自動適用する。生成物はGit管理外。

## 更新と保護

引数なしで前回の選択に基づく更新予定を確認し、--applyで適用する。--policy strictで厳格版へ戻せる。生成物の独自編集を検出した場合は全体を事前停止し、強制上書きしない。既存設定・リンク先も保護する。

自律版はローカルコミットまで委任するが、push・PR・rebase・統合・削除・公開等は明示依頼を必要とする。厳格版は共通Gitガイドの承認範囲に従う。環境ファイル保護は両版で共通。exp作成時は親featを明示する。

適用後は新しいCodexチャット・Claude Codeセッションで権限を確認する。現在のチャットや管理者の制約は変更されない。

```sh
python3 -m unittest discover -s scripts/tests -v
```

## 共通の入口

AGENTS.mdとCLAUDE.mdは固定の共有ファイルとして管理し、テンプレート化・生成を行わない。CLAUDE.mdはAGENTS.mdを読み込む。AGENTS.mdは生成した方針・作業手順を参照し、厳格版・自律版の違いは参照先だけで切り替える。入口へ選択方針名を埋め込まない。

生成物はconfig.toml、settings.json、方針・手順のMarkdown、選択と生成履歴のみ。製品側の固有規約も保持する。

## GitHub CLIの認証と参照操作

`~/.config/gh`の直接読み取り拒否を維持する。Codexは`.codex/rules/github.rules`でPR・Issueのview/listをサンドボックス外実行の承認対象とし、Claudeは同じ4コマンドだけをsandbox.excludedCommandsへ登録してpermissions.askを適用する。gh全体は許可しない。auth token/statusはトークン出力を防ぐため禁止する。ログインは利用者が通常のターミナルで行う。

例外となったghプロセス自身は認証情報を使う。コマンド承認は認証情報を完全に隔離する仕組みではない。管理者が例外実行を禁止している場合は適用できない。新しいセッションで、gh pr list等の参照操作と承認経路を確認する。
