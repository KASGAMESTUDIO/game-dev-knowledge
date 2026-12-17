# 実在の人に「似せる」頭の作り方 調査（2026-10-26）

外部の調べ物のまとめ。決定事項ではない。
価格・規約は調べた時点の物。使う前に公式で確かめて。
**前日の research/RESEARCH_REAL_PERSON_CHARACTER_2026-10-25.md（以下「前の資料」）に書いたこと（スタジオ事例・研究・85mm 以上の写真・Object Capture の段・FaceBuilder/MetaHuman/Headshot の料金・ヘアカードの数など）は繰り返さない**。今回は「顔の目印は合っているのに似ない」頭（結んだ髪の頭）を作り直す時に足りなかった部分だけを書く。
書き方：【事実】＝出典に書いてあること。【推測】＝Claude の見立て。料金は 2026-10-26 に見た物（2026-10 調べ）。

---

## 先に結論（推測）

1. **似ないと言われやすい場所（おでこ・こめかみ・頭のてっぺんの幅・後頭部の上の出っ張り・頭の前後の長さ・首の太さ）は、顔の目印（mediapipe 478 点）がほとんど無い所**。目印をいくら合わせても直らない。プロはここを**スキャン（立体の計測）**で取り、写真の目印は顔の中だけに使う。
2. **「出っ歯・口が出る」は、スマホの広角で近くから撮った写真の典型的なゆがみ**（近いと鼻・口・あごが大きく前に写る）。広角写真に 3D を合わせると、口が出た頭になる。
3. **作りたい髪型の本物の写真が無く、画像 AI で直した絵どうしが食い違っている（例：約 1cm）と、頭の形の正解が決まらない**。**本人にもう 1 回だけ撮影を頼む**のが、どの道具を買うよりも効く。
4. Mac なら道具は Blender などの手持ち＋**iPhone の TrueDepth（顔認証のカメラ）で立体を取るアプリ**で足りる見込み。Windows 専用の道具（Headshot・MetaHuman の本人の顔作り・FaceGen）は使えない。

---

## 【事実】

### A. 写真のゆがみ（口・鼻が出る原因）
- 約 30cm（12 インチ）で撮った顔は、約 1.5m（5 フィート）で撮った顔より**鼻が約 30% 広く**写る（男性平均 30%、女性平均 29%、鼻先は約 7%）。顔の平均寸法から計算した模型の結果で、写真実験ではない。JAMA Facial Plastic Surgery 2018「Nasal Distortion in Short-Distance Photographs: The Selfie Effect」。近い物（鼻・おでこ・あご）ほど大きく写る。https://pmc.ncbi.nlm.nih.gov/articles/PMC5876805/ ・https://zmescience.com/science/news-science/selfies-make-hate-nose-02032018
- iPhone 16 Pro の背面カメラは、広角（標準）24mm・超広角 13mm・**5 倍望遠 120mm（画角 20°）**（35mm 換算）。前面（TrueDepth）カメラの焦点距離は公式の仕様表で見つからなかった。https://www.apple.com/nz/iphone-16-pro/specs
- 80.lv のベール像の作家は、数 m 離れて望遠で撮った写真を選び、ZBrush 側は焦点 約 105 で写真の遠近に近づけた。ZBrush のカメラは本物のカメラと違う（2.5D）ので、頭の大きさの物を置いて合わせる。https://80.lv/articles/christian-bale-s-portrait-imagined-in-3d-with-zbrush

### B. FaceBuilder（KeenTools）の使い方の注意（公式）
- **FaceBuilder は「写真にレンズのゆがみが無い」前提**。広角で近い写真は先にゆがみを取る（Nuke 版の手引き）。https://link.keentools.io/fbn-guide
- 写真ごとの焦点距離とセンサーの大きさは EXIF（写真に付く撮影情報）から自動で入る。EXIF があれば精度が高く、無いと推定になる（2.1.0 の発表）。https://link.keentools.io/210-post
- 写真は 3 枚以上（正面＋耳の見える左右）、Blender では 4〜8 枚が目安。**全部の写真の解像度をそろえる**（FAQ）。ピンははっきり見える所から、目・眉・鼻・口を丁寧に。https://keentools.io/help/faqs-and-links ・https://link.keentools.io/fbb-cc4-written-guide
- 料金・Mac 対応・MetaHuman 互換は前の資料 3.2。

### C. 似せる作家の確かめ方（掲示板・記事）
- **「正面ビューに吸い付ける」癖が最大の失敗**。モデルの頭が写真と同じ傾きのことはまず無い。写真のカメラの傾きに合わせる。https://polycount.com/discussion/236168/trying-to-improve-likeness-sculpting
- **基準の写真をぼかして**、頭全体の形・部品の位置・頭の傾きを粗い段階で先に合わせる（ゲシュタルト・目を細める試験）。同上
- 真横・真正面の平行投影（遠近なし）で作ると比率がおかしくなりやすい。Blender では写真をカメラの背景に入れ、焦点距離と角度を合わせる。数日置いて見直す。https://blenderartists.org/t/how-can-i-improve-the-character-likeness-of-my-subject-are-there-any-tips-i-can-follow/1477732

### D. スキャンして決まった形に合わせる（プロの標準）
- **Wrap（Faceform、旧 R3DS）**（2026-10 調べ）：スキャンに決まった点の並びの頭をかぶせる業界標準の道具。**Indie（年の売上 10 万ドル未満）$570 買い切り**・Professional $1,070（1 台）／$1,470（共有）、1 年の更新込み、2 年目以降は価格の 50%。学生・教員は学習用だけ無料。**公式ページに対応 OS の記載なし（Mac 対応は未確認）**。https://faceform.com/
- FaceGen Artist Pro：$130（2026-10 調べ）、写真 1 枚〜複数から顔。**Mac 版は見つからず、Windows 用の配布だけ**（Mac は CrossOver で動いたという利用者の報告のみ）。https://facegen.com/artist.htm ・https://groups.google.com/g/facegen
- MetaHuman Animator：iPhone 12 以上の Live Link Face で**動画＋深さ**を撮り、Mesh to MetaHuman が**動画 3 コマ＋深さから本人の顔（Identity）**を作る。処理は PC の GPU。https://www.metahuman.com/news/delivering-high-quality-facial-animation-in-minutes-metahuman-animator-is-now-available ・Mac で Identity が使えない件は前の資料 3.2（公式本文は未読）

### E. iPhone で顔を立体で取るアプリ
- **Heges 3D Scanner**：アプリは無料、**3D スキャンは 1 回払いのアプリ内課金**。TrueDepth（顔認証のカメラ）か LiDAR で取る。PLY・OBJ・USDZ（色付き）、STL・GLB（色なし）で書き出し。**iPhone 13 以降の TrueDepth は古い機種より少し精度が落ちる**と本人たちが書いている。今の値段は未確認（初期の記事では €3.49）。https://apps.apple.com/app/id1382310112 ・https://www.sir-apfelot.de/heges-21953/
- 研究のまとめ（2024）：スマホの顔スキャン（Bellus3D・Heges・Capture・Scandy Pro・Scaniverse など）は、多くの研究で「医療で使える程度」。**1mm 未満の研究もあるが、場所によって 3mm を超える**誤差。深さの取りにくい所（前歯の辺りなど）が弱い。結果はアプリ・機種・撮り方で変わる。https://pmc.ncbi.nlm.nih.gov/articles/PMC11654360
- Bellus3D はサービス終了（2022 年末までに停止、データ削除）。https://instituteofdigitaldentistry.com/news/say-goodbye-to-the-bellus3d-dental-facial-scanner-app/
- Polycam（2026-10 調べ）：無料（1 つの形に写真 150 枚まで）／**Basic 年 $150 か月 $30**（300 枚、7 日の無料体験）。料金ページに TrueDepth の顔スキャンの記載なし（写真と LiDAR）。https://poly.cam/pricing
- Scaniverse：無料・端末の中で処理。顔・人の撮影についての記載は見つからず、撮影 180 秒を超えると処理が失敗しうる。https://apps.apple.com/us/app/scaniverse-lidar-3d-scanner/id1541433223
- Capture（Standard Cyborg）は 2024 年の研究で TrueDepth の顔スキャンに使われたが、今の名前・値段は確認できず。https://pmc.ncbi.nlm.nih.gov/articles/PMC11654360

### F. 髪の下の頭の形・結んだ髪
- 頭の形を取る時は**水泳帽・ヘアネット・ウィッグ用キャップで髪を押さえる**のが普通。髪型と帽子によって**耳の辺り・首・頭のてっぺん**のデータが欠けたり間違ったりする。https://ira.lib.polyu.edu.hk/handle/10397/105137
- 光で取るスキャンは「押さえた髪の層」を含んだ外側を取る。帽子と写真測量で頭皮の形を推定した研究は MRI との差が平均 4.27mm。https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12303396/

### G. 髪（前の資料 4 章に足すこと）
- Fiberbake（Blender、ヘアカードの画像と毛の作り、2026-10 調べ）：1 人 $39.99、5 人まで $149.99。https://superhivemarket.com/products/fiberbake-hair-cards/ratings
- 前の資料の「Hair cards from curves」（無料）・Fiber Shop（価格不明）はそのまま。Fiber Shop の今の価格は今回も見つからなかった。

---

## 【推測】よくある「似ない」の見立て

| 言われた事 | ありそうな原因 |
|---|---|
| 出っ歯・口が出る | 写真の中に**広角で近い写真**が混ざり、そこに合わせた（A）。または FaceBuilder の焦点距離が EXIF と違う値（固定値のまま）|
| おでこ・こめかみ・てっぺんが狭い・後頭部の上の出っ張り・頭の前後の長さ | 髪をおろした写真では**頭の形が髪に隠れて見えない**。作りたい髪型の正解が AI の絵しか無いと、絵どうしが食い違う。目印も無い所 |
| 首の太さ | 髪が首の横を隠している・広角で近いと首が細く写る（顔だけ大きく写る） |
| あご | 広角だとあご先が前に大きく写る。横顔の写真が真横（90°）でないと前後の位置がずれる |
| 横の後れ毛が無い | 形の問題ではなく髪の作り。殻だけで、顔の前に垂れる毛のカードが無い |

研究（前の資料 2.1）どおり、知り合いが「似ていない」と言う時は、形のほかに**眉・生えぎわ・肌の色ムラ**も効く。形を直す前に毎回確認する。

---

## おすすめの手順（1 つずつ確かめながら）

### ① 手元の写真を調べる（無料）
1. 写真の EXIF（撮影情報）から、どのカメラ（前面・背面広角・望遠）で何 cm くらいから撮ったかを一覧にする
2. **広角で近い写真を形合わせから外す**（色を貼るのには使ってよい）
3. 今の頭を、各写真と同じ焦点距離のカメラで撮って 50% 重ね・ぼかし・左右反転・横顔の輪郭の 4 枚にする → ずれを数字（mm）で書く
- これだけで「口が出る」の原因が写真のゆがみかどうか分かる

### ② 本人に撮影をもう 1 回だけ頼む（アプリは要課金の可能性）
撮る人はもう 1 人いた方がよい。番号付きの紙にして渡す。
1. **本番の髪型で、写真**：iPhone の背面カメラで「3×」か「5×」（無ければ 2×）、**2m くらい離れて**。正面・左右 45°・左右 真横 90°・後ろ・後ろ斜め・上から（脚立か階段から）・あご下から。無表情・口を閉じる。肩まで入れる（首の太さ用）
2. **同じ髪型で、4K 動画で周りを 1 周**（撮る人が回る。本人は動かない）＝ Object Capture 用
3. **水泳帽かウィッグ用キャップで髪を押さえて**、正面と真横と後ろの写真（頭の形の正解）。帽子は 100 円ショップ〜数百円
4. **TrueDepth の顔スキャン**：Heges（3D スキャンは 1 回払いのアプリ内課金・値段は App Store で確認）で、帽子をかぶった頭と、本番の髪型の頭の 2 回。OBJ か PLY で送ってもらう。本人の iPhone が Face ID の機種なら、撮る人が iPhone を持って頭の周りを回る
5. 曇りの日の日陰か窓の光が直接当たらない部屋、灰色の紙を 1 枚写す（前の資料 8 章）
- 同意：撮影の目的と、使うアプリ（Heges は端末の中で処理）を本人に説明する。顔写真をクラウドの生成 AI に上げるかは、本人の同意とサービスの規約を確かめてから（前の資料 6 章）

### ③ 頭の形を「スキャンから」作る（無料）
1. 帽子の写真＋帽子のスキャン → **頭蓋の形（てっぺん・後頭部・前後の長さ・こめかみ）**
2. 本番の髪型の写真から Object Capture（写真なので `full`）→ **髪の外形・首**
3. FaceBuilder で作った頭を、スキャンに**かぶせる**（Blender の Shrinkwrap と、顔の中だけ目印で合わせる）。目印は**顔の中だけ**、頭の外形・首はスキャンに従う
4. 口・あごは**望遠の正面と真横**で確認（広角の写真は使わない）
- Wrap（$570 買い切り（2026-10 調べ）、Mac 対応未確認）は、Blender のかぶせで足りない時の候補

### ④ 似ているかの確認（無料）
写真と同じ焦点距離のカメラで、①の 4 枚＋**回転動画と同じ角度の 1 周（ターンテーブル）**を作る。ゲームの光と白い光の 2 つ。数字のずれが 2mm 以内になってから人に見せる。

### ⑤ 髪（無料〜要課金）
1. 髪の殻は、②の本物の写真の輪郭から作る（画像 AI の絵は使わない）
2. **顔の横に垂れる後れ毛**は、写真から毛先を切り出した画像を貼った**細いカード 10〜30 枚**（無料の Hair cards from curves で曲線→カード）
3. もっと楽にしたければ Fiberbake（$39.99（2026-10 調べ）、**要購入**）

### ⑥ 写真から頭を作るサービス（KeenFace など）は、②の写真が届いた後に比べる用に使う

---

## 読めなかった・確かめられなかった物
- KeenTools の FaceBuilder for Blender の手引き（Medium）は 403。Nuke 版の手引きと FAQ で代用
- Heges の今の値段、Wrap の Mac 対応、Capture アプリの今の状態、iPhone の前面カメラの焦点距離は公式で見つからず
- Polycam・Scaniverse が TrueDepth の顔スキャンに対応するかは公式に記載なし（対応しないと見るのが安全）
- MetaHuman の Mac の制限は前の資料と同じく公式本文は未読
