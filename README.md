# paper-skills

学術論文のレビューと英文校正に用いる AI エージェント向け Skill 集。論文プロジェクト単位で導入する。

## Skill

| Skill                                        | 用途                                                 |
| -------------------------------------------- | ---------------------------------------------------- |
| [review-paper](skills/review-paper/SKILL.md) | 研究の位置づけ、方法、結果、考察、論文構成を評価する |
| [polish-en](skills/polish-en/SKILL.md)       | 英文の文法、語法、明瞭性、簡潔性を改善する           |

## 導入

論文リポジトリのルートで次のコマンドを実行する。既に同名のディレクトリが存在する場合は別の配置先を指定する。

```bash
git submodule add https://github.com/sakashita44/paper-skills.git .paper-skills
```

submodule の参照を論文リポジトリでコミットすると、利用する版を固定できる。clone 後に submodule を取得していない場合は `git submodule update --init --recursive` を実行する。

エージェントに利用する Skill の `SKILL.md` を指定して、原稿または対象範囲を渡す。例えば「`.paper-skills/skills/review-paper/SKILL.md` に従って原稿をレビューして」と依頼する。関連ファイルは Skill ディレクトリからの相対パスで参照する。

自動検出を利用する場合は、エージェントのプロジェクト用 Skill 配置先（例: `.agents/skills/`、`.claude/skills/`）に必要な Skill ディレクトリをコピーする。コピー先は生成物として扱い、編集は submodule の取得元で行う。ツールによる自動検出やコピーの同期は本リポジトリでは行わない。

版を更新する場合は submodule の参照を更新し、コピーを利用している場合は再配置する。

## 開発

Skill は各ディレクトリの `SKILL.md` で定義する。論文固有の設定や未公開原稿は利用側で管理する。

開発時の品質検査には uv と pre-commit を使用する。初回にフックを導入する。

```bash
bash scripts/setup.sh
uvx pre-commit run --all-files
```

Skill の実行結果については、利用するエージェントと対象原稿に応じて検証する。投稿先の採否や専門家による評価を保証するものではない。

## ライセンス

[MIT](LICENSE)
