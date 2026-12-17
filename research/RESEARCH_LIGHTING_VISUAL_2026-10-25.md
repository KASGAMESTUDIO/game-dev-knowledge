# 照明・画づくり（ライティング／ポストプロセス／素材）で「PS4世代AAAの見た目」を Unity URP の iPhone で出す方法（調査 2026-10-25）

価格・規約は調べた時点（2026-10）の物。使う前に公式で確かめて。

外部調査のまとめで、決定事項ではない。
research/RESEARCH_MOTION_RIG_VISUAL_2026-10-22.md 6節（モデルの凹凸の焼き付け・肌シェーダー）と重ならないように、**場の照明・後処理・素材の値・iPhoneの重さ**に絞った。

---

## 先に結論

1. **プロの共通点は「暗く感じさせる。でも本当に暗くはしない」**。暗さは黒い絵（色の画像）ではなく光の当て方で作り、主役の光（キーライト）1本を先に決めて、余計なライトは足さない。敵と通り道は、縁の光（リムライト）・明るめの霧・色の違いで背景から浮かせる（Naughty Dog／Valve／Level Design Book）。
2. **見た目の土台は「素材の値を正しく」×「光を焼き込む（ベイク）」**。MGSV（FOX Engine）もTLOUも、光の写り込みのない中立の色の画像と、物理的に正しい光が出発点。TLOUの屋内は「焼き込んだ照り返し（バウンス光）」が中心。iPhoneは動く光が苦手なので、**病院の静かな部分は焼き込み、動く光は懐中電灯と点滅灯だけ**にするのが一番効く。
3. **iPhoneで重いのは「柔らかい影」「影を落とす光の数」「全画面の効果」「透ける物の重なり」**。iPhoneのGPUは画面を小さな区画に分けて描く方式（タイル方式）で、Unity公式も Soft Shadows は「タイル方式のGPUで重い」と書いている。
4. **後処理は「ACESかNeutralのトーンマップ＋色の調整（LUT）＋弱いBloom＋周辺減光（Vignette）＋軽い粒（Film Grain）」**がモバイル向きと公式に書かれた組み合わせ。被写界深度（ピンぼけ）・動きのぼかし・画面の写り込み（SSR）はiPhoneでは後回し。
5. **アセット付属の URP 設定をそのまま使うと、影が「遠くまで110m・4段・柔らかい影オン」のような屋外向けのことがあり、暗い屋内ゲームには重くて意味が薄い**（ある試作の設定ファイルで見た例、実機で測ってはいない）。ここを直して浮いた分を、焼き込み・反射の箱（Reflection Probe）・懐中電灯の影に回すのが最初の一手【推測】。

---

## 1. プロのライティングの考え方

### 1-1. Naughty Dog（TLOU／Uncharted）
- 【事実】Naughty Dogのライティングアーティスト Gabe Betancourt：**「キーライトが主人」**。キーの角度・色・強さ・影の形を最初に決めれば仕事の約8割が終わる。補助光（フィル）・照り返し（バウンス）は必要な分だけ。ライトが多すぎると画が濁るので、迷ったら全部消してキー1本からやり直す。写真や映画の1コマを1本の光で真似る練習を勧めている。<https://80.lv/articles/learning-lighting-for-video-games/>
- 【事実】同：**暗部は「押し込むが真っ黒にはしない」**。真っ黒は懐中電灯ステージ・狭い部屋・浅い洞窟・ムービーだけ。Vignetteで暗さを演出できる。目が暗さに慣れる感じを真似る。光で道を示し、戦闘中は敵と遮蔽物（隠れる物）を見分けやすくする。ゲームの邪魔なら演出の光を弱める。モニターを調整し、波形・ヒストグラム（明るさの分布）で確認。（同上）
- 【事実】同：**キャラより大きい形はライトマップ（焼き込みの画像）、小さい物は頂点への焼き込み**という目安。（同上）
- 【事実】TLOUは電気が無い世界なので屋内を**照り返しの光で照らした**。Unchartedの屋外向けエンジンを、柔らかい屋内の影のためにライトマップ中心に作り直した。光の「主な向き」を保存して、焼き込んだ光でも鏡のような反射（スペキュラー）と凹凸の影が正しく出るようにした。暗い所でコントラストを出すため反射の計算を作り直した。キャラには動く「周りの影（アンビエントシャドウ）」を足した。<https://digitalproduction.com/2014/01/21/verfall-mit-historie-retro-artikel/>
- 【事実】SIGGRAPH 2013「Lighting Technology of The Last of Us」（Michał Iwanicki）：ライトマップに向きの情報を持たせて反射と動く物の影を出す。キャラ等は**楕円体（だ円の玉）で近似した影**を落とす。<https://history.siggraph.org/learning/lighting-technology-of-the-last-of-us-by-iwanicki>
- 【事実】GDC 2014「In-Game and Cinematic Lighting of The Last of Us」の紹介文に「懐中電灯の照り返し（flashlight bounce）」が主な改良として挙がる。中身はGDC Vaultが整備中で読めなかった。<https://gdcvault.com/play/1020475/In-Game-and-Cinematic-Lighting>
- 【事実】TLOU2の画像紹介：菌に覆われた廊下が懐中電灯の照り返しで幽霊のように見えた（環境アーティストの投稿）。<https://trevelyan.artstation.com/projects/Oovdd8>
- 【事実】Uncharted 4は場面ごとに暖色→寒色の「色の台本（カラースクリプト）」を組む（ジャングルは暖色、墜落後は青緑、気の沈む場面は暗い青）。<https://gameinformer.com/b/features/archive/2015/01/21/the-secret-depth-of-uncharted-4-s-art-design>

### 1-2. コナミ FOX Engine（MGSV、GDC 2013「Photorealism Through the Eyes of a FOX」）
- 【事実】補正なしの**リニア空間（光の足し算が正しくなる色の扱い）**で描く。色の画像には光源の影響を入れず中立の色にする。光源は現実の物理量に基づく値。要所にライトプローブ（周りの光を記録する点）を置いて照り返しを出す。基準は自社の会議室の写真（身近なので違和感に気づきやすい）。スキャンした物も光の影響を除いた中立のデータ。<https://game.watch.impress.co.jp/docs/news/593640.html>
- 【事実】見る角度で表面のざらつきが変わる「view dependent roughness」。粗さを下げて濡れた見た目を作り、雨の場面で重い液体計算を避けた。現実の光をそのまま写すと「なぞった絵」になるので、最後はアーティストの目で決める。自動露出あり。<https://www.thesixthaxis.com/2013/03/27/kojima-productions-walk-us-through-mgsvs-intricate-fox-engine/>
- 【事実】MGSVの1コマ分解（Adrian Courrèges）：半分の解像度のSSAO（隅を暗くする処理）、焼いた光の情報（SH）から照り返し、影を落とすスポットは1本ごとに4096角の影、**トーンマップは0.6まで直線でそこから丸める**、反射は256角のHDR反射キューブ（時間帯・天気4種で切替）、Bloomは1/4に縮めて4回ぼかし、**色調整LUTは16×16×16**、最後にFXAA、アーティストが置く暗く／明るくするマスク。1コマ 2,331描画・テクスチャ623枚。<https://www.adriancourreges.com/blog/2017/12/15/mgs-v-graphics-study/>
  - 【推測】iPhoneでも真似できるのは「LUTで色を決める」「Bloomは縮めて軽く」「反射は焼いたキューブ」「FXAA」。真似できないのは4096の影を何本も、SSR、ピンぼけ。

### 1-3. カプコン RE Engine（RE7／RE2）
- 【事実】RE2のグラフィックの合言葉は**「濡れ（wetness）」と「暗さ（darkness）」**（ディレクター 門井氏、gamescom 2018）。人物は写真から立体を作る方法（フォトグラメトリ）、光や表情は手で詰める。<https://wccftech.com/resident-evil-2-graphics-movie-like/amp/>
- 【事実】RE7は写真測量で資産の半分強を作り、作る手間と費用を約40%減らした。<https://80.lv/articles/resident-evil-7-the-use-of-photogrammetry-for-vr/>
- 【未確認】RE2/RE7の「暗所のライティング」そのものを扱ったCEDEC講演は見つけられなかった（CAPCOM オープンカンファレンス RE:2019 の資料に入っている可能性、未読）。<https://automaton-media.com/articles/newsjp/20190816-99789/>

### 1-4. Dead Space Remake／Alien Isolation／Left 4 Dead
- 【事実】Dead Space Remake GDC 2023「Harnessing the Power of Light and Darkness」（Motive）：照明器具の作り方、**緊張度を決める仕組み（Intensity Director）と光の振る舞いの連動**、色調整、ACES色空間。本文は有料で未読（概要のみ）。<https://gdcvault.com/play/1029020/-Dead-Space-Harnessing-the>
- 【事実】Dead Space Remakeでは**ヘルメットの明かりをわざと弱くした**。強いと「ずっと懐中電灯をつけている」状態になるので、壁に近づいた時に分かる程度に留めた（ゲームディレクター）。<https://wccftech.com/dead-space-remake-was-made-in-2-5-years-says-motive/amp/>
- 【事実】Alien Isolation 2（UE5）は、標準のLumenが明るい場面向けのため、**とても暗い場所で光の変化（雷・火・サイレン）に毎フレーム素早く反応する**独自の照明を作った。<https://www.techradar.com/gaming/creative-assembly-says-alien-isolation-2s-custom-tech-enabled-a-realistic-atmosphere-unreal-engine-5-couldnt-we-felt-that-a-custom-solution-would-give-us-that-perfect-frame-response-that-you-want-in-that-kind-of-really-really-dark-environment>
- 【事実】Alien Isolation（初代）は煙などの粒子も光で照らして立体感を出した。<https://www.dsogaming.com/news/alien-isolations-engine-supports-up-to-a-million-particles-via-computer-shaders/>
- 【事実】Valve（MIGS 2008「Connecting Visuals to Gameplay」）：TF2はシルエット（輪郭）重視。Left 4 Dead では**暗い所に明るめの霧を入れて、中距離のゾンビの輪郭が見えるようにした**（遊んだ人が見えずに囲まれていたため）。<https://cdn.fastly.steamstatic.com/apps/valve/2008/MIGS08_ConnectingVisualsToGameplay.pdf>（PDFは読み込めず、検索結果とその紹介スレッドで確認：<https://gmod.de/archive/index.php/t-19232.html>）
- 【事実】Into the Dead: Our Darkest Days（Unityのゾンビゲーム、HDRP）：太陽は物理的に正しく、**屋内の光はわざとずっと明るく**して屋内外を1画面で読めるようにした。停電で反射の強さを0.01へ落とす。影を落とす光は画面に最大8本、遠い光は影の解像度を下げ、影の更新を順番に回す。小さい物の影はツールで切る。色調整の後処理はあえて使わず光で画を作った。<https://unity.com/resources/pikpok-into-the-dead-our-darkest-days>

### 1-5. 「暗いのに見える」の作法（まとめ）
- 【事実】Level Design Book：「暗く感じさせ、実際は暗くしない」。平らな環境光をやめて向きのある環境光にし、一部の影だけ真っ黒にして明るさの幅を全部使う。補助光は**弱い青みの点光源・影なし・柔らかい減衰**。リムで輪郭。**暗さを色の画像に描き込まない**。コントラストとスペキュラーを上げると明るくても暗く感じる。青とオレンジに3色目を足す。<https://book.leveldesignbook.com/process/lighting/darkness>
- 【事実】色温度の目安：高圧ナトリウム灯 約2,050〜2,100K（色の再現がとても悪い）／蛍光灯の中立 約4,000K／昼光 約6,500K。<https://www.engineeringtoolbox.com/color-temperature-d_1776.html>、<https://home-energy.extension.org/?p=194>
  - 【推測】病院の使い方：廊下の蛍光灯 4,000〜5,000K（少し緑寄り）、非常灯・誘導灯は緑か赤、外の街灯はナトリウム 2,000K前後のオレンジ、懐中電灯は 5,000〜6,000Kの白。**寒い廊下に暖かい1点（ナースステーションの電球など）**を置くと対比で目が行く。

---

## 2. 物理ベースの素材（PBR）の正しい値

PBR＝光の当たり方を現実の物理に合わせる素材の作り方。Unityの Lit シェーダーの「Base Map（色）・Metallic（金属かどうか）・Smoothness（なめらかさ＝粗さの逆）」がこれ。

- 【事実】**金属でない物の色（アルベド）は sRGB で 30〜240**（厳しめなら 50〜240）。金属の反射の色は 180〜255（反射率70〜100%）。Metallic は基本 0 か 1 の二択。（Allegorithmic/Adobe「PBR Guide」の要約、GDC 2016 スライド経由）<https://www.slideshare.net/slideshow/gdc-2016-endtoend-approach-to-physically-based-rendering/60294641>、<https://80.lv/articles/a-free-pbr-guide-by-wes-mcdermott-vol-2/?amp=1>
- 【事実】別の目安：金属でない物は 60〜240、いちばん暗い所でも50〜60。<https://shinsoj.artstation.com/blog/category/3>（記事本体は403で読めず、検索結果の要約）
- 【事実】基準の値：**石炭 約59（明るさ23%）、新雪 約236（93%）**、つや消しの黒い塗料 約55。<https://old-wiki.warthunder.com/PBR_texture_compliance>
- 【事実】Unity公式の素材の値の表は画像で、文中には数値なし（白いプラスチック＝白・金属度ほぼ0・なめらかさ高い、の例だけ）。<https://docs.unity3d.com/Manual/StandardShaderMaterialCharts.html>
- 【未確認】Frostbite（EA）「Moving Frostbite to PBR」の素材の章（金属でない物の反射 2〜5%など）は、PDFの該当ページまで読めなかった。<https://blog.selfshadow.com/publications/s2014-shading-course/frostbite/s2014_pbs_frostbite_slides.pdf>
- 【推測】病院などの屋内の素材の目安（Unityの値は 0〜1、sRGB 240 ≒ 0.94）：

| 物 | 色の明るさ（sRGB） | Metallic | Smoothness | ひとこと |
|---|---|---|---|---|
| 病院の床（ビニール・塩ビ） | 120〜180 | 0 | 0.4〜0.6（汚れの所は下げる） | 濡れた所だけ 0.8 |
| 白いタイル（目地） | 200〜230（目地は60〜90） | 0 | タイル0.7／目地0.2 | 白でも 240 を超えない |
| 塗った鉄（ベッド・棚） | 塗料の色 | 0（塗装は金属でない） | 0.3〜0.5 | 角のはげた所だけ Metallic 1 |
| むき出しの鉄・ステンレス | 180〜220 | 1 | 0.5〜0.8 | 反射の箱が無いと黒く見える |
| 布（シーツ・カーテン・服） | 白は 200前後 | 0 | 0.1〜0.3 | 光る布は嘘っぽい |
| 血（新しい／乾いた） | 赤 60〜100 | 0 | 新0.8〜0.9／乾0.3 | RE2の「濡れ」はここ |
| コンクリート | 100〜150 | 0 | 0.1〜0.3 | |

- 【事実】汚れ・使い込み感：デカール（壁や床に貼る汚れの板）はURPの標準機能。**iPhoneのようなタイル方式のGPUには「Screen Space」方式が推奨**（Rendering Layersを使わない場合）。法線の復元の質 Low=1回・Medium=3回・High=5回の読み取り。Max Draw Distanceで遠くを切れる。<https://docs.unity.com/en-us/engine/6000.0/manual/visual-effects/decals/renderer-feature-decal/reference>
- 【推測】汚れは「色の画像を暗くする」より「Smoothnessを下げる・上げる」方が素材らしさが出る（乾いた汚れ＝ざらざら、こぼれた液＝つるつる）。

---

## 3. Unity 6 URP で使える物（公式資料から）

| 機能 | 何をする物 | 事実（公式） | iPhone向けの注意 |
|---|---|---|---|
| ベイク（Progressive GPU/CPU Lightmapper） | 光と影を画像に焼き込む。実行中の負担ほぼ0 | Baked を第一に。解像度は**1単位あたり5〜10テクセル**から。Scale In Lightmapで小さい物を減らす。例：1024角7枚→解像度15→12で4枚 <https://developer.android.com/games/optimize/lighting-for-mobile-games-with-unity> | 向きつき（Directional）は**メモリ約2倍**。凹凸に光を効かせたい所だけ <https://docs.unity3d.com/ru/2021.1/Manual/progressive-lightmapper.html> |
| Mixed（混合）ライト | 照り返しは焼き、直接光は実行中 | Mixedは重いのでモバイルは Baked 推奨（同上Android資料） | |
| Adaptive Probe Volumes（APV） | 光の記録点を自動で敷き、動く物も含め画素ごとに照らす | 64個（4×4×4）の塊で敷く、間隔は1/3/9/27m、各画素が近い8点を読む。手で点を動かせない。Light Probe Groupから変換不可 <https://docs.unity3d.com/6000.0/Documentation/Manual/urp/probevolumes-concept.html> 有効化は URP Asset の Light Probe System <https://docs.unity3d.com/6000.0/Documentation/Manual/urp/probevolumes-use.html> | 画素ごとは重い機種がある→**頂点ごとの品質**が用意された（2025-04 リリース）<https://unity.com/blog/engine-platform/2023-2-tech-stream-now-available>、<https://activation.unity3d.com/roadmap/1972-adaptive-probe-volumes-apv-per-vertex-quality> SHはL1が軽い、L2は精密で重い <https://docs.unity3d.com/6000.0/Documentation/Manual/urp/universalrp-asset.html> |
| Reflection Probe（反射の箱） | 周りの景色をキューブに焼いて金属・濡れた床に写す | **URP Assetの Box Projection もオンにしないと箱の形が効かない**。反射の跳ね返り回数1だと写り込んだ金属が黒い <https://docs.unity3d.com/6000.2/Documentation/Manual/class-ReflectionProbe.html>、<https://discussions.unity.com/t/reflection-probes-in-urp-projects-reflection-outside-of-its-box/857235> | 数は少なく、低解像度・圧縮 <https://unity.com/how-to/mobile-game-optimization-tips-part-2> |
| SSAO（隅を暗くする） | 物の接地感・隅の暗さ | Depth Normals が標準、Depthにすると法線を復元（Low1/Med5/High9回読む）<https://docs.unity3d.com/6000.0/Documentation/Manual/urp/post-processing-ssao.html> | 毎フレーム全画面。焼き込みのAOで代えられる所は代える【推測】 |
| Forward / Forward+ | 光の計算の仕方 | Forward：1物体に**主光1＋追加8まで**、カメラあたり追加光 **モバイル32**。Forward+は1物体の上限なし（カメラごとの上限はある）<https://docs.unity3d.com/6000.0/Documentation/Manual/urp/lighting/light-limits-in-urp.html>、<http://docs.unity3d.com/6000.0/Documentation/Manual/urp/rendering/forward-rendering-paths.html> | 廊下に蛍光灯が多いなら Forward+ が候補。ただし多くは焼き込めば実行中の光にならない |
| 影 | | Max Distance を縮めると近くが精細（例：40→10mで1024の影が2048並み）。点光源の影は6枚、スポットは1枚 <https://docs.unity3d.com/6000.0/Documentation/Manual/urp/shadow-resolution-urp.html> **Soft Shadows はタイル方式GPUで重い**（Low=4回、Medium=5×5、High=7×7）<https://docs.unity3d.com/6000.0/Documentation/Manual/urp/universalrp-asset.html> | 懐中電灯＝スポット1枚で安い |
| 後処理 | | モバイル向き：**Bloom（High Quality Filtering オフ）・色調整・Vignette**・色収差・レンズゆがみ。ピンぼけは Gaussian。<https://docs.unity3d.com/Manual/urp/integration-with-post-processing.html> トーンマップ：Neutral＝色を変えにくく色調整の出発点、ACES＝映画的で高コントラスト、色相も動く <https://docs.unity3d.com/6000.0/Documentation/Manual/urp/post-processing-tonemapping.html> LUTの大きさ標準32、Grading Mode は HDR（トーンマップ前に色調整）か LDR（同上 URP Asset） | Volume Update Mode を Via Scripting にすると毎フレームの更新が減る <https://docs.unity3d.com/6000.0/Documentation/Manual/urp/configure-for-better-performance.html> |
| 霧・ボリュメトリック | 光の筋・空気感 | URP標準は距離の霧だけ。光の筋は市販・無料の物：Volumetric Light Beam（iOS対応と明記、スポットの筋専用）<https://discussions.unity.com/t/volumetric-light-beam-volumetric-lighting-solution-compatible-with-mobile-vr-and-webgl/679333>、Unity-URP-Volumetric-Light（無料、追加光が多いと重い、Forward+推奨）<https://github.com/CristianQiu/Unity-URP-Volumetric-Light>、URP Fog Volumes（半分・1/4解像度あり）<https://github.com/sinnwrig/URP-Fog-Volumes> | iPhoneでの実測は どれも 公開されていない。**半分以下の解像度＋光の数を絞る**が前提 |
| 解像度を下げて戻す | | Render Scale＋Upscaling Filter（FSR 1.0／STP）。STPは計算シェーダーが要り TAA を強制 <https://docs.unity3d.com/6000.0/Documentation/Manual/urp/universalrp-asset.html> | 【未確認】Unity 6 の URP が Apple の MetalFX に対応しているかは今回確かめられなかった（検索の上限に達した） |

- 【事実】URPの重さを減らす設定（公式）：HDRは要らなければ切る（使うなら32bit）、深度・不透明の画像は使わなければ切る、MSAAを下げる、影の解像度・距離・段数を下げる、柔らかい影を切る、追加光は Per Vertex か無効、追加光の影を切る、SRP Batcherオン。<https://docs.unity3d.com/6000.0/Documentation/Manual/urp/configure-for-better-performance.html>
- 【事実】Unity公式のモバイルの心得：動く光は最小に、静かな物は焼き、動く物はライトプローブ。影は1つずつ切り、キャラの下は丸い影の板でも代えられる。30fpsなら1コマ33.33ms、60fpsなら16.66ms。カメラ1台で低い機種はCPU最大1ms。`.material`ではなく`.sharedMaterial`。<https://unity.com/how-to/mobile-game-optimization-tips-part-2>

---

## 4. iPhoneでの性能の作法と、他社の実例

- 【事実】Apple の GPU は**タイル方式（画面を区画に分けて、区画ごとにチップ内の小さなメモリで描く）**で、専用のビデオメモリが無い。メモリとの行き来（帯域）を減らすほど速い。前の内容が要らなければ読み込まずに消す（Load/Store Action）。<https://developer.apple.com/videos/play/wwdc2020/10602/>、<https://developer.apple.com/videos/play/wwdc2020/10632>
  - 【推測】だから「全画面を何度も読み書きする後処理」「柔らかい影」「透ける物の重なり」が効いて重くなる。URPの Store Actions を Auto/Discard にする公式の助言もこのため。
- 【事実】**Resident Evil Village（iPhone 15 Pro）**：PC版とほぼ同じ設定項目（レイトレ等を除く）、MetalFX（Appleの解像度を上げて戻す機能）。レビューでは最低設定＋MetalFX性能優先でも**多くの場面で30fps前後かそれ以下**、本体がかなり熱くなり更に落ちる。画面の解像度を下げるとぼやけるので、出力は本来の解像度のまま、テクスチャと異方性フィルタ以外は下げるのが良いと勧めている。<https://m.gsmarena.com/resident_evil_village_for_iphone_review-news-60519.php>、<https://www.notebookcheck.net/Resident-Evil-Village-starts-on-Apple-iPhone-15-Pro-at-60-discount-with-MetalFX-upscaling.763540.0.html>、<https://wccftech.com/resident-evil-village-for-iphone-15-pro-offers-pc-graphics-settings/>
- 【事実】**Death Stranding（iPhone 15 Pro）**：設定の変更なし。内部の解像度は低い（約400p前後の可変、あるいは約780×360との報告があり、MetalFXを使っているかは報道で食い違う）。Digital Foundryの評として「PS4版に近い設定、6.1インチなら良い見た目」と伝えられる。原文のDF記事は読めていない。<https://www.iphones.ru/iNotes/a-gde-raznica-grafika-v-igre-death-stranding-na-iphone-15-okazalas-huzhe-chem-byla-na-playstation-4-stolko-to-let-nazad-02-07-2024>、<https://multiplayer.it/notizie/death-stranding-iphone-15-pro-analisi-digital-foundry-video-confronto.html>、<https://toucharcade.com/2024/01/30/death-stranding-directors-cut-iphone-15-pro-review-graphics-performance-settings-controller/>
  - 【推測】**PS4級の大作でもiPhoneでは内部の解像度をかなり下げている**。小さい画面では解像度より「光と素材」の方が見た目に効く。小さなチームのゲームも Render Scale 0.7〜0.8 で浮いた分を光に回すのは筋が良い。
- 【事実】**原神（Unity、独自の描画の流れ）**：屋外は影を4段（モバイル）／6段（PC最高）。G-buffer方式。**モバイルは一部の効果を切って解像度を下げ、UIの前に画面の大きさへ戻す**。Bloomは1枚にまとめ、Bloomと色調整を最後の1回で済ませる。光の筋やオーロラは粒子でなくアニメする板。ライトマップは使っていない。（外部の解析記事、完全ではないと本人も注記）<https://habr.com/en/articles/874866>、miHoYoのUnity道場講演（コンソール版、詳細はNDAで除外）<https://docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi>
- 【事実】**CoD: Warzone Mobile**：描画の作りはコンソール/PC版とほぼ同じにして、裏側（Vulkan）だけ変えた。<https://developer.android.com/stories/games/codwzm-vulkan>。CoD Mobile 自体の照明の技術講演は見つからなかった。
- 【未確認】iPhoneの発熱で落ちるのを防ぐ Unity の作法（Adaptive Performance 等）は、検索の上限で調べ切れていない。RE Villageの例から「30fps固定で余力を残す」方が安定しそう【推測】。

---

## 5. 付属の設定で見落としやすい所（ある試作で見た例）

【事実（設定ファイルの値）】JU TPS 3（Asset Store のテンプレート）付属の URP Medium の設定が iPhone の標準の品質段に使われていた：HDR オン／MSAA なし／Render Scale 1.0／**影の距離 110m・4段・柔らかい影オン**・主光の影 1024／追加光は1物体3つまで・追加光の影なし／Box Projection オン／従来の Light Probe Group／色調整 LDR・LUT 32。レンダラーは Forward、SSAO 付き。自分で作ったモバイル用の設定ファイルが、どの品質段からも参照されていなかった。
- 【推測】テンプレートを使う時は、品質段がどの URP Asset を指しているかを最初に確かめる。

---

## 6. 【推測】暗い屋内のゲームを iPhone の URP で作る時の設定の順（例）
1. **影を屋内向けに軽くする**：影の距離 20〜30m、段数 1〜2、Soft Shadows はオフか Low。影は懐中電灯（スポット1枚）と少数の固定灯だけ。
2. **固定の光は Baked で焼き込む**（Progressive GPU）：壁・床・天井・大きな家具は Static、解像度 5〜10 テクセル/m から。小物はライトプローブで照らす。蛍光灯は器具の Emission も焼き込みに入れる。
3. **動く物は Light Probe Group** を通り道に沿って置き、次の段で APV（頂点ごとの品質＋SH L1）を実機で比べる。
4. **反射の箱を部屋ごとに1つ**（Baked・Box Projection・解像度 128〜256）。停電の演出は箱の強さを下げる（Into the Dead の 0.01 のやり方）。
5. **素材の値をそろえる**（2節の表）。暗さは色の画像に描き込まない。デカールは Screen Space 方式。
6. **後処理は1本に**：Tonemapping は Neutral と ACES を比べる／LUT で「寒い廊下・暖かい1点」／Bloom 弱め・High Quality Filtering オフ／Vignette と Film Grain は弱め／ピンぼけ・動きのぼかしはオフ／Volume Update Mode は Via Scripting。
7. **暗いのに見える光の置き方**：場面ごとにキーライト1本、中距離に明るめの霧を薄く、通り道の先・拾う物・扉は少し明るく色も変える。懐中電灯は強すぎず、Light Cookie でむら、プレイヤーの周りに影なしの弱い点光源で照り返しを真似る。
8. **解像度を下げて光に回す**（Render Scale 0.75〜0.85＋FSR 1.0、STP は iPhone で動くか確認）。30fps 固定で発熱の余力を残すかは実機で決める。
9. 光の筋は板の筋（Volumetric Light Beam など）を最後に。SSAO は焼き込みの後に、切るか Downsample＋Low で比べる。
10. 調整の値には名前と単位を付け、絵で比べて決める。

### まだ分かっていない事
- 実機（iPhone）の1コマの重さ、影と後処理を変えた時の差（Xcode の GPU の計測で測る必要あり）。
- Unity 6 URP の MetalFX 対応、STP が iPhone で使えるか。
- RE2/RE7 の暗所表現の一次資料（CEDEC・RE:2019）、Dead Space Remake の GDC 本文、TLOU の GDC 本文（GDC Vault 整備中）。
- 検索が上限（1ターン200回）に達したため、iPhone の発熱対策と MetalFX は追加調査が要る。

### 出典の一覧（主な物、本文にも記載）
- Naughty Dog：80.lv Betancourt 取材／Digital Production TLOU 回顧／SIGGRAPH 2013 Iwanicki／GDC 2014 TLOU Lighting（概要のみ）／ArtStation Trevelyan／Game Informer Uncharted 4
- FOX Engine：GAME Watch GDC 2013／TheSixthAxis／Adrian Courrèges MGSV 分解
- カプコン：Wccftech RE2（gamescom）／80.lv RE7 写真測量／Automaton RE:2019
- Dead Space Remake：GDC Vault 概要／Wccftech（ヘルメットの明かり）。Alien Isolation：TechRadar／DSOGaming
- Valve MIGS 2008／Level Design Book「Darkness」／Into the Dead（Unity 事例）
- PBR：GDC 2016 スライド（PBR Guide 要約）／80.lv PBR Guide Vol.2／War Thunder wiki／Unity Material Charts
- Unity 公式：Light limits／Forward+／APV（概念・使い方）／SSAO／Tonemapping／URP Asset／Shadow resolution／Configure for better performance／Post-processing（モバイル）／Decal／Reflection Probe／モバイル最適化 Part 2／Android「Unity のモバイルのライティング」
- iPhone：Apple WWDC20 10602・10632／GSMArena・Notebookcheck・Wccftech（RE Village）／iphones.ru・multiplayer.it・TouchArcade（Death Stranding）／Habr 原神解析／Unity 道場 miHoYo／Android CoD Warzone Mobile
- 読めなかった物：Valve の PDF 本文（中身が取り出せず）、shinsoj の ArtStation 記事（403）、Frostbite PDF の素材の章、GDC Vault 全般（整備中）、Unity 6 の影の総合ページ（404）
