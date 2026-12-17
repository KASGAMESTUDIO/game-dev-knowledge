# Kling 4.0 の使い方と、プリビズから映画らしい動画を作る手順（2026-11-25）
外部の調べ物のまとめ。決定事項ではない。
価格・規約は調べた時点の物。使う前に公式で確かめて。
公開ページだけを読んだ（WebFetch は要約を返すので、引用は原文との照合をしていない）。【公式】【第三者】【宣】＝自社製品の宣伝あり【未確認】【推測】

## 1. Kling の機能（今回使える順）
- **Lip Sync（口合わせ）【公式】** https://kling.ai/blog/what-is-lip-sync （10/21）・https://kling.ai/feature/lip-sync ：できた動画に**自分の音声**を入れて口を合わせる。Workspace → Lip Sync → 人物の動画 →「+ Speech」→「Upload Local Dubbing」→ Generate。顔は正面〜少し斜め、口を隠さない、雑音の無い声。API では 2〜60 秒・720p/1080p・100MB、音 2〜60 秒、1 人、開始位置を指定、元の音の大きさ 0〜2（https://kling.ai/document-api/api/video/lip-sync.md ）。値段は古い案内で 5 秒＝5 クレジット（2026-11 調べ）（https://kling.ai/quickstart/ai-lip-sync-guide ）。**4.0 の動画に使えるか・カメラが動く時は未確認**（自分の MP4 を上げられるので条件は合う）。日本語は英語より少し落ちるという評（古い）
- **Edit Video【公式】**：`Edit @Video1, change … to …. Keep everything else unchanged`。「Reference @Video1」だと編集ではなく参照の生成になる。変えられる物＝表情・動き・カメラ・style・背景・weather・color・materials・画の大きさ・台詞。**lighting は一覧に無く、光・時間帯の例も無い**。値段は（入力＋出力）の秒。全部のコマを作り直すので他もずれる前提【推測】。https://kling.ai/blog/how-to-edit-a-video
- **Elements（要素）【公式】**：人物を 2〜4 枚（正面＋別の角度）で登録、無料。種類に Costumes・Scenes・Items もある。説明に「無視する特徴」。**声（5〜30 秒・1 人）を結び付けられる**。@Image と一緒に使える。7 個まで。絵より顔が合うかは【未確認】。https://kling.ai/quickstart/klingai-element-library-3-user-guide
- **Keyframes【公式】**：絵 10 枚まで、カットをまたいでショットの頭の絵にできる（`0–2.1s @Image1 / 2.1–4.3s @Image2 …`、`Hard cuts…; no morphing`）。光と構図を絵ごとに固定できる。**アプリでは動画・要素・声と一緒に使えない** → プリビズの動きを写す時は使えない。話すだけの短いショット向き
- **白い模型・深度の動画【公式】**：対応と明記（https://kling.ai/blog/kling-4-ai-video-model ）。公式の例文は無い。例文は fal【第三者】`Preserve the movement and camera timing of the supplied white-model video`＋`replacing the unfinished surfaces with the appearance established by the images`。**KLING_MOVIE_PLAYBOOK の 13 節で公式の例文と書いた `Recreate @Video1 shot-for-shot…` は、実写の動画の例だった（11/25 訂正。効いたのは事実）**
- 音と自動カット割りは最初からオンで切れない【公式】→ 音は書き出した後に捨てる。`No dialogue` と書かないと勝手に声が入る
- 台詞の数を固定【公式の例】`exactly 10 spoken lines` → `exactly two spoken lines`。話さない所は `his mouth stays closed; only breath and footsteps`（応用・未試験）
- Flash 720p の下書き（2026-11 調べ）：動画参照ありで 0.4 unit ×（入力＋出力）→ 5＋5 秒で約 40【計算・画面の数字は未確認】。1080p は 0.9 unit×（入力＋出力）→ 5＋5 秒 90、6＋6 秒 108（10＋10＝180 は実際と一致）
- 延長は Coming soon。1 ショットだけ作り直すボタンは見つからない → 3 秒以上で別に作ってつなぐ
- 規約【公式】（2026-11 調べ）https://kling.ai/docs/user-policy ：書面の許可なく商用不可（4.6）・有料会員の商用は別の有料規約（本文は読めず）。サポートに聞いた答え（2026-10、会員中に作った物は OK）と同じ向き。実在の人を出すなら同意書を手元に

## 2. 光と時間帯をそろえる（一番の失敗だった所）
- 渡した絵は文より強い【宣 invideo】／見本ごとの光をそのまま残す【Genra】／元動画の照明が結果に残る【Curious Refuge】／生成側は参照動画から光の向きと時間帯を読む【Blockout の設計書】 → **絵とプリビズの光を先に全部そろえる。時間帯の違う絵（例：夕方の場面に月夜の絵）は外す**
- 光源を 1 文にし、全ショットで**一字も変えず**使う。色温度は数字。「warm・moody・cinematic lighting」は指示にならない（Houbre）https://hackernoon.com/every-ai-generated-shot-invents-its-own-light-heres-how-to-keep-lighting-consistent
- 夕方の低い日＝3000〜3500K。**blue hour・dusk だけだと夜へ寄る**（Kling のブログ https://kling.ai/blog/ai-video-lighting-prompts-volumetric-golden-hour ＋推測）→ `low setting sun at the far end of the avenue, 3200K, long shadows toward the camera`
- 一番広い絵から承認 → それを寄りの見本にする。崩れたら文を足さず、承認済みの絵を見本にその 1 ショットだけ作り直す。原寸で比べる。**夜になったショットは色で救わない**

## 3. 見本の絵
- 1 枚に 1 役。人と服は無地（**白衣は中間の灰色**、白×白は縁が溶ける）・平らな光・影なし。場所は人なし。字・マーク・ナンバーは絵から消す（文では防げない）

## 4. プリビズ
- 服も顔も無い人形＝本人らしさが一番安定（Reallusion 公式）。割り当て文が大事 `Replace the white mannequin in @Video1 with …`。写ると困る形は出さない。光は目的の時間帯にする
- 5 秒ごとに分けて渡す例が多い。Blender→Kling 4.0 と Seedance 2.5 の比べ（https://www.youtube.com/watch?v=vMa-e7Owm3M 、54 秒、コマで見た）：とても簡単な箱の人形＋1 枚目の絵で、両方ともカメラを追っている

## 5. 話すショット
- **別に作る**（1 発言＝1 生成）。8 秒に短い文 1〜2 個。カメラは止めるかゆっくり。声が大事なら無言で作って Lip Sync／後で置く

## 6. つなぎ・仕上げ
- 使えるショット 1 つに平均 3 回（invideo）。前後に余りを付け、動きの途中で切る。順：拡大 → 1 本ずつ白と明るさ → 共通の色 50〜70% → 粒（数字は 2〜3% と 8〜15% で割れる）
- 体の動きは手付けより人の動き（Mixamo・実際の撮影）。作り手がスマホで演じた動画を参照にする手もある
