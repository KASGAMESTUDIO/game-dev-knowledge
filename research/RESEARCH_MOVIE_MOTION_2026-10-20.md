# オープニングムービーの「動き」と「表情」の作り方 調査（2026-10-20）

外部の調べ物のまとめ。決定事項ではない。価格・規約は調べた時点（2026-10）の物。使う前に公式で確かめて。
問い：既製の動き（Mixamo・Meshy）の組み合わせでは足りない「その場面だけの演技」と「表情」をどう作るか。

## 方法の一覧（安い・早い順、2026-10 調べ）
| # | 方法 | 何ができる | 費用 | 注意 |
|---|---|---|---|---|
| 1 | 既製の動き＋ Timeline（今すぐ） | Mixamo・Meshy の動きを並べ、カメラ・字幕・音で見せる | 無料 | 細かい演技は無理。顔のアップを避ける撮り方で補う |
| 2 | **自分で演じて iPhone で撮る → 動画から動きを取る** | 「バットを手に取る」「モニターを見て首をかしげる」など、その場面だけの演技 | **Flow Studio の AI Motion Capture（無料で月 30 秒、下の節）**／Move One（iPhone アプリ、1 人・最長 60 秒・FBX。無料の試し分あり、月額は記事により $15〜30 で食い違い＝公式で要確認）／DeepMotion・QuickMagic・Rokoko Vision | 足の滑り・接地は後で直す。体が隠れる・速い回転は苦手。全身が映る・3〜4m 離れる・三脚 |
| 3 | 文章から動きを作る AI | 「疲れた医師が椅子から立ち上がる」などを文から | Uthana（FBX・Unity の人型に使える、有料のクレジット）／HY-Motion（テンセント、無料・大きな GPU が要る）／Kimodo（NVIDIA、無料・商用可、**NVIDIA の GPU で約 17GB が要る＝Mac では動かない**、クラウドなら有料） | 細かい演技の指定は難しい（各社の説明より）。結果は試さないと分からない |
| 4 | 表情 | 顔の動き | FaceBuilder／Faceit で表情の形（52 個）を作る → iPhone の顔の動きを写す | キャラに表情の形を作る大きな作業。Unity Live Capture は 6.1 で終了予定。時間がかかる |
| 5 | **Kling AI（写真・絵から映像）** | 実写に近い映像 | 有料 | 顔がカットごとに変わりやすい（推測）。本人の写真を送る＝規約の確認が要る。ゲームの絵との差は暗転でつなぐ |

## AREA JAPAN に載っていた Flow Studio
- 連載「Flow Studioと往く」（2026-01-05〜、3 回）・解説の動画「はじめての Flow Studio ウェビナー」
- Flow Studio（Autodesk、旧 Wonder Studio、クラウド）：**実写の動画から動きを取る**。4 つの使い方
  - **AI Motion Capture**：動きのファイルだけ（**FBX か USD**）。動きを大量に取る用。費用は他の半分
  - Animation/Video to 3D Scene：3D の場面として動きを取る（記事では精度がいちばん高い）。Maya・Blender・Unreal・USD
  - Live Action Easy／Advanced：**実写の映像の人を 3D キャラに置き換えた映像**＋カメラの動き・人を消した背景など
- 料金（2026-10 調べ。公式の比較ページのクレジット数＋第三者のまとめの値段、値段は公式ページで表示されず未確認）：無料 300／月・Lite 2,100（約 $10/月）・Standard 6,000（約 $45）・Pro 12,000（約 $95）。**AI Motion Capture は 1 秒 10 クレジット**＝無料で月 30 秒、Lite で月約 3 分半。書き出しの解像度は無料 720p・Lite 1080p
- 服装で精度が変わる（暗すぎ・明るすぎない、体に合う服）。連載第 2 回が撮影の服装の話
- 未確認：商用利用の条件、Unity 用の書き出しの手順（FBX なら Humanoid で読めるはず＝推測）。Mac はブラウザで使えるはず（クラウド、推測）
- 出典：https://area.autodesk.jp/column/tutorial/journey-with-flow-studio/01-4project-types/ ・ https://area.autodesk.jp/movie/flow-studio-webinar/04-ai-motion-capture.html ・ https://www.autodesk.com/products/flow-studio/compare ・ https://www.usagepricing.com/blueprint/wonder-dynamics

## 【推測】選び方の目安
- 仮のムービーは 1（無料・今すぐ）。顔のアップは避け、手元・背中・モニター・扉など「物と動き」で見せる（PS2 時代の大作も顔の表情はほぼ動かない）
- 「ここだけは演技が欲しい」場面は 2（自分で演じて撮る）。職業の手つきなどは、その仕事を知っている人が演じるのが早い
- 実写に近い映像（5）は頭の場面に使い、暗転でゲームの画面へ切り替える

## 出典
- Uthana（Replicate）https://replicate.com/uthana/text-to-motion-diffusion-v2 ／ Scenario の説明 https://help.scenario.com/articles/5065632876-uthana-the-essentials
- 2026 年のまとめ（ベンダー記事）https://app.cinevva.com/guides/ai-animation-generators-3d
- Unity Muse Animate は 2025-10-01 終了 https://docs.unity3d.com/Packages/com.unity.muse.animate@1.2/manual/index.html
- Move One https://www.cgchannel.com/?p=143549 ・ https://www.fxguide.com/?p=406054
- X：KANA（@KanaWorks_AI、2026-09-30）Kimodo をローカルに作った https://x.com/KanaWorks_AI/status/2105242419403149583
- Kimodo のモデル https://huggingface.co/nvidia/Kimodo-SOMA-SEED-v1.1 （GPU の量は二次情報 https://howaiworks.ai/nvidia-kimodo-3d-motion-generation/）
- HY-Motion https://cgworld.jp/flashnews/01-202601-HY-Motion.html
- AI 式モーキャプ比較（note）https://note.com/tomohiro_hiyama/n/n02defd570616 （未読）
- Unity Live Capture（顔）https://docs.unity3d.com/Packages/com.unity.live-capture@1.0/manual/face-capture.html
