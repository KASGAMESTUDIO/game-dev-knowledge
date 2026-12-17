# 調べ物：背景アート・小物・素材で病院の屋内を AAA 級に見せる方法（2026-10-25）

外部調査のまとめで、決定事項ではない。価格・規約は調べた時点（2026-10）の物。使う前に公式で確かめて。
関係する調べ物：research/RESEARCH_LIGHTING_VISUAL_2026-10-25.md（照明・素材の値＝PBR の数値表・デカールの URP 設定）、research/RESEARCH_LEVEL_DESIGN_2026-10-25.md（廊下幅・扉・遮蔽物の寸法、環境で語る話）、research/RESEARCH_IPHONE_OPTIMIZE_2026-10-25.md（iPhone の測り方・描画設定）。
この資料は **「物と素材をどう作るか」** に絞った。

---

## 先に結論

1. **AAA の屋内は「その物専用の絵」ではなく「使い回す質感の絵（タイリング素材）＋混ぜる印（頂点カラー）＋貼る汚れ（デカール）」でできている**。The Order: 1886 は背景の 90〜95% がタイリング素材で、頂点カラーで最大 4 層を混ぜ、血・傷・水たまりはデカールで貼った。Naughty Dog も「1 つの金属の絵を門・柵・排水口・街灯に使い回す」。
2. **足りないのは「場所ごとの汚れ方の差」**。箱投影の UV と Material の色だけだと、同じ物がどこに置いても同じ見た目になる。Blender で **すき間の暗さ（AO）と角の擦れを頂点カラーに焼いて** FBX に入れ、Unity 側で 1 枚の Shader Graph で「すき間に汚れ・角は塗装はげ・上の面にほこり」を出すのが、スクリプトで物を作る流れに一番足しやすい一手【推測】。
3. **寸法は本物の日本の病院から取る**。天井のマス目は 600 か 640mm が標準、床シートは幅 1820mm、手すりは床から 750〜850mm、ベッドは幅 約970〜1000×長さ 約2100mm、非常口の灯りは A級 40cm・B級 20cm・C級 10cm 角。壁ぎわで天井板を切って入れるのは本物の工事でも普通なので、ゲームのマス目（1m）と天井の 640 がずれても気にしなくてよい。
4. **散らかし方は「何があったか」を決めてから置く**。全部に細かい物を置くと何も目立たない（Naughty Dog）。物は固まり（クランプ）にして、空いた所を残す。プレイヤーは建物の繰り返しより **小物の繰り返しに先に気づく**（Bethesda）。
5. **iPhone では「Material の数を増やさない」が最優先**。デカールは SRP Batcher（同じシェーダーの描画をまとめる仕組み）が効かないので、絵を 1 枚にまとめて GPU Instancing（同じ物を 1 回でまとめて描く）を使う。小さい絵を細かく圧縮しても、iPhone は最低 32〜64KB 単位で場所を取るので小さい絵ほど節約にならない。

---

## 0. 調べ方と読めなかった物（正直に）

- WebSearch 約 45 回、WebFetch・PDF 読み取り 約 30 件。
- **読めなかった物**
  - GDC Vault（Fallout 4 のモジュラー講演 2016、What Happened Here 2010）：保守中の画面に飛ばされ、中身は読めず。Fallout 4 の具体的な数値は拾えていない。Skyrim／Fallout 3 の講演（2013）の書き起こしで代用した。
  - ArtStation（TLOU2 の ER・病院、Dead Space Remake のシェーダー）：403 で本文が読めず。検索結果の要約だけ（【要約のみ】と書いた）。
  - Unchartedの講演動画、CGWORLD の背景講座の中身、RE:2 の背景制作の資料：見つからず／有料。
  - Blender 公式マニュアルは読めた（ベイク・Weighted Normal）。
- PDF は手元に一時的に pypdf を入れて文字を取り出して読んだ（The Order: 1886 の SIGGRAPH 2015 資料、Uncharted 4 の技術アート資料、ロックウール工業会の施工要領書）。

---

## 1. モジュラー（組み立て部品）方式の寸法の決め方

モジュラー＝壁・床・角などの部品を決まった大きさで作り、ブロックのように並べて建物を作る方法。

### 1-1. Bethesda（Skyrim・Fallout 3。Fallout 4 も同じ流れ）
出典：Joel Burgess「Skyrim's Modular Approach to Level Design」（GDC 2013 の書き起こし）<https://gamedeveloper.com/design/skyrim-s-modular-approach-to-level-design> ／ ドイツ語の要約 <https://www.pcgames.de/Spiele-Entwicklung-Thema-35261/Specials/So-entstehen-Skyrim-Fallout-und-Co-Das-modulare-Level-Design-von-Bethesda-erklaert-Teil-2-1067744/> ／ 80.lv の Burgess インタビュー <https://80.lv/articles/building-huge-open-worlds-modularity-kits-art-fatigue>

- 【事実】人の背 ＝ **128 単位（約 6 フィート＝約 1.83m）**。→ 1 単位 ≒ 1.43cm。
- 【事実】部品の床の大きさ（フットプリント）は **互いの倍数** にする。**512 単位（約 7.3m）の部屋は 256 単位（約 3.7m）の廊下とぴったり合う**が、384 単位の部屋はすき間か重なりが出る。
- 【事実】スナップ（吸い付き）の刻みは **フットプリントの半分** が普通。刻みが大きいほど早く並び、ずれも見つけやすい。
- 【事実】通れる場所の最小幅は **キャラ 2 人分**（AI がすれ違えるように）。坂は AI は 60° まで登れるが、見た目のために **30〜45°**。**扉の枠の寸法はゲーム全体で 1 種類** に統一。
- 【事実】壁やくぼみはフットプリントの **内側** に収める（はみ出さない）。廊下の部品は 1 方向、部屋の部品は 2 方向に並ぶように作る。床には **厚み** を決めておく（上下の階で床と天井が同じ面にならないように）。
- 【事実】**「つぎはぎ用の部品」を作らない**。足りない時は基本の寸法やスナップの決まりを直す。「戦う所を選べ」＝部品を増やしたがる要望を断る。
- 【事実】まず **1 つを見た目まで完成** させてから、変化版（バリエーション）を作る。変化版の名前は **01/02/03** を付ける。原点は床の中心。
- 【事実】規模の例：洞窟キットは **200 回以上** 使われ、**7 つの小キット**、廊下の小キットだけで **約 50 部品**。2 回しか使わないキットは 3 小キット・廊下 7 部品。**キット担当 2 人で 7 キット**、レベルデザイナーが **約 2 年半で 400 以上の部屋（セル）** を作った。
- 【事実】工程の目安：試作 **1〜3 週** → 灰色の箱での確認 **1〜4 週** → 作り込み **数か月**。
- 【事実】**アートの飽き（アートファティーグ）**：Skyrim の遊ぶ時間の中央値は 100 時間超。プレイヤーは **建物の繰り返しより、小物や細部の繰り返しに先に気づく**。Oblivion の「コピペ倉庫」は批判され、Fallout 3 からやめた。
- 【事実】繰り返しを隠す方法：キットは地味（汎用）に保ち、場所らしさは別の物（小物・敵・照明）で出す。キット同士を混ぜる（キットバッシュ）。1 キットにつき「無理のある決まり」は 1 つまで。**照明と AO（すき間の暗さ）で、部品のつなぎ目のぎこちなさが隠れる**。
- 【事実】Burgess：敵や照明を特定のキットと固定で結び付けない（汚い物を豪華な城に置くと意外性が出る）。足元の寸法・原点・つなぎ目の寸法は **早く決める**（後で変えると作った地図が全部壊れる）。見た目の仕上げは地図ができてから。

### 1-2. The Level Design Book のキットの試し方
出典：<https://book.leveldesignbook.com/process/blockout/metrics/modular>
- 【事実】作ったキットは 3 つの試験をする：**ループバック試験**（引っかかって出られない所がないか。当たり判定が一番壊れやすい）、**積み重ね試験**（多階が作れるか。床に厚みがあるか）、**すき間試験**（斜めの組み立て用の「のり部品」が足りるか）。
- 【事実】**質感の変化版は安い**（形を試し直さなくてよい）。部品の種類を素早く入れ替える道具を作るとよい。

### 1-3. 実例の数値
- 【事実】旧ソ連の病院の作例（UE）：**40cm グリッド**、部屋ごとに飾り付けまで済んだ塊（プレハブ）を並べる。部屋の読み込み分け（ストリーミング）もしやすくなる。<https://80.lv/articles/how-to-build-and-light-a-post-soviet-hospital-with-different-rooms>
- 【事実】日本の街のキット Japanese City Modular は 10cm グリッド。

### 1-4. 【推測】寸法の目安
- 1m グリッド・壁厚 0.2m・天井 2.7〜3m、メイン廊下 3〜3.5m、裏の廊下 2〜2.2m、扉 1.25×2.5m（research/RESEARCH_LEVEL_DESIGN）を基準にしてよい。Bethesda の決まりで言えば **部屋 4m・6m・8m／廊下 2m・3m（どれも 1m の倍数）、スナップ 0.5m**。
- 天井のマス目（日本は 600／640mm、6節）と 1m グリッドは合わないが、**本物でも壁ぎわは天井板を切って入れる**（ロックウール工業会の施工要領に「壁際の切断加工した天井板」の確認項目がある）。天井は「床のマス目とは別のタイリング素材」として貼ればよい。

---

## 2. 素材の作り方：タイリング＋トリム＋頂点カラー＋デカール

### 2-1. AAA の土台は「タイリング素材が 9 割」
- 【事実】**The Order: 1886**（Ready at Dawn、SIGGRAPH 2015）：背景の表面は **90〜95% がタイリング素材**、**頂点カラーで最大 4 層** を実行時に混ぜ、**高さマップ（凹凸の高さの絵）** で「すき間から先に汚れが入る」ような混ぜ方をした。血・傷・水たまりは **デカールの投影機** で、複雑な形に沿わせて安く貼った。面取りは **カメラからの距離で段階を分け**、少ない面でもきれいに光るよう **頂点の法線（面の向きの情報）を調整する道具** を作った。同じ部品を並べても 1 個ずつ混ぜ方を変えられる仕組みで「全部が一品物に見える」ようにした。素材は 3 段の図書館：①質感だけの基準素材（擦れの段階付き）→ ②よく使う素材（タイリング）→ ③個別の物。
  <https://history.siggraph.org/learning/crafting-victorian-london-the-environment-art-and-material-pipelines-of-the-order-1886>（PDF：<https://history.siggraph.org/wp-content/uploads/2022/10/2015-Talks-Phail-Liff_Crafting-Victorian-London-The-Environment-Art-and-Material-Pipelines-of-The-Order-1886.pdf>）
- 【事実】**Naughty Dog（Anthony Vaccaro、Uncharted 4）**：物ごとに専用の絵を作らず **タイリングの絵を使い回す**（例：1 つの金属の絵を門・柵・排水口・街灯に）。1 枚直せば全部が直る。**テクスチャの量の制限が背景の一番の壁**。繰り返しは **頂点ブレンド（頂点カラーで 2 つの質感を混ぜる）** で崩す。<https://80.lv/articles/environment-art-tips-from-anthony-vaccaro/>
- 【事実】**Naughty Dog（Andres Rodriguez）**：似た面は **デカール・混ぜ素材・ワールド座標で上から重ねる効果** で崩す。部品は少数の作り込んだ物を何度も置き、回転・反転・壊れ版・アクセント版で繰り返しを隠す。<https://80.lv/articles/andres-rodriguez-environment-art-interview/>
- 【事実】Naughty Dog の Uncharted 4 は PBR（物理に合わせた素材）前提で、**素材の値が正しいこと**が光の反応の一貫性に必須。Substance Designer で素材を量産。<https://gamesbeat.com/how-uncharted-4s-artists-created-their-amazing-landscapes/>
- 【要約のみ】TLOU2 の病院（回想）で素材担当が「頂点ブレンド・UV 展開・シェーダーの調整」をしたと ArtStation に書いている（本文 403）。手術室は 5 場面で照明・小物・混ぜ方を変えて使い回した。<https://meshmodeler.artstation.com/projects/rARVG2> ／ <https://trevelyan.artstation.com/projects/NxaD0z>
- 【要約のみ】Dead Space Remake：建物用に **高さで見える段差付きのデカール（POM デカール）＋タイル素材＋場所に合わせた汚し** の重ね方。**箱の範囲（ボリューム）で部屋ごとに汚れ・傷み・腐敗の量を決め**、同じ箱の中の小物も同じだけ汚れる。トリムシートとタイリング素材で、既存の部品から部屋を組み立てた。<https://waqasiqbal.artstation.com/projects/elPxyw> ／ <https://amcrostudio.artstation.com/projects/496q3Y>

### 2-2. トリムシート（帯状の質感を並べた 1 枚の絵）
- 【事実】トリムは **1 方向（横か縦）にだけ繰り返す** 帯。幅木・タイルの縁・配線・手すり・区切りに使う。目立つひびや強い色の差を入れない（繰り返しがばれる）。**グリッドの上に並べて、UV をスナップさせる**。帯の高さはそろえなくてよい（例 64px と 256px が混在）。**同じグリッドのまま中身だけ違うシート**（金属版・木版）を作れば UV を触らずに変化を出せる。<https://80.lv/articles/arabian-afternoon-working-with-trim-sheets-efficiently>
- 【事実】The Level Design Book：壁の絵は **横方向に繰り返す** ように作り、上下の端に床・天井との境目の細部を入れ、**真ん中は無地に近く**（壁の高さを変えても使える）。「トリムシートは近道ではない（使いこなしが難しい）」。**今は面取りを法線マップでごまかさず、形として作ることが多い**。<https://book.leveldesignbook.com/process/env-art/texturing>
- 【事実】旧ソ連の病院の作例：**細い縁の部品に焼いた法線** を貼って、形を増やさずに角の面取りに見せる。トリム部品は **決まったテクセル密度** にして、一品ずつの UV 展開を減らした。どの面も最初から頂点カラーで汚せるように作り、汚れ・漏れの層を白黒の印で重ねる。<https://80.lv/articles/how-to-build-and-light-a-post-soviet-hospital-with-different-rooms>

### 2-3. テクセル密度（1m あたりに何ピクセル使うか）
- 【事実】肩越し三人称の家庭用ゲームでは **512 px/m（4m の壁に 2048px）が標準的** という声が多い。一人称は 1024 px/m。<https://polycount.com/discussion/comment/1740645>（Polycount の掲示板の発言。公式の値ではない）
- 【事実】旧ソ連の病院の作者は「頼まれれば 2048 px/m、でもゲームには **1024 px/m を勧める**（違いが分かりにくく軽い）」。（上記 80.lv）
- 【事実】**数値そのものより、全部の面でそろえること**が大事。1m の壁と 3m の壁に同じ 1 枚の絵を貼ってはいけない。<https://polycount.com/discussion/comment/2520940>（掲示板）
- 【事実】大きさがそろっていないトリムは、性能の低い機械で絵を半分の大きさに落とした時に破綻する。<https://www.patreon.com/posts/lets-talk-about-94999921>（検索結果の要約）
- 【推測】iPhone・肩越しカメラなら：**床・壁は 256〜512 px/m、手で触れる距離の小物（ベッドの柵・カート・受付の天板）は 512 px/m**。Blender の箱投影（1m で絵 1 枚）なら「512px の絵を 1m に 1 回」＝512 px/m になる。これを全 Material でそろえるのが一番安い改善。

### 2-4. 濡れ・水たまり（Uncharted 4 の作り方）
出典：Naughty Dog「The Technical Art of Uncharted 4」SIGGRAPH 2016（PDF を読んだ）<https://advances.realtimerendering.com/other/2016/naughty_dog/index.html>
- 【事実】水たまりは **4 つの帯** に見える：A 真ん中＝水面で完全に平ら／B 表面張力で水が下の形に貼り付いた所／C 染み込んで **色だけ暗い**（凹凸や光り方はあまり変わらない）所／D 乾いた所。
- 【事実】アーティストが触るのは **「濡れ（Wetness）」と「すき間の多さ（Porosity）」の 2 つだけ**。すき間の多い物ほど濡れて暗くなる。暗くする計算は **色を 2 乗した色へ寄せる** だけで、本物とよく合う。濡れが 98% を超えたら面の向きを真上にして、下の形が平らでなくても水面が平らに見えるようにした。**ほぼ全場面で使った**。
- 【事実】同資料の **Micro Shadowing**：AO（すき間の暗さ）の絵を色に描き込まず、光の向きと AO から「細かい影」を計算した。硬い影でなくなめらかな影にする。

### 2-5. デカール（貼る汚れ）
- 【事実】URP のデカール：iPhone のようなタイル方式の GPU には **Screen Space 方式** を推奨。**SRP Batcher は効かない**（Material Property Block を使うため）→ **GPU Instancing をオンにした共通 Material で束ねる**。**デカールの絵は 1 枚（アトラス）にまとめる** と Material が減る。**透明な物には貼れない**。<https://docs.unity3d.com/Manual/urp/renderer-feature-decal-reference.html> ／ 検索結果の Unity 公式マニュアル要約
  （細かい設定値は RESEARCH_LIGHTING_VISUAL の 2 節に既出）
- 【事実】TLOU2 のネズミの王の戦い：**複数のひびの層が時間で広がるデカール** で壁が割れる様子を出した。【要約のみ】<https://trevelyan.artstation.com/projects/mDg1LZ>
- 【事実】Star Citizen・Alien Isolation：中くらいの面数の形＋面取り＋法線の調整に、**ネジ・パネルの線・文字を小さな板（メッシュデカール）で貼る**。法線だけ変える板と、色・つや・法線を変える板がある。板は少し浮かせてちらつきを防ぐ。（Polycount の掲示板、非公式）<https://polycount.com/discussion/comment/2333200>

---

## 3. 使い込み感（角の擦れ・すき間の汚れ・ほこり）を Blender で作る

### 3-1. 角とすき間の印（曲率＝カーブの強さ）
出典：<https://www.strayspark.studio/blog/curvature-maps-blender-substance-painter-alternative>
- 【事実】Blender には曲率を焼く専用の機能は **無い**。代わりに：
  - **ジオメトリノード（Blender の、ノードで形やデータを作る仕組み）**：`Edge Angle`（辺の両側の面の角度）→ `Map Range` で 0〜1 に → `Store Named Attribute` で頂点カラーに保存。面の向きとの内積で「出っ張った角（＋）」と「へこんだすき間（−）」を分ける。面数が少ないと粗い。
  - **Pointiness（とがり具合）**：0.5 を引いて 5〜20 倍、0〜1 に切る。出っ張り＝Clamp(値×10)、へこみ＝Clamp(−値×10)。面数が少ないとまだらになる。
  - 使い方：出っ張り → 塗装の下の金属を見せる量、へこみ → 色を暗く・つやを下げる（汚れ）。
- 【事実】Blender の Cycles ベイク：**AO を「アクティブなカラー属性（頂点カラー）」に直接焼ける**（UV が要らない）。ほかに Normal・Emit なども焼ける。<https://docs.blender.org/manual/en/latest/render/cycles/baking.html>
- 【事実】頂点カラーへの AO 焼きは「角で反転して見える」「黒い点が出る」報告がある。無料アドオン Vertex Oven（GitHub 無料／Blender Market $20）もある。<https://projects.blender.org/blender/blender/issues/85057> ／ <https://blenderartists.org/t/vertex-oven-bake-ao-to-vertex-colors/1208146>

### 3-2. 面取り＋法線の調整（少ない面で硬い物をきれいに）
- 【事実】Blender の **Weighted Normal モディファイア**：周りの面の大きさ・角度で頂点の向きを決め直し、**平らな面が平らに光る** ようにする。Bevel モディファイアの「面の強さ」と組み合わせられる。Keep Sharp で鋭い辺を保つ。<https://docs.blender.org/manual/en/latest/modeling/modifiers/normals/weighted_normal.html>
- 【事実】Polycount：面取り＋重み付き法線で角がきれいに光り、法線マップが要らなくなる。スムージングが 1 つで済むので頂点の分割が減り、頂点数も減る。**ただし FBX の書き出し・読み込みで法線が作り直されて消えることがある**（最後に付ける）。<https://polycount.com/discussion/comment/2577213>
- 【事実】The Order: 1886 は面取りを **距離で段階分け**（2-1）。

### 3-3. 実例
- 【事実】精神病院の電気治療室の作例：壁の漆喰の混ぜは頂点ペイント、親 Material で **汚れの絵・つや・細かい法線（ディテール法線）** をまとめて扱い、「全部を古く、ほこりっぽく」。人の模型を置いて大きさを確かめながら小物を作った。約 3 か月。<https://80.lv/articles/setting-up-an-eerie-hospital-room-in-substance-3ds-max-unreal>
- 【事実】Alien: Isolation：「1979 年の映画のセットで作れなかった物は作らない」という決まりで、すべての物を確かめた（道具としての決まり）。コンピューターはわざと遅く、壊れかけに見せた。画面の映像は VHS に録って古いテレビで流して撮り直した。<https://www.engadget.com/2014-03-19-making-everything-new-old-again-in-alien-isolation.html> ／ <https://hudsandguis.com/home/2014/06/04/alien-isolation>

---

## 4. 「物語のある散らかり方」

（「この部屋で何があったか」の基本は RESEARCH_LEVEL_DESIGN 2-13 に既出。ここは置き方の作法だけ）
- 【事実】Naughty Dog（Vaccaro）：**細部で全部を埋めない**。物は **固まり（クランプ）** にし、目を休める空き地を残す。固まりの大きさと間隔を変える。主役の物は、明暗の差と周りの空きで目立たせる。戦う場所は形をはっきり、読みやすく。（2-1 の 80.lv）
- 【事実】Naughty Dog（Rodriguez）：物を足すほど「見た目の雑音」が増える。固まりにすれば 1 つの絵として読める。**固まりの影を 1 つの大きな影にまとめて、明るい所をすっきり** させる。通り道（プレイ空間）はできるだけきれいに。細かい物は **プレイヤーがよく見る所** に置き、奥は「ありそう」に見せるだけ。
- 【事実】TLOU2：**「壊れ・植物をあちこちにばらまくな」**。なぜこうなったか（水で弱った？日が当たる？土がたまる？）を考える。廃墟は **小さな場面（ビネット）** で作る（例：部屋に突っ込んだトラック）。物理で動く物は **約 1000 個** が実用の上限。<https://80.lv/articles/how-naughty-dog-created-the-immersive-world-of-the-last-of-us-part-ii/>
- 【事実】Naughty Dog（Brizitskiy）：その建物は **なぜあり、誰が建てたか**。材料はどこから来たか。気づかれなくても本物らしさが増す。照明はブロックアウトの段階で決め、**影になる所を作り込まない**。見えない光源を置かない（素材が「乾いて」見える）。<https://80.lv/articles/approach-to-environment-design-in-aaa-games>
- 【事実】Harvey Smith／Matthias Worch「What Happened Here? Environmental Storytelling」（GDC 2010）：小物・演出・質感・照明・構図に加え、**ゲームの仕組みの反応** でも語れる。プレイヤーが情報をつないで「ここで何があったか」を自分で組み立てる。Smith「**見落とせることが、見つける意味になる**」。<https://gdcvault.com/play/1012647/What-Happened-Here-Environmental>（中身は読めず）／ <https://niemanstoryboard.org/2011/01/14/harvey-smith-on-environmental-storytelling-and-embedding-narrative/>

---

## 5. 各社の事例のまとめ

| 作品 | 背景の作り方の要点 | 出典の状態 |
|---|---|---|
| Uncharted 4 | タイリング使い回し、頂点ブレンド、濡れの関数（4 帯・2 つのつまみ）、Micro Shadowing、Substance Designer | 80.lv・SIGGRAPH PDF を読んだ |
| TLOU2 | 物語のある散らかし、ビネット、動くひびのデカール、病院で頂点ブレンド、自動 LOD（Simplygon） | 80.lv は読んだ／ArtStation は要約のみ |
| The Order: 1886 | タイリング 90〜95%、頂点カラー 4 層＋高さ、デカール投影、距離で面取り、法線調整 | SIGGRAPH PDF を読んだ |
| RE7（RE ENGINE） | アセットの **半分強がフォトグラメトリ（写真から立体）**、100 種以上のカメラ、開発の時間と費用 **約 40% 減**、撮った後に人が手直し | 80.lv を読んだ <https://80.lv/articles/resident-evil-7-the-use-of-photogrammetry-for-vr/> |
| RE:2 | RE ENGINE、肩越し視点。背景制作の具体的な資料は見つからず | 未確認 |
| Dead Space Remake | 一から作り直し、ボリュームで部屋ごとの汚れ量、トリムシートとタイリングで部屋を組む、照明器具の作り直し | 要約のみ <https://mp1st.com/news/dead-space-remake-devs-rebuilt-usg-ishimura-from-scratch-to-make-most-of-modern-hardware> |
| Alien: Isolation | 「1979 年に作れない物は作らない」、映画資料 3TB、わざと古く壊れかけ、メッシュデカール | engadget を読んだ |

【推測】フォトグラメトリを背景の主力にしない場合でも、**ひとつだけの主役の物（例：古い医療機器・自販機）を本物から撮って形の参考にする** 使い方はありうる（Mac 標準の Object Capture で動画から立体にできる）。

---

## 6. 日本の病院らしさ（本物の寸法）

| 物 | 数値 | 出典 |
|---|---|---|
| システム天井のマス目 | **600 または 640mm が標準**。天井板は 632×632（592×592 の表記も）、厚さ 12・15mm。T バーの支持間隔は 640 角で 約1,280mm、600 角で 約1,200mm | ロックウール工業会 施工要領書 <https://www.rwa.gr.jp/download/data/C8G_202107.pdf> |
| 壁ぎわの天井板 | 壁ぎわ・角は **天井板を切って** 入れる（切った板の寸法とすき間の確認が検査項目） | 同上 |
| 医療施設の天井材 | ダイロートン（ロックウール吸音板）を医療施設向けに **防カビ仕様** に（2025 年） | 大建工業 <https://www.daiken.jp/news/detail/pdf/20250722065839.pdf>（検索結果の要約） |
| 床シート | 医療福祉向け「ホスピリューム NW」：厚さ 2.0mm、**幅 1820mm**、9m 巻き | 東リ（検索結果の要約）<https://kyodonewsprwire.jp/release/201507252237> |
| 幅木（ソフト巾木） | 高さ **40・60・75・100mm**、長さ 909mm | 検索結果の要約 <https://files.bcart.jp/office-b/uploads/img/llo.pdf> |
| 手すり | 1 段なら床から **750〜850mm**、2 段なら 600〜650mm と 750〜850mm。太さ 外径 **30〜40mm**、壁とのすき間 **40〜50mm**、連続して付ける | 千葉県の整備基準 <https://www.pref.chiba.lg.jp/kenshidou/machizukuri/jourei/aramashi/documents/24seibikijun-kyotsu.pdf>（病院専用の基準ではない） |
| 病院のベッド | 例 KA-75120A：**幅 970×長さ 2125×高さ 721〜1096mm**、キャスター径 125mm。ICU 用 KA-H7410B：幅 996×長さ 2180〜2300mm | 販売店の掲載（メーカー公式ではない）<https://www.matsuyoshi.co.jp/item/00875620/pdf> |
| 非常口の灯り（誘導灯） | 表示面の縦が **A級 0.4m 以上・B級 0.2〜0.4m・C級 0.1〜0.2m**（パナソニックの説明では 40・20・10cm 角）。見える距離 避難口 A級 60m・B級 30m・C級 15m | パナソニック <https://www2.panasonic.biz/jp/lighting/plam/manual/facilities/exit-sign/class/> ／ <https://www2.panasonic.biz/jp/terasu/skill/dictionary/guidelight.html> |
| 消火栓箱の表示 | 地色は赤系で文字は白系（または逆）。1 号消火栓の文字は 1 字 50cm² 以上。発光の黄色テープ 短辺 50mm 以上×長辺 400mm 以上を **箱の下端から 200mm 以上** の位置に | 岡山市・徳島市の基準 <https://www.city.okayama.jp/kurashi/cmsfiles/contents/0000021/21204/03-24.pdf> |
| 案内のピクトグラム | 病院の改善例：青地に白抜き、大きさ **250mm**、取付高さ **1150mm**（高齢者の目線）、カッティングシートとマグネットで変えやすく | 厚労省 安全衛生の事例 <https://anzeninfo.mhlw.go.jp/anzenproject/concour/2017/sakuhin3/n424.html>（検索結果の要約） |
| 案内用図記号 | JIS Z8210（病院・お手洗い・受付など）。色は「図と地の明るさの差（マンセル明度差 5 以上）」で決める自治体基準あり | 大阪府の基準（検索結果の要約）<https://www.pref.osaka.lg.jp/documents/2475/12_hyoushiki.pdf> |

- 【未確認】非常口の灯りの色（避難口＝緑地に白い人、通路＝白地に緑の矢印、というのが一般的な知識）は、今回読んだページに書いていなかった。作る前に写真で確認する。
- 【推測】**廃墟化の見せ方**（本物の病院の作りから考えた案）：グリッド天井は板を「載せているだけ」なので、**板が何枚か落ちて T バーと天井裏の配管が見える** のが一番安くて効く（形は板 1 枚と穴の黒い面だけ）。ほかに、床シートの継ぎ目（1820mm ごと）のめくれ、幅木のはがれ、手すりの下の壁の黒い擦れ（ストレッチャーやカートが当たる所）、天井の水染み、掲示物の日焼け。どれも **既存の部品の変化版か、デカール** で作れる。

---

## 7. 作業の手順と道具

### 7-1. 手順（AAA の流れ）
1. **ブロックアウト**（灰色の箱）：遊べる形で作り、照明の向きもここで決める（Brizitskiy・Vaccaro）。Unity なら ProBuilder。
2. **ベースの形**：キットの寸法・原点・つなぎ目を固めてから作り込む（Burgess）。
3. **素材**：タイリング素材とトリムシートを先に作り、物に割り当てる（The Order・Vaccaro）。スクリプト（numpy など）で計算して絵を作る手もある。
4. **デカール・頂点カラーの汚し**：場所ごとの差をここで出す。
5. **照明**：焼き込みと反射の箱（RESEARCH_LIGHTING_VISUAL）。
6. **仕上げ**：小さな場面（ビネット）、LOD、iPhone での計測。

### 7-2. Substance Painter（塗りの定番ソフト、月 $22.99）の代わり
- 【事実】**Material Maker**：無料・オープンソースの、ノードで質感の絵を作るソフト（Substance Designer の代わり）。塗るソフトではない。<https://blenderartists.org/t/material-maker-v-1-5-solid-open-source-alternative-to-substance-designer/1392820>
- 【事実】**ArmorPaint**：立体に直接塗るソフト。ソースからなら無料、ビルド済みは 20 ドル未満（2022 年の情報）。「まだ粗く、Substance Painter の 1 対 1 の代わりではない」「ブラシの数が足りない」という評価。<https://www.blendernation.com/2019/11/01/check-out-promising-open-source-3d-painting-tool-armorpaint/> ／ <https://all3dp.com/2/best-substance-painter-alternatives/>
- 【事実】価格は 2026 年のガイドで Substance Painter 月 $22.99（年 $219.99）。<https://www.strayspark.studio/blog/substance-painter-alternatives-blender-2026>
- 【推測】物も絵も「全部 Python で作る」方針なら、**塗るソフトは入れず、Blender のベイク（AO・曲率を頂点カラーへ）＋ numpy の絵＋ Unity のシェーダーで混ぜる** 方が合う。ArmorPaint は「どうしても手で 1 点だけ汚したい主役の物」用に覚えておく程度。

### 7-3. 無料の素材集
- 【事実】**Poly Haven**：テクスチャ・HDRI・立体はすべて **CC0**（実質パブリックドメイン）、商用可、表記不要。<https://polyhaven.com/license>
- 【事実】**ambientCG**：すべて **CC0 1.0**、ゲームに生ファイルを入れることも可、表記不要。<https://docs.ambientcg.com/license/>
- 【推測】外部素材を使わない方針なら、「自作の絵の比べる相手（見本）」か「床・コンクリートなど写真らしさが要る所の下地」に限る使い方もある。

### 7-4. AI で作る質感の絵
- 【事実】AI の質感生成ツールは「数分で PBR 一式」をうたうが、**つなぎ目が最初から消えるとは限らず、繰り返し直しが要る**（業者自身が書いている）。無料版は保存できない物もある。比べた情報の多くは業者の宣伝。<https://www.3daistudio.com/blog/best-ai-texture-and-pbr-generators-2026>
- 【推測】使いどころは **張り紙・ポスター・汚れの模様の元絵** など「1 枚物」で、壁・床の繰り返す素材はnumpy などの計算で作る方が、つなぎ目と色の値（明るさ 30〜240）を管理しやすい。

### 7-5. ジオメトリノードの散らかし
- 【事実】ゴミ・がれきを面にばらまく市販のジオメトリノード（密度・乱数の種・大きさのばらつき）がある。浮いて見える原因はたいてい原点の位置と、回転・大きさの未適用 → **原点を底の中心に、回転と大きさを適用してから** ばらまく。<https://superhivemarket.com/products/smart-scatter-kit/faq> ／ <https://superhivemarket.com/products/trash-scatter-blender>

---

## 8. iPhone で重くしない背景

（設定の一覧は research/RESEARCH_IPHONE_OPTIMIZE に既出。ここは「作り方」で効く事だけ）
- 【事実】The Level Design Book の描画回数（ドローコール）の目安：**古いスマホ・Quest 50〜100、PS4・Switch 約 1000、PS5 約 3000**。1 万を超えたら今すぐ直す。屋内の区切られた地図はオクルージョンカリング（壁の向こうを描かない）が一番効く。**透ける絵（アルファ）より形を作る方が安いことが多い**（増える面のコストは小さい）。<https://book.leveldesignbook.com/process/env-art/optimization>
- 【事実】Naughty Dog の発言として「物がとても多い場面では LOD の手間が割に合わないこともある」（同上）。TLOU2 は Simplygon で LOD を自動生成。
- 【事実】Unreal のモバイル向け資料の数値として「1 画面 50 万三角形・700 ドローコールまで（iPad Air で約 30fps）」という掲示板の書き込み（本文は未確認）。iPhone は三角形の数より **メモリの帯域・重ね描き・シェーダー** が詰まりやすいという意見が多い。<https://answers.unrealengine.com/questions/353062/view.html> ／ <https://discussions.unity.com/t/how-many-polygons-is-too-much/4454>
- 【事実】絵を 1 枚にまとめる（アトラス）と、**違うのが絵だけの Material は 1 つにできる**。Static Batching は同じ Material が条件で、メモリを使う。**SRP Batcher は「絵の違い」は解決しない**（色などの数値の違いだけ）。<https://docs.unity3d.com/520/Documentation/Manual/DrawCallBatching.html> ／ <https://learn.unity.com/tutorial/texture-atlases-7428>
- 【事実】ASTC 圧縮の大きさ：256×256 の絵で **4x4 ブロック＝64KB、12x12＝7.6KB**。ただし iPhone 11 で測った人によると **1024 より小さい絵は 8x8 と 12x12 でメモリが変わらない**（GPU は 32〜64KB 単位で場所を取るため）。Unity の Profiler と Xcode の数字が違うことがあり、**Xcode の Metal デバッガーで測る**。<https://developer.apple.com/forums/thread/701426> ／ <https://docs.unity3d.com/2018.4/Documentation/Manual/class-TextureImporterIos.html>
- 【事実】Unity 6.2 から **Mesh LOD（読み込み時に LOD を自動で作る）** がある。モデルの Inspector で「Generate mesh LODs」をオン。読み込み時間は延びる。`_LOD0/_LOD1` と名前を付けた従来の LOD Group との併用は非推奨。<https://docs.unity3d.com/6000.2/Documentation/Manual/lod/mesh-lod-generate-lods.html>
- 【推測】目安：
  - **Material は「質感の種類」ごとに 1 つ**（塗装鉄・ステンレス・樹脂・布・ゴム…）。色の違いは BaseColor で。物ごとに Material を作らない。
  - 汚れの差は **頂点カラー（Material が増えない）** と **デカール（アトラス 1 枚＋GPU Instancing）** で出す。
  - 小物の三角形は 1〜5K を目安に。作る道具で三角形の数を一覧に出し、5K を超える物だけ面取りの段数を下げる。

---

## 9. 【推測】スクリプトで物を作る流れに足せること（要点）
- 全 Material の「1m あたりのピクセル数」を表にしてそろえる（床・壁 256〜512 px/m、小物 512 px/m）。
- Blender で AO・角・上向きの面を頂点カラー（例：R＝すき間、G＝角、B＝上向き）に焼いて FBX に入れ、URP Lit は頂点カラーを使わないので Shader Graph を 1 つ作って「すき間の汚れ・角の塗装はげ・上のほこり」を混ぜる。ゴムや布は角の擦れを 0 に。
- カメラに近い物ほど面取りの段数を多くし、Weighted Normal を付ける。FBX の書き出し（`mesh_smooth_type`）と Unity の Normals の読み込み設定で法線が作り直されないか、1 個で確かめてから広げる。
- 帯状のトリムシート（幅木・手すり・バンパー・角のガード・ドア枠・配線モール・床の見切り）を 1 枚作り、「新しい版／汚れた版」の 2 枚にすれば UV はそのまま差し替えられる。
- デカールは 1 枚のアトラスにまとめ、URP の Screen Space デカール・GPU Instancing・Max Draw Distance で遠くを切る。張り紙は光る文字でなく汚れのある印刷物の絵にする。
- 変化版は `_01/_02/_03`、壊れ版は「天井板が落ちた天井」「ガラスが割れた扉」など同じ部品の形違いを少数。ビネットは何があったかを 1 行で書いてから組む。
- LOD はまず Unity 6.2 の Mesh LOD（自動）を 1 つの物で試し、崩れる物だけ手で `_LOD1` を作る。
- 調整の値（汚れの量・角の擦れ・ほこり・濡れ）には名前と単位を付け、絵で比べて決める。


### まだ分かっていない事
- Fallout 4 の講演の具体的な数値（GDC Vault が保守中）。
- 非常口の灯り・消火栓箱の本体の寸法と色の正式な値（メーカーのカタログで確認する）。
- iPhone で頂点カラーの Shader Graph とデカールが何 ms かかるか（実機で測っていない）。
- Blender の FBX 書き出しが `mesh_smooth_type="FACE"` のまま Weighted Normal が Unity に届くか（試していない）。

### 出典の一覧（本文にも記載）
- Bethesda／Skyrim：<https://gamedeveloper.com/design/skyrim-s-modular-approach-to-level-design>、<https://80.lv/articles/building-huge-open-worlds-modularity-kits-art-fatigue>、<https://www.pcgames.de/Spiele-Entwicklung-Thema-35261/Specials/So-entstehen-Skyrim-Fallout-und-Co-Das-modulare-Level-Design-von-Bethesda-erklaert-Teil-2-1067744/>、Fallout 4 講演の紹介 <https://www.gamedeveloper.com/design/come-to-gdc-and-learn-how-bethesda-built-the-world-of-i-fallout-4-i->
- The Level Design Book：<https://book.leveldesignbook.com/process/blockout/metrics/modular>、<https://book.leveldesignbook.com/process/env-art/texturing>、<https://book.leveldesignbook.com/process/env-art/optimization>
- Naughty Dog：<https://80.lv/articles/environment-art-tips-from-anthony-vaccaro/>、<https://80.lv/articles/andres-rodriguez-environment-art-interview/>、<https://80.lv/articles/approach-to-environment-design-in-aaa-games>、<https://80.lv/articles/how-naughty-dog-created-the-immersive-world-of-the-last-of-us-part-ii/>、<https://advances.realtimerendering.com/other/2016/naughty_dog/index.html>、<https://gamesbeat.com/how-uncharted-4s-artists-created-their-amazing-landscapes/>
- Ready at Dawn：<https://history.siggraph.org/learning/crafting-victorian-london-the-environment-art-and-material-pipelines-of-the-order-1886>
- Capcom：<https://80.lv/articles/resident-evil-7-the-use-of-photogrammetry-for-vr/>
- Dead Space：<https://mp1st.com/news/dead-space-remake-devs-rebuilt-usg-ishimura-from-scratch-to-make-most-of-modern-hardware>（ArtStation は要約のみ）
- Alien: Isolation：<https://www.engadget.com/2014-03-19-making-everything-new-old-again-in-alien-isolation.html>、<https://hudsandguis.com/home/2014/06/04/alien-isolation>
- 作例：<https://80.lv/articles/arabian-afternoon-working-with-trim-sheets-efficiently>、<https://80.lv/articles/how-to-build-and-light-a-post-soviet-hospital-with-different-rooms>、<https://80.lv/articles/setting-up-an-eerie-hospital-room-in-substance-3ds-max-unreal>
- 道具：Blender マニュアル（ベイク・Weighted Normal）、<https://www.strayspark.studio/blog/curvature-maps-blender-substance-painter-alternative>、<https://polyhaven.com/license>、<https://docs.ambientcg.com/license/>
- Unity：<https://docs.unity3d.com/Manual/urp/renderer-feature-decal-reference.html>、<https://docs.unity3d.com/6000.2/Documentation/Manual/lod/mesh-lod-generate-lods.html>
- 日本の建物：ロックウール工業会、千葉県、パナソニック、岡山市・徳島市、厚労省の事例（6 節の表）
