# 引き継ぎ

この文書は、spec の範囲ごとの状態と、実装する側へ渡す申し送りを持つ。「残る反例」は、範囲の読みが返した反例の直しの状態と、Implementation Ready になった範囲を示す。「申し送り」は、1 か所にしか効かない問いを示す。引用の行番号は、その引用を読んだ時点の spec のもの。

## 残る反例

2026-10-21 に範囲の読みを行い、各範囲の反例を直した。各範囲の読み手の確認を待つ。直していない反例は、表の「状態」に示す。読み手が反例ゼロを返した範囲を、下の「Implementation Ready になった範囲」に記録する。全範囲が Implementation Ready になったら、この節を消す。

| 範囲 | 範囲の読みの反例 | 状態 |
| --- | --- | --- |
| 体験設計の層 | 9 | 直した。読み手の確認待ち |
| flows と共通の型 | 13 | 直した。読み手の確認待ち |
| Content | 8 | 直した。読み手の確認待ち |
| Schema | 1 | 直した。読み手の確認待ち |
| Form | 4 | 直した。読み手の確認待ち |
| Webhook と入口 | 3 | 直した。読み手の確認待ち |
| Identity と Workspace | 4 | 直した。読み手の確認待ち |
| Token と Audit | 4 | 3 件を直した。`DeviceAuthorizationProcess.redeem` が使うトークンの ID の出どころは、決めた直しが依頼の `id` を前提にする不変条件と食い違うため直していない。読み手の確認待ち |
| Media | 3 | 直した。読み手の確認待ち |
| Installation | 3 | 直した。読み手の確認待ち |
| 計 | 52 | |

### Implementation Ready になった範囲

なし

## 申し送り

条件 3・4・6・7 の、1 か所にしか効かない問い。受け手は実装する側で、効く箇所を含む Issue・フェーズで決める。決めた項目はここから消し、spec に効く決定なら spec に書く。

| ドメイン | 申し送り |
| --- | --- |
| 共通 | 2 |
| Content | 9 |
| Schema | 9 |
| Form | 12 |
| Webhook | 8 |
| Identity | 6 |
| Workspace | 7 |
| Token | 4 |
| Audit | 2 |
| Media | 10 |
| Installation | 10 |
| 計 | 79 |

### 体験設計の層

#### 申し送り 01

- 問い: 版の復元で、最新の内容が選んだ非推奨の選択肢の値を、版の値に戻すか、最新の値のまま保つか
- 効く 1 か所: `spec/scenario/content-editing.md` の EDIT-14 の手順 4（`restoreRevisionAsDraft`）
- 読み手の引用:

  > **版の復元で、非推奨の選択肢の値をどう扱うか**（条件 3）
  > - 問い: 最新の内容が非推奨の選択肢を選び、版が非推奨でない選択肢を選んでいる場合、復元は版の値（非推奨でない選択肢）に戻すか、最新の値のまま保つか
  > - 効く場所: EDIT-14 の手順 4（`restoreRevisionAsDraft`）
  > - 引用: `spec/scenario/content-editing.md:347`「非推奨の項目・選択肢・ブロックの値は、最新の内容にある値のまま保ち、版の値で変えない。」。契約の層との対応（`spec/review/contract.md:423`）は、非推奨の選択肢から非推奨でない選択肢へ変えることを「新たに使わない」操作としている

#### 申し送り 02

- 問い: ログインの試行の制限の「15 分」は、固定の区切りか、直近 15 分の移動窓か
- 効く 1 か所: `spec/scenario/app-integration.md` の APP-12 の制限の表の、AUTH-02 の「試行の制限」の行（ログインのユースケース）
- 読み手の引用:

  > **ログインの試行の制限の窓**（条件 3）
  > - 問い: 「15 分あたり 5 回」は、固定の 15 分の区切りか、直近 15 分の移動窓か。「その 15 分」はいつ終わるか
  > - 効く場所: AUTH-02 の「試行の制限」（ログインのユースケース）
  > - 引用: `spec/scenario/app-integration.md:383`「15 分あたり 5 回の失敗で、その 15 分が過ぎるまで受け付けない」

#### 申し送り 03

- 問い: 公開・公開取り消し・ごみ箱への移動・完全削除を、編集の画面（P09）に置き続けるか
- 効く 1 か所: `spec/pages/index.md` の P09
- 読み手の引用:

  > **P09 が編集と公開状態の変更の二つを負う**（条件 7。画面の分け方はドメインの境界を変えない）
  > - 問い: 公開・公開取り消し・ごみ箱への移動・完全削除を、編集の画面に置き続けるか
  > - 効く場所: P09
  > - 引用: `spec/pages/index.md:19`「一件のコンテンツの内容を確認・編集し、公開状態を変える」

#### 申し送り 04

- 問い: 通知設定の権限の内容と受付管理の権限の内容を、一画面（P15）に置き続けるか
- 効く 1 か所: `spec/pages/index.md` の P15
- 読み手の引用:

  > **P15 が通知の設定と受付・保持の設定の二つを、権限で出し分けて負う**（条件 7。画面の分け方はドメインの境界を変えない）
  > - 問い: 通知設定の権限の内容と、受付管理の権限の内容を一画面に置き続けるか
  > - 効く場所: P15
  > - 引用: `spec/pages/index.md:432-437` の権限ごとの表

#### 申し送り 42

- 問い: ごみ箱のコンテンツの復元で、未公開として戻したことを、移った先の P09 のどの状態で示すか
- 効く 1 か所: `spec/pages/index.md` の P11 の「復元済み」と、P09 の「状態」
- 読み手の引用:

  > **P11 の「復元済み」の遷移先**（条件 4）
  > - 引用: `spec/pages/index.md:359`「P09 へ移り、未公開として戻したことと、…を示す」
  > - 問い: 移った先の P09 の「状態」に、この結果を示す状態がありません。P09 のどの状態で示すのか

#### 申し送り 43

- 問い: 外部メールを使えない設置の P02 で、送れないことを示すのは画面を開いたときか申請の後か。管理者復旧（HOST-11）への依頼を示すか
- 効く 1 か所: `spec/pages/index.md` の P02 の「外部メールを使えない設置」
- 読み手の引用:

  > 引用: 「外部メールを使えない設置: 回復のメールを送れないことを示す」
  > 問い: きっかけ（画面を開いたときか、申請の後か）と、HOST-11 への依頼を示すかどうかが scenario（AUTH-04）に無い。どちらにするか

#### 申し送り 44

- 問い: P07 の「コードの期限切れ」は、画面を開いたときの状態か、承認の拒否か
- 効く 1 か所: `spec/pages/index.md` の P07 の「コードの期限切れ」
- 読み手の引用:

  > 引用: 「コードの期限切れ: 確認用のコードの期限が過ぎているとき」
  > 問い: これは画面を開いたときの状態か、承認の拒否か。拒否なら、`spec/scenario/authentication.md:177` は理由だけを示す

#### 申し送り 45

- 問い: 宛先がすべて削除され、未対処の送信失敗の組が残るワークスペースで、P28 は「宛先が無い」だけを示すか、一覧（対処済みとして記録する操作を含む）も示すか
- 効く 1 か所: `spec/pages/index.md` の P28 の「状態」
- 読み手の引用:

  > **申し送り 1（条件 3）: P28 の「宛先が無い」と「一覧」は同時に取るか**
  >
  > - 問い: 宛先がすべて削除され、未対処の送信失敗の組が残るワークスペースで、P28 は「宛先が無い」だけを示すのか、一覧（対処済みとして記録する操作を含む）も示すのか
  > - 効く 1 か所: `spec/pages/index.md` の P28 の「状態」
  > - 引用: `spec/pages/index.md:612`「宛先が無い: 宛先が一つも無いとき」。`spec/scenario/publishing.md:283`「宛先が WS-09 で削除されている組は、…再試行に選べない。メンバーはその組を対処済みとして記録する。」。一覧を示さないと、`spec/scenario/index.md:111` の未対処の件数が消せない

#### 申し送り 46

- 問い: 最後に利用したワークスペースが利用終了の途中のとき、ログインで名称順の先頭へ移すか、開いて「許可されていないワークスペース」として P06 へ移すか
- 効く 1 か所: `spec/scenario/authentication.md` の AUTH-02 の手順 3
- 読み手の引用:

  > **申し送り 2（条件 3）: ログインで開くワークスペースに、利用終了の途中のワークスペースを数えるか**
  >
  > - 問い: 最後に利用したワークスペースが利用終了の途中のとき、それを「利用を終了したために利用できない」に含めて名称順の先頭へ移すか、開いて「許可されていないワークスペース」として P06 へ移すか
  > - 効く 1 か所: AUTH-02 の手順 3（ログインのユースケースが開くワークスペースを決める箇所。P01・P03 はこれを参照するだけ）
  > - 引用: `spec/scenario/authentication.md:59`「最後に利用したワークスペースが無い場合と、利用を解除された、または利用を終了したために利用できない場合は、…名称のコードポイント順で先頭のワークスペースを示す。」。一方 `spec/scenario/index.md:66` と `spec/scenario/authentication.md:144` は「利用終了の途中のワークスペース」と「利用を終了したワークスペース」を別の語で並べる

### flows と共通の型

#### 申し送り 05

- 問い: 止まった派生形式の生成のやり直しの一回の件数を、一覧の 1 ページの件数（`Pagination.maxLimit`）と同じにするか、Media の定数を持つか
- 効く 1 か所: `spec/usecases/media.md` の「止まった派生形式の生成をやり直す（`restartStalledDerivatives`）」のトランザクション境界
- 読み手の引用:

  > 一覧の 1 ページの件数の定数を、定期ジョブの読み取りの件数に使っている（条件 7）。APP-12 の 1 ページの件数を変えると、止まった派生形式の生成のやり直しの一回の件数も変わる。効く 1 か所は `spec/usecases/media.md` の「止まった派生形式の生成をやり直す（`restartStalledDerivatives`）」のトランザクション境界。
  > - `spec/domains/common.md` 178 行「`Pagination.maxLimit` は、一覧の 1 ページの件数の上限。値は……APP-12 の「一覧の 1 ページの件数」が定め、技術設計の層では、この定数だけが持つ」
  > - `spec/usecases/media.md` 363 行「`findStalled` は、UnitOfWork を開く前に、`limit` に `Pagination.maxLimit` を渡して、一度の起動で一度だけ呼ぶ」
  > - 問い: このジョブの件数は、ページの件数と同じでよいか。Form の `FormSweep.maxLimit` のように、Media の定数を持つか

#### 申し送り 06

- 問い: 管理画面からのコンテンツの作成で、送り直しに使う ID をクライアントが作るか、サーバー側の入口が要求ごとに作るか
- 効く 1 か所: 管理画面のコンテンツの作成の入口（作成のフォームと server function）。spec では `spec/usecases/content.md` の「コンテンツを作成する（`createContent`）」の入力
- 読み手の引用:

  > 管理画面からのコンテンツの作成で、ID を誰が作るかが決まっていない（条件 6）。`AGENTS.md` の「Idempotent create」は「The client keeps the id across a failed attempt — a fresh id per submit would defeat it」とする。効く 1 か所は、管理画面の作成の入口（作成のフォームと、その server function）。
  > - `spec/domains/common.md` 546 行「コンテンツID の指定が無い要求では、入口が `generate` で作って渡す」
  > - `spec/usecases/content.md` 187 行「送り直しでは、同じ ID を渡す」
  > - 問い: 管理画面のクライアントが ID を作って送り直しに使うのか、サーバー側の入口が要求ごとに作るのか。後者なら、応答を受け取れなかった作成の送り直しで、コンテンツが二件できる

#### 申し送り 47

- 問い: 続きの起動の前に宣言したトークンの期限を過ぎた場合、「索引だけ」→ `active` は起こるか。起こらないなら、その「索引だけ」から出る遷移は何か
- 効く 1 か所: `spec/usecases/installation.md` の `bootInstallation` の `resume_initial_configuration`
- 読み手の引用:

  > **申し送り 1: 期限を過ぎた宣言トークンの「索引だけ」は、続きの起動で `active` になるか**
  >
  > - 問い: 初期構成の読み込みが最初の段の後に止まり、続きの起動の前に、宣言したトークンの期限（`at`）を過ぎた場合、「索引だけ」→ `active` は起こるか。起こらないなら、その「索引だけ」から出る遷移は何か
  > - 効く 1 か所: 「設置を起動する（`bootInstallation`）」の `resume_initial_configuration`（Installation と Token の「初期構成の宣言」）
  > - 引用:
  >   - `spec/flows/index.md:519`「異常: 最初の段の後に止まった読み込みが残す「索引だけ」。出る遷移は、次の起動の、経路の索引だけ → `active`（F-24）」
  >   - `spec/usecases/installation.md:98`「宣言の検証は、`load_initial_configuration` と `resume_initial_configuration` の起動だけが行う」
  >   - `spec/domains/token.md:283`「`at` が `now` 以前なら `ExpiryInPast`」

#### 申し送り 48

- 問い: 作成を終える前に初期所有者が受諾したワークスペースで、同じ ID の作成を実行し直すと、作成済みを返すか、`InitialOwnerAlreadyJoined` を返すか
- 効く 1 か所: `createWorkspace` の実行し直しの結果（`spec/testcases/installation/createWorkspace.md`）
- 読み手の引用:

  > **申し送り 2: 作成を終える前に初期所有者が受諾したワークスペースで、作成を実行し直すと何が返るか**
  >
  > - 問い: `open`（作成が終わっていない）/ `active`（`designated`）の組に同じ ID の作成を実行し直したとき、作成済みを返すのか、`InitialOwnerAlreadyJoined` を返して `creation.finished` が偽のまま残るのか
  > - 効く 1 か所: `createWorkspace` の実行し直しの結果（`spec/testcases/installation/createWorkspace.md` に該当する行が無い）
  > - 引用:
  >   - `spec/flows/index.md:913`「| `open` / `active`（`vacant`）→ `open` / `active`（`designated`） | 「招待を受諾する（`acceptInvitation`）」…」。作成の進み具合を区別しない
  >   - `spec/domains/workspace.md:1323`「| 準備中、または開設済みで `creation.finished` が偽 | 登録せずに区画の段から続ける（作成の続き） |」
  >   - `spec/domains/workspace.md:931`「所有者がいるワークスペースなら `BusinessRuleError`（`InitialOwnerAlreadyJoined`）」
  >   - `spec/domains/workspace.md:1345`「発行がエラーを返した手順は、この段を行わない」

#### 申し送り 49

- 問い: `fn` がメソッドの呼び出しで投げられた `ConflictError` を捕まえて正常に終えたとき、`run` は値を返すか、その `ConflictError` を投げるか
- 効く 1 か所: `UnitOfWorkProvider` のアダプター
- 読み手の引用:

  > **申し送り 3: `fn` が、メソッドの呼び出しで投げられた `ConflictError` を捕まえて正常に終えたとき、`run` は何をするか**
  >
  > - 問い: 書き込みは一つも反映しないとして、`run` は値を返すのか、その `ConflictError` を投げるのか。ネストとペイロードの上限は「捕まえても同じエラーを投げる」と明記するが、競合には明記が無い
  > - 効く 1 か所: `UnitOfWorkProvider` のアダプター（呼び出しの時点で一意性を確かめるアダプターだけが、この場面に当たる）
  > - 引用:
  >   - `spec/domains/common.md:277`「`ConflictError` は、メソッドの呼び出しか、UnitOfWork の確定のどちらかで現れる。どちらの場合も、その UnitOfWork の書き込みは一つも反映されない。… 呼び出し側は、`run` が `ConflictError` を投げることだけを前提にする」
  >   - `spec/domains/common.md:474`「外側の `fn` がこれを捕まえて正常に終わっても、外側の `run` は同じ `SystemError` を投げ、何も反映しない」
  >   - `spec/domains/common.md:562`「`fn` がこれを捕まえて正常に終わっても、`run` は同じ `SystemError` を投げ、何も反映しない」

#### 申し送り 50

- 問い: `PublishedChangeNotice` で、変更の種類ごとに `uniqueValues` の前後の有無を型で分けるか。`changes` を空でない列の型にするか
- 効く 1 か所: `spec/domains/common.md` の「PublishedChangeNotice」の型
- 読み手の引用:

  > **申し送り 4: `PublishedChangeNotice` の型が、変更の種類と前後の値のあり得ない組を許す（条件 7）**
  >
  > - 問い: `change` ごとに `uniqueValues` の前後の有無を型で分けるか（`published` は `after` だけ、`unpublished` は `before` だけ、`updated` は両方）。`changes` を空でない列の型にするか
  > - 効く 1 か所: `spec/domains/common.md` の「PublishedChangeNotice」の型。代案はドメインの境界と集約の分け方を変えない
  > - 引用:
  >   - `spec/domains/common.md:212-216`「type UniqueValueChange = Readonly<{ field: string; before: string | null; after: string | null; }>;」
  >   - `spec/domains/common.md:238`「`uniqueValues` は、変更の前後で異なる一意な値。`null` は、未設定または公開内容なし」
  >   - `spec/domains/common.md:239`「`changes` は 1 件以上で、同じコンテンツは一度だけ現れる」

### Content

#### 申し送り 07

- 問い: 並行した保持方針の変更で、後の要求を拒否するか
- 効く 1 か所: `spec/testcases/content/changeRetentionPolicy.md` の TC-content-changeRetentionPolicy-04
- 読み手の引用:

  > **並行した保持方針の変更で、後の要求を拒否するか。**（効く場所: `spec/testcases/content/changeRetentionPolicy.md` の TC-content-changeRetentionPolicy-04）
  > - 引用: 「二人のメンバーが、保持方針の変更を並行して行う | 先に確定した変更だけが保存される。他方は `ConflictError`（`STALE_VERSION`）を返す」
  > - `changeRetentionPolicy` の入力は `version` を持たない（`spec/usecases/content.md:608`「**入力**: 履歴を保持する日数、ごみ箱のコンテンツを保持する日数」）。後の要求が先の確定の後に保持方針を読めば、両方が確定して記録が二件残る。期待結果は割り込みの順に依り、一つに決まらない。WS-10 は確認の後の変化を挙げていない（`spec/scenario/index.md:59`「各操作が挙げない内容（件数など）は、確認の時点の値として示し、その後の変化は確定を妨げない」）

#### 申し送り 08

- 問い: `PublicationLedger.record` は `changes` を並べ替えるのか、並びを確かめるのか
- 効く 1 か所: `spec/domains/content.md` の「PublicationLedger」
- 読み手の引用:

  > **`PublicationLedger.record` は `changes` を並べ替えるのか、並びを確かめるのか。**（効く場所: `spec/domains/content.md` の「PublicationLedger」）
  > - 引用: `spec/domains/content.md:462`「`changes` | その操作の変更の一覧。コンテンツID の昇順に並ぶ」、`spec/domains/content.md:467`「`changes` は、その操作が返した `PublicationChange` ごとの `PublicationChange.toNotice` の値」
  > - ユースケースの対象の列は入力の順を保つ（`BatchTargets` は「残した要素の順を保つ」）ので、`record` が並べ替えなければ、並びの約束が成り立たない。`record` の実装の中で決めれば、ほかへは広がらない

#### 申し送り 09

- 問い: ごみ箱からの復元が別の復元と競り合ったとき、`ContentNotInTrash` と `STALE_VERSION` のどちらで示すか
- 効く 1 か所: `spec/testcases/content/restoreTrashedContent.md` の TC-content-restoreTrashedContent-14
- 読み手の引用:

  > **ごみ箱からの復元が、別の復元と競り合ったときの示し方。**（効く場所: `spec/testcases/content/restoreTrashedContent.md` の TC-content-restoreTrashedContent-14）
  > - 引用: 「C の復元が C を読んだ後、確定までに、ほかのメンバーによる C の復元が確定した | `ConflictError`（`STALE_VERSION`）を返す」
  > - シナリオは同じ状況を「他のメンバーが先に復元していた場合、CMS は通常の管理対象にあることを示す」（`spec/scenario/publishing.md:208`）と定め、確認を挟まない操作なので「確認を示し直す」流れが無い。読む時点の差で `ContentNotInTrash`（TC-content-restoreTrashedContent-05）と `STALE_VERSION` に分かれる結果を、画面でどう示すかは、この一行の中で決まる

#### 申し送り 51

- 問い: 同じ ID・同じ値の作成の送り直しが、モデルや項目が非推奨になった後に届いたとき、「同じ内容で既にある」を返すか、`ModelDeprecated`・`ValidationError`（`deprecated`）を返すか
- 効く 1 か所: `spec/usecases/content.md` の `createContent`
- 読み手の引用:

  > **申し送り A（条件 3）作成の送り直しと、その後に非推奨になったモデル・項目**
  >
  > - 問い: 同じコンテンツID・同じ値の作成の送り直し（EDIT-11、APP-09）が、最初の作成の確定の後にモデルや項目が非推奨になってから届いたとき、「同じ内容で既にある」を返すか、`ModelDeprecated`・`ValidationError`（`deprecated`）を返すか
  > - 効く 1 か所: `spec/usecases/content.md` の `createContent`
  > - 引用: `spec/usecases/content.md:189`「`ContentValidation.checkEdit`（`before` は `null`）、`ContentRepository.findById`、`Content.isReplayOf`、…`Content.create`」。`spec/domains/content.md:1118`「`base` が `null` なら、`proposed` の非推奨の部分のすべてを返す」と `:2346`〜`:2348` の拒否の順（行 10 の値の違反、行 12 の `ModelDeprecated`）は、同じ内容の判定（拒否でない）との前後を定めない

#### 申し送り 52

- 問い: `checkReferenceAndUniqueStatus` の出力の「参照先の表示に使う情報」は何を持つか
- 効く 1 か所: `spec/usecases/content.md` の `checkReferenceAndUniqueStatus`
- 読み手の引用:

  > **申し送り B（条件 3）`checkReferenceAndUniqueStatus` の「参照先の表示に使う情報」の中身**
  >
  > - 問い: 出力の「参照先の表示に使う情報」は何を持つか（モデル、一覧表示用の項目の値、公開状態、下書きの有無）
  > - 効く 1 か所: `spec/usecases/content.md` の `checkReferenceAndUniqueStatus`
  > - 引用: `spec/usecases/content.md:137`「参照切れ、参照先の表示に使う情報、一意な値の重複を返す」、`:142`「参照先ごとの状態」。上流は `spec/scenario/content-editing.md:124`「リンク先の一覧表示用の項目、公開状態、下書きの有無を示す」と `:173`「選んだ参照先の一覧表示用の項目の値、公開状態、下書きの有無を示す」。画面の語彙（「表示」）で出力を名指ししている点も、このユースケースの中で閉じる

### Schema

#### 申し送り 10

- 問い: TC-schema-prepareSchemaApply-06 の「同じ値の種類の変更」が指す操作は何か
- 効く 1 か所: `spec/testcases/schema/prepareSchemaApply.md` の TC-schema-prepareSchemaApply-06
- 読み手の引用:

  > 条件 4。前の行を指す「同じ」が、言葉どおりに読むと、ドメインの規則では起こらない操作を指してしまう。効く箇所は `spec/testcases/schema/prepareSchemaApply.md` の TC-schema-prepareSchemaApply-06。
  > - 引用: `prepareSchemaApply.md:12`「反映。同じ値の種類の変更。変換できない文字列を持つのは、下書き、ごみ箱のコンテンツ、履歴の版だけ」
  > - ドメインでは、同じ値の種類への変更は移行定義の不整合で、準備まで進まない（`spec/domains/schema.md:1650`「同じ値の種類への値の種類の変更は、移行定義の不整合」）。
  > - 「上と同じ、テキストから数値への値の種類の変更」と書けば曖昧さが消える。

#### 申し送り 11

- 問い: フォームの項目の書式を、定義に無い `email` ではなく `constraints.format` で書くか
- 効く 1 か所: `spec/testcases/schema/requestDirectSchemaApply.md` の TC-schema-requestDirectSchemaApply-18・19
- 読み手の引用:

  > 条件 4。テストケースが、スキーマのフォームの項目に無いフィールド名を使っている。効く箇所は `spec/testcases/schema/requestDirectSchemaApply.md` の TC-18・19。
  > - 引用: `requestDirectSchemaApply.md:24`「`email` が真のテキストの項目 reply」「reply の `email` を偽にしたスキーマ」
  > - `FormFieldType` の `text` は `email` を持たず、書式は `constraints.format` で表す（`spec/domains/schema.md:1019`）。`email` は Form の `ReceivedField` の値で、`spec/domains/form.md` の「ReceivedForm」が `constraints.format` から写す。
  > - 「`constraints.format` が `email` の項目」と書けば、定義に沿う。

#### 申し送り 12

- 問い: 適用中の反映の「進行」は `Preparation.progress` の結果か、ジョブの `phase` か
- 効く 1 か所: `spec/usecases/schema.md` の `getMigrationStatus`
- 読み手の引用:

  > 条件 4。テストケースが期待する出力が、ユースケースの使う振る舞いに無い。効く箇所は `getMigrationStatus`。
  > - 引用: `spec/testcases/schema/getMigrationStatus.md:14`「適用中の反映のジョブ（ジョブの ID J、実行者と受け付けた時点の名称、要求の日時、`status`、進行）を返す」
  > - 一方、`spec/usecases/schema.md:486-487` の「使用するドメインの振る舞い・ポート」は `Preparation.progress` を挙げていない。「進行」が `Preparation.progress` の結果を指すのか、ジョブの `phase` を指すのかが決まらない。

#### 申し送り 13

- 問い: 手元のスキーマに不整合があるとき、`checkMigrations` が食い違いを求めるか
- 効く 1 か所: `spec/usecases/schema.md` の `checkMigrations`
- 読み手の引用:

  > 条件 3。手元のスキーマ自体に不整合があるとき、`checkMigrations` が食い違いを求めるかどうかが決まらない。効く箇所は `checkMigrations`。
  > - 引用: `spec/usecases/schema.md:721-724`。使う振る舞いは `MigrationSequence.issues`、`StructureMigration.fold`、`Schema.structureOf`、`ContentStructure.diff`、`StructureMigration.lossyOperations` だけで、`SchemaValidation.validate` が無い。
  > - これに対し `generateMigration`（`:696`）と `computeSchemaFingerprints`（`:674`）は、先に `SchemaValidation.validate` を呼ぶ。
  > - キーが重複したスキーマを `Schema.structureOf` に渡したときの結果は定めていない。

#### 申し送り 14

- 問い: 移行定義に不整合があるとき、`checkMigrations` がデータを失い得る操作を返すか
- 効く 1 か所: `spec/usecases/schema.md` の `checkMigrations`
- 読み手の引用:

  > 条件 3。移行定義に不整合があるとき、`checkMigrations` がデータを失い得る操作を返すかどうかが決まらない。効く箇所は `checkMigrations`。
  > - 引用: `spec/testcases/schema/checkMigrations.md:12`「食い違う定義は空（求めない）」、`:18` も同じ。
  > - データを失い得る操作の扱いは、どの行にも書いていない。

#### 申し送り 15

- 問い: 確定の UnitOfWork が確定せず「反映・事前確認を失敗させる」を呼んだとき、`commitSchemaApply` が何を返すか
- 効く 1 か所: `spec/usecases/schema.md` の `commitSchemaApply`
- 読み手の引用:

  > 条件 3。確定の UnitOfWork が確定せず、「反映・事前確認を失敗させる」を呼んだ場合に、`commitSchemaApply` が何を返すかが決まらない。効く箇所は `commitSchemaApply`。
  > - 引用: `spec/usecases/schema.md:358`「**出力**: 成功で終えたジョブ（`SucceededJob`）、または引いたジョブ」、`:410`「`CommitObstacle.failureOf` が失敗の内容を返せば、『反映・事前確認を失敗させる』を別の UnitOfWork で呼ぶ」
  > - TC-schema-commitSchemaApply-35 から 38、40 は、ジョブの状態だけを書いている。

#### 申し送り 16

- 問い: `blocking` の除外条件を、取り除く操作の列挙でなく、すべての単位の後の構造に値の位置が残るかで定めるか
- 効く 1 か所: `spec/domains/schema.md` の「ValueMigration」
- 読み手の引用:

  > 条件 7。`blocking` の除外条件を、取り除く操作の種類を列挙して定めている。効く箇所は `ValueMigration`。
  > - 引用: `spec/domains/schema.md:1748`「後続の操作で取り除かれた場合（項目、その項目を持つ項目のまとまり・繰り返しの要素・ブロックの種類、モデルの削除）は、`blocking` に加えない」
  > - 代案は「すべての単位を終えた後の構造に、その値の位置が残る場合だけ加える」の一文にすること。取り除く操作が増えても、この規則は直さずに済む。ドメインの境界と集約の分け方は変わらない。

#### 申し送り 53

- 問い: 直接反映の要求で、運用設定を `WorkspaceSchema` と同じ UnitOfWork で読む必要があるか
- 効く 1 か所: `spec/usecases/schema.md` の `requestDirectSchemaApply` のトランザクション境界
- 読み手の引用:

  > **H-1（条件 6）直接反映の要求が運用設定を「同じ UnitOfWork で読む」ことに保証が無い**
  >
  > - 効く 1 か所: `requestDirectSchemaApply` のトランザクション境界
  > - 問い: 運用設定を UnitOfWork の中で読むことで、何を保とうとしているのか。共通の規則では、UoW の中で読んでも、確定の時点まで値が変わらないとは限らない。確認の要否（`lossNotAcknowledged`）を確定の時点まで保つ必要があるのか、要求の時点で示すだけでよいのかを決める必要がある
  > - 引用:
  >   - `spec/usecases/schema.md:233`: 「「反映を要求する」と同じ。運用設定は、`WorkspaceSchema` と同じ UnitOfWork で読む」
  >   - `spec/domains/common.md:262`: 「UnitOfWork の中の読み取りは、読んだ時点で確定済みの書き込みを反映する。読んだ内容が、その UnitOfWork の確定の時点まで変わらないことを、ポートは約束しない」

#### 申し送り 54

- 問い: 反映の要求の拒否の型を、二つの軸の組でなく、要求の変種ごとの直和で定義するか
- 効く 1 か所: `spec/domains/schema.md` の「反映の要求の検証」の型（`AnyApplyRequest`、`PlanFor`、`ApplyRejection`）
- 読み手の引用:

  > **H-2（条件 7）要求の型の、二つの軸の分離に例外がある**
  >
  > - 効く 1 か所: Schema の「反映の要求の検証」の型（`AnyApplyRequest`、`PlanFor`、`ApplyRejection`）。ドメインの境界と集約の分け方は変えない
  > - 問い: 二つの軸（`source` と `mode`）は「各段は、二つの軸のどちらか一方だけで、掛かる要求が決まる」と書かれている。しかし実際には、要求の組から `direct` × `dryRun` を除いている。さらに `PlanFor<M>` は、`mode` で `source` を絞っている。直接反映の事前確認という次の要求が来ると、段 8（`lossNotAcknowledged`）が `source` × `mode` の両方に依ることになる。`ApplyRejection<S, M> = CommonRejection | RejectionByMode[M] | RejectionBySource[S]` の構造は、その組を表せない
  > - 引用:
  >   - `spec/domains/schema.md:216-219`: `AnyApplyRequest` の三つの変種（`direct` は `commit` だけ）
  >   - `spec/domains/schema.md:282`: 「`type PlanFor<M extends ApplyMode> = M extends "dryRun" ? MigrationsPlan : ApplyPlan;`」
  >   - `spec/domains/schema.md:295`: 「各段は、二つの軸のどちらか一方だけで、掛かる要求が決まる」
  > - 代案: 拒否の型を、要求の変種ごとに直和で定義する（`ApplyRejection<Request>`）。そうすれば、軸の組み合わせの例外を型で表せる。改訂が広がるのは Schema のドメインの型と、`planApply` のテストケースの範囲に限られる

### Form

#### 申し送り 17

- 問い: 読み直した時点で止まっていない通知を、止まった通知の検出が送るか
- 効く 1 か所: `spec/usecases/form.md` の「止まった通知を検出する」のトランザクション境界
- 読み手の引用:

  > 止まった通知を読み直した時点で止まっていない通知（`findStalled` の後に再試行が始まり、新しい `queuedAt` の `waiting` になった通知）を送るか。
  > - 効く場所: `spec/usecases/form.md` の「止まった通知を検出する」のトランザクション境界
  > - 引用: `spec/usecases/form.md:459`「`findStalled` が返した通知ごとに、通知を読み、共通の「通知の送信」を、その通知の `attempt` で行う」。`start` は `waiting` なら止まっているかどうかによらず `send` を返す（`spec/domains/form.md:715`）。楽観ロックがあるので二重送信にはならないが、止まっていない通知まで定期ジョブが送るかどうかが決まっていない。

#### 申し送り 18

- 問い: 既に無い回答が複数あるとき、`NotFoundError` が添える ID は何件か
- 効く 1 か所: `spec/testcases/form/previewRetryRecipients.md` の TC-form-previewRetryRecipients-09
- 読み手の引用:

  > `previewRetryRecipients` で、既に無い回答が複数あるときに `NotFoundError` が添える ID は何件か。
  > - 効く場所: `spec/testcases/form/previewRetryRecipients.md`
  > - 引用: `spec/testcases/form/previewRetryRecipients.md:11`（TC-09）「`NotFoundError`。S9 の ID を添える」。`retryNotifications` は無い回答をすべて `notFound` として返す（`spec/domains/form.md:794`）。

#### 申し送り 19

- 問い: 通知の送信で `MailConnectionRepository.find` が `null` を返したときの扱い
- 効く 1 か所: `spec/usecases/form.md` の共通の「通知の送信」
- 読み手の引用:

  > 共通の「通知の送信」で `MailConnectionRepository.find` が `null` を返した場合の扱い。
  > - 効く場所: `spec/usecases/form.md` の共通の「通知の送信」
  > - 引用: `spec/usecases/form.md:71`「その時点の `MailConnection` を読み、`Submission.outgoingMail` で作ったメールを、`MailSender.send` で…送る」。不変条件の上では起きないはずだが、`null` を前提にしない理由がどこにも書かれていない。

#### 申し送り 20

- 問い: UnitOfWork の前と中で読んだ送信接続設定が違うとき、更新を拒否するか
- 効く 1 か所: `spec/usecases/form.md` の「送信接続設定を更新する」のトランザクション境界
- 読み手の引用:

  > `updateMailConnection` で、UnitOfWork の前に読んだ設定と UnitOfWork の中で読み直した設定が違う場合、更新を拒否するか。
  > - 効く場所: `spec/usecases/form.md` の「送信接続設定を更新する」のトランザクション境界
  > - 引用: `spec/usecases/form.md:110`「入力の検証と認証情報の保護は、UnitOfWork の前に、`PartitionReader` で読んだ設定で行う。UnitOfWork の中で設定を読み直して `update` に渡す」。読み直した `expectedVersion` で `save` するので、並行した更新を黙って上書きする。

#### 申し送り 21

- 問い: 利用再開前の処理で、読んだ通知が `waiting` / `sending` でない、または `null` のときの扱い
- 効く 1 か所: `spec/domains/form.md` の「利用再開前の処理」
- 読み手の引用:

  > 利用再開前の処理で、`findById` で読んだ通知が `waiting` / `sending` でない場合、または `null` の場合の扱い。
  > - 効く場所: `spec/domains/form.md` の「利用再開前の処理」（Installation のユースケースが呼ぶ）
  > - 引用: `spec/domains/form.md:1990`「返った通知ごとに、…`SubmissionNotification.abandon(notification, settings, now)` の結果を `save` で保存する」。`abandon` は `SubmissionNotification<Waiting | Sending>` だけを受ける（`spec/domains/form.md:596-600`）。

#### 申し送り 22

- 問い: 確認した回が今の回と違う通知の対処の記録を、`notFailed` と区別する理由（`attemptChanged` など）で返すか
- 効く 1 か所: `spec/domains/form.md` の「対処の記録」
- 読み手の引用:

  > 確認した回が今の回と違う通知の対処の記録を、理由 `notFailed` で返していること（条件 7。代案はドメインの境界を変えない）。
  > - 効く場所: `spec/domains/form.md` の「対処の記録」
  > - 引用: `spec/domains/form.md:806`「`notification.attempt` が `confirmed` と等しくない | `refused`。理由は `notFailed`」。`spec/testcases/form/markFailuresHandled.md:10`（TC-09）は、再び送信失敗になった通知を `notFailed` と返す。再試行には `alreadyRequested` があり、対処の記録にだけ区別が無い。「再試行が始まっていた」と示す要求が来ると、`HandlingDecision` と P17 の表示の両方を直すことになる。代案は理由に `attemptChanged` を加えること。

#### 申し送り 55

- 問い: 受付の UnitOfWork で読んだ設定が `active` でないか無く、スキーマの版が変わっていないとき、`acceptSubmission` は何を返すか
- 効く 1 か所: `spec/usecases/form.md` の `acceptSubmission`
- 読み手の引用:

  > **受付の UnitOfWork で読んだ設定が `active` でないか無く、しかもスキーマの版が変わっていない（不変条件が破れている）とき、`acceptSubmission` は何を返すか**（条件 3）
  > - 効く 1 か所: `acceptSubmission`
  > - 引用: `usecases/form.md:315`「読んだ設定が `active` でない、または無い場合は、`receive` を呼ばずに `fn` を終える」。版が変わっていれば `SCHEMA_CHANGED` になるが、変わっていない場合の出力は定めていない

#### 申し送り 56

- 問い: `PendingFormSettingsRepository.findAll` の「`formKey` の昇順」は、コードポイントの順か、保存先の照合順序か
- 効く 1 か所: `spec/domains/form.md` の `PendingFormSettingsRepository.findAll`（アダプター）
- 読み手の引用:

  > **`PendingFormSettingsRepository.findAll` が使う「`formKey` の昇順」は、コードポイントの順か、保存先の照合順序か。PostgreSQL の既定の照合順序は `_` と大文字・小文字の扱いがコードポイントの順と違い、in-memory と並びが変わる（キーは `_` と大文字を含み得る。`domains/schema.md:857`）**（条件 6）
  > - 効く 1 か所: `PendingFormSettingsRepository.findAll`
  > - 引用: `domains/form.md:1741`「`expectedVersion` とともに、`formKey` の昇順で返す」。`domains/common.md:283` が定めるのは「ID の順」だけ（Content は `content.md:1721`、Workspace は `workspace.md:678` で、それぞれコードポイントの順を明記している）

#### 申し送り 57

- 問い: 検索の文字列（`Confidential<string>`）を `findPage` のアダプターが取り出して照合に使うことは、取り出した値の渡し先の規則に含まれるか
- 効く 1 か所: `spec/domains/form.md` の `SubmissionRepository.findPage`（アダプター）
- 読み手の引用:

  > **検索の文字列（`Confidential<string>`）を `findPage` のアダプターが取り出して照合に使うことは、取り出した値の渡し先の規則に含まれるか**（条件 4）
  > - 効く 1 か所: `SubmissionRepository.findPage` のアダプター
  > - 引用: `domains/form.md:51`「取り出した値を渡す先は、その値を保存・送信・保護するポートと、その値を見る権限を確かめた実行者への出力に限る」と、`:1634`「`search: Readonly<{ text: Confidential<string>; …}>`」

#### 申し送り 58

- 問い: 「一件以上」の列（`Sending.recipients`、`Submission.notifiedTo`）を、空でない列の型で表すか
- 効く 1 か所: `spec/domains/form.md` の `SubmissionNotification` と `Submission`
- 読み手の引用:

  > **「一件以上」の列を、通常の配列ではなく空でない列の型で表すか（`SubmissionProblems` は `readonly [P, ...P[]]` で表している）**（条件 7）
  > - 効く 1 か所: `SubmissionNotification`（`Sending.recipients`）、`Submission.notifiedTo`
  > - 引用: `domains/form.md:530`「`recipients: readonly EmailAddress[]`」と `:822`「`sending` の `recipients` は、一件以上」。`:391`「`notifiedTo: readonly EmailAddress[]`」と `:486`「`notifiedTo` は一件以上」

#### 申し送り 59

- 問い: `FormSettings.bind` を、`KeyBinding.apply` の `bound` の結果からだけ作る形にし、`FormKeyMismatch` を無くすか
- 効く 1 か所: `spec/domains/form.md` の `FormSettings.bind`
- 読み手の引用:

  > **`bind` の引数が、キーの一致しない組を表せる。`FormKeyMismatch` は `planSchemaChange` からは起きず、どのテストケースにも現れない。代案は、`bind` を `KeyBinding.apply` の `bound` の結果からだけ作る（ドメインの境界と集約の分け方は変えない）**（条件 7）
  > - 効く 1 か所: `FormSettings.bind`
  > - 引用: `domains/form.md:201`「`form.key` が紐付け待ちの設定の `formKey` と異なれば `FormKeyMismatch`」と、`:242`（`bound` になったときだけ `bind` を呼ぶ）

### Webhook と入口

#### 申し送り 23

- 問い: 試行の種類と手動再試行の回数の、あり得ない組み合わせを型で排除するか
- 効く 1 か所: `spec/domains/webhook.md` の「WebhookDelivery」のフィールドの型
- 読み手の引用:

  > 条件 7: 試行の種類と手動再試行の回数の、あり得ない組み合わせを型が排除していない。`first` と `automatic` の試行は `retryRound` が 0 の送信にしか現れず、`manual` は 1 以上の送信にしか現れない。それでも型は、`retryRound: 2` の `first` を表せる。
  > - 効く場所: `spec/domains/webhook.md`「WebhookDelivery」のフィールドの型
  > - 引用: `spec/domains/webhook.md:258-267`「`type WebhookDelivery<S extends DeliveryState = DeliveryState> = Readonly<{ … state: S; retryRound: number; … }>`」。`:275`「`manual` は、一回だけの手動再試行で、何回目の手動再試行かは送信の `retryRound` が持つ」。`:364`「送信を `pending` にし、`retryRound` を 1 増やして…`attempt` は `manual`」
  > - 代案は、`Pending` の変種に回の範囲を結び付けるもの（例: `first` と `automatic` は `round: 0` に限る）。集約の分け方を変えないので、申し送りにした。

#### 申し送り 24

- 問い: P28 の「再試行の結果」の状態を、どのユースケースで読むか
- 効く 1 か所: `spec/pages/index.md` の P28
- 読み手の引用:

  > 条件 3: P28 の「再試行の結果」の状態を、どのユースケースで読むかが決まっていない。`requestDeliveryRetry` は、受け付けた時点の状態（送信待ち）しか返さない。終わった後の組ごとの結果は、`listDeliveries` を読み直すことでしか得られない。選んだ組は、別々のページにあり得る。
  > - 効く場所: P28 の実装（`spec/pages/index.md`「P28 表示アプリへの通知の状況」）
  > - 引用: `spec/pages/index.md:622`「再試行の結果: 再試行が終わったとき。組ごとの結果を示す。再び送信失敗になった組には、新しい理由を示す」。`spec/usecases/webhook.md:334`「受け付けた（組ごとの `requested` または `alreadyRequested` と、その組の今の送信結果）」

#### 申し送り 60

- 問い: 公開の変更の記録から `PublicationInput` を作る写し方を、ユースケースに置くか、Webhook または変換用のドメインの関数に置くか
- 効く 1 か所: `spec/usecases/webhook.md` の `createChangeNotification`
- 読み手の引用:

  > 1. **（条件 6）通知の元の決め方がユースケースにある**
  >    - 問い: 公開の変更の記録から `PublicationInput` を作る写し方、とくに `operation` が `migrated` なら `schemaApply` にするという規則は、ユースケースに置いてよいか。ユースケースはオーケストレーションだけを持つので、Webhook または変換用のドメインの関数に置くか
  >    - 効く 1 か所: `createChangeNotification`
  >    - 引用: `spec/usecases/webhook.md:262-269`「写し方は、この表だけが定める。… `source` | 記録の `operation` が `migrated`（スキーマの反映の確定）なら `{ kind: "schemaApply", schemaVersion }`…」、`spec/domains/webhook.md:192`「記録からの写し方は、…`createChangeNotification` だけが定める」

#### 申し送り 61

- 問い: 消費者が読んだ `PublicationLedgerRepository.findByOperationId` が `null` のとき、エラーにせずに終えるか、ほかの失敗として投げるか
- 効く 1 か所: `spec/usecases/webhook.md` の `createChangeNotification`
- 読み手の引用:

  > 2. **（条件 3）公開の変更の記録が無い場合の扱いが決まらない**
  >    - 問い: 消費者が読んだ `PublicationLedgerRepository.findByOperationId` が `null` だった場合、「対象の集約が既に無い」に当たってエラーにせずに終えるのか、「ほかの失敗」として投げるのか。記録は集約に数えない（`spec/domains/index.md:205`）ので、どちらに当たるかが読み取れない
  >    - 効く 1 か所: `createChangeNotification`
  >    - 引用: `spec/domains/webhook.md:665`「公開の変更の記録が無い場合の扱いは、index.md の「イベントの消費者と定期ジョブ」に従う」、`spec/domains/index.md:460`「次の四つの場合は、エラーにせず…。対象の集約が既に無い。…」

#### 申し送り 62

- 問い: `record` が送信を変えなかったときに `save` を呼ぶか
- 効く 1 か所: `spec/usecases/webhook.md` の共通の手続き「送信の試行」
- 読み手の引用:

  > 3. **（条件 3）`record` が送信を変えなかったときに `save` するかが決まらない**
  >    - 問い: `record` が渡された送信をそのまま返したとき（送信待ちでない、または別の試行）、`save` を呼ぶのか。呼ぶと、読み直しから確定までの間に別の書き込みがあれば `STALE_VERSION` を投げる。呼ばなければ何も起きない
  >    - 効く 1 か所: 共通の手続き「送信の試行」
  >    - 引用: `spec/usecases/webhook.md:45`「結果の記録は、一つの UnitOfWork。送信の読み直し（`findById`）、`record`、`save` を行う。書き込みは、送信ごとに `save` の一回」、`spec/domains/index.md:353`「現在と同じ値への変更は、…何も書かない」、`spec/testcases/webhook/sendRequestedDelivery.md:20`（`-15`）「エラーにせずに終える」

#### 申し送り 63

- 問い: `retryDueDeliveries` が `findDue` に渡す `limit` の値
- 効く 1 か所: `spec/usecases/webhook.md` の `retryDueDeliveries`
- 読み手の引用:

  > 4. **（条件 3）`retryDueDeliveries` の `findDue` に渡す `limit` が決まらない**
  >    - 問い: 起動ごとに `findDue` を呼ぶときの `limit` の値はいくつか（上限は 100）
  >    - 効く 1 か所: `retryDueDeliveries`
  >    - 引用: `spec/usecases/webhook.md:315`「`WebhookDeliveryRepository.findDue`（…前の呼び出しの `next` を渡し、`next` が `null` になるまで続きを読む）」、`spec/domains/webhook.md:669`「`findDue` の `limit` の上限は 100」

#### 申し送り 64

- 問い: 署名の計算を `@repo/core` のドメインの純粋な関数に置き、`WebhookSender` のアダプターと `verifyNotification` の両方から使うか
- 効く 1 か所: `spec/domains/webhook.md` の「WebhookSender」の署名の規則（`WebhookSender` のアダプターと `packages/client` の `verifyNotification`）
- 読み手の引用:

  > 5. **（条件 7）署名の規則を 2 か所で実装する**
  >    - 問い: 署名の計算（`X-Lane-Timestamp`、`.`、本文を連結した値の HMAC-SHA256）を、`WebhookSender` のアダプターと `packages/client` の `verifyNotification` がそれぞれ実装する。`@repo/core` のドメインに純粋な関数（例えば `NotificationSignature.sign` / `verify`）を置き、両方から使うか。この代案は、ドメインの境界も集約の分け方も変えない
  >    - 効く範囲: `WebhookSender` のアダプターと `verifyNotification`
  >    - 引用: `spec/domains/webhook.md:811`「署名は、`X-Lane-Timestamp` の値、`.`、本文のバイト列をこの順に連結した値の、HMAC-SHA256 である」、`spec/usecases/app-api.md:444`「`verifyNotification` | …「WebhookSender」の規則で署名を計算し直す」、`spec/usecases/app-api.md:352`「`packages/client` は、Schema ドメインの値と純粋な関数を `@repo/core` から使う」

### Identity と Workspace

#### 申し送り 25

- 問い: `completeAccessRecovery` で、`AccessRecovery.admit` に渡す回復依頼とアカウントを UnitOfWork の前と中のどちらで読むか
- 効く 1 か所: `spec/usecases/identity.md` の `completeAccessRecovery` のトランザクション境界
- 読み手の引用:

  > `completeAccessRecovery` で、`AccessRecovery.admit` に渡す回復依頼とアカウントを UnitOfWork の前と中のどちらで読むか（条件 3）
  > - 効く場所: `spec/usecases/identity.md` の `completeAccessRecovery` のトランザクション境界
  > - 引用（`spec/usecases/identity.md:135`）: 「一つの UnitOfWork（`recoveryRequestRepository` と `accountRepository` の読み取り、両方の `save`、…）。`PasswordHasher.hash` と `UsageLimiter.check` は、UnitOfWork の前に呼ぶ」。`admit` は「照合値の計算の前に呼ぶ」（`spec/domains/identity.md:519`）ので、`hash` の前に読み取りが要る。読み直す場合に `complete` へ渡す `admission.reset.account` と `save` の `expectedVersion` がどちらの読み取りのものかが決まっていない

#### 申し送り 26

- 問い: 新しいアカウントで受諾する場合に、事前の確認が参加の囲いを読まず `JoiningGuard.ticket(null)` を使うか
- 効く 1 か所: `spec/usecases/workspace.md` の `acceptInvitation` の「事前の確認」
- 読み手の引用:

  > 新しいアカウントで受諾する場合の、事前の確認の参加の囲いの読み取り（条件 3）
  > - 効く場所: `spec/usecases/workspace.md` の `acceptInvitation` の「事前の確認」
  > - 引用（`spec/usecases/workspace.md:132`）: 「`JoiningGuardRepository.findById`（そのアカウントの参加の囲い）、`JoiningGuard.ticket`」。アカウントを作る場合、ID は前段の `IdGenerator.generate` で決まり、事前の確認の時点で読む対象が無い。`JoiningGuard.ticket(null)` の 0 を使うことの明示が無い

#### 申し送り 27

- 問い: 所属の索引の修復で、`withdraw` の除外と取り下げの確定の `confirm` を、ページの UnitOfWork にまとめるか、組ごとにするか
- 効く 1 か所: `spec/usecases/workspace.md` の `repairMembershipIndex`
- 読み手の引用:

  > 定期ジョブの修復で、`withdraw` の項目の除外と、取り下げの確定で `Member` を読んだ組の `confirm` を、ページの `confirm`・`remove` の UnitOfWork にまとめるか、組ごとの UnitOfWork にするか。確定しなかった項目の件数の数え方もこれに依る（条件 3）
  > - 効く場所: `spec/usecases/workspace.md` の `repairMembershipIndex`
  > - 引用（`spec/usecases/workspace.md:256`）: 「`confirm` の組と `remove` の項目は、ページごとに、設置の区画の一つの UnitOfWork（書き込みは 2 回以下）。`withdraw` は「共通」の「所属の索引の修復」」。`spec/domains/workspace.md:732`〜`733` は、取り下げの確定と項目の除外を、それぞれ一つの UnitOfWork とする

#### 申し送り 28

- 問い: `JoiningGuard` の `generation` を持たず、`version` から求めるか
- 効く 1 か所: `spec/domains/workspace.md` の「JoiningGuard」
- 読み手の引用:

  > `JoiningGuard` の `generation` と `version` は、どちらも生成時の値が決まっていて `advance` だけで 1 ずつ進むので、常に `generation = version + 1` になる。成り立たない組を型が許す（条件 7。代案は、`ticket` を `version` から求めて `generation` を持たない形。ドメインの境界と集約の分け方を変えない）
  > - 効く場所: `spec/domains/workspace.md` の「JoiningGuard」
  > - 引用（`spec/domains/workspace.md:338`〜`339`）: 「`generation` | 参加の世代。生成時は 1。`advance` で 1 増える」「`version` | 生成時は 0。`advance` で 1 増える」

#### 申し送り 29

- 問い: 最後に利用したワークスペースを、`MembershipIndex` から別のポートに分けるか
- 効く 1 か所: `spec/domains/workspace.md` の「MembershipIndex」
- 読み手の引用:

  > `MembershipIndex` が、所属の索引の項目と、アカウントごとの最後に利用したワークスペースの二つを保存する（条件 7。代案は、最後に利用したワークスペースを別のポートに分ける形。ドメインの境界と集約の分け方を変えない）
  > - 効く場所: `spec/domains/workspace.md` の「MembershipIndex」
  > - 引用（`spec/domains/workspace.md:1214`）: 「アカウントとワークスペースの組ごとに、項目の状態（`joining` / `joined`）と世代を持ち、アカウントごとに、最後に利用したワークスペースを持つ」

#### 申し送り 65

- 問い: `AccountName`・`PlainPassword`・`WorkspaceName` の文字を、コードポイントで数えるか、UTF-16 のコード単位で数えるか
- 効く 1 か所: `spec/domains/identity.md` と `spec/domains/workspace.md` の各値オブジェクトの `create`
- 読み手の引用:

  > **申し送り A（条件 3）名前・パスワード・ワークスペースの名称の「文字」の数え方**
  >
  > - 問い: `AccountName`（1〜100 文字）、`PlainPassword`（12〜128 文字）、`WorkspaceName`（1〜100 文字）の文字を、コードポイントで数えるか、UTF-16 のコード単位で数えるか
  > - 効く 1 か所: 各値オブジェクトの `create`（`spec/domains/identity.md:276-277`、`spec/domains/workspace.md:371`）
  > - 引用: `identity.md:277`「`PlainPassword` | `string`（ブランド） | 12 文字以上 128 文字以下。文字の種類は問わない。…」。Schema と Media は自分のファイルで「文字数は Unicode のコードポイントで数える」と定める（`spec/domains/schema.md:993`、`spec/domains/media.md:490`）が、Identity・Workspace・common には同じ定めが無い

#### 申し送り 66

- 問い: 宛先のアカウントが無く、別のアカウントでログインしている人が名前とパスワードで受諾した場合、`email_mismatch` で拒否するか、宛先のアカウントを作って参加させるか
- 効く 1 か所: `spec/usecases/workspace.md` の `acceptInvitation` の入力と入口
- 読み手の引用:

  > **申し送り B（条件 3）宛先のアカウントが無く、別のアカウントでログインしている人が、名前とパスワードで受諾した場合**
  >
  > - 問い: 入口が、ログイン中のセッションを無視して「アカウントを持たない人」の入力（名前、パスワード）を渡した受諾を、`email_mismatch` で拒否するか、宛先のアカウントを作って参加させるか
  > - 効く 1 か所: `acceptInvitation` の入力と入口（`spec/usecases/workspace.md:127-129`「入力: 招待の値と、次のどちらか / アカウントを持たない人: 名前、パスワード / アカウントを持つ人: セッションのアカウント」）
  > - 引用: `spec/domains/workspace.md:948`「ログインしていない人と、アカウントを作って参加する人は `null`」（`viewer` が `null` なので `email_mismatch` にならない）。上流は `spec/scenario/authentication.md:45`「招待の宛先と異なるメールアドレスのアカウントでログインしている場合、CMS は参加を承認させず、宛先が異なることを示す」。テストケースは宛先のアカウントがある場合だけを持つ（`TC-workspace-acceptInvitation-21`、`TC-workspace-inspectInvitation-03`）。画面（P04 の「宛先が異なる」）は内容の確認の段で止めるので、細工した要求だけが当たる

#### 申し送り 67

- 問い: `previewMemberRemoval` をドメインの語で名付け直すか。`listMembers` の出力の説明から、画面の確認の求め方を外すか
- 効く 1 か所: `spec/usecases/workspace.md` の `previewMemberRemoval` と `listMembers`
- 読み手の引用:

  > **申し送り C（条件 6）解除の影響の確認と多要素認証の確認のユースケースが、画面の確認の語彙で書かれている**
  >
  > - 問い: `previewMemberRemoval` を、確認の画面の段（preview）でなく、ドメインの語（例: 解除するメンバーが発行した有効なトークン）で名付け直すか。`listMembers` の出力の説明から、画面の確認の求め方を外すか
  > - 効く 1 か所: `spec/usecases/workspace.md` の `previewMemberRemoval` と `listMembers`
  > - 引用: `spec/usecases/workspace.md:166`「## メンバーの利用の解除の影響を確かめる（`previewMemberRemoval`）」、`:168`「解除の確認に示す、…」、`:150`「権限の変更（WS-02）と所有者の変更（WS-04）の確認は、対象のメンバーが通知設定の権限（`notification:manage`）を新たに持つかどうかを、この権限の組から求める」

### Token と Audit

#### 申し送り 30

- 問い: 操作履歴の対象が現在もあるかの判定を、Audit のドメインの関数として定めるか
- 効く 1 か所: `spec/usecases/audit.md` の `getAuditLogEntry`
- 読み手の引用:

  > 操作履歴の対象が「現在もある」かの判定を、ドメインが持たない（条件 6、ビジネスロジックの配置）。
  > - 問い: 対象の種類ごとの判定（トークンは `standing` が `active` のときだけ、招待は期限内で受諾も取り消しもされていないときだけ、フォームは現行スキーマに同じ `FormId` があるときだけ「ある」）を、Audit のドメインの関数として一文で定めるか
  > - 効く 1 か所: `spec/usecases/audit.md` の `getAuditLogEntry`
  > - 引用: `spec/domains/audit.md:231`「対象が現在もあるかは、…`getAuditLogEntry` が、対象の種類ごとに、対象を所有するドメインの読み取りで求める。種類ごとの条件は、ユースケーステスト（…getAuditLogEntry.md）が定める」、`spec/usecases/audit.md:31`「対象が現在もあるかは、`operation.target` の種類ごとに、対象を所有するドメインの次の読み取りと判定で求める」

#### 申し送り 31

- 問い: 現行スキーマに無い紐付け済みの要素だけを持つトークンを、一覧で「範囲が空」と示すか
- 効く 1 か所: `spec/usecases/token.md` の `listTokens`
- 読み手の引用:

  > 現行スキーマに無い紐付け済みの要素だけを持つトークンの「範囲が空」の示し方（条件 3）。
  > - 問い: 反映の確定と並行した発行で、削除したモデルの要素を持って残ったトークン（`spec/testcases/token/issueToken.md:16` の後者）は、`TokenScope.isEmpty` が偽で、示す要素も無い。一覧で「範囲が空」と示すか
  > - 効く 1 か所: `spec/usecases/token.md` の `listTokens`
  > - 引用: `spec/domains/token.md:267`「現行スキーマに無い要素は、トークンの削除まで範囲に残り、どの対象にも当たらず、範囲を示すときに含めない」、`:701`「`isEmpty` は、`selection` で要素が無ければ真」、`spec/usecases/token.md:82`「`TokenScope.isEmpty`」、`spec/scenario/workspace-admin.md:219`「範囲に選んだモデル・フォームがすべて削除されたトークンは、どの対象も操作できない。CMS は一覧で範囲が空であることを示す」

#### 申し送り 32

- 問い: 承認済みの依頼の確認が示す「承認の時点のワークスペース」を、何から読み、どの値で示すか
- 効く 1 か所: `spec/usecases/token.md` の `getDeviceAuthorization`
- 読み手の引用:

  > 承認済みの依頼の確認が示す「承認の時点のワークスペース」の求め方（条件 3）。
  > - 問い: 名称を何から読み、どの値で示すかを決めるか（`resolveAccountWorkspaces` の列に `approval.workspaceId` があり、`MemberAccess` が `granted` のときだけ示す、など）。テストケースは結果を決めているが、ユースケースは読むものを挙げていない
  > - 効く 1 か所: `spec/usecases/token.md` の `getDeviceAuthorization`
  > - 引用: `spec/usecases/token.md:297`「…所属ワークスペースの列（…）、承認の時点のワークスペース（ID と名称）」、`spec/testcases/token/getDeviceAuthorization.md:13`「承認の後に、承認したメンバーが W の利用を解除された、または、W が多要素認証を必須にし、承認したアカウントは多要素認証を設定していない | … | 依頼の状態 `approved` を返す。承認の時点のワークスペースを示さない」

#### 申し送り 68

- 問い: `DeviceApprovalEligibility` の判別子 `selectable` を、承認の対象にできるかを表す語に改めるか
- 効く 1 か所: `spec/usecases/token.md` の `getDeviceAuthorization`
- 読み手の引用:

  > 4. **ユースケースの出力に入る画面の語彙**
  >    - 問い: `DeviceApprovalEligibility` の判別子 `selectable`（選べる）を、承認の対象にできるかを表す語に改めるか
  >    - 効く 1 か所: `getDeviceAuthorization`
  >    - 引用: `spec/domains/token.md:1141-1148`（`selectable: true` / `selectable: false`）、`:1171`「承認の画面を開いたアカウントが所属するワークスペースの一つを、依頼の対象に選べるかを判定する」、`spec/usecases/token.md:298`（出力が `DeviceApprovalEligibility` を持つ）

#### 申し送り 69

- 問い: `GrantedTokenAccess` を、`actor.kind` と `designation.binding` で対応する直和にするか
- 効く 1 か所: `spec/domains/token.md` の `GrantedTokenAccess`
- 読み手の引用:

  > 5. **トークンの認可結果で、実行者と表示の元が対応しない組を型が許す**
  >    - 引用: `spec/domains/token.md:923-932`。`GrantedTokenAccess` の `actor: TokenActor` と `designation: TokenDesignation` は互いに独立している。`appToken` と `binding: "member"` の組を型が許す。受ける側の `spec/domains/audit.md:111-123` の `AuditActorSource` は、種類ごとに対応させている
  >    - 代案: `GrantedTokenAccess` を、`actor.kind` と `designation.binding` で対応する直和にする。操作履歴と `Performer` を作る各ユースケースで、絞り込みの分岐が無くなる

#### 申し送り 70

- 問い: 操作履歴の変更の内容の項目を、`AuditOperation` の変種ごとに型で持つか
- 効く 1 か所: `spec/domains/audit.md` の `AuditChange`
- 読み手の引用:

  > 6. **操作履歴の変更の内容の項目名を、操作の種類ごとに型で表していない**
  >    - 引用: `spec/domains/audit.md:169`「`AuditChange = Readonly<{ field: string; …}>`」、`:225`「項目の名前と意味、値を `AuditValue` で表す形は、その操作を行うユースケースが定める」。例: `spec/usecases/token.md:148`（`origins`、`usageLimitMax`、`usageLimitWindowMs`）、`:487`（`baseUrl`）
  >    - 代案: `AuditOperation` の変種ごとに、`changes` の項目を型で持つ。`preview.url_changed` に `baseUrl` 以外の項目が入る、という起こり得ない状態を排除でき、P25 が項目名を表示する側との対応も型で決まる

### Media

#### 申し送り 33

- 問い: 失敗した派生形式の「失敗の理由」を、どの振る舞いで求めるか
- 効く 1 か所: `spec/usecases/media.md` の「メディアを取得する」（`getMedia`）の「使用するドメインの振る舞い・ポート」
- 読み手の引用:

  > 失敗した派生形式の「失敗の理由」をどの振る舞いで求めるか。`statuses` は生成状況だけを返す。失敗の状態でも、定義が現行と異なれば `generating` として示すので、理由を示すかどうかがこの判定と絡む。効く 1 か所は `getMedia`（`spec/usecases/media.md`「メディアを取得する」の「使用するドメインの振る舞い・ポート」L168）。
  > - `spec/domains/media.md` L387-388「状態の定義…が、その定義から `key` を除いた値と異なる | `generating`」「それ以外 | 状態の `status`」
  > - `spec/testcases/media/getMedia.md` L5「`failed` の派生形式は失敗の理由を返し、生成済みとして返さない」
  > - `spec/pages/index.md` L395「派生形式の生成中・失敗: 派生形式が生成中または失敗のとき。失敗の理由を示す」

#### 申し送り 34

- 問い: `MediaName`・`MediaSearchInfo`・`MediaDescriptionText` の `create` は、前後の空白を除いた値を保持するか
- 効く 1 か所: `spec/domains/media.md` の「値オブジェクト」
- 読み手の引用:

  > `MediaName`、`MediaSearchInfo`、`MediaDescriptionText` の `create` は、前後の空白を除いた値を保持するのか、入力をそのまま保持するのか。検証は「前後の空白を除いて」数えるが、保持する値が書かれていない。`fromFileName` だけは空白を除くと明記している。効く 1 か所は Media の値オブジェクト（`spec/domains/media.md`「値オブジェクト」）で、`MediaProfile.describe` の「現在の値と等しければ」の判定と、`findPage` の部分一致はその結果に従う。
  > - `spec/domains/media.md` L496「`MediaName` | 前後の空白を除いて 1 文字以上 200 文字以下」
  > - 同 L527「`fromFileName` は、ファイル名の前後の空白を除き、先頭から 200 文字までを名称にする」

#### 申し送り 35

- 問い: 一覧の検索で大文字と小文字を区別しないとき、英字の外の文字も同一視するか
- 効く 1 か所: `spec/domains/media.md` の「MediaRepository」の `findPage`（アダプター）
- 読み手の引用:

  > 一覧の検索の「英字の大文字と小文字を区別しない」で、英字の外の文字（`Ä` と `ä` など）を同一視するかどうか。JavaScript の `toLowerCase` で書いた in-memory 実装は同一視するが、SQLite の `LIKE` は ASCII の外を同一視しない。効く 1 か所は `MediaRepository.findPage` のアダプター。
  > - `spec/domains/media.md` L838「前後の空白を除いた文字列が、`profile` の `name` または `searchInfo` に部分一致する。英字の大文字と小文字を区別しない」

#### 申し送り 36

- 問い: `schema.applied` の処理で `scan` に渡す `limit` の値
- 効く 1 か所: `spec/usecases/media.md` の `applyDerivativeDefinitions`
- 読み手の引用:

  > `schema.applied` の処理で、`scan` に渡す `limit` の値。`scan` は上限（`Pagination.maxLimit`）だけを定め、ユースケースは渡す値を書いていない。効く 1 か所は `applyDerivativeDefinitions`。
  > - `spec/usecases/media.md` L336「`scan` を `mediaId` の昇順に、返る件数が `limit` より少なくなるまで繰り返し」
  > - `spec/domains/media.md` L1216「`limit` の上限は `Pagination.maxLimit`」

#### 申し送り 37

- 問い: 一つの UnitOfWork で公開使用の記録と非公開化を両方書いたとき、どちらの理由で拒否するか
- 効く 1 か所: `spec/testcases/ports/mediaRepository.md` の TC-20 と `spec/testcases/ports/mediaUsageRepository.md` の TC-28・29（`MediaRepository` と `MediaUsageRepository` のアダプター）
- 読み手の引用:

  > 一つの UnitOfWork で、公開使用の記録とそのメディアの非公開化を両方書いた場合に、どちらの理由で拒否するか。ポート適合テストはどちらの理由も認めており、期待結果が一つに決まらない。両方を一つの UnitOfWork で書くユースケースは無いので、効く 1 か所は `MediaRepository` と `MediaUsageRepository` のアダプター。
  > - `spec/testcases/ports/mediaRepository.md` L56（TC-20）「`ConflictError` になる。理由は `MEDIA_IN_PUBLIC_USE` または `MEDIA_NOT_PUBLIC`」
  > - `spec/testcases/ports/mediaUsageRepository.md` L55-56（TC-28、TC-29）「理由は `MEDIA_NOT_PUBLIC` または `MEDIA_IN_PUBLIC_USE`」「理由は `MEDIA_NOT_FOUND` または `MEDIA_IN_USE`」

#### 申し送り 71

- 問い: 一覧の検索の「前後の空白」は全角空白（U+3000）を含むか
- 効く 1 か所: `spec/domains/media.md` の `MediaRepository.findPage`（アダプター）
- 読み手の引用:

  > **S-1. `findPage` の検索語で、ASCII 以外の文字の大文字・小文字と、「空白」の範囲**
  > - 問い: 「英字」は ASCII の A–Z だけを指すのか（全角英字、`É`/`é` などを同じとみなすか）。「前後の空白」は全角空白（U+3000）を含むか
  > - 効く 1 か所: `MediaRepository.findPage` のアダプター（`MediaListFilter.matches` を使うかどうか）
  > - 引用: `spec/domains/media.md:838`「英字の大文字と小文字を区別しない。`null` と、空白を除いて空になる文字列は絞り込まない」

#### 申し送り 72

- 問い: `restartStalledDerivatives` が返す「失敗にした件数」を、ユースケースが前後の状態を比べて数えるか、振る舞いが返すか
- 効く 1 か所: `spec/usecases/media.md` の `restartStalledDerivatives`
- 読み手の引用:

  > **S-2. `restartStalledDerivatives` が返す「失敗にした件数」の求め方**
  > - 問い: `MediaDerivatives.restartStalled` は、失敗にしたキーを返さない。ユースケースが前後の状態を比べて数えてよいか、それとも振る舞いが件数を返すか
  > - 効く 1 か所: `restartStalledDerivatives`
  > - 引用: `spec/usecases/media.md:351`「**出力**: そのワークスペースで、生成を始め直した派生形式の件数と、失敗にした派生形式の件数」。`spec/domains/media.md:329-332` の `restartStalled` は `DerivativesChange<…>` だけを返す

#### 申し送り 73

- 問い: `listMedia` で管理情報が揃わずに落としたメディアを、総件数 `count` から引くか
- 効く 1 か所: `spec/usecases/media.md` の `listMedia`
- 読み手の引用:

  > **S-3. `listMedia` で途中のメディアが消えたときの総件数**
  > - 問い: `findPage` の後で管理情報が揃わずに落としたメディアを、総件数 `count` から引くか
  > - 効く 1 か所: `listMedia`
  > - 引用: `spec/testcases/media/listMedia.md:9`（TC-media-listMedia-05）「画像だけを返す」。`count` には触れていない

#### 申し送り 74

- 問い: TC-ports-mediaRepository-81〜84 の前提の三つの画像を、キーごとに同じ定義で作るか
- 効く 1 か所: `spec/testcases/ports/mediaRepository.md` の TC-ports-mediaRepository-81〜84
- 読み手の引用:

  > **S-4. TC-ports-mediaRepository-81〜84 の `definitions` の作り方**
  > - 問い: 画像 A・B・C が同じキーに違う定義の状態を持つと、記法の「キーごとに、その状態の定義と等しい定義の列」が一つに決まらない。前提の三つの画像を、キーごとに同じ定義で作ると決めてよいか
  > - 効く 1 か所: `spec/testcases/ports/mediaRepository.md` の該当ケース
  > - 引用: `spec/testcases/ports/mediaRepository.md:16`「`derivativeStatuses` を指定する `filter` の `definitions` は、断りが無い限り、前提の画像の派生形式の記録が持つキーごとに、その状態の定義と等しい定義の列」

### Installation

#### 申し送り 39

- 問い: 復旧の出力に、設置が利用再開前であることを含むか
- 効く 1 か所: `spec/usecases/installation.md` の `restoreInstallation` とそのテストケース
- 読み手の引用:

  > 「バックアップから設置全体を復旧する」の出力に、設置が利用再開前であることを含むかどうか。
  > - 効く 1 か所: `restoreInstallation`（ユースケースとそのテストケース）。
  > - 引用: `spec/usecases/installation.md:405`「**出力**: 復旧した（復旧点）」。`spec/testcases/installation/restoreInstallation.md:5`（TC-01）「復旧点（バックアップの取得日時）と、設置が利用再開前であることを返す」。

#### 申し送り 40

- 問い: `BootReadiness` の設定の規則を、`system_mail` の例外でなく、設定ごとの「宣言しなくてよい」で表すか
- 効く 1 か所: `spec/domains/installation.md` の「BootReadiness」
- 読み手の引用:

  > `BootReadiness` の設定の規則が、`system_mail` だけの例外で成り立っている。
  > - 効く 1 か所: `spec/domains/installation.md` の「BootReadiness」。
  > - 引用: `spec/domains/installation.md:732`「`not_declared` の `data_store`、`media_store`、`secret_key`、`public_url` は `setting_missing`。`not_declared` の `system_mail` は、外部メールを使えない設置として受け付ける」。設定ごとに「宣言しなくてよい」を持たせる構造にすれば、例外が消える。ドメインの境界と集約の分け方は変わらない。

#### 申し送り 41

- 問い: データの更新を、`InstallationEnvironment` から別のポートに分けるか
- 効く 1 か所: `spec/domains/installation.md` の「InstallationEnvironment」
- 読み手の引用:

  > `InstallationEnvironment` が、実行環境の読み取りと、保存済みのデータの更新という 2 つの責務を持つ。
  > - 効く 1 か所: `spec/domains/installation.md` の「InstallationEnvironment」。
  > - 引用: `spec/domains/installation.md:1263`「目的: 設置の実行環境から、容量、データの版、更新を持つ版、設置の公開の URL、復旧できる大きさの上限を取得し、保存先と保管先の動作を確かめ、保存済みのデータを更新する」。`updateData` だけが設置のデータを書き、「取得・置き換え・更新の排他」に加わる。データの更新を別のポートに分けても、ドメインの境界と集約の分け方は変わらない。

#### 申し送り 75

- 問い: 利用の再開が出力する「再開した後の設置の状態」は、記録を消した後に求め直した値か、消す前の確認から決まる値か
- 効く 1 か所: `spec/usecases/installation.md` の `resumeInstallation`
- 読み手の引用:

  > **利用の再開が出力する「再開した後の設置の状態」は、記録を消した後に状態を求め直した値か、消す前の確認から決まる値か**（条件 3）
  > - 効く 1 か所: `resumeInstallation`
  > - 引用: usecases/installation.md 463 行「**出力**: 再開した後の設置の状態（`InstallationState` の `kind`）」、477 行（状態の確認は消す前にだけ書かれている）

#### 申し送り 76

- 問い: 導入時の動作確認は「書き込みが無い」と言えるか（`probe` は保存先とメディアの保管先に確認用の値を書く）
- 効く 1 か所: `spec/usecases/installation.md` の `runSetupCheck`
- 読み手の引用:

  > **導入時の動作確認は「書き込みが無い」のか。`probe` は保存先とメディアの保管先に確認用の値を書く**（条件 4）
  > - 効く 1 か所: `runSetupCheck`
  > - 引用: usecases/installation.md 196 行「不要。書き込みが無い」と、domains/installation.md 1287 行「`data_store` では、保存先に確認用の値を書き、読み出して一致を確かめ、取り除く」

#### 申し送り 77

- 問い: `capture` は、ほかの取得中の写しを「初めに」消すのか、拒否のときは「消さずに」終えるのか
- 効く 1 か所: `spec/domains/installation.md` の `BackupStore.capture`
- 読み手の引用:

  > **`capture` は、ほかの取得中の写しを「初めに」消すのか、拒否のときは「消さずに」終えるのか（拒否するかどうかを決める前に消してはならない）**（条件 4）
  > - 効く 1 か所: `BackupStore.capture`
  > - 引用: domains/installation.md 1174 行「初めに、取得中のまま残っているほかのバックアップの写しを消す。続けて…取得する」と、1219 行・1227 行「写しを取らず、…ほかの写しも消さずに、`ConflictError`」

#### 申し送り 78

- 問い: 区画の外のポート（`BackupStore`）が返す `ALREADY_EXISTS` は、common の定義（「同じ区画に」）に当たるか
- 効く 1 か所: `spec/domains/installation.md` の `BackupStore.capture` / `complete`
- 読み手の引用:

  > **区画の外のポート（`BackupStore`）が返す `ALREADY_EXISTS` は、common の定義（「同じ区画に」）に当たるか**（条件 4）
  > - 効く 1 か所: `BackupStore.capture` / `complete`
  > - 引用: common.md 833 行「`ALREADY_EXISTS` | 同じ区画に、同じ ID の集約が既にある」と、domains/installation.md 1174・1176 行（同じ `id` のバックアップに `ALREADY_EXISTS`）

#### 申し送り 79

- 問い: 「取得・置き換え・更新の排他」を、設置のデータ全体を扱う一つのポートが持つ形にするか
- 効く 1 か所: `spec/domains/installation.md` の「取得・置き換え・更新の排他」
- 読み手の引用:

  > **「取得・置き換え・更新の排他」は 1 か所で定めているが、三つのポート（`BackupStore`、`InstallationEnvironment.updateData`、`UnitOfWorkProvider.run`）のアダプターが状態を共有することを要する。設置のデータ全体を扱う操作を一つ増やす（例: データの書き出し）と、表と三つのアダプターに広がる。代案（データ全体を扱う一つのポートが排他を持つ）は、ドメインの境界と集約の分け方を変えない**（条件 7）
  > - 効く 1 か所: 「取得・置き換え・更新の排他」
  > - 引用: domains/installation.md 1214 行「写しの取得（`capture`）、置き換え（`restore`）、データの更新（`InstallationEnvironment.updateData`）、設置のデータへの書き込み（UnitOfWork）が重なったときの結果は、この表だけが定める」

#### 申し送り 80

- 問い: 終了前の確認の名簿の状態を、`string` でなく、あり得ない値を排除する型で表すか
- 効く 1 か所: `spec/domains/installation.md` の `WorkspaceClosure.preview`
- 読み手の引用:

  > **終了前の確認の名簿の状態が `string` で、あり得ない値を型で排除していない（依存を避けるため）**（条件 7）
  > - 効く 1 か所: `WorkspaceClosure.preview`
  > - 引用: domains/installation.md 816 行 `workspace: WorkspaceRef & Readonly<{ status: string }>;`、837 行「（`status`。値は Workspace が定める）」
