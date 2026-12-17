# 普通の人の 3D モデルをゾンビに見せる方法の研究（2026-10-23）

外部の調べ物のまとめ。決定事項ではない。価格・規約は調べた時点の物。使う前に公式で確かめて。

- 調べ物だけ（シェーダー・道具・Unity は触っていない。何も買わず、ダウンロードもしていない）
- 表記：**【事実】**＝出典か、ある試作のファイルで確かめた事／**【未確認】**＝確かめられなかった事／**【推測】**＝Claude の考え
- 前提の例：「死んで数時間」の見た目を狙い、骸骨・腐敗のような行き過ぎはしない。血は口から、目は白くにごった目、ゲーム中に表情は動かさない

---

## 0. よくある「灰色に塗っただけ」の原因（ある Unity URP の試作のゾンビのシェーダーを見て分かった事）

- 【事実】肌の色を **元の絵の明るさ（lum）× 1 色** にしていた。そのため元の肌にあった赤み・黄み・青みの差（ほお・鼻・耳の赤み、ひげそり跡の青み）が全部消えて、**どこも同じ色の灰色**になる。「灰色に塗っただけ」に見える一番の理由だと考える【推測】
- 【事実】つや（Smoothness）はマテリアルに 1 つの値（例 0.2）だけ。肌・血・口・服・目が全部同じつや
- 【事実】血と汚れの印（マスク）を「体の立体の位置のノイズを順位で並べ直したもの」で作っていたので、**体じゅうに同じ密度でまだらに出る**（服の上の赤い斑点が迷彩柄のように均一に見えた）。マスクの 4 つ目の枠（A）は空いていた
- 【事実】血の色は 1 色、境目は 0.02 の幅でほぼくっきり
- 【事実】ノーマルマップがある体と無い体が混ざっていた。細かい凹凸（Detail）は使っていない。URP Lit の写しのシェーダーなら、Lit の `_DETAIL`（細かい色・凹凸の重ね）の処理は中に残っている
- 【事実】顔は MediaPipe 478 点で目印を取り、白くにごった目・目のまわり 8mm の赤黒いくぼみ・紫灰色の唇・口からの血を画像に描いていた。撮ると目のまわりは**赤〜オレンジの細い輪**に見え、「くぼみ」より「赤いアイライン」に近かった【推測】
- 【事実】良いと言われた見本のゾンビの絵は、①肌が暗く色むらがある ②服が全体にくすんで暗い（汚れが全体に乗っている）③**汚れ・血・破れがひざ・すそ・胸の前・袖口に集まる** ④目のまわりが暗い。試作の体は服が明るく清潔で、血だけが均一に散っていた

---

## 1. 外部の知見

### 1-1. 死後の体の変化（本物の死体の知識。「死んで数時間」の手がかり）
- 【事実】**死斑（livor mortis）**：血が体の低い所へたまって紫〜赤紫になる。20〜30 分で始まり、目で見えるのはおよそ 2 時間後、4〜6 時間で広い面にまとまり、8〜12 時間で固定する。仰向けなら背中・おしり・手足の後ろ側。押しつけられていた所は白く抜ける（[PMC のレビュー](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12450430/)、[ScienceABC](https://www.scienceabc.com/pure-sciences/what-is-livor-mortis.html)）
- 【事実】**ぶら下がった体**では手・前腕・足・すねが強く赤くなる（[American Military University の解説](https://amu.apus.edu/area-of-study/criminal-justice/resources/livor-mortis-provides-crucial-evidence-for-investigators)）。立っている体に近いのはこの形
- 【事実】**角膜のにごり**：目が開いたままだと早く乾いてにごる（10 分〜数時間、出典で幅がある）。白目の出ている所が乾いて茶黒い帯（tache noire）になる（[Preprints.org](https://www.preprints.org/manuscript/202408.1040)、[unica.it の論文 PDF](https://iris.unica.it/retrieve/53120e14-652c-4c41-8228-096f47bd1512/Nioi-2024-Creation-of-an-experimental-animal-%20%281%29.pdf)）→ 今の「白くにごった目」は事実に合っている。**乾いた目＝つやが無い**のが死んだ目らしさ【推測】
- 【事実】唇は乾いて茶色っぽく硬くなる（[学生向けスライド](https://www.slideshare.net/slideshow/time-since-death-fmtpptx/258519402)、信頼度は低め）
- 【推測】まとめると「死んで数時間」の見た目は：**血の気が抜けて全体は青白い／低い所（立っているゾンビなら手先・足先・すね）だけ紫に沈む／目と唇が乾いてつやが無い／目のまわりと口のまわりが暗い**。腐敗（緑・ふくれ・皮むけ）はまだ起きない時間なので、やり過ぎない線と合う

### 1-2. 特殊メイク（人の顔を化粧でゾンビにする手順）
- 【事実】一般的な手順：①白っぽい下地 ②黒・暗い灰色で**ほお・鼻のまわり・目のくぼみ**に影を入れて、こけて見せる ③境目はスポンジでぼかす ④**目の下・首・こめかみに細い筆で薄い血管**（「薄く、本物らしく」）⑤唇を暗く ⑥目と口のまわりに赤紫のあざ色 ⑦血は**口の端・目の端に置いて自然に垂らす**（[ABC Action News](https://www.abcactionnews.com/news/from-mere-mortal-to-walking-dead-become-a-ravenous-zombie-in-10-easy-steps)、[NYX](https://www.nyxcosmetics.com/blog/how-to-do-zombie-makeup.html)、[Sinead Marie Photography](https://sineadmariephotography.format.com/sinphotography/how-to-be-a-zombie)）
- 【推測】要点は「色を変える」より「**影の位置（くぼみ）を足す**」こと。今のやり方は色だけ変えていて、影の位置を足していない

### 1-3. ゲーム・映画のゾンビの作り方（公開されている範囲）
- **The Last of Us**
  - 【事実】PlayStation 公式のコスプレガイドは、段階が進むほど肌が青白く半透明になり、**青紫の血管がはっきり見える**と説明している（ストーカーの段階。ランナーではより弱い）（[公式 PDF](https://secure.cdn.us.playstation.com/the-last-of-us-part-i/cosplay-guides/the-last-of-us-part-i-cosplay-guide-infected.pdf)。PDF が大きく本文は直接読めず、検索の要約で確認）
  - 【事実】Naughty Dog の Raouf Bejaoui はクリッカーを Substance 3D Designer のノイズと形だけで作った（5 か月）（[80.lv](https://80.lv/articles/a-fully-procedural-clicker-from-hbo-s-the-last-of-us)）
  - 【事実】HBO 版の群れは Wētā FX がスタントの人のスキャンから作り、照明担当が使える手続き的なテクスチャのつまみを出していた（[Weta FX インタビュー](https://immersivemedia.substack.com/p/weta-fxs-dennis-yoo-and-nick-epstein)）＝「普通の人のスキャン＋上から変える」という考え方
- **Resident Evil 2 Remake（RE ENGINE）**
  - 【事実】ディレクター門井一憲氏：傷と反応をできるだけリアルに、顔のテクスチャは 2048×2048（[Newsweek](https://www.newsweek.com/entertainment/video-games/resident-evil-2-wet-gore-remake-director-kazunori-kadoi-zombies-shotgun-night-1305780)、[Complex](https://www.complex.com/life/2019/01/resident-evil-2-remake-gore-interview)）
  - 【未確認】ゾンビの肌のシェーダー・傷の重ね方の技術資料（GDC・CEDEC）は見つからなかった
- **Dead Island 2（FLESH）**
  - 【事実】皮ふ・脂肪・筋肉・骨の層を持ち、武器ごとに層を削る（[Wikipedia](https://en.wikipedia.org/wiki/Dead_Island_2)、[TweakTown](https://www.tweaktown.com/news/88189/dead-island-2-devs-made-their-own-gore-tech-system-called-flesh/)）。iPhone には重すぎる【推測】。見た目の作り方の参考にはならない
- **Days Gone・Dying Light**
  - 【未確認】ゾンビの見た目の作り方の公開資料は見つからなかった（Days Gone は GDC 2018 の影の話だけ：[Wccftech](https://wccftech.com/freak-o-system-days-gone-ps4-shadows/amp/)）
- **群れの見た目を 1 体ずつ変える方法**
  - 【事実】群集ツール Golaem：1 体ごとの番号で色相をずらす、番号でテクスチャを切り替える（[Golaem](https://golaem.com/content/doc/golaem-crowd-documentation/adding-color-variation)）。ただ掛け算で色を付けるより、色の枠ごとの印（マスク）で塗り分ける方がきれい（[AEGON Games](https://www.aegongames.com/?p=499)）→ **印の絵＋1 体ごとの番号で塗り分けるのは業界の普通のやり方**

### 1-4. Substance Painter でのゾンビ肌の手順
- 【事実】Pablo Munoz Gomez（Substance Source の記事）：①**赤・黄・青の 3 色を混ぜて肌の色むら**を先に作る ②肌の細かいきめ（法線・高さ）③傷あとの素材を本来と違う使い方で「はがれかけた皮」に ④ほくろ＋かさぶた＋焦げた肉の素材を混ぜて「死んだ皮」⑤手や顔の涙の所に「細い血管」「日焼けでむけた皮」素材をマスクで ⑥血（[Substance Magazine](https://magazine.substance3d.com/substance-source-and-pablo-munoz-gomez-skin-micro-details/)）
- 【事実】Polycount の投稿：「年齢」の 1 つのつまみで乾き・ひび・肌の色を同時に変え、新しいゾンビと古いゾンビをランダムに作る（[Polycount](https://polycount.com/discussion/comment/2333656)）
- 【事実】リアルな肌の作り方では、細かさを大・中・小の 3 段に分けて扱う（[80.lv 001agt](https://80.lv/articles/001agt-tutorial-skin-texturing-for-real-time-characters/?amp=1)）。サブサーフェス（光が肌の中で散る）は Painter で scattering チャンネルを足して 1 にする（[Adobe Learn](https://www.adobe.com/learn/substance-3d-painter/web/texturing-characters-in-substance-3d-painter)）
- 【推測】小さな試作では①の「肌の色むら」がいちばん足りなくなりやすい。Substance が無ければ、同じ事を Blender／Python で印の絵に描いて作れる。サブサーフェスは**死んだ肌は血が通っていないので無くてよい**（むしろ足すと生きて見える）

### 1-5. Unity（URP）・iPhone での重さ
- 【事実】URP Lit の「Detail Inputs」：マスク（A チャンネル）の所だけ、細かい色と細かい法線を重ねる。タイリングで細かく繰り返せる（[Unity マニュアル Lit](https://docs.unity3d.com/6000.0/Documentation/Manual/urp/lit-shader.html)）
- 【事実】Lit の一部の機能はシェーダーの種類（variant）になり、SRP Batcher のまとまりが増える。使わない機能は切るよう書かれている（同上）
- 【事実】Unity のモバイル向け助言：テクスチャの数が重さの主な原因、軽い Simple Lit／Unlit が速い（[Unity mobile tips](https://unity.com/how-to/mobile-game-optimization-tips-part-2)、[Unity Learn](https://learn.unity.com/tutorial/optimizing-shaders-for-mobile-platforms-5216)）
- 【推測】iPhone の重さの目安（測っていない）：
  - **0（タダ）**＝Blender／Python で今ある画像（base・mask・cloth）に描き込む・形を少し動かす
  - **小**＝今読んでいる画像の空いた枠（mask の A、cloth の A）を使うシェーダーの計算を数行足す（画像の読み込みは増えない）
  - **中**＝新しい画像を 1 枚読む（細かい血管・凹凸のタイル）
  - **大**＝アルファで穴を抜く（iPhone の GPU は描く順を速くする仕組みがあり、アルファで抜くと効きにくくなる。一般的な知識で、未計測）

---

## 2. AI の道具で「画像だけゾンビの肌にする」

### 2-1. Meshy Retexture（形はそのまま、文字か絵の指示で画像を作り直す）
- 【事実】公式 API 説明（[docs.meshy.ai Retexture](https://docs.meshy.ai/api/retexture.md)）
  - 入力：Meshy の作業 ID か、モデルのファイル（GLB・glTF・OBJ・FBX・STL）
  - 指示：文字（800 字まで）、または見本の絵（1 枚）、または見本の 4 方向の絵（meshy-7 のみ）
  - **`enable_original_uv`＝元の UV（画像の貼り方）を残す**。Meshy で作ったモデルには true を勧めている
  - `enable_pbr`＝金属・ざらつき・法線の画像も出す。解像度 2K／4K／8K。`remove_lighting`（影の焼き込みを消す）は meshy-6 の 2K／4K だけ
  - 無料プランは API で作れない（402）。失敗したらクレジットは返る
- 【事実】料金（2026-10 調べ）：Retexture は **2K／4K で 10 クレジット、8K で 15 クレジット**（[docs.meshy.ai API pricing](https://docs.meshy.ai/api/pricing.md)）。Web アプリ側の値段の表は版で数字がずれていて、最新は [meshy.ai/pricing](https://meshy.ai/pricing) で確かめる必要あり
- 【事実】ライセンス（2026-10 調べ）：有料プラン（Pro 以上）は商用の権利あり、無料は CC BY 4.0（表示が要る）（[docs.meshy.ai pricing](https://docs.meshy.ai/pricing)）。プランごとに Retexture が使えるかは【未確認】
- 【推測】使い方と限界
  - **良い所**：体・頭が Meshy 製で UV も Meshy の物なら、`enable_original_uv=true` で新しい画像が**今の印の絵とそのまま重なる**はず（【未確認】実際に試していない）。良い見本のゾンビの絵を「見本の絵」にすれば、その色むら・くすみを写せる可能性
  - **悪い所**：画像を丸ごと作り直すので、①顔が別人になる（頭の付け替えで作った顔の違いが減るかも）②**顔中に血を描く可能性が高い**（文字の指示で「no blood」と書いても守られるかは未確認）③目が黒目に戻る → 結局目と口を描く処理をもう一度通す必要 ④服の柄も変わる
  - **使うなら**：頭だけ 1 つずつ、`enable_original_uv=true`、見本の絵＝良い見本の顔、文字＝「pale grey-blue dead skin, uneven blotchy tone, darker sunken eye sockets, dry cracked lips, no blood, no wounds, eyes closed-looking」のような指示。出てきた画像は**肌の色むらの参考（または肌の部分だけ）に使い、目・口・血は自分の顔の処理で上書き**。1 回 10 クレジット × 3 案程度の試し
### 2-2. Stable Diffusion／ControlNet
- 【事実】ComfyUI は Apple Silicon（M1〜M4）の Mac に入れられる、GPL-3.0（[ComfyUI GitHub](https://github.com/comfyanonymous/ComfyUI)）
- 【事実】Blender 用の StableGen（ComfyUI を使い、深さ・輪郭・法線の ControlNet で形に合わせて投影、既存の画像を描き直す refine モードあり、最後に UV の画像へ焼く）は **Windows／Linux だけ、NVIDIA の GPU を推奨**、GPL-3.0、モデルで 10〜50GB 以上（[StableGen GitHub](https://github.com/Zaws77/StableGen)）→ Mac では使えない可能性が高い
- 【事実】Ready Player Me は UV の画像の上で ControlNet を使うため、法線と位置の画像で**専用に学習させた**。学習データの影が焼き込まれる問題があった（[Ready Player Me の記事](https://readyplayer.me/blog/how-we-used-stable-diffusion-to-enable-geometry-aware-avatar-outfit-texturing)）
- 【推測】**UV の画像（顔がバラバラに開いた絵）をそのまま AI に描き直させるのは失敗しやすい**。普通の画像 AI は「顔に見えない絵」を顔として扱えない（RPM が専用学習をした理由）
- 【推測】現実的な方法：**正面から撮った顔の画像を AI で描き直し → 画像の点ごとの立体の位置（正面から描き込む処理なら持っている）を使って UV の画像へ戻す**。目・口・あごの位置は MediaPipe で分かっているので、描き直しの後に位置がずれたか自動で確かめられる。横顔・耳の後ろは正面から見えないので元の画像のまま（境目をぼかす必要あり）
- 【未確認】SDXL など各モデルの商用ライセンス、Mac での速さ
### 2-3. ほかの画像 AI（GPT の画像・Gemini など）
- 【推測】2-2 の「正面の顔を描き直して戻す」は、ローカルの SD でなく GPT などの画像の編集でも同じ手順で使える。ただし**1 回ごとに顔の形・目の位置が少しずれる**ので、MediaPipe の点で合わせ直す処理が要る。各サービスの利用条件（商用・アップロードした画像の扱い）は【未確認】
### 2-4. AI の道具のまとめ【推測】
- AI で全部作り直すより、**「印の絵＋シェーダー＋顔の描き込み」の作り方に、AI を「肌の色むら・くすみの見本作り」としてだけ使う**方が、決めた見た目の決まりを守りやすい。顔の血・黒目を AI が勝手に描いても、最後に自分の顔の処理で上書きできる

---

## 3. 普通の人をゾンビに見せる手順の案（優先度の高い順・一般化）

手間：小＝数時間／中＝半日〜1 日／大＝数日。重さ：上の 1-5 の目安。全部【推測】（スマホで未計測）。

### ① 血と汚れを「理由のある場所」に集める（手間：小　重さ：0）
- よくある形：血・汚れが立体のノイズで体じゅうに均一 → 迷彩柄に見える
- 変える：マスクを作る時、血・汚れに「場所の重み」を掛けてから順位に並べる
  - 血：**口の下〜あご〜首〜胸の前**（口から垂れた／かみついた）、**袖口・手**（つかみかかった）、少しだけ前腕。背中・すそはほとんど無し
  - 汚れ：**ひざ・すね・すその下 15cm・おしりの下・ひじ・袖口**（倒れた・這った）
- 期待：服が「誰かが赤い絵の具をはねた」→「この人に何かがあった」に変わる

### ② 肌の色むらを戻す（手間：小〜中　重さ：0〜小）
- よくある形：肌＝明るさ × 1 色で、赤み・黄み・青みが全部消える
- 変える案 A（重さ 0）：肌の印の所の「元の色の色み」を少しだけ残す。式の例：`skin = lum*色 + (base − lum)*0.15〜0.3`（元の色と明るさの差を少し足す）
- 変える案 B（重さ 0）：Blender 側で肌の場所ごとの色を印に焼く。Pablo Munoz Gomez の考え方（赤・黄・青）を死体向けに：**ひたい・ほお＝黄ばんだ灰色、目のまわり・唇・指先＝紫がかった暗い色、鼻・耳のふち＝わずかに赤み**。空いた枠（mask の A など）に「暗く紫に沈む量」を入れる
- 期待：「灰色のペンキ」→「血の気が抜けた人の肌」。いちばん効く一つだと考える

### ③ 死斑と手足の先の暗さ（手間：小　重さ：0〜小）
- 1-1 の事実：立っている体は手・前腕・足・すねの先に血がたまる。8〜12 時間で固定＝「死んで数時間」と合う
- 変える：**手の指先・手の甲・すねの下・足**に「紫に沈む量」を入れる（②と同じ枠）。指先と**爪は特に暗い紫灰色**
- 倒れていた人から作ったゾンビは、**背中側・片側**に死斑を入れると「倒れていた人が起き上がった」と分かる（体ごとに上下を選べる）
- 色の目安：暗い赤紫（明るさは今の肌の 0.6〜0.75 倍、赤＞青＞緑）。まだら（細かい斑）でぼかす
- 期待：手が見える距離（攻撃してくる時）で効く。TPS の距離では手足の先が暗いだけで「人形らしさ」が減る

### ④ つやの塗り分け：乾いた肌・乾いた目・ぬれた口と血（手間：小〜中　重さ：小）
- 変える：シェーダーで Smoothness を印から作る。肌＝**0.08〜0.12（乾いてくすむ）**、服＝そのまま、**口の中・口の血・新しい血＝0.6〜0.75（ぬれて光る）**、古い血（服のしみ）＝0.15、**目＝低く（乾いた角膜、1-1 の事実）**
- 計算は今読んでいる mask の値から作れるので画像は増えない
- 期待：ぬれた口だけ光る＝口からの血が目立つ。肌の「プラスチックっぽさ」が減る

### ⑤ 目のまわりと口のまわりの「くぼみ」を影として描く（手間：小〜中　重さ：0）
- 目：輪を**太く・ぼかして（上まぶたの上の骨のくぼみ〜目の下 1.5〜2cm）**、色は赤でなく**暗い紫灰色**（明るさ 0.5〜0.7 倍）。赤は目のふちの 1〜2mm だけ
- ほお：MediaPipe のほお骨の下の点に沿って、うすい影の帯（こけたほお）
- 口：口角から下へうすい影（ほうれい線〜あご）。唇は紫灰色に**乾いたひび**（細い明るい線）
- こめかみ・目の下に、**ごく薄い青紫の血管**（TLOU の事実、メイクの「薄く」）。顔中にはしない
- 形を動かさずに影を描くので、「顔が変形した」とは言われにくい
- 期待：顔が見える距離で「人間に灰色を塗った」→「やつれた死体」

### ⑥ 服を全体にくすませる・ほつれ／破れを描く（手間：小〜中　重さ：0）
- 服全体に「汚れ」を薄く（血の汚れとは別に、全体に 10〜20% 暗く黄ばませる）。特に白衣・ガウンの白が光らないように。白い服は「汚れた白」にする
- 破れは**穴を抜かず**、色だけで描く（破れの形の暗い色＋ふちの白いほつれ）＝重さ 0。ひざ・ひじ・袖口・すそに
- 期待：服の「新品っぽさ」が消える

### ⑦ 細かい凹凸（しわ・毛穴・ひび）を重ねる（手間：中　重さ：中）
- URP Lit の Detail（細かい法線のタイル）を肌の所だけに重ねる。マスクは空いた枠を使う
- ノーマルマップの無い体に効く。TPS の距離では効果は小さい【推測】
- 画像が 1 枚増え、シェーダーの種類も増えるので、**①〜⑥のあとでスマホの重さを測ってから**決める

### ⑧（やらない方がよいもの）
- **サブサーフェス（肌の中の光）を足す**：血が通っていない死体らしさと逆。重い
- **穴の開いた服（アルファで抜く）**：スマホで重くなりやすい。⑥の色で描く方で十分
- **形を大きく変える（ほおを深くへこませる等）**：「顔が変形した」と言われやすい。やるなら Blender で 2〜3mm の小さな量だけ、3 案で比べる
- **骸骨・腐って緑・皮がむける**：「死んで数時間」の見た目に合わない
- **AI で全部作り直す**：2 章のとおり、顔の血・黒目が戻ってくる

### 進め方の案
1. ①と②案 A を 1 体で作り、**今・弱く・強く**の 3 案を撮って見比べる
2. 良ければ ③④⑤ を同じ 1 体で
3. 全部の体に広げ、スマホで重さを測る
4. ⑦ と AI の見本作りは、そのあと必要なら

### 調整する値の候補（名前と単位）
- 血の場所の重み（口〜胸／袖口／その他）：割合
- 汚れの場所の重み（ひざ・すそ／ひじ・袖口／その他）：割合
- 肌の色むら（元の色みを残す量）：0〜1
- 死斑の暗さ：今の肌の明るさの倍率（0.6〜1.0）
- 肌のつや／ぬれた血のつや／目のつや：Smoothness 0〜1
- 目のまわりの影の幅：mm、暗さ：倍
- 服の全体のくすみ：割合

---

## 出典（このファイルで使った物）
- 死斑：https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12450430/ ／ https://www.scienceabc.com/pure-sciences/what-is-livor-mortis.html ／ https://amu.apus.edu/area-of-study/criminal-justice/resources/livor-mortis-provides-crucial-evidence-for-investigators
- 目・唇の乾き：https://www.preprints.org/manuscript/202408.1040 ／ https://iris.unica.it/retrieve/53120e14-652c-4c41-8228-096f47bd1512/Nioi-2024-Creation-of-an-experimental-animal-%20%281%29.pdf ／ https://www.slideshare.net/slideshow/time-since-death-fmtpptx/258519402
- 特殊メイク：https://www.abcactionnews.com/news/from-mere-mortal-to-walking-dead-become-a-ravenous-zombie-in-10-easy-steps ／ https://www.nyxcosmetics.com/blog/how-to-do-zombie-makeup.html ／ https://sineadmariephotography.format.com/sinphotography/how-to-be-a-zombie
- The Last of Us：https://secure.cdn.us.playstation.com/the-last-of-us-part-i/cosplay-guides/the-last-of-us-part-i-cosplay-guide-infected.pdf ／ https://80.lv/articles/a-fully-procedural-clicker-from-hbo-s-the-last-of-us ／ https://immersivemedia.substack.com/p/weta-fxs-dennis-yoo-and-nick-epstein
- RE2 Remake：https://www.newsweek.com/entertainment/video-games/resident-evil-2-wet-gore-remake-director-kazunori-kadoi-zombies-shotgun-night-1305780 ／ https://www.complex.com/life/2019/01/resident-evil-2-remake-gore-interview
- Dead Island 2：https://en.wikipedia.org/wiki/Dead_Island_2 ／ https://www.tweaktown.com/news/88189/dead-island-2-devs-made-their-own-gore-tech-system-called-flesh/
- Days Gone：https://wccftech.com/freak-o-system-days-gone-ps4-shadows/amp/
- 群れの見た目：https://golaem.com/content/doc/golaem-crowd-documentation/adding-color-variation ／ https://www.aegongames.com/?p=499
- Substance：https://magazine.substance3d.com/substance-source-and-pablo-munoz-gomez-skin-micro-details/ ／ https://polycount.com/discussion/comment/2333656 ／ https://80.lv/articles/001agt-tutorial-skin-texturing-for-real-time-characters/?amp=1 ／ https://www.adobe.com/learn/substance-3d-painter/web/texturing-characters-in-substance-3d-painter
- Unity：https://docs.unity3d.com/6000.0/Documentation/Manual/urp/lit-shader.html ／ https://unity.com/how-to/mobile-game-optimization-tips-part-2 ／ https://learn.unity.com/tutorial/optimizing-shaders-for-mobile-platforms-5216
- Meshy：https://docs.meshy.ai/api/retexture.md ／ https://docs.meshy.ai/api/pricing.md ／ https://docs.meshy.ai/pricing ／ https://meshy.ai/pricing
- SD・ControlNet：https://github.com/comfyanonymous/ComfyUI ／ https://github.com/Zaws77/StableGen ／ https://readyplayer.me/blog/how-we-used-stable-diffusion-to-enable-geometry-aware-avatar-outfit-texturing

## 見つからなかった物（【未確認】）
- RE ENGINE・The Last of Us（ゲーム）・Days Gone・Dying Light のゾンビの肌の作り方の技術資料（GDC・CEDEC）
- Meshy Retexture が顔の血・黒目を描かずに済むか、元の UV のまま使えるか（試していない）
- SDXL など各画像モデルの商用ライセンス、Mac での速さ
- すべての提案のスマホでの重さ（未計測）
