# X の投稿の読み取り（2026-11-06）

外部の調べ物のまとめ。決定事項ではない。規約・価格は調べた時点（2026-11）の物。使う前に公式で確かめて。

ゲーム制作に関わる X の投稿 4 件。fxtwitter API で本文を読み、動画はコマを並べて見て、公式ページ・ライセンス本文で確かめた。

## すぐ使う候補

### Quixel Megascans が無料に — @quixeltools 11/05
https://x.com/quixeltools/status/2118346475528994821 ／ 公式 https://quixel.com/news/update-megascans-are-going-free-again
- 【事実】Fab の Megascans 全体が無料になる。11/12 までに順に切り替わるので、まだ無料でない物もある（投稿）
- 【事実】（2026-11 調べ）全 Quixel 素材の規約を更新。Megascans・Megaplants で AI の学習も可（公式）
- 【事実】Fab の Standard License：Unreal 以外でも使える、商用可、クレジット不要、改変可、素材単体の再配布は禁止（https://www.fab.com/eula の要約。本文の EULA が正式）
- 【未確認】今回の無料がいつまでか（公式に記載なし。2024 年は期間限定で、2025 年から有料に戻った）。Megascans だけの追加条件。受け取る時に素材のページのライセンス欄を見る
- 【参考】2024 年の Epic の説明では、Fab で受け取った Quixel 素材はずっと使える
- 【推測】使い道：床・壁・土・アスファルトなどの面の素材と屋外の植物。スマホ向けは軽い解像度と LOD で

## 試す候補

### 動画を作る道具 14 個 — @fuji_ai_ 11/04
https://x.com/fuji_ai_/status/2117957583957004361
- 【事実】動画の中の 14 個：remotion-dev/skills、Blender、faster-whisper、Chatterbox、GSAP、mcp-for-blender、chrome-devtools-mcp、FFmpeg、Remotion、impeccable、three.js、ComfyUI、yt-dlp、HyperFrames
- 動画のレシートに「個人と 3 人までのチームは無料」の注記あり。どの道具の条件かは【未確認】（Remotion の可能性。各ライセンスは今回調べていない）
- 【推測】ゲーム本体よりは SNS 動画向け。字幕作りに faster-whisper・Remotion・HyperFrames は試す価値あり

## 使わない

### RGB MoCap（動画から動き）— @OJI3_NIKKE 11/05
https://x.com/oji3_nikke/status/2118372636707455412 ／ https://github.com/toyxyz/toyxyz_RGBMocap
- 【事実】Windows 専用、NVIDIA の GPU が必要（README）。この Mac（Apple M5）では動かない。ディスク約 45GB
- 【事実】アプリのコードは MIT だが、AI の重みと人体の型はそれぞれの条件（README）。ExMR の重みは教育・研究・非営利だけ（https://huggingface.co/twehrbein/ExMR）。SMPL-X も初期設定は非商用（10/23 の調べ）
- 【未確認】GVHMR・FlowHMR の商用可否、Windows 機の GPU、武器の振りの質（公式に記載なし、投稿の動画はダンス）
- 判定：売るゲームには入れられない前提で扱う。商用の許可を取るなら別の話

### MiniMax H3（ローカル）＋ Character-Swap-LoRA — 同じ投稿 ＋ 11/05 の引用元
https://x.com/oji3_nikke/status/2118219102204645435 ／ https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA
- やり方：動画から動きを取る → Blender でカメラを付ける → 画面を録画 → H3 の LoRA で実写風の人に置き換え
- 【事実】（2026-11 調べ）H3 Community License（本文）：除外地域は米・英・EU・韓国。日本は使える。ただし「出力を除外地域で使う・配る・表示する」のも禁止。商用品は画面に「MiniMax H3」と目立つ表示が必要。公開する時は AI 生成と明示が必要
- 【事実】LoRA は作者が実験的と明記、Mac の記述なし。H3 は約 330 億パラメータ
- 判定：Steam・App Store を世界へ出すなら、ムービーに入れられない。投稿者本人も「クオリティが低い」と書いている
- 考え方（Blender の動きを AI で実写風にする）は 有料の動画 AI（Kling など）でできるかもしれない。【未確認】

## 追記：Megascans の候補選び（11/06）
- 【事実】（2026-11 調べ）素材のページ（Striped Asphalt）：標準ライセンス、テクスチャセット＋gltf、8K の zip で 255.8MB、Normal・AO・Roughness など入り、ページの「AI の使用を許可」欄は「いいえ」（11/06 時点、規約更新の反映前かもしれない）
- 【事実】「Urban Japanese Street」シリーズが見つかった範囲で 39 個（車止め・柵・配電箱・シャッター・消火栓・ベンチなど）
- 11/06 朝は無料と ￥156〜790 が混ざっていた。公式は 11/12 までに切り替えと案内
