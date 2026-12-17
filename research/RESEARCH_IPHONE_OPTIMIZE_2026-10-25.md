# 調べ物：Unity 6 URP のゲームを iPhone でなめらかに動かす（2026-10-25）

外部の調べ物のまとめ。決定事項ではない。規約・端末の数字は調べた時点の物（2026-10 調べ）。使う前に公式で確かめて。
例として、ある Unity 6 / URP の協力 TPS の試作（Asset Store の TPS テンプレートを土台にした物）の設定と測った数字を匿名で載せている。設定ファイルは**読んだだけで、何も書き換えていない**。

---

## 先に結論（5行）

1. **いちばん効きそうなのは「熱」**。例の試作の 10 分試験で 5 分目に 60→30fps へ落ちたのは、Player 設定「Adjust iOS FPS based on thermal state」が ON で、熱が Serious になると **30fps、Critical で 15fps に Unity が自分で落とす**設定（`thermalStateSeriousIOSFPS: 30`）になっているため、と考えると数字が合う【推測：設定は事実、因果は未確認】。対策は「熱を出さない重さにする（予算の約65%）」＋「熱が上がったら画質を下げる（Adaptive Performance）」。
2. **iPhone で実際に使われている画質が、自分で作ったモバイル用の URP Asset ではなかった**（例の試作）。iPhone の Quality は「Medium」で、それが指す URP Asset は TPS テンプレート付属の Medium の URP Asset（解像度 100%・影 4 段・影距離 110m・柔らかい影 ON・HDR ON）＋ Renderer に **SSAO（Depth Normals・縮小なし）** が ON【事実】。ここがモバイル向けの推奨と大きくずれている。
3. 描画は、**影の段数・距離、SSAO、HDR、解像度スケール**を下げるのが先。描画コールは SRP Batcher が既に ON。GPU Resident Drawer は Forward+ が必要で、今の Forward のままでは使えない。
4. CPU は**ゾンビの Animator（Culling Mode）と NavMesh の回避の質、ログ出力、毎フレームの GC** が候補。目標は 30fps 安定なら 1 フレーム約 22ms、60fps なら約 11ms 以内（Unity 推奨の 65%）。
5. 測り方は「Unity Profiler（実機につなぐ）→ Xcode の Metal Performance HUD と Instruments『Game Performance Overview』で 10 分以上」。平均 fps ではなく**いちばん遅いコマと熱の段階**を見る。

---

## 0. 例：ある試作の設定を読んだ結果（どこを見るかの見本）

【事実】ファイルを読んで確かめたこと（書き換えなし）

| 項目 | 今の値 | ファイル |
|---|---|---|
| Unity | 6000.6.0f1、URP 17.6.0 | ProjectSettings/ProjectVersion.txt、Packages/manifest.json |
| iPhone の Quality | **Medium**（index 1） | ProjectSettings/QualitySettings.asset `m_PerPlatformDefaultQuality: iPhone: 1` |
| Medium が使う URP Asset | **TPS テンプレート付属の Medium の URP Asset**。プロジェクト作成時の `Mobile_RPAsset.asset` は Quality から使われていない | 同上、guid 照合 |
| 付属 Medium の中身 | Render Scale 1.0 / HDR ON / MSAA なし / 主光源の影 1024 / **影距離 110m・4 段（カスケード）** / **柔らかい影 ON** / 追加ライト 1 物体 3 個まで・影なし / LOD Cross Fade ON / Reflection Probe Blending・Box Projection ON / Light Cookies ON / Terrain Holes ON / SRP Batcher ON / GPU Resident Drawer OFF / Store Actions 最適化 OFF / Volume 更新 Every Frame | その URP Asset の .asset |
| Renderer | テンプレート付属の Renderer：Forward / Depth Priming 無効 / Intermediate Texture = Always（1）/ **SSAO 機能 ON（Source=Depth Normals、Downsample=OFF、Blur 高、Intensity 1.5）** | その Renderer の .asset |
| 参考：Mobile_RPAsset | Render Scale 0.8 / 影距離 50m・1 段 / 柔らかい影 OFF / 追加ライト 4 個 | Settings/Mobile_RPAsset.asset |
| 熱で fps を落とす | `adjustIOSFPSUsingThermalState: 1`、Serious=30、Critical=15 | ProjectSettings.asset |
| ProMotion | OFF（＝最大 60Hz） | 同上 |
| Frame Timing Stats | ON（リリースでも CPU/GPU 時間が取れる） | 同上 |
| GC | Incremental GC ON | 同上 |
| Static Batching（iPhone） | ON、Dynamic Batching OFF | 同上 |
| Shader の削り | URP「Strip Unused Variants」ほか ON。Preloaded Shaders なし | UniversalRenderPipelineGlobalSettings.asset、GraphicsSettings.asset |
| Fixed Timestep | 約 0.030 秒（33Hz）。Max Allowed 0.333 | TimeManager.asset |
| 物理メッシュの事前ベイク | `bakeCollisionMeshes: 0`（OFF） | ProjectSettings.asset |
| iOS の最低 OS | 15.0 | 同上 |
| テクスチャ（自分のゲームのフォルダ内） | 約 430 枚、**iPhone 個別設定 0 枚**。最大サイズ 2048 が 324 枚、1024 が 81 枚。Read/Write ON が 4 枚 | 各 .meta |
| モデル（.fbx） | 227 個、Mesh Compression すべて OFF、Read/Write すべて OFF | 各 .meta |
| 音 | 252 個、249 個が Decompress On Load、Force To Mono は 3 個だけ | 各 .meta |
| 測る仕組み | 自作の記録スクリプト 2 つ（10 秒ごとに fps・遅いコマ・メモリ／targetFrameRate=60、熱の段階も記録） | 自作のスクリプト |

【事実】例の試作のこれまでの計測
- 10 分の長時間試験（iPhone 17 = iPhone18,3、A19、メモリ 7.6GB、画面 2622×1206、ゾンビ 40 体、目標 60fps）：1〜4 分 60fps → 5 分目 57.7fps（熱「高い」）→ **6〜10 分は 30.0fps で安定**。CPU 6.5→10.5ms、GPU 12〜14ms、三角形 約 118 万、SetPass 約 105〜113、メモリ 約 560MB。
- 別の日：本番のステージ・ゾンビ 51 体で 30.1fps（targetFrameRate 未指定＝iOS は 30fps が上限）、いちばん遅いコマ 34〜36ms、メモリ 564MB、読み込み直後に 800ms の止まり。

【推測】長時間試験で 5 分後に「ちょうど 30.0fps」に張り付いたのは、熱が Serious になって Unity の「熱で fps を下げる」設定が 30 に切り替えた結果と考えると説明がつく（CPU 時間が増えたのは iOS が CPU の速さを下げたため）。ログの「高い」が Serious に当たるかは、熱を読むネイティブのコードで確認が必要。

---

## 1. 測り方

### 1-1. Unity 側
- 【事実】Unity 推奨：**「早く・何度も・実機で」測る**。Development Build＋Autoconnect Profiler で実機につなぐ。CPU と Memory の項目は常に表示。標準 300 フレームしか残らないので Preferences で最大 2000 に増やせる。`Gfx.WaitForCommands`（メインスレッドが詰まっている）と `Gfx.WaitForPresent`（GPU が詰まっている）でどちらが原因か分かる。変更の前後は Profile Analyzer で比べる。**測る間に 10〜15 分、端末を冷ます**。
  出典：https://unity.com/en/blog/games/optimize-your-mobile-game-performance-tips-on-profiling-memory-and-code-architecture-from
- 【事実】フレーム予算：30fps＝33.33ms、60fps＝16.66ms。**モバイルは熱の余裕のため約 65%（30fps なら約 22ms、60fps なら約 11ms）に収める**のが Unity の推奨。（同上）
- 【事実】FrameTimingManager（＝実機で CPU/GPU 時間を軽く取る仕組み）。リリースビルドでは Frame Timing Stats を ON（例の試作は ON 済み）。結果は 4 フレーム遅れ。**Metal では GPU 時間がフレーム時間より大きく出ることがある**（タイル方式 GPU のため）。
  出典：https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/frametimingmanager
- 【事実】URP の描画の重さは Frame Debugger、Rendering Debugger、Render Graph Viewer（＝描画の工程表。工程がまとまらなかった理由も出る）で見る。
  出典：https://docs.unity.com/en-us/engine/6000.6/manual/analysis/graphics-performance-profiling/in-urp.md 、https://docs.unity3d.com/Manual/urp/render-graph-viewer-reference.html
- 【事実】Memory Profiler（＝メモリの中身の写真を撮る道具）。テクスチャが最大の消費者になりやすく、同じ絵が 2 回読まれる「重複」がよくある問題。Unity 6 の iOS ではメッシュのメモリが増えたという報告があり「仕様」扱い。
  出典：https://docs.unity3d.com/ru/Manual/BestPracticeUnderstandingPerformanceInUnity2.html 、https://issuetracker.unity3d.com/issues/ios-mesh-memory-allocation-increases-in-unity-6-when-deployed-for-ios

### 1-2. Apple 側（Xcode）
- 【事実】**Metal Performance HUD**（＝画面の上に fps・メモリ・熱の段階・GPU 時間を重ねて出す）。目標は fps のグラフが平らなこと。ゲーム中のシェーダーのコンパイルは止まり（ヒッチ）の原因。
- 【事実】**Instruments「Game Performance Overview」**：数分〜数時間の長い記録向け。**Metal System Trace**：問題の数フレームを細かく。**Metal Debugger（GPU Frame Capture）**：1 フレームの重いシェーダー上位、ヒートマップ、メモリ（圧縮されているか）。
- 【事実】熱対策：Info.plist でアプリを「ゲーム」に分類すると **Game Mode**（資源を多くもらえ、裏の作業が減る）。**Sustained Execution Mode** で最初から最後まで安定した性能に。熱の段階は `ProcessInfo.thermalState` で読める。**Xcode のデバイス画面の Thermal Conditioner で熱い状態を再現**できる。Instruments の Power Profiler で CPU・GPU・画面の電力。
- 【事実】Apple の目安：古い端末は中画質 30fps、最新端末は高画質 60fps。ProMotion 端末なら **40fps や 48fps** も試す価値あり。調整の順は ①描画解像度（MetalFX・動的解像度）②素材と効果の質（LOD・テクスチャ）③画面の機能。
  出典（上 4 つ）：https://developer.apple.com/videos/play/meet-with-apple/242
- 【事実】WWDC26「Find and fix performance issues in your Metal games」：**平均ではなく最大と標準偏差を見る**（例：平均 16.74ms でも最大 125ms）。iOS でも「Performance Trace」を開発者設定で ON にすると、遊んだ後から何時間分でも記録を取り出せる（Lookback）。`metalperftrace overview --json` で数字を機械で読める。StateReporting で「どのステージ・どの画質で遅いか」を記録に付けられる（iOS 27）。
  出典：https://developer.apple.com/videos/play/wwdc2026/388/
- 【事実】Unity から Xcode のフレームキャプチャを使うには、Xcode の Scheme で GPU Frame Capture を Metal にする。FrameCapture API でも撮れる。
  出典：https://docs.unity.com/en-us/engine/6000.6/manual/platform-specific/cross-platform-features/xcode-frame-debugger-integration
- 【事実】Apple GPU は**タイル方式（TBDR＝画面を小さな四角に分け、チップ内の速いメモリで描く）**。見えない面は塗る前に捨てる（Hidden Surface Removal）ので重ね塗りに強いが、工程の間で絵をメモリに書き戻すと帯域（＝電力と熱）を使う。Instruments の「性能の制限要因」に HSR の項目もある。
  出典：https://developer.apple.com/videos/play/wwdc2020/10632 、https://developer.apple.com/wwdc20/10603
- 【推測】アルファテスト（`discard`、葉っぱや金網の切り抜き）は HSR を効かなくする。今回の検索では公式の明言は見つからなかった。

### 1-3. 熱（サーマルスロットリング）と Adaptive Performance
- 【事実】`PlayerSettings.adjustIOSFPSUsingThermalState`：ON だと熱が Serious / Critical になったとき **Unity が iOS の fps を下げる**。
  出典：https://docs.unity.com/en-us/engine/6000.6/script-reference/unityeditor/playersettings
- 【事実】**Adaptive Performance**（＝熱と負荷を見て画質を自動で下げる Unity の仕組み）。Unity 6.x では Project Settings で ON にし、iOS は **Apple Provider**（Apple の ThermalState を読む部品。Editor と同じ版が自動で入る）を選ぶ。使うと「Adjust iOS FPS based on thermal state を OFF にして」と Unity が求める。リリースビルドは Frame Timing Stats が必要。汎用の Basic Provider では熱の情報が取れない。
  出典：https://docs.unity3d.com/Manual/com.unity.adaptiveperformance.apple.html 、https://docs.unity.com/en-us/engine/6000.6/manual/unity-editor/editor-settings-reference/comp-manager-group/adaptive-performance-project-settings
- 【事実】使える値：`WarningLevel`（NoWarning / ThrottlingImminent＝もうすぐ落ちる / Throttling＝落ちている）、`TemperatureLevel`、CPU・GPU どちらが詰まっているか（`PerformanceBottleneckChangeEvent`）。例として熱が上がったら `QualitySettings.lodBias` を下げる。
  出典：https://docs.unity3d.com/Manual/adaptive-performance/track-timing-thermal-data.html 、https://docs.unity3d.com/Manual/adaptive-performance/introduction.html
- 【事実】例の試作の manifest に `com.unity.modules.adaptiveperformance` が既にあった（Unity 6.6 では本体の部品）。設定が ON かは未確認。
- 【事実】他のゲームの熱：原神は iPhone 15 Pro（A17 Pro）で 60 分遊ぶと平均 51.2fps、放熱板を改造すると 60 近くに。iPhone 15 Pro Max は気温 25℃で本体 48℃、30 分後 59.1fps・4.13W。
  出典：https://www.notebookcheck.com/Apple-iPhone-15-Pro-mit-Vapor-Chamber-Mod-erzielt-deutlich-bessere-Performance.771060.0.html 、https://www.smartworld.it/news/apple-iphone-15-pro-fornetto.html
- 【事実】iPhone 17 Pro は放熱板（ベイパーチャンバー）で長く性能を保つと説明されている。iPhone Air は薄くて熱で落ちやすい。
  出典：https://www.notebookcheck.net/Apple-A19-vs-A19-Pro-CPU-and-GPU-benchmarks-reveal-performance-gap-between-Apple-s-latest-chipsets.1119723.0.html
- 【未確認】iPhone 17（無印）に放熱板があるかは今回確認できなかった。

---

## 2. 描画（GPU と描画コール）

### 2-1. URP の設定（Unity 公式の「軽くする設定」一覧）
【事実】出典：https://docs.unity3d.com/6000.3/Documentation/Manual/urp/configure-for-better-performance.html
- Depth Texture・Opaque Texture は必要なときだけ ON（例の試作：両方 OFF ✓）
- **HDR は要らなければ OFF**、使うなら精度 32bit（例の試作：ON）
- 主光源の影の解像度を下げる（1024 ✓）
- **影の最大距離を短く、カスケード段数を減らす**（例の試作：110m・4 段 ✗）
- 追加ライトの影 OFF（✓）、**柔らかい影 OFF か低品質**（ON ✗）
- **モバイル：Reflection Probe の Blending と Box Projection を OFF**（両方 ON ✗）
- **モバイル：LOD Cross Fade を OFF**（ON ✗）
- **モバイル：Store Actions を Auto か Discard**（OFF ✗）
- Volume Update Mode を Via Scripting（Every Frame ✗）
- Terrain Holes OFF（ON。地形を使っていなければ不要）
- MSAA を下げるか OFF（OFF ✓）
- Intermediate Texture は Auto（Always ✗）。Depth Priming はモバイルでは Disabled（✓）
- Native RenderPass は Metal で ON（タイルのメモリに絵を置いたまま工程をまとめる）
- Complex Lit を避ける。静止物は Baked Lit、動く物は Simple Lit
- **SSAO は設定によって重さが大きく変わる**
- カメラは少なく：Unity の別記事では「低い端末でカメラ 1 台が最大 1ms」
  出典：https://unity.com/blog/technology/optimize-your-mobile-game-performance-expert-tips-on-graphics-and-assets

### 2-2. SSAO（画面のすき間を暗くする効果）
- 【事実】Source＝Depth Normals だと、毎フレーム DepthNormals の工程で法線の絵を別に描く。Depth にすると深さから法線を作る（サンプル数 1/5/9）。
  出典：https://docs.unity3d.com/6000.3/Documentation/Manual/urp/post-processing-ssao.html
- 【事実】全画面の効果（ブルーム・ぼかし・AO）はモバイルではフレーム予算の大きな部分を食う、という一般の解説あり。出典：https://abratabia.com/mobile-browser-performance/reducing-draw-calls.php
- 【推測】例の試作の SSAO は Depth Normals＋縮小なし＋ぼかし高で、iPhone では重い部類。**Downsample ON・Source=Depth・iPhone 用 Renderer では OFF** の 3 案で GPU 時間を比べる価値が高い。見た目が変わるので絵で比べて選ぶ。焼き込み照明に AO が入っていれば SSAO を切っても差は小さいかもしれない。

### 2-3. 描画コールを減らす
- 【事実】SRP Batcher：URP Asset で ON（済み）。シェーダーが対応している必要あり。`Renderer.material` ではなく `sharedMaterial` を使う（コピーで束ねが崩れる）。Dynamic Batching は頂点 300 未満の小さい物だけ。Static Batching は動かない物向け、メモリは増える。
  出典：https://unity.com/blog/technology/optimize-your-mobile-game-performance-expert-tips-on-graphics-and-assets
- 【事実】**GPU Resident Drawer**（＝同じ形の物を GPU でまとめて描く Unity 6 の仕組み）：**Forward+ が必須**、OpenGL ES 以外の compute 対応 API（Metal は該当）。手順は Graphics の BatchRendererGroup Variants を Keep All → SRP Batcher ON → GPU Resident Drawer を Instanced Drawing → Renderer を Forward+。ビルド時間が延びる。Static Batching は OFF にした方が良いことがある。同じメッシュが多い大きなシーンで効く。数値は公表なし。Skinned Mesh（ゾンビ）は対象外（Mesh Renderer だけ）。
  出典：https://docs.unity3d.com/6000.3/Documentation/Manual/urp/gpu-resident-drawer.html
- 【推測】Forward のゲームを Forward+ にするとライトの扱いと見た目が変わり、「URP 設定を変えたら iPhone が真っ暗」のような事故の危険もある。**GPU Resident Drawer は最初の候補ではない**（大きい判断）。
- 【事実】三角形・描画コールの「何個まで」という公式の上限は見つからなかった。Web 向けの記事は「モバイルは 200〜500 回まで」とするが、ネイティブ iOS には当てはまらない可能性。
  出典：https://abratabia.com/mobile-browser-performance/reducing-draw-calls.php

### 2-4. オクルージョンカリング（壁の向こうを描かない）
- 【事実】焼き込み式（Umbra）は**非推奨になり、Unity 6.7 で作った Project では焼き込み画面が隠される**（6.6 で作った Project ではまだ使える）。CPU で計算するので節約分を食うこともある。
- 【事実】GPU Occlusion Culling は焼き込み不要だが GPU Resident Drawer と同じ制限（Forward+）。モバイルで速いとは限らず「入れて測れ」というのが現場の意見。
  出典：https://docs.unity3d.com/6000.2/Documentation/Manual/OcclusionCulling.html 、https://docs.unity3d.com/6000.2/Documentation/Manual/urp/gpu-culling.html 、https://discussions.unity.com/t/gpu-occlusion-culling-and-scene-loading-questions/1541672
- 【推測】病院は部屋と廊下で見通しが悪いので、焼き込み式でも効きやすい形。ただし将来消える機能なので、まず「部屋ごとに物を消す」簡単な仕組みや、影を出す物を減らす方が長持ちする。

### 2-5. LOD・影・ライト
- 【事実】LOD Group で遠くは簡単な形に。動かない物は焼き込み、動く物は Light Probe。MeshRenderer ごと・ライトごとに影を切る。丸い影の絵（ブロブ影）で代用。
  出典：https://unity.com/blog/technology/optimize-your-mobile-game-performance-expert-tips-on-graphics-and-assets
- 【事実】Tencent は「適応 LOD」の講演（SIGGRAPH 2024 Advances）。Honor of Kings は 1080p 60fps のためにシェーディングを最適化（GDC）。
  出典：https://advances.realtimerendering.com/s2024/ 、https://gdcvault.com/play/1028837/Practical-High-Performance-Rendering-On

### 2-6. 解像度（いちばん効くつまみ）
- 【事実】Apple は「まず描画解像度」を挙げる（MetalFX＝Apple の拡大技術、空間版と時間版）。出典：https://developer.apple.com/videos/play/meet-with-apple/242
- 【事実】URP 公式の拡大（STP）は compute が必要。**動的解像度とは併用不可、Render Scale のみ**。モバイルでは軽い処理に切り替わる。URP の拡大の一覧に **MetalFX は無い**。
  出典：https://docs.unity3d.com/Manual/urp/stp/stp-upscaler.html 、https://docs.unity3d.com/Manual/resolution-scale-introduction.html
- 【事実】Unity で MetalFX を使う公式部品は見つからない。自作のネイティブ部品の例はあるが、iPhone 13 で「ネイティブより画質も GPU 時間も悪い」という報告もある。
  出典：https://developer.apple.com/forums/thread/736915 、https://developer.apple.com/forums/thread/737761
- 【推測】iPhone 17 の画面は 2622×1206。Render Scale 1.0 は約 316 万画素を毎フレーム塗っている。0.8 で約 64%、0.7 で約 49% の画素数になる。**Render Scale を 3 案（1.0 / 0.8 / 0.7）で比べて選ぶ**のが最も安くて効く。

### 2-7. タイルに置いたまま描く（On-tile rendering、Unity 6.6 の新機能）
- 【事実】Renderer の「Tile-Only Mode」で、深さや途中の絵をメインメモリに書かずに済ませ、帯域（電力・熱）を減らす。**使えない機能：Depth/Opaque Texture、TAA、MSAA、組み込みポストプロセス、HDR、拡大、動的解像度、カメラ重ね、Deferred**。
  出典：https://docs.unity.com/en-us/engine/6000.6/manual/analysis/graphics-performance-profiling/in-urp/on-tile-rendering.md
- 【推測】HDR・SSAO・ポストプロセスを使うゲームには当てはまらない。写実寄りの見た目の方針とはぶつかりやすい。ただ「Store Actions を Auto」は同じ帯域の節約を手軽に得られる。

### 2-8. シェーダーバリアント（同じシェーダーの組み合わせ違い）
- 【事実】使わない組み合わせを削るとビルド時間・サイズ・読み込み・メモリが減る。削りすぎると似た物で代用され、**実機だけ紫色や真っ暗**になることがある。Unity 6000.2 で「Preload Shaders で集めた物も削られた」報告あり。
  出典：https://docs.unity3d.com/6/Documentation/Manual/shader-variant-stripping.html 、https://discussions.unity.com/t/shader-stripping-stripping-out-shaders-that-are-neccesary/1692227
- 【推測】過去の「URP 設定を戻して iPhone が真っ暗」は、iOS ビルドが URP Asset に書いた設定を戻した結果、必要な組み合わせが削られた可能性がある。**URP Asset を変えたら必ず iOS ビルドのログで shader エラー 0 を確認**（メモリの決まりどおり）。
- 【事実】Apple：ゲーム中のシェーダーのコンパイルは止まりの原因。出典：https://developer.apple.com/videos/play/meet-with-apple/242
- 【推測】10/24 の「読み込み直後の 800ms」はシェーダーの初回コンパイルかもしれない。Shader Variant Collection の Warmup で読み込み画面に移せる可能性。未確認。

---

## 3. CPU

### 3-1. Animator（ゾンビ数十体）
- 【事実】Culling Mode：AlwaysAnimate（画面外も動かす）/ CullUpdateTransforms（画面外では IK と骨の書き込みを止める）/ **CullCompletely（画面外で完全停止）**。距離で切り替える例が公式にある。Skinned Mesh の「Update When Offscreen」は OFF。
  出典：https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/animatorcullingmode.md 、https://docs.unity3d.com/6000.3/Documentation/Manual/MecanimPeformanceandOptimization.html
- 【事実】レイヤーは少なく（重み 0 なら飛ばされる）、Avatar Mask で不要な IK・指を外す、拡大縮小のカーブを避ける、文字列でなくハッシュで呼ぶ。（同上）
- 【事実】2016 年のフォーラム：モバイルで兵士 約 30 体から遊べない重さ。骨の数が効くという指摘。焼いたアニメを GPU で描く方式なら 1 万体で描画 20 回という例も（古い端末での最良例）。
  出典：https://forum.unity3d.com/threads/playing-hundreds-of-animations-on-mobile.444599/ 、https://github.com/unitycoder/Render-Crowd-Of-Animated-Characters
- 【事実】遠いキャラはアニメの更新回数も減らす（距離で間引く）。出典：https://dev.to/unitysourcecode/choosing-a-genre-specific-optimization-strategy-for-unity-mobile-games-10ep
- 【推測】ゾンビは画面外でも足音・攻撃の判定をするので、CullCompletely にすると**ルートモーションで動くゾンビが止まる**恐れがある。まず CullUpdateTransforms を試し、ゾンビの動きが変わらないか Claude がログで確かめるのが安全。

### 3-2. 物理・NavMesh
- 【事実】Fixed Timestep を目標 fps に合わせる（30fps なら 0.03）、Max Allowed Timestep を下げる（重い時に物理が雪だるま式に増えないように）、Layer Collision Matrix を単純に、Mesh Collider を単純な形に、**Prebake Collision Meshes を ON**。
  出典：https://unity.com/blog/games/optimize-your-mobile-game-performance-get-expert-tips-on-physics-ui-and-audio-settings
  → 例の試作：Timestep 約 0.03 ✓、Max Allowed 0.333（大きい）、Prebake OFF。
- 【事実】NavMeshAgent が多いときは**回避の質（Obstacle Avoidance Quality）を下げる**と CPU が減る。Priority の低い相手は回避計算で無視される。
  出典：https://docs.unity3d.com/ru/current/Manual/class-NavMeshAgent.html

### 3-3. GC（ゴミ集め）を出さない書き方・更新の間引き
【事実】出典：https://unity.com/en/blog/games/optimize-your-mobile-game-performance-tips-on-profiling-memory-and-code-architecture-from
- Incremental GC を ON（例の試作 ✓）
- `WaitForSeconds` を使い回す、`CompareTag` を使う、文字列の連結・ボクシング・LINQ・正規表現を毎フレーム使わない
- 毎フレーム不要な処理は `Time.frameCount % 3 == 0` のように間引く
- 空の Update を消す。**Debug.Log をリリースでは消す**（`[Conditional]` で包む）
- GetComponent・Find は Start で取っておく。Animator / Shader のプロパティはハッシュ
- オブジェクトプール（弾・効果・血しぶきを作って壊さず使い回す）
- 【事実】例の試作では「kinematic の体に速さを入れた」警告が 6 分で 6,269 回出ていた（直した）。実機ではログ 1 回ごとに書き出しの手間がかかる。

### 3-4. IL2CPP
- 【事実】iOS は IL2CPP（C# を C++ に変換）。Code Generation は「Faster runtime」（既定、速い）と「Faster (smaller) builds」（ビルドが短いが遅くなりうる）。Unity 6.2 以降は Player Settings にある。
  出典：https://docs.unity.cn/6000.2/Documentation/Manual/scripting-backends-il2cpp.html
- 【事実】例の試作：`il2cppCodeGeneration: {}`＝既定のまま（Faster runtime と推定）、Managed Stripping の iPhone 個別設定なし。【未確認】Xcode 側が Release 構成でビルドされているか（Debug だと遅い）。

### 3-5. UI
- 【事実】1 つの要素の更新で Canvas 全体が作り直される。動かない UI と、よく変わる UI（体力・弾数）を別の Canvas に分ける。
  出典：https://unity.com/blog/games/optimize-your-mobile-game-performance-get-expert-tips-on-physics-ui-and-audio-settings

---

## 4. メモリ

- 【事実】ASTC は A8 以降の Apple 端末の推奨。4×4＝1 画素 8bit 〜 12×12＝0.89bit。**ブロックサイズの正解は無く、5×5 か 6×6 から始めるのがよい**（Unity Learn）。法線マップは ETC だと荒れやすく ASTC が最良。
  出典：https://learn.unity.com/tutorial/texture-size-color-space-and-compression-6266 、https://docs.unity3d.com/ja/2023.2/Manual/class-TextureImporterOverride.html 、https://discussions.unity.com/t/normal-map-compression-square-shaped-artifacts/860074
- 【推測】目安：色の絵（地面・小物）6×6、**顔・法線マップ・文字のある札は 4×4 か 5×5**、遠くの物や汚れの重ね絵は 8×8。例の試作は iPhone 個別設定が 0 枚＝全部 Unity の既定（iOS は ASTC、既定のブロックは 6×6 と思われる・未確認）。
- 【事実】Read/Write ON はテクスチャ・メッシュのメモリが 2 倍。最大サイズを見た目が保てる最小に。UI・2D はミップマップ不要、3D は必要。Mesh Compression はディスクだけ減る（実行中のメモリは変わらない）。使わない法線・接線・BlendShape を外す。
  出典：https://unity.com/blog/technology/optimize-your-mobile-game-performance-expert-tips-on-graphics-and-assets
  → 例の試作：Read/Write ON のテクスチャ 4 枚（中身未確認、コードで読む用かもしれない）。
- 【事実】音：200KB 未満は Decompress On Load、200KB 以上は Compressed In Memory、BGM は Streaming。効果音は 22,050Hz まで。Vorbis が基本、短く何度も鳴る音は ADPCM。
  出典：https://unity.com/blog/games/optimize-your-mobile-game-performance-get-expert-tips-on-physics-ui-and-audio-settings
  → 例の試作：252 個中 249 個が Decompress On Load（長い環境音や台詞があればメモリを食う）、3D の音なのにステレオのものが多い（Force To Mono で半分）。`unity:optimize-audio` Skill で一括確認できる。
- 【事実】iPhone 1 アプリのメモリ上限は端末と OS 次第。`com.apple.developer.kernel.increased-memory-limit` で上げられる場合があるが保証なし。`os_proc_available_memory` で残りを確認する。12GB の iPhone でも約 6GB で頭打ちの報告。Unity のゲームが 3GB の iPad で 1.26GB で落ちた報告。
  出典：https://developer.apple.com/tutorials/data/documentation/bundleresources/entitlements/com.apple.developer.kernel.increased-memory-limit.md 、https://developer.apple.com/forums/thread/834805 、https://developer.apple.com/forums/thread/826325
- 【推測】例の試作の約 560MB は iPhone 17（7.6GB）では余裕がある。古い 4GB 端末も対象にするなら 1GB 前後を上限の目安に。Addressables（＝必要な時だけ読み込む仕組み）はステージが増えて読み込み時間・メモリが問題になってからで十分。今回 Addressables の iOS 向け実例は深く調べられなかった。

---

## 5. 目標値と他のゲームの移植

### 5-1. iPhone の世代と GPU の力（3DMark Steel Nomad Light、高いほど速い）
【事実】
| チップ（端末） | Steel Nomad Light | Wild Life Extreme |
|---|---|---|
| A19 Pro（iPhone 17 Pro） | 2,956 | 6,557 |
| **A19（iPhone 17、測った端末）** | 2,566 | 5,736 |
| A18 Pro（iPhone 16 Pro） | 2,102 | 4,812 |
| A17 Pro（iPhone 15 Pro） | 1,541 | 約 3,700〜3,880 |
| A16（iPhone 14 Pro / 15） | A17 Pro より 10〜20% 遅い（Notebookcheck の説明） | — |

出典：https://www.notebookcheck.net/Apple-A19-vs-A19-Pro-CPU-and-GPU-benchmarks-reveal-performance-gap-between-Apple-s-latest-chipsets.1119723.0.html 、https://www.notebookcheck.net/Apple-A19-Pro-hands-on-GPU-benchmarks-show-40-upgrade-versus-A18-Pro-but-the-Snapdragon-8-Elite-is-hardly-inferior.1117278.0.html 、https://www.notebookcheck.com/Apple-A17-Pro-GPU-Grafikkarte-Benchmarks-und-Spezifikationen.756244.0.html
【読めなかった】A15・A16 の正確な点数、長時間の熱の試験結果。

【推測】iPhone 17 は A17 Pro（RE Village・AC Mirage・Death Stranding が動く最低ライン）の約 1.7 倍。iPhone 15 Pro で 30fps を保てれば、iPhone 17 では 60fps か「30fps＋余裕で熱を出さない」が狙える。

### 5-2. 大作の iPhone 移植（どれも 30fps が基本）
- 【事実】**Resident Evil Village**（iPhone 15 Pro）：60fps には届かないが 30fps を下回ることは少ない。MetalFX（品質／性能）と内部解像度を選べる。外部画面では 1560×720・30fps 固定。
  出典：https://www.macwelt.de/article/2116671/resident-evil-village-iphone-test.html 、https://toucharcade.com/2023/10/31/resident-evil-village-iphone-15-pro-resolution-frame-rate-performance-video-analysis-mrmacright-youtube 、https://www.notebookcheck.net/Resident-Evil-Village-starts-on-Apple-iPhone-15-Pro-at-60-discount-with-MetalFX-upscaling.763540.0.html
- 【事実】**Death Stranding**（iPhone 15 Pro、Digital Foundry の分析を伝える二次記事）：動的解像度で平均 **約 400p**、MetalFX なし、目標 30fps、混んだ場面で 12〜15fps まで瞬間的に落ちる。設定は PS4 版に近く、違いは主に解像度。
  出典：https://multiplayer.it/notizie/death-stranding-iphone-15-pro-analisi-digital-foundry-video-confronto.html 、https://www.iphones.ru/iNotes/a-gde-raznica-grafika-v-igre-death-stranding-na-iphone-15-okazalas-huzhe-chem-byla-na-playstation-4-stolko-to-let-nazad-02-07-2024
- 【事実】**AC Mirage**（iPhone 15 Pro）：画面の 4 分の 1 程度（1278×590）で描いていると推定（GSMArena）、30fps 上限、Medium で安定 30・High では 30 を割る。
  出典：https://m.gsmarena.com/assassins_creed_mirage_for_iphone_review-news-63311.php 、https://toucharcade.com/2024/06/07/assassins-creed-mirage-iphone-15-pro-resolution-frame-rate-graphics-modes-ipad-m4-pro-testing-video-gameplay/
  【読めなかった】Ubisoft への TouchArcade のインタビュー本文（403 で取得不可）。
- 【事実】**原神**：iPhone 15 Pro で 60 分平均 51.2fps（熱で落ちる）。miHoYo の Unity 講演（Unity Dojo）は家庭用機の話で、モバイルの詳細は無かった。
  出典：https://www.notebookcheck.com/Apple-iPhone-15-Pro-mit-Vapor-Chamber-Mod-erzielt-deutlich-bessere-Performance.771060.0.html 、https://docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi
- 【読めなかった】**CoD Mobile** の描画の講演は見つからなかった。GDC 2026 の Arm「Unity モバイルの性能調整と拡大」講演は GDC Vault が保守中で読めなかった（https://gdcvault.com/play/1035616/Performance-Tuning-and-Upscaling-for）。
- 【推測】まとめ：PS4 級の見た目を iPhone で出している大作は**「30fps＋かなり低い内部解像度＋拡大」**が共通。小さいチームが 30fps を正式な目標にするのは業界の普通。60fps にするならそれ以上に何かを削る必要がある。

### 5-3. 目安の数（まとめ）
| 項目 | 目安 | 根拠 |
|---|---|---|
| fps | 30 を安定（最新端末は 60 も可）。ProMotion なら 40・48 も | Apple【事実】 |
| 1 フレームの仕事 | 30fps：約 22ms 以内、60fps：約 11ms 以内 | Unity 65% ルール【事実】 |
| いちばん遅いコマ | 平均の 2 倍を超える物を減らす | WWDC26 の考え方【推測で数値化】 |
| 描画コール・三角形 | 公式の上限なし。例の試作の 40 体試験は SetPass 約 110・三角形 約 118 万で GPU 12〜14ms | 自前の測定【事実】 |
| メモリ | iPhone 17 は余裕。古い端末対応なら 1GB 前後 | 【推測】 |
| 長さ | **10 分以上**遊んで落ちないこと（熱は 5 分目から） | PERF01b【事実】 |

---

## 6. 進める順の例（まず何を測り、何を直すか）

方針：1 回に 1 つだけ変えて、実機で 10 分測り、数字で比べる（見た目が変わる物だけ絵で比べて選ぶ）。**設定を変える時は iOS ビルドのログで shader エラー 0 を確認**。

### A. まず測る
1. **今の一番重いステージを iPhone で 10 分**：fps・いちばん遅いコマ・CPU/GPU 時間・**熱の段階（Nominal/Fair/Serious/Critical）**を 1 分ごとに記録。自作の記録に熱と CPU/GPU 時間（FrameTimingManager）を足すのが早い。
2. **Xcode の Metal Performance HUD** を ON にして 1 回、Instruments「Game Performance Overview」で 1 回。GPU と CPU のどちらが詰まっているかを決める。
3. **Metal Debugger で 1 フレーム撮る**：どの工程（影・SSAO・DepthNormals・ポストプロセス・本体）が何 ms かを表にする。
4. 「熱で fps を下げる」設定が 30fps 落ちの原因か確かめる（ログの熱の段階と fps の切り替わりの時刻を合わせる）。

### B. 見た目がほぼ変わらない直し（数字で確かめる）
5. **iPhone 用の URP Asset を、テンプレート付属品から切り離す**（付属の物はデモ用のことが多い。iPhone 専用の Asset を作るか Mobile_RPAsset を整える）
6. 影のカスケード 4→1〜2 段、影距離を場所に合わせて短く（屋内なら 20〜40m で足りる見込み）
7. Store Actions を Auto、Reflection Probe Blending・Box Projection OFF、LOD Cross Fade OFF、Terrain Holes OFF、Intermediate Texture を Auto、Volume を Via Scripting
8. 敵の Animator を CullUpdateTransforms、Skinned Mesh の Update When Offscreen OFF、NavMesh の回避の質を 1 段下げる（動きが変わらないかログで確認）
9. リリースビルドで Debug.Log を減らす、Prebake Collision Meshes ON、Max Allowed Timestep を 0.1 前後に
10. 音：長い音は Compressed In Memory／Streaming、3D の効果音は Force To Mono

### C. 見た目が変わるので 3 案で比べて選ぶ
11. **Render Scale**：1.0 / 0.8 / 0.7
12. **SSAO**：今のまま / 縮小 ON＋Source=Depth / OFF
13. **柔らかい影・HDR**：ON / OFF
14. テクスチャ：顔・法線は ASTC 4×4〜5×5、背景 6×6、遠景 8×8（容量と見た目を絵で比べる）

### D. 熱が残るなら（中くらいの作業）
15. **Adaptive Performance＋Apple Provider**：熱が ThrottlingImminent になったら Render Scale・影・LOD を 1 段下げる。「熱で fps を下げる」設定は OFF にする（Unity が求める）
16. Info.plist でゲームに分類（Game Mode）、Xcode の Thermal Conditioner で熱い状態を再現して試す
17. 目標 fps を正式に決める（30 固定＋余裕で熱を出さない／60 を狙う／ProMotion で 40）→ ゲームの手ざわりに関わる

### E. 大きい判断
18. Forward+ ＋ GPU Resident Drawer ＋ GPU Occlusion Culling（静止物が多い屋内では効く可能性。ただし見た目と shader の事故の危険）
19. MetalFX の自作部品（公式なし、効果に疑問の報告あり）
20. On-tile rendering（HDR・SSAO・ポストプロセスを捨てる必要がある）

---

## 7. 調べた情報源（35 件）と読めなかった物

読めた・使った物：
1. Unity e-book（Unity 6 版）案内：https://unity.com/en/resources/mobile-xr-web-game-performance-optimization-unity-6 （本文 PDF は取得していない）
2. Unity blog 測り方・メモリ・コード：https://unity.com/en/blog/games/optimize-your-mobile-game-performance-tips-on-profiling-memory-and-code-architecture-from
3. Unity blog 描画・素材：https://unity.com/blog/technology/optimize-your-mobile-game-performance-expert-tips-on-graphics-and-assets
4. Unity blog 物理・UI・音：https://unity.com/blog/games/optimize-your-mobile-game-performance-get-expert-tips-on-physics-ui-and-audio-settings
5. URP 軽くする設定：https://docs.unity3d.com/6000.3/Documentation/Manual/urp/configure-for-better-performance.html
6. GPU Resident Drawer：https://docs.unity3d.com/6000.3/Documentation/Manual/urp/gpu-resident-drawer.html
7. GPU Occlusion Culling：https://docs.unity3d.com/6000.2/Documentation/Manual/urp/gpu-culling.html
8. Occlusion Culling（非推奨の告知）：https://docs.unity3d.com/6000.2/Documentation/Manual/OcclusionCulling.html
9. On-tile rendering：https://docs.unity.com/en-us/engine/6000.6/manual/analysis/graphics-performance-profiling/in-urp/on-tile-rendering.md
10. URP 描画の測り方一覧：https://docs.unity.com/en-us/engine/6000.6/manual/analysis/graphics-performance-profiling/in-urp.md
11. SSAO：https://docs.unity3d.com/6000.3/Documentation/Manual/urp/post-processing-ssao.html
12. STP：https://docs.unity3d.com/Manual/urp/stp/stp-upscaler.html
13. 解像度スケール：https://docs.unity3d.com/Manual/resolution-scale-introduction.html
14. Render Graph：https://docs.unity3d.com/Manual/urp/render-graph-introduction.html
15. シェーダーの削り：https://docs.unity3d.com/6/Documentation/Manual/shader-variant-stripping.html
16. 削りすぎの報告：https://discussions.unity.com/t/shader-stripping-stripping-out-shaders-that-are-neccesary/1692227
17. Adaptive Performance Apple：https://docs.unity3d.com/Manual/com.unity.adaptiveperformance.apple.html
18. Adaptive Performance 設定：https://docs.unity.com/en-us/engine/6000.6/manual/unity-editor/editor-settings-reference/comp-manager-group/adaptive-performance-project-settings
19. Adaptive Performance 熱と時間：https://docs.unity3d.com/Manual/adaptive-performance/track-timing-thermal-data.html
20. PlayerSettings（熱で fps）：https://docs.unity.com/en-us/engine/6000.6/script-reference/unityeditor/playersettings
21. FrameTimingManager：https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/frametimingmanager
22. targetFrameRate（iOS 既定 30）：https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/application/targetframerate
23. AnimatorCullingMode：https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/animatorcullingmode.md
24. Mecanim の性能：https://docs.unity3d.com/6000.3/Documentation/Manual/MecanimPeformanceandOptimization.html
25. NavMeshAgent：https://docs.unity3d.com/ru/current/Manual/class-NavMeshAgent.html
26. IL2CPP：https://docs.unity.cn/6000.2/Documentation/Manual/scripting-backends-il2cpp.html
27. Xcode フレームデバッガー連携：https://docs.unity.com/en-us/engine/6000.6/manual/platform-specific/cross-platform-features/xcode-frame-debugger-integration
28. Apple「iPhone と iPad のゲーム性能」：https://developer.apple.com/videos/play/meet-with-apple/242
29. WWDC26 Metal ゲームの性能：https://developer.apple.com/videos/play/wwdc2026/388/
30. WWDC20 Apple GPU 最適化：https://developer.apple.com/videos/play/wwdc2020/10632
31. Apple メモリ上限の権限：https://developer.apple.com/tutorials/data/documentation/bundleresources/entitlements/com.apple.developer.kernel.increased-memory-limit.md
32. Apple フォーラム（メモリ・MetalFX×Unity）：https://developer.apple.com/forums/thread/834805 、https://developer.apple.com/forums/thread/736915
33. Notebookcheck（A19 / A17 Pro / 原神の熱）：上記 5-1・1-3 の URL
34. 移植の記事（RE Village・Death Stranding・AC Mirage）：上記 5-2 の URL
35. Unity Learn ASTC：https://learn.unity.com/tutorial/texture-size-color-space-and-compression-6266

読めなかった・見つからなかった物：
- Unity e-book（Unity 6 版）の PDF 本文（登録フォーム経由のため未取得。内容は同じ著者の blog 3 本で代用）
- GDC Vault（保守中で表示されず）、AC Mirage の Ubisoft インタビュー（403）
- CoD Mobile・原神のモバイル描画の技術講演（見つからず）
- Digital Foundry の原文（二次記事経由の数字）
- Reddit の iPhone×URP の具体的な体験談（検索で出てこなかった）、X の投稿（今回は未調査）
- iPhone 17（無印）の放熱構造、A15/A16 の点数、Unity 公式の iOS 専用最適化ページ（中身がほぼ e-book へのリンクだけ）
