# ローカルの skill 管理

コマンドの詳しい挙動、adapter の違い、lock の互換性を説明します。概要と導入は [README](README.md) を参照してください。

## リポジトリ側の準備

`skillctrl` は Git リポジトリを前提に動作します。`add` と `merge` は、
`.agents/skills` がなければ作成します。カスタマイズの要件は、必要に応じて intent ファイルに保存します。

```
.agents/skills/<name>/                  imported and adapted skills
.agents/skillctrl/intents/<name>.md     what your customization must keep doing
```

native の project lock は root の `skills-lock.json` のままです。通常の登録は
`npx skills` の形式を保ち、別名・統合入力・追加の取得情報は
`.agents/skillctrl/lock.json` に保存します。独自の登録やフィールドを native の
lock に追加しません。native のコマンドは通常の登録を復元・更新でき、native にない
別名と統合の管理には skillctrl を使います。

同じ lock に、upstream 登録と intent の両方を持つ
skill ディレクトリ全体の確認済み hash を保存します。intent のない導入済み skill と
自作 skill は対象外です。取得は受理 hash を更新せず、`check` はローカルの乖離と
対象外の記録の削除待ちを offline で報告します。

既存の native lock は、version・他の provider・未知のフィールドを保持し、登録が
変わらなければ元のバイト列も保持します。追加の情報は対応する native 登録に紐付け、
native 側で独立に編集・削除された場合は古い追加情報を使いません。旧 version 3 と
skillctrl の独自登録も読み、取り込みが成功したときだけ、認識した別名・統合の登録を
専用ファイルへ移します。read-only のコマンドと dry run は移行しません。root の lock が
ない場合に限り、成功した取り込みで旧 `.agents/.skill-lock.json` を root に移します。

独自 lock は version 1 で、取得元対応を `upstreams`、確認済み hash を
`acceptedHashes` に保存します。`add`・`merge`・`update` は取得情報だけを更新し、
`record` は取得をせず確認済み hash だけを更新します。`remove` は対象の登録と hash を削除します。

独自 lock がなければ、旧 `.agents/skillctrl/upstreams.json` と
`.agents/skillctrl/intents/lock.json` を読みます。次の独自 lock 書き込みが成功した時点で
両方を統合して旧ファイルを削除します。新しい内容を受理することはありません。
`check` と dry run は移行しません。統合後は独自 lock を優先し、古いファイルから
削除済みの登録を復活させません。旧 skillctrl は統合した lock を読めないため、
移行後は新しい CLI を使います。
取得元を変更する操作は、repo ごとに1つずつ実行します。`add`・`merge`・`update`・
`remove` や native の登録変更を同時に実行することには対応していません。
取り込みは、並行した変更より前に準備した取得情報で置き換える場合があります。

## 手順

```sh
# Search the public index without installing anything
skillctrl find review --owner owner

# Import a skill
skillctrl add owner/repo:chosen-skill

# Refresh the original without AI or acceptance
skillctrl update chosen-skill

# Save requirements, then edit and verify the skill directly
mkdir -p .agents/skillctrl/intents
cp requirements.md .agents/skillctrl/intents/chosen-skill.md

# Check differences from the accepted hashes
skillctrl check

# Compute and save the hash after verifying a deliberate edit
skillctrl record chosen-skill

# Remove the skill, its saved intent, and registrations
skillctrl remove chosen-skill
```

`owner/repo` と `chosen-skill` は説明用の仮名です。確認した取得元と skill 名に
置き換えてください。意図には、例えば「指示を簡潔にし、コード変更の完了前に
テストを要求する」といった振る舞いを記載します。

取得処理は adapter に委ねます。既定の `skills` は PATH にある安定版の
`skills` 1.x（1.7.0 以上）を再利用します。見つからない、互換性がない、または
版を確認できない場合は `npx --yes --ignore-scripts skills@1.7.0` を呼びます。
skills の個別導入は任意で、npx を使う場合は Node.js と npm が必要です。
skills は Node.js 22.20.0 以上を要求します。`--adapter gh` は `gh skill install` を
呼びます。`--adapter git` で従来の直接 Git 取得も選べます。
`SKILLCTRL_ADAPTER` で既定値を設定でき、明示した flag が優先されます。
`--adapter` の値は `skills`・`gh`・`git` に限定します。無効な flag 値や、実際に
使われる `SKILLCTRL_ADAPTER` の値は、ローカル操作や dry run でも実行前に拒否します。
互換 skills CLI と npx の両方がなければ、導入方法を示してエラーを返します。
npx を使うことは stderr に表示し、固定版を初回に取得する場合があります。
npm cache は一時 staging 外に保持し、明示設定か呼び出し元の ~/.npm を使います。
project の依存や global CLI は導入しません。取得処理が失敗しても npx や別の adapter で再試行しません。
実行環境は対象リポジトリの既存のツール管理方式で管理し、その pin と cooldown を保持します。
skillctrl は版を指定しない npm package を要求しません。
ローカル操作と dry run は skills や npx の解決・実行を行いません。

```sh
skillctrl --adapter skills add owner/repo:chosen-skill
skillctrl --adapter gh add owner/repo:chosen-skill
skillctrl list
skillctrl check chosen-skill
```

| command | 役割 |
| --- | --- |
| `find` / `search` | `skills` / `git` は skills.sh API、`gh` は `gh skill search` で検索。skills 1.7.0 の find には JSON 出力がないため API を使います。 |
| `add` / `install`, `update` | adapter で原本を取得し、skillctrl が検証・取り込み・登録を担当。原本が変わった skill は、手元の skill へ 3-way merge します。AI と受理 hash 更新は行いません。 |
| `list` / `ls` | 手書きを含む project の skill 一覧。 |
| `check` | 手元の受け入れ済み hash の差分だけをオフラインで確認。名前で対象を限定できます。upstream 参照・取り込み・reviewer 実行はしません。 |
| `remove` / `rm` | ローカルの実体・対応する意図ファイル・登録を削除。ネットワークや adapter コマンドは不要。 |
| `merge` | skillctrl 独自の routing skill 作成。intent や AI は不要です。 |
| `record` | 現在の skill ディレクトリから hash を計算し、指定 skill の lock の値を作成・置換します。内容は実行前に確認します。未解決の衝突マーカーが残った skill は拒否します。 |

adapter は一時ディレクトリと一時 home に取得し、project の root にある
`skills-lock.json` の管理場所は変更しません。GitHub CLI が埋め込む追跡 metadata は
SKILL.md に残します。GitHub CLI は一時 home に切り替える前に既存の
認証を解決し、取得プロセスだけに渡します。モデル用の credential は除去します。取得ツール自体は信頼する
実行コマンドとして扱います。探索方法・release/ref の選択・取得ファイルの実行属性は
backend の仕様に従います。切替で原本が変わった場合の調整は直接編集して行います。command adapter が
取得 commit を提供しない場合、存在しない commit を記録しません。
adapter は実行ごとに選びます。探索方法・取得元の解決・実行属性は backend ごとに
異なるため、その違いが重要な場合は明示的に選びます。配布元のこの repo は自身の
統合登録を専用ファイルに保存するため、配布パッケージを native の導入済みの依存として
記録しません。日本語の skill ガイドの metadata は文書として掲載し、導入用の
frontmatter を付けないため、翻訳が配布物として選ばれることを防ぎます。

CI は任意です。通常の CLI には reviewer やモデルの設定は不要です。
エディタや今使っている agent で直接編集し、確認後に record します。

`record NAME` は現在の skill ディレクトリ全体から hash を計算し、
`.agents/skillctrl/lock.json` の `acceptedHashes` にある NAME の値を作成・置換します。
NAME は対象 skill 名で、hash を渡す引数ではありません。同じ内容なら同じ hash になります。
native の登録と原本の追跡情報は更新しません。
本文・upstream 登録・Git の staging は変更せず、reviewer も実行しません。
意図を満たすかの検証は実行前に自分で行います。
`record --dry-run` は操作の概要だけを表示し、hash の計算・比較はしません。差分の確認には `check [NAME...]` を使います。
upstream 登録と intent のある指定 skill の hash だけを更新し、他の対象の hash は保持します。対象外の記録は取り除きます。
引数なしの `record` は対象外の記録の整理だけを行い、内容を受理しません。intent を全部削除した後にも使えます。

`check` は upstream を参照せず、手元の差分だけを `local` に報告します。
skill ディレクトリ全体と受け入れ済み hash の比較であり、意図を満たすかの AI 検証ではありません。
差分があるだけでは異常終了せず、JSON で報告します。名前を省略すると upstream 登録と
intent の両方がある全 skill を比較し、名前を指定するとその範囲に絞ります。
upstream の取得は明示的な `update` で行います。upstream の更新だけでは手元の受理状態は変わりません。
ローカルと自動化で同じコマンドを使います。CI は check の JSON にある `.local.lock_changed`
で失敗を判定し、scheduler は `update` の後に確認・編集・明示的な record を行います。
具体的な手順は [agent workflow のガイド](skills/skillctrl/references/ci.md)を参照してください。

原本を更新するときは、現在のローカル調整を確認してから次を実行します。

```sh
skillctrl update chosen-skill > update.json
jq '.updates' update.json
git diff -- .agents/skills/chosen-skill
# Resolve conflicts and check the upstream change against the saved intent
skillctrl record chosen-skill
git diff -- .agents/skills/chosen-skill .agents/skillctrl/lock.json
```

単体 skill の原本が変わると、update は現在の skill へファイル単位で 3-way merge します。
base は登録済みの `skillFolderHash` で Git object または upstream の履歴から復元します。
upstream が変えていないファイルとローカル専用ファイルは、手元の内容と実行権限を保持します。
同じ箇所のテキスト編集は diff3 マーカーで示します。
`git diff -- .agents/skills/chosen-skill` で適用した変更と衝突を確認し、
`updates[].changes` で upstream のファイル変更を確認します。

update は、変更のあった skill ごとの結果を `updates` に出力します。

```json
{"repo": "/path/to/repo", "skills": ["chosen-skill"], "updates": [{
  "name": "chosen-skill", "path": ".agents/skills/chosen-skill", "layout": "single",
  "status": "conflicted", "base": "upstream-history",
  "changes": [{"path": "SKILL.md", "upstream": "modified", "result": "conflict"},
              {"path": "references/new.md", "upstream": "added", "result": "applied"}],
  "conflicts": [{"path": "SKILL.md", "kind": "content", "lines": [[12, 20]]}]
}]}
```

| `status` | 意味 |
| --- | --- |
| `merged` | upstream の変更をすべて適用し、ローカルの編集も残っています。 |
| `conflicted` | 衝突しない変更は適用済みで、列挙したファイルの解消が必要です。テキストの衝突には `local`・`previous original`・`new original` のラベルが付いた diff3 マーカーを、報告した行範囲（1 始まり、両端を含む）に書き込みます。バイナリと変更/削除の衝突はローカル側を残すので、新しい原本は登録済み upstream の source と skill path から確認します。 |
| `replaced` | 検証できる旧原本がなく、従来どおり新しい原本で skill を置き換えました。理由は `reason` に出ます。 |
| `refreshed` | merged skill の references を更新しました。変わった入力は `inputs` に出ます。ルート本文は保持します。 |

`base` は検証できた最初の取得元です。repo の Git object（`repository`）、
`blob:none` で取得した upstream の全 branch・tag の履歴（`upstream-history`、全 adapter 共通）、
従来の `git` adapter による記録済み source commit の再取得（`upstream`）の順に探します。
取得した tree は登録済み tree hash と照合します。履歴からの復元に source commit は不要です。
shallow な取得はせず、サーバーが filter に対応していれば必要な tree の blob だけを取得します。
同一 update 内では source ごとに履歴を共有し、終了後に破棄します。update はネットワークを
必要としますが、`check` は引き続きオフラインです。履歴の書き換えで tree が消えるなど、
復元できない場合は `replaced` と理由を報告し、ローカル専用ファイルを含む skill 全体を
置き換えます。履歴の通信・読み取り・検証に失敗した場合は、記録済み commit でも復元
できなければ更新全体を中止します。衝突があっても exit 0 です。

旧 `.agents/skillctrl/originals/` は参照も更新もせず、そのまま残します。
すべての呼び出し元を更新した後、内容を確認して手動で削除してください。
追跡済みなら `git rm -r -- .agents/skillctrl/originals` で削除し、commit します。
新たな作成は行いません。merged skill の登録済み `references/` は従来どおりです。

保存した intent に沿って skill を直接編集して衝突を解消し、確認後に
`record chosen-skill` で明示的に受理します。`record` は衝突マーカーが残った skill ディレクトリを拒否するので、先に解消してください。
intent のない skill は受理 lock の対象外です。commit 前に最終的な変更を確認します。

標準出力は JSON、ログとエラーは stderr に出ます。exit 0 は成功、exit 1 は失敗です。
全コマンドが現在の repo で動き、AI の起動・commit・push・PR 作成は行いません。
外部の自動化も同じコマンドを使い、agent・タイマー・draft PR の作成を管理します。

## 複数の原本を統合する

`add` と `merge` は同じ `owner/repo:skill` を位置引数に並べて取得元を指定します。
`add` はそれぞれ別の skill を導入します。
`merge` は原本を1つの skill 配下に保存し、root の `SKILL.md` を routing として作ります。
intent や reviewer は不要です。

```sh
# Import separate skills
skillctrl add owner/first:first-skill owner/second:second-skill

# Combine the same inputs under one routing skill
skillctrl merge --name combined \
  owner/first:first-skill \
  owner/second:second-skill
skillctrl update combined
```

取得元は説明用の仮名です。原本は `references/first-skill/`、`references/second-skill/`
に保存し、root の `SKILL.md` から参照します。reference・script と相対参照も保持します。
原本の manifest は skillctrl の独立した skill の検索対象にはしません。
有効化時には対象 agent の探索の挙動も確認してください。配下の manifest まで探索する
agent は、保存した原本も別の skill として公開する場合があります。異なる取得元でも元の skill 名が
同じ場合は取得前にエラーにします（大文字小文字も区別しません）。手書きの reference は
保持します。旧形式は update 時に配置を保持し、merge の再実行で新しい配置に切り替えます。`merge` を再実行すると更新元の
一覧を置き換えて routing を再生成します。`update` は現在の root を保持して原本を更新します。

統合方針を調整する場合は、intent ファイルと root の routing を直接編集します。

```sh
mkdir -p .agents/skillctrl/intents
cp integration-requirements.md .agents/skillctrl/intents/combined.md
# Edit and verify .agents/skills/combined/SKILL.md
skillctrl record combined
```

統合先の intent は `combined.md` です。既存の入力 skill とそのローカル intent
は合成・削除しません。調整時には原本を保持し、衝突マーカーが残った内容は record できません。
指定した repo が作業先です。旧 skillctrl CLI は専用の追跡ファイルを読みません。

単一の導入には `add owner/repo:upstream-name --name local-name` を使えます。ローカルの
ディレクトリ名・登録名を変え、原本の本文と frontmatter は保持します。
`update local-name` は登録した upstream 名を使い、`check local-name` は手元の受理 hash だけを確認します。
`--name` は選択した skill が1つの場合だけ使えます。複数の別 skill を導入するときは省略します。
取得 CLI と同じ `add owner/repo --skill upstream-name` も使えます。`--skill` は1つの repo を位置引数に指定する書式で使い、owner/repo:skill の入力とは併用できません。
複数の入力は異なる skill 名を指定します。


## skill を複数の root に分けて置く

skill を複数の package（plugin ごとの dir など）として配る repo では、`.agents/skillctrl/config.json` に名前付きの skill root を書けます。このファイルが無ければ、skill はすべて `.agents/skills` に置かれます。

```json
{
  "version": 1,
  "skillRoots": {
    "core": "plugins/core/skills",
    "local": "plugins/local/skills"
  }
}
```

path は repo からの相対で、互いに重なってはいけません。skill 名は全 root を通して一意にします。登録・intent・受理 hash は今までどおり名前だけで引くので、既存の lock はそのまま使えます。同じ名前が 2 つの root にあるとエラーになります。

```sh
# root が複数あるとき、新しい skill には root の指定が要る
skillctrl add --root local owner/repo:skill
skillctrl merge --root core --name combined owner/first:a owner/second:b

# update・remove・record・check は、skill がある root を自分で見つける
skillctrl update skill
skillctrl list   # skill 名から root 名への "roots" も返す
```

既存の skill は今の場所に残り、`--root` はまだ無い skill にだけ効きます。skill を別の root へ移すときは、Git で dir を動かし、`.claude/skills/<name>` の link があれば新しい dir へ張り直します。tree が同じなので受理 hash は変わりません。

`add`・`merge`・`update`・`remove` は、Claude Code が skill を見つけられるように全 skill の link を `.claude/skills/` に張り直します。skill を plugin として Claude Code に配る repo ではこの link は要りません。`claudeLinks` を `false` にすると、skillctrl は `.claude/skills/` を読み書きしません。

```json
{
  "version": 1,
  "skillRoots": { "core": "plugins/core/skills" },
  "claudeLinks": false
}
```

省略時は `true` です。`false` にしても既にある link は残るので、Git で消します。

## 安全の根拠

意図の再適応は、外部からの入力に対してモデルがコードを書き換える処理です。
どこまでを信頼するか、何を拒否するかを明記します。

- **原本は隔離して準備します。** adapter は作業 repo の外で取得し、取り込み前に
  symlink・Git 制御ファイル・配置先の除外規則を検証します。`git` adapter は
  追跡済み blob と実行属性を保持します。command adapter は各ツール本来の
  探索・導入仕様に従い、skillctrl は取得した skill の script を実行しません。
- **更新で変わっていない原本は取り込みません。** これが手動適応を毎回失わずに保つ仕組みです。
- **変わった原本は差し替えずに merge します。** update は旧原本と新原本の差分だけを手元の
  skill に適用し、衝突を報告します。検証できる旧原本がない場合だけ skill を置き換え、その旨を報告します。
- **受理 hash。** native の登録は root の `skills-lock.json`、別名・統合・追加の取得情報は
  `.agents/skillctrl/lock.json` に保存します。
  同じ lock の `acceptedHashes` は、受け入れ済みの実体の Git tree hash です。
  skill ディレクトリ全体（本文・reference・実行属性）が
  hash に含まれ、意図ファイルは含まれません。意図の変更・削除だけを理由に
  再適応が起動することはありません。取得元の skill を一意に選べない場合は拒否します。
  skill が削除されても intent が残っている場合は、
  自動復旧せず報告します。
- **未コミットの編集があっても使えます。** `add` / `merge` / `update` / `remove`
  は、無関係な作業内容と呼び出し元の staging を保持します。未コミットの編集を
  含む skill ディレクトリを置き換える場合は、取り込み前に拒否します。原本が
  変わっていなければ、その編集を上書きしません。main checkout も linked worktree も、
  指定した repo をその場で変更します。worktree の作成や作業ディレクトリの変更は行いません。
  別の repo を対象にする場合は、`cd` で移動してから実行します。
- **確認と公開は呼び出し側の責務です。** skillctrl は AI を起動せず、agent の判断も検証しません。
  保存した intent に沿っているか確認してから record します。自動化でも同じ確認を使い、
  変更範囲・テスト・認証情報・PR の作成は repo 側の workflow で管理します。
  手順は [agent workflow のガイド](skills/skillctrl/references/ci.md)を参照してください。
