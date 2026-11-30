# CLAUDE.md — きゅうり生育予測ノート（摘心栽培）

施設キュウリの摘心栽培向けに、生育予測・かん水量・液肥量を計算するWebアプリ。
GitHub Pages で公開する静的サイトで、ビルドは行わない。

作業フォルダは `D:\AI_claude\cucumber-fertilizer-planner\`（GitHub リポジトリ `y-ookuma/cucumber-fertilizer-planner` の複製）。
`main` ブランチに push すると GitHub Pages に反映される。

## ファイル構成

| ファイル | 内容 |
|---|---|
| `index.html` | アプリ本体（HTML・CSS・JSを1ファイルに収めている。約500KB） |
| `README.md` | 利用者向け説明書。**本文の正本** |
| `doc/【マニュアル】施設きゅうりの摘心栽培における生育予測に基づいた栽培管理導入マニュアル.pdf` | 計算方法の根拠となるマニュアル（表2-1, 2-3, 2-7, 5-1, 図4-2 など） |
| `doc/回帰分析の考え方*.html` | 回帰分析の解説ページ |
| `doc/【記録】生育調査シート.pdf` | 調査用紙（「生育調査を記録する」カードと同じ並び、A4縦2ページ・5回分）。入力項目を変えたら作り直す |
| `doc/【記録】灌水・施肥記録シート.pdf` | 潅水・施肥の手書き用紙（A4縦2ページ・1か月分。列は「毎日の記録」の潅水の欄＋天気・回数・希釈倍率・給液EC・目安L）。元は `tools/doc_src/【記録】灌水・施肥記録シート.html`、headless Chrome の `--no-pdf-header-footer --print-to-pdf` で作る。「📤 出力」の `btnExportIrrSheet` から開く |
| `doc/【論文】Blanco_Folegatti2005_*.pdf` | 参照論文（CC BY-NC 4.0 のためリポジトリに収録） |
| `doc/【検証3】論文とマニュアルの突き合わせとアプリの対応表.pdf` | 東出ら2012とマニュアルの突き合わせ・アプリの対応状況（自作。アプリの対応が変わったら作り直す） |
| `doc/【検証2】マニュアルの食い違いとアプリの対応表.pdf` | マニュアル内の食い違い8項目・作成元の回答（2026-10）とアプリの採り方（自作。A4横1枚。対応が変わったら作り直す） |
| `doc/【検証1】マニュアルの根拠の弱い点と対応案.pdf` | マニュアルの根拠の弱い点・論文で補えた点／補えない点・作成元の回答（2026-10）と、アプリ・現場・作成元の対応案（自作。A4横3枚。対応が変わったら作り直す） |
| `tools/doc_src/` | 検証1・検証2のPDFの元のHTML。直したら Edge で印刷する（`msedge --headless=new --no-pdf-header-footer --print-to-pdf=出力.pdf file:///…html`）。PDFだけを直接直さない |
| `doc/【論文】東出ら2012_*.pdf`・`doc/【論文】安ら2015_*.pdf` | 参照論文。再配布の許可がないため `.gitignore` で除外し、手元だけに置く。GitHub に上げない。`.gitignore` は接頭辞が付いても外れるよう `doc/*東出ら2012_*.pdf` の形にしてある。`git add -A doc` の前に `git status` で確認する |
| `data/rac.json` | RACコード表（登録番号→農薬名・RACコード・有効成分）。GitHub Actions が毎週作り直す。手で編集しない |
| `tools/build_rac.py` | ACFinder の `acis.db`・`spec.db` から `data/rac.json` を作るスクリプト |
| `.github/workflows/rac-update.yml` | 毎週月曜 6:00（JST）に macs-labo/macs の DB を取得して `data/rac.json` を更新・コミットする。DB本体はコミットしない（FAMICデータの再配布になるため） |
| `privacy.html` / `terms.html` / `icon` / `LICENSE` | 公開用の付属ファイル |

## アーキテクチャの要点

- データは `state` オブジェクトにまとめ、`saveState()` で window.storage → IndexedDB（DB `kyuuri`・ストア `kv`）→ localStorage の順に保存する。
  - localStorage は約5MBで上限に達したため IndexedDB に移した。`loadState()` は保存時刻 `at` を比べて新しい方を読み、localStorage にしか無いデータは IndexedDB へ移してから消す。
  - 起動時に `navigator.storage.persist()` で永続保存を依頼する。
  - 保存中（`savePending>0`）と保存失敗中（`saveFailed`）は、`beforeunload` でタブを閉じる前の確認を出す。
- Google Sheets 同期は GIS の OAuth トークン（約1時間）を使う。`push()` / `pull()` が送受信する。
- 外気象は Open-Meteo API から取得する。
- 変更の検知は `changeSeq` と `state.auth.dirty` / `dirtyAt` で行い、自動同期は3秒のデバウンスで `push(true)` を呼ぶ。
- スプレッドシートは11シート（観察項目 `state.obs` を作業項目 `state.tasks` と同じ作りで追加。毎日の記録の `obs` 列）：`SHEET_ORDER`、`SH`（列定義）、`SHKEY` で定義している。

## 守るべき設計ルール（決定済み）

1. **時刻はJSTのみを扱う。** UTCのデータは9時間ずれて昼温・夜温・DIFが崩れる。READMEにも明記済み。
2. **DIFの大小だけで栄養成長・生殖成長の向きを示さない**（2026-10-05 に変更。2026-09-24〜は表2-7の向きで表示していた）。
   - 根拠：岩手県農業研究センターの回答（2026-10）。本文p.15と表2-7の食い違いは見直し中で、表2-7は削除を含め検討。どちらの向きも確定していない。DIF単独の作用と変温管理全体の調整を区別してほしいとの依頼。
   - `plan()` の「昼夜温差 DIF」の行は、草勢で決める夜温（強める＝低く、弱める＝高く）だけを示す。栄養・生殖の調整は変温管理モデル（表2-1、平均気温・DIF・高温時間帯・夕方の降温の組み合わせ）で示す。
   - 早見表（表2-7）は参考として残し、DIFの欄に見直し中の注記を付ける。
   - 節間長の読み方（長い＝栄養、短い＝生殖。表3-1）は変えない。
3. **いまの側の判定は `dev`（平準点より上か下か）の符号で行う。**
   - 相関の符号が変わる日数（茎16日・節間12日）は「平準点を通過する日」。
   - 負の相関が最大になる日数（32日・24日）は「反対側のピーク」。
   - 自分のハウスの周期の目安（`ownCycle`・カード `cardCycle`）：補間しない実測値を直線で傾き除去し、三角形の重み（±`CYC_WIN`=7日、差0日は r=1）で日数ごとの自己相関を出し、正→負の日数を「平準点を通過」、その後の最小を「反対側のピーク」とする。調査10回以上・期間42日以上で表示。**予測（`analyse`）はマニュアルの16日・12日のまま**で、推定値は確認用。
4. **管理強度（マニュアル図4-2）**
   - 平準点から離れていく局面＝強、戻る局面＝弱。
   - 振れ幅＝|dev|：小 <0.34、中 <0.67、大 それ以上（`SWING_MID` / `SWING_BIG`）。
5. **かん水係数はマニュアル表2-3の範囲内にする。** 現在の値は 160/140/110/90/70。
   - 飽差の補正（`vpdFactor`：1+(飽差−4.5)×0.06、0.85〜1.20）は本アプリの仮置きで、マニュアル・論文由来ではない。画面とREADMEにそう明記している。使う・使わないは `state.vpdCorr`（未設定＝使う）で選び、「設定」シートの `vpdCorr` 列（on/off）で同期する。
   - 液肥のN/K比は表2-5の目安 0.6〜1.5（`NK_MIN`／`NK_MAX`）を外れたら「目安の範囲外」と表示する（`nkOut`・`nkCell`）。候補の選び方（`fertPick`）は変えず、表示と注意書きで知らせる。
6. **LAIは東出ら（2012）にもとづいて扱う。**
   - 受光率 f = 1 − e^(−1.17・LAI)（`LAI_K`）。適正の目安 1.5〜2.5（`LAI_LOW` / `LAI_HIGH`、論文の「LAI 2で約90%」から決めた本アプリの値）。
   - 調査記録の LAI を日ごとに線形補間（`laiSeries`、定植日は 0）。LAI の記録があれば作物係数は `kcForLai`（LAI 2.0 で 1.0）、なければ `kcForDays`。
   - NARO式（安ら 2015 野菜茶研報14）：RLA(n)=0.896/(1+14.811e^(−0.51n))、株葉面積＝∫₀ᴺRLA×最大葉面積（`rlaIntegral`・`laiFromLeaves`）。最大葉面積は Blanco・Folegatti 2005 の 0.88LW−4.27（cm²）。「摘心後」モード（葉数×0.896×最大葉）は本アプリの簡略化で論文の検証外。葉の測定は株ごとに入力し（`leafGrid`、株1〜6）、株ごとの値を `lcModeP`・`lcNP`・`lcLP`・`lcWP`（株の位置を保つ配列、空欄は null）に保存する。LAI欄には各株LAIの平均を入れる。`lcN`・`lcL`・`lcW` は3項目がそろった株の平均、`lcMode` は grow／pinched／mixed（以前の版との互換とCSV用）。
   - 光から見た収量の目安（第3段階）：見込み収量＝Σ受光量×LUE（既定0.85、幅0.69〜1.00）×果実分配率（定植40日0.56→98日0.79を直線、`fracAuto`）÷果実乾物率（`npkDM`、既定5.0%）。LUE・分配率の手入力は `state.lightModel`（端末のみ、シート同期なし）。
   - 果実乾物率の既定は 5.0%（東出ら 2012 の実測。以前は 4.0%）。
   - ハウスに被覆資材（`cover`、`COVER_GROUPS` から選択または手入力）・被覆の層数（`layers`＝一重／二重／三重以上）・遮光カーテン（`shade`＝なし／あり）・遮光率（`shadeRate`、%手入力）・実測の透過率（`tauManual`、%）を登録できる。
   - 透過率 `houseTau`＝1層の目安（`COVER_TAU`）^層数 × `TAU_FRAME`(0.85)。実測値があれば優先。遮光は屋外日射 `SHADE_ON_WM2`(800W/m²) 以上の時刻だけ（1−遮光率）を掛ける。目安の数値は本アプリの仮置きで、論文由来ではない。
   - `lightInHouse` が外気由来（`wxf`）の r・rdir・rdif・par にだけ透過率を掛ける。保存値は屋外のまま、`envDaily` の集計時に換算する。日射比例かん水（外気象の予報 `wxCache`）は対象外。
   - 受光量 `ipar`＝受光率（補間LAI）×積算PAR。環境表の列・日計CSV・回帰分析のXに追加。
7. 外気象で補った値には `wxf` フラグを付け、画面では `外` マーク（`WX_MARK`）で示す。回帰では白抜きの点として区別する。
8. 回帰分析のYは「日次収量」を推奨する。持出養分は少なめに出る旨の注記がある（`YIELD_REG_WARN` / `NUTRIENT_SCOPE_NOTE`）。
9. **収量は毎日の記録の合計を優先する**（`effectiveYield`）。
   - 生育調査の手入力値は、その期間に毎日の記録の収量が1日も無いときだけ使う。
   - 見込み収量（`npkYieldSuggestion`）は毎日の記録の直近14日（`YIELD_SUGGEST_DAYS`）から1日あたりの収量を出す。毎日の記録が無ければ生育調査の直近2回分を使う。
10. **開花数・着果数は株ごとに保存する**（`flowerP`・`fruitP`、株の位置を保つ配列）。`flower`・`fruit` は合計として残す。
    - `fruitStats` が1株あたり開花数・着果数と着果率（両方を入れた株の着果数合計÷開花数合計）を出す。
    - 株ごとの値がない以前の記録は、合計÷測定株数（茎径か節間長の株数）を近似とし `est:true` で表示に「近似」を付ける。
    - シートでは株ごとの配列を空白区切り、空欄は `-` で書き出す（`cellOut`／`PLANT_COLS`）。
11. データを失う操作（同日の記録の上書き、各種の削除、未送信の変更がある状態での取り込み）には確認ダイアログを出す。
12. **岩手県農業研究センターの開発・監修・推奨ではないことを、READMEと利用画面の両方で示す**（同センターの依頼、2026-10）。
   - 全タブ上部の帯 `#disclaimer`、フッター、PDF出力の `.print-disc` に表示する。帯の「位置づけと由来の説明」とバッジは `openReadme('about')` でREADME冒頭の「本アプリの位置づけと内容の由来」を開く。
   - カードの由来（マニュアル `man`／文献 `lit`／独自 `own`）は `CARD_SRC`（見出しの文字 → 由来）で決め、`renderSrcTags()` が見出しの直後に `.src-tags` を入れる。カードを増やしたら `CARD_SRC` とREADMEの表も直す。見出しの文字を変えるとバッジが外れるので注意。

マニュアルと食い違う変更をするときは、先に根拠（表・図の番号）を示して確認をとる。

## 実装上の約束

- **`saveState(false)`**：ユーザーデータ以外の変更（ハウスの切替、認証の設定、push/pull後の保存など）で使う。未送信フラグを立てないためのもの。
- **シートや列を追加するとき**は次をそろえて直す：
  - `SHEET_ORDER` / `SH` / `SHKEY`
  - `cellIn` の型変換
  - `push` / `pull`
  - アプリ内のシート構成カード
  - README 6章
- **表示項目の選択（チェックボックス）を増やすとき**は、`state.xxxCols` に配列で持ち（未設定＝既定、空配列＝全部外した）、「設定」シートの `SETTINGS_SHEET_COLS`・`push` の書き込み・`pull` の `cfg()` 復元をそろえる（例：`envCols`、`recCols`）。
- **README を編集したら、`index.html` 内の `const README_MD = "...";` も同じ内容に更新する。**
  - これは `file://` で開いたときの予備。通常は `README.md` を fetch して表示する。
  - 更新手順：README.md の中身を `\` → `\\`、`"` → `\"`、改行 → `\n` の順でエスケープし、その1行を置き換える。
- **ハウス内環境・毎日の記録タブは「グラフ化／結果表示／入力」の3択にする**（`TAB_INFO.<tab>.graph`）。グラフを描く関数と入れ先は `GRAPH_TABS` にタブごとに登録する。
  - `setMode` は mode に `'graph'` を取り、`#modeSeg` の `data-n`（ボタン数）と `data-pos`（位置）を決める。グラフ化のボタンは `data-n="3"` のときだけ表示する。
  - グラフ化の対象カードは、表を `.tbl-pane`、グラフを `.viz-pane`（`envViz`・`lagViz`・`waterViz`・`dailyViz`）に入れ、`body[data-mode="graph"]` で出し分ける。印刷（`printCards`）は画面の表示のまま出る。
  - グラフは Chart.js 4.5.1（jsDelivr、`CHARTJS_URL`）。「グラフ化」を初めて押したときに `loadChartJs()` で読み込む（オフラインでは表を案内する）。描画は `scheduleGraphs()` → `renderGraphs()` → `drawGraphs()`。グラフ化のときだけ描き、テーマ切替でも描き直す。
  - ハウス内の推移は1枚のグラフ（`ENV_SERIES`・`ENV_AXES`）。線＝気温・DIF・飽差など、棒＝積算PAR・日射など。単位ごとに軸を分け、選んだ系列の軸だけ出す。既定は `ENV_VIZ_DEFAULT`（平均気温・DIF・飽差・積算PAR・日射）。グラフに出す系列は localStorage の `kyuuri:envVizSel`（端末のみ、表の `envCols` とは別）。
  - 潅水量と蒸散量の比較は、潅水量＝棒・右軸（`yW`）、蒸散量換算＝線・左軸（`yE`）。同じLなので左右の軸は同じ最大値にそろえる（利用者の指定。2軸だが比較をゆがめないため）。
  - 系列の色は `--viz-1`〜`--viz-8`（dataviz スキルの既定パレット、ライト／ダーク別）。外気由来の日は白抜きの点。
  - 毎日の記録は `renderDailyChart`：収量（線・左軸 `yY`）と積算収量（線・右軸 `yC`、薄い塗り）。記録の最初の日から最後の日までを日ごとに並べ、収量のない日は線でつなぐ（積算は据え置き）。
  - 各グラフの右上に「↓PNG」ボタン（`pngBtn(id,表題)`、`data-png`、アイコンは `download`）。`saveChartPng` がライト配色・2倍解像度で描き直した canvas を白背景に貼り、上に表題とハウス名、右上に作成年月日、右下に「Copyright (c) 保存した年 きゅうり生育予測ノート」を入れて保存する。グラフを足すときはボタンも付ける。
  - 印刷（`printCards`）は `graphImages()` で canvas を画像にして差し込む。ダーク表示中はライトの配色で描き直してから取り込む。
  - 「環境と生育のずれ」の集計は `lagRows` を表とグラフで共用する。
- **グラフタブ（`chart`、回帰分析とカレンダーの間）は、横軸＝日付・縦軸＝各タブの項目（8項目まで、`GRAPH_MAX`）**。
  - 項目は `GRAPH_GROUPS`（`now`＝生育調査・`daily`＝毎日の記録・`wx`＝外気象 `wxCache`・`env`＝`ENV_SERIES`）。キーは `区分:項目`（例 `env:tmean`）、値は `graphData`。
  - 表し方は項目ごと（`mode`：`raw`＝生値〈既定〉・`ma`＝移動平均・`cum`＝積算、`GRAPH_MODES`）。`movingAvg`：その日を含む直近Z日（`z`、2〜60日）の平均。毎日の値はZ日の半分以上そろう日だけ、生育調査（`sparse`）は調査日だけ。`cumulative`：表示する期間の初日からの合計（値のない日は前日のまま、sparse は調査日だけ）。積算の単位は `cumUnit`（「/日」を外す、それ以外は「·日」）で、別の軸に積算の値だけ描く。
  - 注釈（`type:'anno'`）は on／off だけを表す：生値が `GRAPH_ANNO_ON`（=1）以上の日に、`graphAnnoPlugin`（`afterDatasetsDraw`）がグラフの上端から下端まで項目の色の点線を引く。データセットは見えない軸 `gAnno` 上の点（on の日だけ1、凡例とツールチップ用）。表し方は使わず生値で判定し、単位の軸は作らない。`daily:fertL` を注釈にしたときは、その日の液肥の名前（`graphData` の `info`、`fertId`→`state.ferts`）をツールチップ・表・CSVに添える。
  - かん水と液肥（`water:irrOut`・`water:irrIn`）：`graphIrrCoef()`（いまの `irrigationCoef`×飽差補正）×日射×栽植株数÷1000（L/日）。irrOut は `wxCache` の rad、irrIn は `envDaily` の rad（wx 印あり）。
  - 注釈専用の項目（`annoOnly`）：`daily:task`・`daily:obs`（作業・観察。`pick` は毎日の記録の欄名 `tasks`／`obs`、`GRAPH_PICKS`。項目に選んだ名前 `t` を1つだけ持つ。選択肢は `graphPickNames(pick)`＝`state.tasks`／`state.obs`＋毎日の記録の名前。その作業の日＝1、毎日の記録はあるがしていない日＝0）と `cal:spray`（農薬散布。`houseSprays()` の日ごとの件数、`info` に農薬名（RACコード））。`graphTypeOf` で常に `anno`、表し方は `raw`。表・CSVに元の値は出さない。
  - 全画面（`toggleChartFs`・`btnChartFs`）：`#cardChart` を Fullscreen API で全画面に。使えない端末は `.pseudo-fs`（position:fixed）で代用。`fullscreenchange` でボタンと Chart の大きさを更新、`setMode` でグラフ以外に移ると終了。
  - ドラッグで拡大（`attachGraphZoom`・`graphZoomPlugin`、外部プラグインは使わない）：マウス・ペンの pointer イベントで始点〜終点の日付を `graphZoom={from,to}` に入れ、横軸の `min`／`max`（位置）にする。保存しない。ダブルクリック・「拡大を戻す」（`btnChartZoomReset`）・期間の変更で解除。PNG・CSVは拡大中の範囲、表は期間の全体。積算の起点は期間の初日のまま。指（touch）は対象外。
  - グラフの形は項目ごと（`type`：`bar`／`line`／`anno`、`GRAPH_TYPES`。未設定は `graphTypeOf` で項目の既定＝`GRAPH_GROUPS` の `bar`）。生値・積算は選んだ形、移動平均は元の値を選んだ形で薄く、平均はいつも線。
  - 選択は `state.graphCfg`（`{items:[{k,c,mode,z,type,t?}],days,from,to}`。期間は `graphRange`：`from`/`to`（YYYY-MM-DD、空＝自動）、空の `to` はデータの最新日、空の `from` は `to` から `days`（既定90）日。「設定」の `graphDays` は `from~to` か日数、未設定は `GRAPH_DEFAULT`＝4項目とも生値。以前の版の `ma:true` は `mode:"ma"` として読む）。色 `c` は項目について回り、外しても他の色を変えない。「設定」シートの `graphSel`（`k|c|r/m/c|z|b/l/a[|作業名（URLエンコード）]` を空白区切り。形の無い4つ組・以前の `k|c|z`〈z=0＝移動平均なし〉も読める）・`graphDays` で同期。
  - `TAB_INFO.chart` は `modal:false,graph:true`。モード切替は「グラフ化／結果表示」の2つ（`#modeSeg[data-noinput]`）。開くとグラフ化、結果表示は表（`renderChartTable`）。
  - `envDaily()` は重いので、1回の描画の間だけ `graphEnvMemo` で使い回す。
  - 「↓PNG」の隣の「↓CSV」（`btnChartCsv`、`csvChart`・`saveChartCsv`）：表示中の期間で値のある日を古い順に、項目ごとに元の値・移動平均または積算・外気由来の印の列。ファイル名は `グラフ_ハウス名_日付.csv`。
- **カレンダータブ（`cal`）は、毎日の記録・生育調査・農薬散布を月表示で3色に分ける**（`--cal-daily`・`--cal-rec`・`--cal-spray`）。
  - 農薬散布は `state.sprays`（`{id,houseId,date,work,code,name,rac}`）。「農薬散布」シートで同期し、シートが空（見出し行も無い）なら端末の分を残す（作業項目と同じ扱い）。
  - かん水計画の日射（`wtRadSrc`＝`state.wtRadSrc`、`out`＝屋外の予報〈既定〉／`in`＝`houseRadFromWx`＝時別の予報×`houseTau`、遮光は800W/m²以上の時刻だけ）。`irrigationPlan` は日ごとに `out`・`inn` の両方を持ち、`src` の方を本体に使う。比べる表示は `state.wtCmp`（`wtCmpTable`）。「設定」シートの `wtRad`。マニュアル表2-3の係数の基準の日射（屋外かハウス内か）はマニュアルに記載なし。
  - サインイン後（`signIn` のコールバック → `afterSignIn(sync)`）：同期（`pull`／未送信ありで OK なら `push`）→ 緯度経度があれば `getWeather`。その間 `busyOn`／`busyOff`（`#busyOverlay`、header・.app を inert、2分で自動解除）。シート未指定・緯度経度なしはそれぞれ飛ばす。
  - かん水量の目安/面積：目安の量は `targetWater(d,h)`（`irrigationPlan` の total と面積）。ハウス一覧の `targetWaterText` は表示中のハウスだけ（wxCache がそのハウスの分のため）。
  - ハウス内の推移の表（`#envTable`）：行（`tr[data-date]`）を押して選択（`envSelDate`）、ダブルクリック・Enter・「選んだ日を編集」（`btnEnvEdit`）で `openEnvEdit(date)`。編集は `state.env` のその日の時別の値（`ENV_EDIT_FIELDS`）を直接書き換え、直した項目は `wxf` から外す。日別は保存せず `envDaily()` で計算し直す。
  - 作業一覧CSV（JAの栽培履歴の書き出し）は `parseSprayCsv`：「作業名」と「農薬コード…」を含む行を列名として探し、作業名「防除」の行だけ取り込む。Shift_JIS／UTF-8 は `decodeCsvBuf` で判定。
  - 二重登録の判定は同じハウスで `sprayKey`（日付＋農薬コード＋農薬名）。
  - RACコードは `racTable`（`data/rac.json` の `RAC_DB` → 組み込みの `RAC_BUILTIN`〈サンプルの防除14剤〉）と `racFor`（同じ農薬コードの手入力を優先）。記録ごとに出どころ `racSrc`（`manual`／`db`／`builtin`）を持つ。起動時に `loadRacDb()` → `applyRacTable()` で、手入力でない記録を表の値に合わせる（`saveState(false)` で未送信にしない）。表に無い農薬はいまの値を残す。
  - `data/rac.json` の RAC 表記は `tools/build_rac.py` が作る（`m_dokusei.rac` を優先し、無い成分は spec.db の `rac_ai`。`-`・`-(生)`・`-(植)` は除く）。表記を変えるときはスクリプトと `RAC_BUILTIN` をそろえる。
  - 種類ごとの表示・非表示は localStorage の `kyuuri:calKinds`（端末のみ）。
  - Googleカレンダー同期（`gcalSync`、ボタン `btnGcalSync`）はアプリ→Googleの一方向・手動。表示中のハウスの予定を `gcalWanted` で作り、`extendedProperties.private` の `kyuuriKey`（種類:記録ID）・`kyuuriHouse`・`kyuuriHash` で見分けて、登録・更新（ハッシュが違うとき）・削除（記録が消えたとき、同じキーの2件目以降）を行う。印の無い予定には触れない。ただし同じ日の「[ハウス] 生育調査 …」「[ハウス] 毎日の記録…」の印の無い予定（ログアウトタブの「最新の記録を登録」で入れたもの）は引き取って印を付ける。色は `GCAL_COLOR`。登録先は `gcalId()`（`state.gcalId`、空欄＝`primary`）と名前 `state.gcalName` で、ログインタブの「Googleカレンダーと同期」カード（`gcalIdIn`・「一覧から選ぶ」`gcalPick`）で決め、「設定」シートの `gcalId`・`gcalName` 列で同期する。カレンダータブは名前とIDを表示するだけ（`cvGcalName`・`cvGcalId`）。`gcalBase()` を同期と「カレンダーへ登録」（`calInsert`）の両方で使う。許可された権限は `grantedScope`（トークン応答の `scope`）で確かめ、一覧の権限が無ければ「権限を許可し直す」（`btnGcalReauth`、`prompt:consent`）を出す。名前は `calendarList/{id}`（権限が無ければ events.list の応答の `summary`）、一覧は `calendarList?minAccessRole=writer`（スコープ `calendar.calendarlist.readonly`）。同じ操作を繰り返しても結果が変わらないようにしてある（途中で失敗しても押し直せば続きから）。
- **ライト／ダークの切替はヘッダーのボタン1つ（`btnTheme`）で行う。**
  - `applyTheme(t,save)` が `<html>` の `data-theme="dark"` を付け外しし、ボタンの文言（切り替え先のモード）と title を更新する。アイコンは `.ico-dark`（月）・`.ico-light`（太陽）を CSS で出し分ける。
  - 保存先は localStorage の `kyuuri:theme`（端末のみ、シート同期なし）。ちらつき防止のため `<head>` 冒頭のスクリプトで先に適用する。
  - 印刷時は `beforeprint` / `afterprint` で一時的にライトに戻す。
  - ダーク用の配色は `:root[data-theme="dark"]` にまとめる。
- コードの書き方は周囲に合わせる（1ファイル構成、短い関数名、コメントは少なめ）。
- UIの文言と README は日本語。README の章番号を本文中で参照しない（章の構成が変わるとずれるため）。

## 動作確認

- Node.js は入っていない。JSの確認は **headless Edge** で行う。
  - `msedge --headless=new --disable-gpu --user-data-dir=<スクラッチパッド内の新しいフォルダ> --virtual-time-budget=8000 --dump-dom file:///...` を使う。
    - 利用者のEdgeが起動中だと、`--user-data-dir` なしでは既存のEdgeに渡されて出力が空になる（2026-09-26 に確認）。PowerShell の `Start-Process ... -RedirectStandardOutput -Wait` で実行すると確実。
  - テスト用スクリプトを差し込んだコピーをスクラッチパッドに作り、エラーや結果をDOMに書き出して読む。
  - IndexedDB など実I/Oを伴う非同期処理は `--dump-dom` では完了前に書き出される。その場合はローカルHTTPサーバーでページを開き、結果を POST で受け取る方法をとる。
  - テストで起動した Edge は PID を指定して終了する（`taskkill /IM msedge.exe` は利用者のブラウザまで閉じるので使わない）。
- Googleサインインの実際の流れはローカルでは試せない。未確認であることを報告する。
- PDFの本文は Python の pypdf で取り出す。

## 環境（Windows / PowerShell 5.1）

- `&&` は使えない。`;` と `if ($?)` を使う。
- Git は `C:\Program Files\Git\cmd\git.exe`、GitHub CLI は `gh`。PATH が通っていないシェルではフルパスで呼ぶ。
- D: ドライブは所有者を記録しないため、`safe.directory` に登録済み。
- ZIPを作るときは `Compress-Archive` ではなく .NET の `ZipArchive` を使う。
  - パス区切りは `/`、ファイル名はUTF-8にする（Macでの文字化けやフォルダ崩れを防ぐため）。

## Git の運用

- push の前に `git fetch` で GitHub 側の変更を確かめる。GitHub の Web 画面から直接更新することもあるため。
- force push はしない。
- コミットメッセージは日本語で、何をなぜ変えたかを1行目に書く。

## 未着手の改善候補

- 節あたり着果数（東出ら 2012 の収量構成要素。節数の記録が必要）
- .ics の UID を再現性のあるものにする
- 計算のメモ化（パフォーマンス）
- XSS対策の強化
