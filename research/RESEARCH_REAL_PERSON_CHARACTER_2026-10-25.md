# 実在の人をゲーム用 3D キャラにする作り方 調査（2026-10-25）

価格・規約は調べた時点の物。使う前に公式で確かめて。

外部の調べ物のまとめ。決定事項ではない。
書き方：【事実】＝出典に書いてあること。【推測】＝Claude の見立て。料金は調べた時点の物で、買うかどうかを勧める物ではない。法的な助言ではない。

---

## 先に結論

1. **プロも「スキャン → 決まった形の顔に合わせる → 目・口・髪は手で直す」**。カプコン（顔用ブースのカメラ 38 台）、セガ（30 台）、Quantic Dream（149 台）、EA（偏光ライト）とも同じ流れ。**髪はどこもスキャンが苦手で、手で作る**。小さなチームでも「Object Capture などの写真測量 → FaceBuilder などの器（決まった形の頭）を合わせる → 写真を貼る → 髪は別に作る」という流れなら、方向としてはプロと同じ（推測）。
2. **知り合いの顔に「似ている」と感じるかは、形と同じかそれ以上に「肌・髪・眉の色と模様」で決まる**（研究：友だちの顔は形より色・模様で見分けられた／眉を消すと目を消すより見分けにくくなる）。本人を知っている人が見るなら、**肌の色ムラ・眉・生えぎわ・ひげの色**を写真どおりに出すのがいちばん効く（推測）。
3. **次に効くのは撮影の質**。低い解像度の動画（例：720p）のコマから Object Capture の `medium`（画像 4096、三角形 10 万未満）で作ると、細かさは動画で頭打ちになる。**iPhone の望遠（2〜3 倍）で撮った高解像度の写真**を使い `full`（画像 8192・ノーマルなど 5 種類）にすると、形と肌の細かさが上がる見込み（推測）。
4. **髪は「ヘアカード（髪の絵を貼った細長い板）」がゲームの標準**。iPhone の目安は MetaHuman の携帯用で髪 約 3,000 頂点・ひげ 約 1,000 頂点、画像は最大 2048。**写真から輪郭を取って殻を作るやり方を土台にして、ふち・生えぎわ・うなじにだけ少しカードを足す**のが軽くて合う（推測）。
5. PS4 世代の主役の目安：Kratos（God of War 2018）は全身 8 万ポリゴン、そのうち顔が 3.2 万、画像は 140 枚以上。iPhone ではこの 1/4〜1/5 くらいが現実的（推測）。

---

## 1. プロのスタジオのやり方

| スタジオ・作品 | 分かったこと | 出典 |
|---|---|---|
| **カプコン DMC5**（RE ENGINE、バイオ7 から続くやり方） | 【事実】主要キャラ 9 体をフォトグラメトリ（写真から立体を作る方法）で制作。Canon EOS を**体のブース 103 台・顔のブース 38 台**、シャッターを合わせる仕組みは社内製。ソフトは Agisoft PhotoScan（今の Metashape）。撮影直後は約 1 億 3 千万ポリゴン → ZBrush でゲーム用 約 3.4 万ポリゴン。ネロの全身は画面上 約 19 万ポリゴン。頭の画像は 2048×2048 が基本で、色・透け・金属・粗さ・ノーマル・透過・影（AO）・肌の下の散乱の 8 種類。しわ用に色とノーマルを 3 通りずつ。ムービー用の表情の形は 480 個。**黒く光る革はスキャンに向かないので素材や色を変えて撮った**。服の裾に針金を通して形を保った | CGWORLD https://cgworld.jp/feature/201908-gg2019-dmc5.html |
| カプコン バイオ7 | 【事実】100 種類以上のカメラを買い、スキャンスタジオを作った。素材の半分強をこの方法で作り、制作時間を 40% 減らした。**髪はこの仕組みでは難しく、モデラーが要る** | 80.lv https://80.lv/articles/resident-evil-7-the-use-of-photogrammetry-for-vr/ |
| カプコン RE2 | 【事実】レオン・クレアの服は実物を作ってスキャン。顔は「スタントの役者と顔のモデルの体格差を埋める目標」としてスキャンを使った | TechRadar https://www.techradar.com/news/how-photogrammetry-brought-resident-evils-world-of-undeath-to-life ・PlayStation Blog https://blog.eu.playstation.com/2018/07/20/how-capcoms-powerful-re-engine-rebuilt-resident-evil-2s-leon-kennedy-claire-redfield-and-raccoon-city/ |
| カプコン RE ヴィレッジ | 【事実】ドミトレスクの顔はモデルの Helena Mankowska さんの顔を取り込んだ（本人の投稿）。声と動きは別の俳優。**顔・体・声を別の人で分けてよい**例 | Wikipedia https://en.wikipedia.org/wiki/Lady_Dimitrescu |
| **小島プロダクション FOX Engine（MGSV）** | 【事実】GDC 2013 講演。PhotoScan で立体と画像を作り、Mudbox で直す。**役者の顔をスキャン → その形で粘土の像 → 特殊メイク（辻一弘氏）→ もう一度スキャン**。計算はリニア（ガンマ 1.0）で、写真は**カメラの補正を切って RAW で撮り、18% グレーのカードで明るさを合わせる**。照明の基準は社内の会議室（見慣れた場所なので違和感に気づきやすい）。現実をそのまま写すだけでなく、アーティストの目で手を加えるという方針 | 4Gamer https://www.4gamer.net/games/209/G020941/20130329004/ ・TheSixthAxis https://www.thesixthaxis.com/2013/03/27/kojima-productions-walk-us-through-mgsvs-intricate-fox-engine/ ・GDC Vault（動画、未視聴）https://gdcvault.com/play/1019121/Photorealism-Through-the-Eyes-of |
| Death Stranding | 【事実】ノーマン・リーダスは顔のスキャン（ニューヨーク）と動きの撮影。デル・トロ監督は顔・体・表情を衣装ごとにスキャン。どこの会社が撮ったかは見つからなかった | The Hollywood Reporter https://www.hollywoodreporter.com/heat-vision/norman-reedus-death-stranding-genius-genius-hideo-kojima-1247502 ・DualShockers https://www.dualshockers.com/hideo-kojima-mads-mikkelsens-pictures-death-stranding/ |
| **セガ 龍が如く** | 【事実】カメラは Canon X7i、55mm。暗室で数秒動かずに撮る。テクスチャは色・ノーマル・つや・影・肌の透け・正面の反射の強さ など 8 枚＋しわのノーマル。**ほくろやシミの余計な凹凸は先に平らにしてから ZBrush で細部を足す**。**陰影を手で消すが、消しすぎると単調になる**。架空のキャラは社員のスキャンを元に眉の角度や目つきを直す | SEGA TECH Blog https://techblog.sega.jp/entry/2018/12/26/100000 |
| Naughty Dog TLOU2 | 【事実】ゲーム中の顔は、ムービーの顔の撮影とは別の仕組み。7 つの基本感情から始め、感情ごとに約 40 の形 × 15〜20 組 ＝ 約 15,000 の手で作った形。視線は「見る先」の印で動かし、小さな目の動き（サッカード）で考えている感じを出す。息づかいの動きも 6 種類 | PlayStation Blog https://blog.playstation.com/?p=334953 |
| Naughty Dog（前作） | 【事実】頭は「Visual Arts のスキャンチームが撮ったデジタルダブル（本人の写し）」と、関わった作家が書いている。役者の表情を同じ点の並びの頭へ移す方法を 2016 年に見せた | gameanim https://www.gameanim.com/?p=59355 |
| Quantic Dream（Detroit） | 【事実】配役を決めた後、顔と体を 3D スキャンして分身を作る。スタジオは**カメラ 149 台・LED 149 灯**のかご、1 回 1〜2 時間 | Destructoid https://www.destructoid.com/?p=187169 ・PC Games https://www.pcgames.de/Quantic-Dream-Firma-15676/Specials/David-Cage-Star-Wars-Eclipse-Jedi-Photogrammetrie-3D-Face-Scan-Modell-1400247/ |
| **EA Sports（FIFA など）** | 【事実】写真のそばかす・毛穴を目印にして写真どうしを合わせ、立体を作る。**生のスキャンは粗いので、元の写真を見ながら形と画像を最後に作り直す**。**偏光ライト（光の向きをそろえるフィルター）でスキャンの質とゲーム内の光への馴染みが良くなった**。今は 180° のカメラ配置。ピントが浅いのでピント合わせが大事 | EA 公式 https://www.ea.com/en-gb/amp/news/in-their-own-words-scanning-the-stars-in-ea-sports-fifa |
| EA（二次情報） | 【事実（二次）】Madden 17・FIFA 19 で一眼 12 台＋同期フラッシュと公表したことがある、とする記事。今も同じかは不明 | MacMyths https://macmyths.com/how-ea-quickly-captures-3d-scans-of-athletes-faces-for-its-sports-games/ |
| Hellblade（Senua） | 【事実】演じた Melina Juergens さん（社内の映像編集者）の顔をセルビアの 3Lateral でスキャン。スキャナーは非公開。顔は頭に付けたカメラ 1 台で撮り、Cubic Motion の計算で 3Lateral の顔の仕組みを動かした。GDC 2016 のデモは 8 週間で作った | fxguide https://www.fxguide.com/?p=185219 ・Siliconera https://www.siliconera.com/ninja-theory-details-the-lengthy-process-of-creating-senuas-face-in-hellblade/ |
| Call of Duty MW（2019） | 【事実】**200 台が同時に撮る**仕組みで物や人を撮った。人のスキャンは主に倒れた体（遺体）の形に使った。ギリースーツも撮った物から | Activision Blog https://blog.activision.com/call-of-duty/2019-06/Initial-Intel-How-Photogrammetry-is-Helping-to-Shape-Call-of-Duty-Modern-Warfare-into-a-new-high-watermark-for-graphics-in-gaming ・PressReader https://www.pressreader.com/usa/call-and-times/20191020/281818580606124 |

【推測】共通点：①大きなスタジオでも**生スキャンはそのまま使わず、決まった形に合わせて作り直す**②**髪・目・口の中は手**③**写真の光を消す（色だけにする）のが肌の質を決める**④服は**実物を作って撮る**のが速い。小さなチームで足りなくなりやすいのは③（光の消し方）と、撮影の解像度。

---

## 2. 何が「似ている」を決めるか（研究と作家のコツ）

### 2.1 研究で分かっていること
| 分かったこと | 中身 | 出典 |
|---|---|---|
| **知り合いの顔は色・模様が大事** | 【事実】友だちの顔の写真を「形の情報だけ」「色・模様（肌の反射）の情報だけ」に分けたら、**色・模様の方がよく見分けられた**（Russell & Sinha 2007） | Perception https://journals.sagepub.com/doi/10.1068/p5779 |
| 色・模様は形と同じくらい大事 | 【事実】Sinha らの「顔の見分けの 19 の結果」：色素（肌の色・模様）の手がかりは形と少なくとも同じくらい大事（結果 9）。形がぼやけると色の手がかりが効く（結果 10）。色は**生えぎわの位置・形**を見分ける助けになる | Proc. IEEE 2006 https://inc.ucsd.edu/mplab/~marni/Igert/19results_sinha_06.pdf |
| **眉がとても大事** | 【事実】知り合いの顔から眉を消すと、見分けが大きく落ち、**目を消した時より落ちた**（Sadr ほか 2003） | Perception https://journals.sagepub.com/doi/10.1068/p5027 ・同 19 の結果（結果 5） |
| 細部より全体の配置 | 【事実】知っている顔は 7×10 ピクセルにぼかしても半分以上分かり、19×27 でほぼ全部分かる。細かい部品より**全体の配置**で分かっている（結果 1・2） | 同上 |
| 光の向きで見え方が変わる | 【事実】片側から照らした顔を覚えて、反対側から照らした顔を見せると、同じ人か分かるが、同じ光の時より成績が落ちる（結果 12） | 同上 |
| 少しの誇張は分かりやすくする | 【事実】形を平均から少し離す（カリカチュア＝特徴の誇張）と分かりやすい。3D の顔 40 個の実験で、効く最小の誇張は平均からのずれの ±0.21 倍（Rodríguez ほか 2009）。顔の形は少し誇張された形で覚えられている（19 の結果 7） | Applied Cognitive Psychology https://pmc.ncbi.nlm.nih.gov/articles/PMC2995276 |
| 色・模様の誇張 | 【事実（抜粋のみ）】形だけ／色・模様だけを誇張した研究（Itz ほか 2014 NeuroImage）。知っている顔では色・模様の誇張の効き目が大きいらしいが、要旨の全文は読めていない | https://cris-portal.uni-muenster.de/portal/en/publication/22993810 |

【推測】作る時の使い方：
- 似ていない時、**形を直す前に「眉の太さ・形」「生えぎわ」「肌の色ムラ・ひげの青み」「髪の色」**を写真と並べて見る。顔の目印の位置が合っていても「なんとなく似ていない」時は、髪・眉・肌・メガネを直すと似ることが多い（研究と同じ向き）。
- 誇張は**形を 1〜2 割だけ本人の特徴の方向へ**（例：生えぎわの形、眉の太さ・まっすぐさ、ひげの濃さ）。やりすぎるとマンガになるので、3 案（今・少し強く・強く）を並べて選ぶ形が合う。
- ゲームの光で「似る・似ない」が変わる。**確認の絵は、ゲームの光と、均一な白い光の 2 つで撮る**。

### 2.2 作家のコツ
- **写真の焦点距離**【事実】顔を似せる作家は**85mm 以上の望遠で、数 m 離れて撮った写真**を使う。広角は顔がゆがんで合わせられない。80.lv のクリスチャン・ベールの例は、レッドカーペット（70〜200mm で撮られる）の写真を正面・横・斜めの 3 枚選び、3D 側のカメラも 105mm 相当にした。https://80.lv/articles/christian-bale-s-portrait-imagined-in-3d-with-zbrush ・The Rookies https://www.therookies.co/blog/breakdowns/creating-a-realistic-3d-character-from-photography
  - 【推測】iPhone の広角（1 倍）で近くから撮った写真は鼻が大きく、耳が小さく写る。**本人の写真は 2〜3 倍の望遠で 1.5〜2m 離れて**もらうと形合わせが正確になる。撮影情報（焦点距離）が消えた写真は、ずれの元になりうる。
- **計り方の格子**【事実】目頭と目頭の真ん中に縦線、横線は耳の穴・鼻の付け根・唇の真ん中・眉の上・あごの下。写真で長さを測り、3D でも同じ単位で測る（同 80.lv）
- **同じ人でも年齢で顔が変わる**【事実】撮った年が違う写真を混ぜない。https://discover.therookies.co/2022/08/24/a-guide-to-creating-a-famous-likeness-in-3d/
- **横顔のずれ**【事実】正面は合っていても横顔で鼻・耳・口の位置がずれやすい。数日おいて見直すと気づく（Blender Artists・Polycount の掲示板）https://blenderartists.org/t/how-can-i-improve-the-character-likeness-of-my-subject-are-there-any-tips-i-can-follow/1477732 ・https://polycount.com/discussion/236168/trying-to-improve-likeness-sculpting
- **目の穴は丸い球を先に入れる**【事実】目の球を先に置くと、目のくぼみが浅くなったり左右でずれたりしにくい。目の穴の外側の上は内側より少し高い。眉は目の球より前へ出ている https://novedge.com/blogs/design-news/zbrush-tip-orbital-and-brow-plane-construction-in-zbrush
- **無表情は不気味の谷に落ちやすい**【事実】（同 80.lv）。【推測】確認用の絵は無表情とゲーム中の顔の両方で。

### 2.3 似ていない原因の見つけ方（手順の案・推測）
1. 写真と同じ焦点距離・同じ角度のカメラで 3D を撮る
2. **3D を 50% 透かして写真に重ねる** → 輪郭・目・眉・生えぎわ・耳のずれを見る
3. **白黒にして並べる**（形のずれだけ見る）と、**ぼかして並べる**（全体の配置と色だけ見る）を両方やる。研究のとおり、ぼかしても似ていなければ配置か色の問題
4. 左右反転して見る（目が慣れて見落としたずれに気づく。作家の間でよく言われるコツ、出典は見つからず＝推測）
5. ゲームの光と均一な光で 1 枚ずつ
- 【推測】形より先に、眉・生えぎわ・肌の色ムラ・ひげの色・髪の色を見ると、「なんとなく似てない」の原因が言葉にしやすい

---

## 3. 顔

### 3.1 写真測量
| 道具 | 分かったこと | 出典 |
|---|---|---|
| **Apple Object Capture** | 【事実】細かさの段と結果：preview＝三角形 2.5 万未満・画像 1024／reduced＝5 万未満・2048／**medium＝10 万未満・4096**／**full＝25 万未満・8192、色・ノーマル・影・粗さ・高さ（displacement）の 5 枚**／raw＝3,000 万未満、色の画像だけ最大 16 枚（3D ソフトへ持ち出す用）。iPhone 上では reduced だけ、Mac は全部。写真は 70% 以上重ねる、30〜200 枚、PNG・JPEG・HEIC（Maxon・Vuforia の案内） | Apple https://developer.apple.com/documentation/realitykit/photogrammetrysession/request/detail ・Maxon https://help.maxon.net/c4d/en-us/Content/html/Moves_Object_Capture.html ・Vuforia https://library.vuforia.com/using-3d-scans/model-targets-apples-object-capture |
| RealityScan 2.0（前の RealityCapture、デスクトップ） | 【事実】2025-06 に改名、AI で背景を切り抜く機能（GPU の VRAM 10GB 以上推奨）。前年の売上 100 万ドル未満は無料と報じられた（2026-10 調べ）。**Mac 版は確認できず**（Windows のみと見られる） | CG Channel https://www.cgchannel.com/?p=167877 ・RealityScan https://www.realityscan.com/news/realityscan-20-new-release-brings-powerful-new-features-to-a-rebranded-realitycapture |

【推測】720×1280 の動画のコマから作ると、画像 4096（medium）でも細かさは動画で決まる（raw にしても変わらないことがある）。**元を写真（iPhone の 1,200 万〜4,800 万画素）にすれば、full の 8192 とノーマル・高さの画像まで意味が出る**。

### 3.2 写真・AI から頭を作る道具（公式で確かめた）
| 道具 | 分かったこと（2026-10 時点） | 出典 |
|---|---|---|
| **KeenTools FaceBuilder for Blender** | 【事実】写真数枚〜1 枚。高・中・低ポリ切替、複数の写真から画像を混ぜて貼る、MetaHuman 互換の UV。**ARKit 互換の表情 51 個**（資料によって 51 か 52 か食い違うが、FaceBuilder 公式は 51。ARKit 本来は 52 で、足りない 1 つは舌と見られる＝推測）。Live Link Face に対応。Mac（Intel・Apple Silicon）OK。15 日の無料体験あり。料金（2026-10 調べ）：個人 月 $19.99、または年払い $191.88（月 $15.99 相当）、会社 年 $699。自前の形には合わせられないが、FaceBuilder の形を自分の形に「包む」ことはできる | https://keentools.io/products/facebuilder-for-blender |
| KeenTools Photo to 3D Head API | 【事実】写真から MetaHuman と同じ点の並びの頭（画像・表情付き）を作る有料のサービス。Unity でも使えると宣伝 | https://cloud.keentools.io/solutions/gaming |
| Reallusion Headshot 3（Character Creator の追加機能） | 【事実】2026-07 公開。自社の顔スキャンで学習した AI が手元で動く。1 枚の写真から頭、輪郭線で形を直す、表情の形 58 個、**写真の光を消す機能（DeLight）**、写真に合わせた体形も作る。料金（2026-10 調べ）：Headshot 3.1 は買い切り $199、Character Creator 5 は $299 か月 $29／年 $99。**Windows のみ**（Mac は不可） | CG Channel https://www.cgchannel.com/2026/07/reallusion-releases-headshot-3-0/ ・必要環境 https://kb.reallusion.com/Product/53240/System-Requirements |
| **MetaHuman**（Epic） | 【事実】2025-06（UE 5.6）から UE の規約に入り、**Unity など他のエンジンでも使ってよい**（年の売上 100 万ドル未満は無料。AI の学習には使えない。2026-10 調べ）。携帯の推奨は LOD3：頭 約 2,500 頂点・体 約 1,507 頂点・髪のカード 約 3,000 頂点・ひげ 約 1,000 頂点・画像 最大 2048。**Mac でも MetaHuman Creator は動く（5.7〜）が、写真・スキャンから本人の顔を作る「Identity」と「Conform」は Mac では使えない**（Windows のみ）。Unity へ入れる公式の手順は見つからない | 規約 https://www.metahuman.com/license ・CG Channel https://www.cgchannel.com/2025/06/you-can-now-sell-metahumans-or-use-them-in-unity-or-godot/ ・LOD 表 https://dev.epicgames.com/documentation/metahuman/platform-support-and-lod-specifications-for-metahumans ・Mac の制限（公式ページの本文は読めず、検索の抜粋と掲示板）https://dev.epicgames.com/documentation/metahuman/hardware-requirements |
| Hunyuan3D 3.0（Tencent） | 【事実】2025-09 公開。会社の発表では「キャラ向けに顔の輪郭をはっきりさせた」「精度 3 倍」。無料で使える（2026-10 調べ）。顔の正確さの第三者の比較は見つからない | AIBase https://www.aibase.com/news/21325 ・Notebookcheck https://www.notebookcheck.net/Tencent-s-new-Hunyuan-3D-3-0-brings-realistic-AI-model-generation-to-developers-and-creators.1116964.0.html |
| Rodin（Hyper3D）Gen-2／2.5 | 【事実】四角形の面 4,000〜5 万を選べる（骨入れ向け）、T／A ポーズ指定。料金は月 $12〜$120 と書く集計サイトがあるが信頼度は中、公式未確認（2026-10 調べ） | Runware https://runware.ai/docs/models/hyper3d-rodin-gen-2/guides/topology-and-polygon-budget ・Scenario https://help.scenario.com/en/articles/rodin-hyper3d-models-the-essentials/ |
| Tripo・Meshy | 【事実（個人の感想）】Tripo は「頭を作ってから整える流れで今いちばん好き」という声。Meshy は速くて安いが面の並びが乱れやすいという比較。**顔の似せ具合を同じ写真で比べた試験は見つからなかった** | Reallusion 掲示板 https://discussions.reallusion.com/t/honest-breakdown-of-headshot-3/17076 ・3D AI Studio https://www.3daistudio.com/blog/rodin-2-5-vs-tripo-vs-hunyuan-3d-comparison |
| 研究：MeshLAM（2026-04） | 【事実】写真 1 枚から FLAME（研究でよく使う顔の型）の形と UV の画像を 1 回の計算で出し、動かせる頭にする。コードが出ているかは未確認 | https://arxiv.org/pdf/2604.22865 |

【推測】Mac だけで「写真から本人の頭」を作れるのは今も **FaceBuilder（有料）か、自作の方法（Object Capture の形に、目印を使って FaceBuilder などの器を曲げて合わせる）**。AI の画像→3D は顔の似せには向かず、体・服・小物に使う方が安全。

### 3.3 面の並び（トポロジー）
- 【事実】龍が如くは約 5,000 頂点の共通の顔に合わせ込む。DMC5 はゲーム用 約 3.4 万ポリゴン（全身）。Tekken の一八は頭 2,800 ポリゴン（髪と口の中を入れて 6,000）、Kratos は顔 3.2 万（PlayStation Blog https://blog.playstation.com/2019/12/16/the-polygonal-evolution-of-5-iconic-playstation-characters/ ）
- 【事実】MetaHuman の頭は LOD0 で 24,000 頂点・表情の形 669 個・骨 713 本、LOD3 で 2,500 頂点・骨 283 本（同 LOD 表）
- 【事実】ノーマルマップを使うと、人型のモデルで「これ以上増やしても違いが分からない」面の数が、ノーマルなしの 24 万〜95 万から **3,000〜14,000** に下がった（Purdue の研究）https://docs.lib.purdue.edu/dissertations/AAI1565037
- 【推測】FaceBuilder の器はすでに整った並び。**頭は器の点の並びのまま、細かさはノーマルマップで足す**のが iPhone 向き。

### 3.4 肌の画像（光を焼き込まない撮り方）
- **クロス偏光**【事実】ライトとカメラの両方に偏光フィルターを付けて 90° ずらすと、**肌のテカリ（鏡のような反射）が消え、色だけが写る**。ただし影（拡散光の陰影）は残るので、均一な光が要る。フィルターを平行にしたもう 1 組を撮ると、つや・粗さ・ノーマルも取れる（CVPR 2023：**スマホと安い偏光フィルムで顔を撮る**研究）https://openaccess.thecvf.com/content/CVPR2023/papers/Azinovic_High-Res_Facial_Appearance_Capture_From_Polarized_Smartphone_Images_CVPR_2023_paper.pdf
- 【事実】EA も偏光ライトで質が上がったと書いている（1 章）。FOX Engine は RAW＋18% グレーのカードで明るさを合わせた（1 章）
- 【事実】セガ：ほくろ・シミの凹凸は平らにしてから細部を足す。陰影は手で消すが消しすぎると単調（1 章）
- 毛穴の細かさを足す：Texturing XYZ の SKAP（2026-03、ブラウザで頭の画像 2K〜8K から 16K の毛穴・細かいしわの画像を作る、1 クレジット $1、料金の全体は未確認。2026-10 調べ）https://www.cgchannel.com/2026/03/texturing-xyzs-skap-takes-your-skin-textures-to-the-next-level/
- 【推測】小さなチームで手軽にできるのは：**曇りの日の屋外か、窓のない部屋で白い壁に向かって撮る**＋**グレーのカード（100 円ショップの灰色の紙でも目安になる）を 1 枚写し込む** → 写真ごとの色合わせが楽になる。偏光フィルム（数千円）は、肌のテカリが写真に強く出て困った時に。写真の影を弱めるには、無料の Agisoft De-Lighter か、頭の形から計算した影で写真を割る方法がある。顔に貼る時は正面に近い写真ほど重みを大きくする。消しすぎると単調になる（セガ）ので、消す前と後を並べて選ぶ。

### 3.5 目・歯・まつ毛
- 【事実】リアルな目は、目の球に加えて**目のふちの影の膜（Eye Occlusion）**と**涙の線の膜（Tear Line）**の 2 枚の薄い形を重ねる（Character Creator の資料）。目頭の赤い部分（涙丘）・目と瞼の間の水の層（メニスカス）を作る https://manual.reallusion.com/character-creator-4/Content/ENU/4.0/15_Digital_Human_Shader/Eyes/New-Eye-Elements.htm ・https://manual.reallusion.com/Character-Creator-5/Content/ENU/5.0/15_Digital_Human_Shader/Eyes/Digital-Human-Tearline-Shader.htm
- 【事実】Unity 公式の URP の作例（Defender）に、**目の奥行きを出す視差（パララックス）の目のシェーダー**、肌のシェーダー、髪のシェーダーが入っている（後の 4.3）
- 【推測】ゲーム中のカメラ距離では、目のふちの影の膜（黒→透明のぼかし 1 枚、半透明の材質 1 つ）だけでも「目が浮いて見える」「死んだ目」が減る。いちばん安くて効く。

---

## 4. 髪

### 4.1 ヘアカードの作り方
- 【事実】Unreal の髪のカード自動作成の作例：髪の土台の層 2,000 三角形・中間 7,500・上の層 25,000・はみ出し毛 10,000・**短い毛の層は「束 500・三角形 10,000・画像 75 種」＝形の多くを絵で出す**。合計 約 54,500（PC 用の LOD0）。下の LOD は半分ずつ減らす https://dev.epicgames.com/documentation/unreal-engine/creating-hair-cards-and-lods-using-hair-card-generator
- 【事実】MetaHuman の髪のカード頂点：LOD0 30,000／LOD1 15,000／LOD2 10,000／**LOD3（携帯）3,000**／LOD4 1,500。ひげ：15,000→7,000→3,000→**1,000**→500（同 LOD 表）
- 【事実】Blender の無料の仕組み：Daniel Bystedt の「Hair cards from curves」（Geometry Nodes、Blender 3.6 以上、Gumroad で $0 から。2026-10 調べ）。Blender の毛の曲線をカードの板に変える https://80.lv/articles/free-hair-cards-from-curves-setup-for-blender ・https://www.cgchannel.com/?p=156171
- 【事実】有料：LS Hair Card Tool（Blender 4.2 以上）、Simple Hair Cards（色・透け・粗さの画像も作る）、Fiber Shop（毛の束を画像に焼いてカードに、最大 4096、価格は記事に無い）、GS CurveTools（Maya、2020 年に $25.99）https://superhivemarket.com/products/ls-hair-card-tool ・https://www.cgchannel.com/2022/02/check-out-new-real-time-hair-creation-tool-fiber-shop/ ・https://www.digitalproduction.com/2020/11/11/gs-curvetools-v1-1-digital-hair-creation/
- 【事実】Maya の毛（XGen）→ GS CurveTools でカードにする作例は約 20 万ポリゴンで、作者自身が「ゲームには多すぎる」と書いている https://80.lv/articles/3d-artist-shared-maya-xgen-to-hair-cards-workflow
- 【事実】カードの画像は 高さ・ノーマル・色・**流れ（毛の向き）**の画像を作る https://80.lv/articles/tutorial-on-how-to-create-hair-textures-for-games

### 4.2 写真から髪型を作る研究
- 【事実】DiffLocks（CVPR 2025）：写真 1 枚から毛 1 本ずつの 3D の髪を作る。4 万の髪型の合成データで学習。データ・重みは登録制。**Linux 用・研究のみの許可という報告**（未確認）https://openaccess.thecvf.com/content/CVPR2025/html/Rosu_DiffLocks_Generating_3D_Hair_from_a_Single_Image_using_Diffusion_CVPR_2025_paper.html ・https://difflocks.is.tue.mpg.de/
- 【事実】Im2Haircut（ICCV 2025）も写真 1 枚から毛の 3D https://iccv.thecvf.com/virtual/2025/poster/2401
- 【推測】どれも「毛 1 本ずつ」でゲーム用のカードにする所は自分でやる必要があり、商用の許可も怪しい。**「写真の輪郭から殻を作り写真を貼る」方法の方が、ゲーム用には確実**。

### 4.3 URP の髪のシェーダー・並べ替えの問題
- 【事実】Unity 公式の **URP Defender Character Demo**（GitHub）：Shader Graph で作った**マーシュナー型の髪（光が毛の中を通る反射を計算）**と**異方性（毛の向きに沿って伸びるハイライト）**の髪、肌、視差の目。**主に iPhone で試験**。キャラは非商用のみ、髪の仕組みは「自分の制作に使ってよい」と書いてある（シェーダーの細かい許可条件は未確認。2026-10 調べ）。Unity 2021.2.13 以上・URP 12.1.4 以上。毛 1 本ずつの方式は画面に 1 万本以下を推奨 https://github.com/unitytechnologies/urp-defender-character-demo
- 【事実】半透明のカードは向きによって前後の並びが崩れる。HDRP は深さの前処理・後処理で直せるが URP には無い（Unity の掲示板）。URP で深さだけの前処理は `DepthOnly` の pass を足す。全部の pass で同じ所を描く（切り抜きの式をそろえる）必要がある https://discussions.unity.com/t/transparency-issue-with-hair/869540 ・https://docs.unity3d.com/6000.0/Documentation/Manual/urp/writing-shaders-urp-depth-only.html
- 【事実】Alpha to Coverage（切り抜きのふちを MSAA でなめらかにする）は URP でも使え、MSAA が有効な時だけ意味がある。URP は切り抜き＋MSAA の時に自動でオンにする https://docs.unity3d.com/2022.3/Documentation/Manual/SL-AlphaToMask.html ・https://issuetracker.unity.com/issues/18909/purple-border-appears-on-alpha-clipped-object-borders-when-building-for-quest-2
- 【推測】iPhone での定番の形は「**髪の中身は切り抜き（不透明）で描く → ふちだけ半透明で 2 回目**」か「**切り抜き＋Alpha to Coverage（MSAA 4 倍）**」。切り抜きだけの髪なら、**MSAA が入っていれば Alpha to Coverage を足すだけでふちのギザギザが減る**見込み。Ben Golus の記事（切り抜きのふちをなめらかにする方法）は今回 403 で読めなかった。

### 4.4 短髪・坊主・ひげ（推測が多い）
- 【事実】Unreal の作例：短い毛は「束を多く・三角形を少なく」して形を絵で出す（4.1）
- 【推測】「横・後ろは刈り上げ、上だけ厚い」髪は、①頭の画像に**刈り上げ部分の毛の色と生えぎわの点々を描く**（肌を透かした短い毛）②上の厚い所だけ殻 ③殻のふちに**短いカード（長さ 1〜3cm）を生えぎわに沿って 50〜150 枚**、の 3 層が軽くて自然。無精ひげ・薄いあごひげも①の頭の画像で、濃いあごひげだけ短いカードを足す。
- 【推測】殻の髪がうなじ・耳の後ろで「急に終わる」「カツラみたい」に見えるのは、殻のふちが 1 本の線で切れているため。**ふちに細いカード（後れ毛・うなじの短い毛）を数十枚**足すと「だんだん薄くなる」が出せる。

---

## 5. 体と服

- 体型：【事実】Headshot 3 は写真に合わせた体形も作る（Windows のみ）。【推測】Mac では、本人の全身写真（正面・横、望遠で離れて）を Blender の背景に置き、AI などで作った体を**肩幅・首の長さ・手足の長さ・頭の大きさの比**で合わせる。Meta の SAM 3D Body も比率を見る用に使える
- 服：【事実】Marvelous Designer → ZBrush → 低ポリに作り直し（リトポ）→ 高ポリの細部を焼き込み、が定番。**MD の布の細かさ（粒子の間隔）を下げてゲームに近い面数で書き出す**近道もある。**重なった布は焼き込みで崩れやすい**。MD は個人 月 $39／年 $280（2026-10 調べ）、Windows・macOS 14 以上、2026.1 で Mac の GPU（Metal）計算に対応 https://www.moddb.com/games/hng/news/a-brief-look-of-the-character-model-workflow ・https://polycount.com/discussion/comment/2550233 ・https://www.cgchannel.com/2026/08/clo-virtual-fashion-releases-marvelous-designer-2026-1/
- 服は実物を撮る：【事実】カプコンは服を作ってスキャン、裾に針金、黒い革は素材を変えて撮った（1 章）。【推測】本人の実物の服を Object Capture で撮るのが速くて本物らしい。白い服は光るので曇りの日に。黒い光る素材は避ける
- 一体にまとめるか：【事実】Unity の古い手引き（2017〜2018 年版）は「1 体に動く形は 1 つ、材質は 2〜3 個」。2 つに分けると描く時間が倍近くになることがある、と書いている（ポリゴン 300〜1,500 という数字は古すぎて今は当てはまらない）https://docs.unity3d.com/2018.3/Documentation/Manual/ModelingOptimizedCharacters.html
  - 【推測】iPhone で数人が同時に出るゲームなら、**体＋服＋頭は 1 つの形にまとめ、材質は 肌／服／髪（切り抜き）／目・メガネ（半透明）の 3〜4 個**が目安。頭・髪・メガネが別の SkinnedMeshRenderer になっていれば、軽くする時に 1 つにまとめる候補
- ポリゴン数・画像の目安（PS4 主役の数字）：Kratos 全身 8 万（顔 3.2 万）・画像 140 枚以上、The Order: 1886 の主役は 10 万超、DMC5 ネロ 約 19 万（画面上）、Uncharted 4 のドレイクは前作のジョエルの 2 倍以上 https://www.pushsquare.com/news/2014/02/the_order_1886_pushes_the_power_of_ps4_with_intricate_character_models ・https://www.psu.com/news/e3-2014-uncharted-4-runs-at-1080p-nathan-drake-features-double-the-polygons-of-joel/
  - 【推測】iPhone で数人の仲間＋敵多数なら、**主役 1 体 1.5〜2.5 万三角形（頭 5,000〜8,000、髪 3,000〜5,000 を含む）、画像は頭 2048・体 2048・髪 1024〜2048**。カメラが近づくムービーだけ高い版を使う手もある

---

## 6. 権利・同意（法的な助言ではない）
- 【事実】米国の声優・俳優の組合（SAG-AFTRA）の 2025 年のゲームの取り決め：デジタルの写し（レプリカ）を作る・使うには、**別の書面で、はっきりと、具体的な同意**が要る。AI の使い道ごとに説明を受けた同意。「その人だと客観的に分かる」かが基準 https://www.thewrap.com/sag-aftra-video-game-deal-details/ ・https://technologylaw.fkks.com/post/102mewu/inside-the-new-sag-aftra-interactive-media-agreement-new-standards-for-ai-and-di
  - 【推測】日本の一般の方には直接は関係ないが、「何に使うか（ゲーム本編・宣伝・応募・AI で声）」を**用途ごとに書いて同意をもらう**考え方は参考になる
- 【事実】**Meshy の利用規約**（2.9、2026-10 調べ）：Enterprise 以外の利用者の入力（上げた写真）と出力を、Meshy がサービスの学習・改善に使ってよい。有料でも学習を止める方法は規約には書いていない https://www.meshy.ai/terms-of-use
  - 【推測】**本人の顔写真は、入力を学習に使うと書いてあるサービスには上げない**（体・服だけ）。顔は手元の Mac の中だけで作るやり方（Object Capture・FaceBuilder・Blender）がこの点で安全
- 【事実】MetaHuman は AI の学習に使ってはいけない（3.2）

---

## 7. 読めなかった物・確かめられなかった物（正直に）
- GDC 2013 FOX Engine 講演の動画本体（GDC Vault）は見ていない。要約記事のみ。キーファー・サザーランドの顔スキャンの記事は見つからなかった
- Death Stranding の顔を撮った会社、TLOU2 の顔のポリゴン数、MGSV のスネークのポリゴン数は見つからなかった
- バイオ RE2・ヴィレッジの顔の作り方の CEDEC 講演は見つからなかった（DMC5 の CGWORLD 記事が一番詳しい）
- EA の英語版の記事は 1 つの URL が 404、amp 版で読めた。カメラの台数は書いていない
- Ben Golus の Alpha to Coverage の記事（Medium）は 403 で読めなかった
- MetaHuman の Mac の制限は公式ページの本文が読めず、検索の抜粋と掲示板から
- R3DS Wrap の今の価格・Mac 対応は見つからなかった
- Itz ほか 2014（色・模様の誇張）は要旨の途中まで
- KeenTools の料金ページ（/pricing）は 404。製品ページの料金を使った
- Tripo の学習利用の規約は読めていない

---

## 出典の数
WebSearch・WebFetch で約 45 件にあたり、上に URL を書いた物は 50 以上（読めなかった物は 7 章）。
