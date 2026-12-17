# バットの3連続の振り：撮った動きの入手先 調べ直し（2026-10-29）

外部の調べ物のまとめ。決定事項ではない。価格・規約は調べた時点（2026-10）の物。使う前に公式で確かめて。

調べた日：2026-10-29。10/23 の調べ（research/RESEARCH_MELEE_MOCAP_2026-10-23.md）の続き。**10/23 に書いた物は繰り返さない**（新しく見つかった物・値段や更新日の確かめ直し・足りなかった所だけ）。
買っていない・登録していない・ダウンロードしていない。

記号：
- **【事実】** 公式ページ（Unity Asset Store の商品ページ、販売元・サービスの公式ページ、Unity 公式の説明書）で、この日に確かめたこと。出典 URL 付き
- **【未確認】** 公式に書いていない、読めなかった、第三者のサイトにしか無いこと
- **【推測】** Claude の考え。確かめていない

言葉：
- 撮った動き（mocap）＝人が実際に動いて撮った物。手付け＝アニメーターが1コマずつ作った物
- Humanoid＝Unity の「人型の骨」の共通の形。自分のキャラにそのまま付け替えられる形
- Root Motion＝体ごと前へ進む量が入っている物。その場版（In-place）＝進まない物
- IK＝「手をここに置け」と目標を決めると、ひじ・肩の曲がりを計算で合わせる仕組み

値段の注意：Asset Store の値段は、この日に商品ページの中のデータで見た USD（ページには「税込み」と出る物がある）。一覧の画面では $19.98 などと少しずれて出る物があった。買う時はその時の表示を見る。

---

## 1. 結論：両手で振るバットに一番良さそうな3つ

前提の【事実】：今回も「**金属バットを両手で振る、撮った動きの集まり**」は Unity 向けには見つからなかった。バット専用の物は「手付け」か「一人称（腕だけ）」か「女性キャラ用で作り方不明」だった（下の 2-3）。なので、**重い物を両手で振る撮った動き**から選ぶ。

| 順位 | 名前（販売元） | 値段 | 推す理由 | 気になる所 |
|---|---|---|---|---|
| 1 | **Mocap - Axe Combat Animations**（Soft Kitty Studio） | **$19.99** | 【事実】撮った動き（"motion-captured"）、「重さ・勢い・振り切り（follow-through）を大事にした」と販売元が明記。**連続攻撃5つ＋ため攻撃**、全部 Unity の Humanoid、Unity 6（6000.3.12）で提出、2026-04-24 公開。【事実】販売元が「体格の違う人型（太め・誇張した体型）にも合わせる仕組み（Weapon Helper）付き」と書いている。安く「撮った動きに替えたら良くなるか」を試せる | 【未確認】斧を片手で持つか両手か（動画で確かめる）。評価はまだ無い |
| 2 | **Giant Hammer animations（Motion Cast#18 Vol.2）**（Motion Cast） | **$25** | 【事実】スタントの女性が**専用に作った大きな段ボールのハンマーを実際に持って**撮った。「本物の重さと動きの速さの釣り合いを取った」と明記。打撃25＋移動20、Root Motion あり・なし両方 | 【未確認】Humanoid の記載なし。【推測】大きいハンマーなのでバットより遅く重すぎる振りがある。2024-10 版・Unity 2021.3 で提出 |
| 3 | **Classic 3D Survival Horror animations（Motion Cast#11 Vol.1）**（Motion Cast） | **$140** | 【事実】960個すべて撮った動き（手で直しあり）。その中に**「iron bar（鉄の棒）」の動きが101個**。武器の重さの種類がバット・鉄パイプに一番近い。【事実】多くの動きに「元気・少し疲れ・へとへと」の3通りがある | 高い。【事実】2024-09 のレビューに「撮ったまま売っている、最初と最後のコマで飛ぶ」という厳しい声。2026-02 に 2.0.1 へ更新し「批判を受けて直した」と販売元。【未確認】Humanoid の記載なし、鉄の棒を両手で持つか |

次点：**Spear And Halberd Animset（Kubold）$49.99**（10/23 の1位候補）。【事実】176個の撮った動き、「大剣・大斧にも合う」と明記、値段は 10/23 と同じ、更新は 2020-05-26（Unity 2017.4.30）のまま。長い武器の構えなのでバットには少し遠い【推測】。

**買う前に無料で試せる物（大事）**：めり込み（3 の問題）が起きるかは、自分のキャラに付けてみないと分からない【推測】。下の無料の物で、まず「自分のキャラ＋撮った（または作った）両手の振り」で腕が胴に入らないかを先に試すと、お金を払う前に分かる。
- Human Melee Animations FREE（Kevin Iglesias、無料）https://assetstore.unity.com/packages/3d/animations/human-melee-animations-free-165785
- RPG_Animations_Pack_FREE（DoubleL、無料）https://assetstore.unity.com/packages/3d/animations/rpg-animations-pack-free-288783 （【事実】販売元が「買う前に無料版で自分のキャラに合うか確かめて」と書いている）
- 【未確認】どちらも撮った動きかは書いていない（【推測】手付け）。手ざわりの比べには使えないが、**体格の問題の試し**には使える。

---

## 2. 一覧表（今回新しく見た物・確かめ直した物）

### 2-1. 両手の重い武器・鈍器（撮った動き）

| 名前 | 販売元 | 値段 | 動きの数 | 撮った／手付け | Humanoid | Root Motion／その場 | 最終更新・対応 Unity | 見本動画（公式ページに埋め込み） |
|---|---|---|---|---|---|---|---|---|
| Mocap - Axe Combat Animations | Soft Kitty Studio | $19.99 | 【事実】待機・構え、連続攻撃 #1〜#5（互いにつながる）、技4（斧を投げる・受ける含む）、ため攻撃（始め→ため→放つ） | 【事実】撮った（"Motion-captured"） | 【事実】全部 Mecanim Humanoid | 【未確認】 | 【事実】v1.0・2026-04-24・Unity 6000.3.12 | https://www.youtube.com/watch?v=Ed6zRRByJFA |
| Giant Hammer animations (Motion Cast#18 Vol.2) | Motion Cast | $25 | 【事実】打撃25（うち4つは持ち方2通り）＋歩き・走り・横移動など20、計45 | 【事実】撮った。段ボールの大ハンマーを持って撮影、手で直しあり、30fps | 【未確認】 | 【事実】root あり・なし両方 | 【事実】2024-10-14・Unity 2021.3.11 | https://www.youtube.com/watch?v=tohcrrr5hrI ／ https://www.youtube.com/watch?v=ypadFWw0JMI |
| Classic 3D Survival Horror animations (Motion Cast#11 Vol.1) | Motion Cast | $140 | 【事実】960個。武器別に 鉄の棒101・ナイフ12・素手151・銃類など。打つ・被弾・押しのけてとどめ・倒れた相手へのとどめ・死亡など | 【事実】撮った（複数の方式、30fps、手で直し）。指の動きは一部だけ | 【未確認】 | 【未確認】（歩き等にループ版あり） | 【事実】v2.0.1・2026-02-19・Unity 2021.3.9/2021.3.11 | https://www.youtube.com/watch?v=4Gt4A2y9Apg ほか（https://youtu.be/6uM3RuM4hKg ／ E7CxQx79Ghc ／ QFSFaqZJzwM） |
| ANIMSET: 2 HANDED MELEE WEAPON | PROTOFACTOR | $19.99 | 【事実】118個（うち48が Root Motion 版）：待機・歩き・走り・しゃがみ・攻撃・被弾・死亡 | 【事実】"humanoid motion capture animations" | 【事実】humanoid と明記 | 【事実】Root Motion 版48・その場70（販売元サイト） | 【事実】v1.642・2026-07-06・**Unity 6000.5.1、URP のみ**（Built-in・HDRP は不可） | 公式ページに動画なし。WebGL の見本：https://protofactor.biz//UltimateAnimationCollectionPlayer.html |
| Heavy Weapons MoCap Collection | Morro Motion | $40 | 【事実】2H Sword MoCap 1・2 と Halberd のまとめ | 【事実】motion capture | 【事実】二足の人型。全部に T ポーズ入り（付け替え用） | 【未確認】 | 【事実】2015-10-19 | https://www.youtube.com/watch?v=7c_5MGiM-Bw ／ rw_6wK8j_QI ／ EwkTydupSYs |
| Boss Mocap Animations Vol.1 | Yummy Games | $19.99 | 【事実】64個。**片手**の武器（メイス等）のボス用 | 【事実】撮った | 【事実】humanoid と明記 | 【事実】その場27・Root Motion 37 | 【事実】2025-07-11・Unity 2021.3.45 | https://www.youtube.com/watch?v=OdnIwqP1zI4 |
| MC Longsword Vol.1 | MoCap Central | $89.99 | 【事実】180個以上、初心者の剣士（3連続攻撃・被弾など） | 【事実】撮った | 【事実】Unity Humanoid 対応 | 【事実】一部は両方 | 【事実】v1.2.1・2026-04-09・Unity 2022.3〜6、URP 必須 | https://www.youtube.com/watch?v=Zj3OdCSJhKQ |
| Spear And Halberd Animset（確かめ直し） | Kubold | $49.99 | 【事実】176個 | 【事実】mocap | 【未確認】 | 【未確認】 | 【事実】v1.0・2020-05-26・Unity 2017.4.30（10/23 と同じ） | https://www.youtube.com/watch?v=-VfzVMIWW7U ／ sR4LfIPj10I |

### 2-2. 両手の重い武器（手付け・または作り方が書いていない）— 参考

| 名前 | 販売元 | 値段 | 内容 | 作り方 | 更新・Unity | 見本動画 |
|---|---|---|---|---|---|---|
| Hammer Animation Pack | Studio9CG | $49.99 | 【事実】835個。連続攻撃・ため・とどめ・8方向移動など | 【事実】**手付け**（"Handcrafted 60FPS"） | 【事実】2026-09-11・Unity 6000.0.77 | https://www.youtube.com/watch?v=MJH7Cii0lbQ |
| Mace Animation Set | Nephilite Studios | $44.99 | 【事実】218個、片手・**両手**・二刀の攻撃（弱・ため・走り・転がり・跳び）、受けなど | 【未確認】 | 【事実】2025-10-21・Unity 2022.3.18、Humanoid | https://www.youtube.com/watch?v=QArb97igMmc |
| RPG_Animations - Two Hand Base | DoubleL | $40 | 【事実】両手武器の基本、連続攻撃につなげられる | 【事実】販売元が「自分で作った」（【推測】手付け） | 【事実】v1.10・2026-08-09・Unity 6000.0.32、Humanoid、Root Motion とその場 | https://www.youtube.com/watch?v=3T3t8bbSDCU |
| Greatsword Anims | RamsterZ | $39.99 | 【事実】87個（攻撃20・受け9・回避5・とどめ5など） | 【未確認】 | 【事実】2023-07-13・Unity 2020.3/2022.3 | https://www.youtube.com/watch?v=WWEd231YhGE |
| Human Melee Animations（確かめ直し） | Kevin Iglesias | $23 | 10/23 と同じ | 【未確認】（公式に書いていない） | 【事実】v2.1・2026-06-19・Unity 6000.0.59（10/23 と同じ） | — |

### 2-3. バット「専用」として見つかった物（どれも今回の目的には合わない）

| 名前 | 場所・販売元 | 値段 | 内容 | 合わない理由 |
|---|---|---|---|---|
| Baseball Bat Animations for Unreal Engine (One-Handed & Two-Handed) | Fab・HandMade | ￥4,733〜￥9,468（個人／会社の2段） | 【事実】その場108＋Root Motion 108、片手・両手、2連・3連、被弾、肩にかつぐ歩き。2026-08-15 公開・2026-10-14 更新。見本 https://youtu.be/qX-NjlVlIw8 | 【事実】**手付け**（"hand-crafted (keyframed)… No motion capture data"）。【事実】形式は **Unreal Engine の物だけ**（FBX ではない）→ Unity へは Unreal で書き出し直しが要る【推測】 |
| Bat Psycho Girl Animations | Unity Asset Store・Wolff's Studio | $14.99 | 【事実】212個、バット攻撃＋相手のやられ、背後からのとどめ、倒れた相手へのとどめ。Root Motion とその場。2026-04-20・Unity 6000.1.17。見本 https://www.youtube.com/watch?v=yu_kGXC09rM | 【事実】**女性キャラ用**、「狂ったような遊び心のある」動き。【未確認】撮ったか手付けか |
| Baseball Bat Animation | Unity Asset Store・Gamma_Studios | $15 | 【事実】26個。2026-06-08 | 【事実】**一人称（腕だけ）**の動き→三人称の全身には使えない |
| Survival Melee Animations and Weapons Pack 2 | Fab・DeadPixelLabs | ￥3,155 | 【事実】つるはし・消防斧・**バット**の両手の動き。一人称向け（三人称でも見られると記載）。2026-07-06 更新 | 【事実】形式は Unreal Engine だけ。【未確認】撮ったか |
| Brutal Zombie Slayer Animation Pack（追加で確認した分） | Unity Asset Store・Raisecreation | $24.20（税込）／ページのデータでは $22 | 【事実】プレイヤーとゾンビの2人組のとどめ・もがき59個（バット4＝Smash／SmashLying／Overhead／HighKnee、斧4、ナイフ4など）。2026-10-11・Unity 6000.4.7、評価なし。見本 https://youtu.be/S9dR9gK8Eoo 。【事実】キーの説明に「A custom skeleton rig」「Pelvis Bone Root_motion」 | **連続攻撃が無い**→とどめの動きの候補。販売元が「骨や体格が違うと調整が要る」と記載。【未確認】撮ったか・Humanoid か。【事実（追加の確認）】同社の別商品のページに「All animations are created in Autodesk Maya」＝同社は手付けの会社 |
| Raisecreation の他の物（追加で確認した分） | 同上（https://assetstore.unity.com/ja-JP/publishers/101248） | 各 $10〜$24（税抜き表示） | 約40個の動き集。Healing $10・Knockdown & Get-Up $10・Stagger & Injured Reaction $10・Heavy Weapon Takedown（大斧・大剣・ウォーハンマー）$24 | バットの連続攻撃は無い。手付け |
| Basic Character Animations FREE（追加で確認した分） | Burak Uzun | 無料 | 歩き・走り・しゃがみ・泳ぎ・ジャンプだけ（2026-10-12） | 攻撃が無い |
| Baseball Core Motions - Pitcher, Catcher, Hitter, etc | Unity Asset Store・POLYGONCRAFT | $59 | 【事実】35個の**撮った動き**、全部 Humanoid。投げる・捕る・打つ・守る。v2.1・2023-07-18・Unity 2019.4.14。見本 https://www.youtube.com/watch?v=KVCHhacKe4c | 【未確認】打撃が何個か（ページに数が無い）。【推測】野球のスイングは「ボールを打つ形」で、ゾンビを叩く連続攻撃とは違う。参考程度 |

### 2-4. 販売元ごとの「バット・鈍器」の有無

- **MoCap Online**：【事実】自社サイトの商品34件を全部見た。近接の武器は**無料の剣（T.C. Sword）と Ninja（素手）だけ**、バット・こん棒・斧は無い。https://mocaponline.com/products.json
- **Kubold**：【事実】新しい物は無い。Spear And Halberd は 10/23 と同じ。
- **RamsterZ**：【事実】Greatsword Anims、Melee Weapon Stealth Finishers、Female Clown（10/23）など。バットの連続攻撃の撮った物は見つからなかった。
- **Kevin Iglesias**：新しい物は Dwarf Melee Animations FREE（無料）。撮ったか手付けかは公式に書いていない。
- **ActorCore（Reallusion）**：【事実】"bat" で検索して0件。「Weapon Combat」の分類に20パック（剣と盾・ライフル・ピストル・魔法・"Iconic Hero Motions"〔剣・刃物・槍・斧・素手〕$149 など）。バット・こん棒の物は無い。https://actorcore.reallusion.com/3d-motion?themetag=Weapon%20Combat
- **Rokoko の動き集**：【事実】無料の「戦い・武器の動き10個」があるが、中身の名前・使用許諾はページに書いていない（登録が要る）。【未確認】バットがあるか。
- **Movin**：【未確認】動き集の店は見つからなかった（【推測】撮影機材の会社で、動き集は売っていない）。
- **Fab の Unreal 向け撮った動き**：Hammer Actions（nikoff、撮った動き10個、2026-03）など。【事実】Unreal 向けで値段は読めなかった。見本 https://youtu.be/pXlOlpUMsQU

### 2-5. 使用許諾（売るゲームに使えるか）

- **Unity Asset Store**：【事実】上の Asset Store の物は全部「Standard Unity Asset Store EULA」、1社・個人向け（Single Entity）と複数社向け（Multi Entity）を選ぶ形（例：PROTOFACTOR・Kubold・Kevin Iglesias のページで確認）。【推測】ゲームに入れて売るのは可、動きのファイルそのものを配るのは不可（標準の形）。
- **Fab**：【事実】Fab 標準ライセンスの要約に「商業的な使用」「プロジェクトに組み込んで商用として配布」「**Unreal Engine に限定されず、互換性のあるツールで使える**」「単体での転売・再配布は不可」「個人・会社の2段は権利の中身が同じ」。【事実】個人の段は「過去12か月のデジタルコンテンツの収入が10万ドル以下」の人だけ。最終更新 2024-10-01。https://www.fab.com/eula
- **MoCap Online**：10/23 と同じ（売上100万ドル・利用者100万人まで）。

---

## 3. Mixamo と同じ失敗（腕が胴にめり込む）は避けられるか

### 3-1. 答え（短く）
**完全には避けられない。でも「左手を柄に付けたまま、右手は動きのまま」にする作り方と、買う前の無料の試しで、かなり減らせる**【推測】。
理由：Unity の Humanoid の付け替えは「骨の回り方」を写す仕組みで、胴の厚さはそもそも考えに入っていない（下の【事実】）。なので、細い体で撮った動きを胴の厚いキャラに付けると、腕が胴に入ることは、どの動き集でも起こりうる。

### 3-2. Unity 公式に書いてあること【事実】
- Humanoid の付け替え（Retargeting）は「同じ動きを骨の組み直しなしで別の人型に付ける」仕組み。条件は Humanoid と、**T の字の姿勢**で作った Avatar。「元のキャラと同じ部品を付け、値を調整する必要があるかもしれない」とだけ書いてあり、体格の差の扱いは書いていない。https://docs.unity.com/en-us/engine/current/manual/animation-section/animation-mecanim/avatar-creationand-setup/retargeting
- Humanoid は Translate DoF を切っていると「**回り方だけ**で骨を動かす」。https://docs.unity3d.com/6000.4/Documentation/Manual/MuscleDefinitions.html
- IK は Humanoid だけで使える。Animator の層の歯車から **IK Pass** を入れると `OnAnimatorIK` が呼ばれ、`SetIKPositionWeight`／`SetIKPosition` で手を目標へ置ける。説明書の例は「持つ物に空の目印を付け、手が物に触れて、**突き抜けない**位置に置く」。https://docs.unity.com/en-us/engine/current/manual/animation-section/animation-mecanim/avatar-creationand-setup/inverse-kinematics
- IK の目標は、手足の目標の位置と向きで、出発点は「**動きから得た今の位置と向き**」。https://docs.unity3d.com/6000.4/Documentation/ScriptReference/Animator.GetIKPosition.html
- Animation Rigging の **Two Bone IK** は「根元（肩）・中（ひじ）・先（手）」の3つと目標を決め、先が目標へ届くように根元と中を曲げる。**Hint（ひじの向きの目印）**を付けると曲がる向きを決められる。https://docs.unity3d.com/Packages/com.unity.animation.rigging@1.3/manual/constraints/TwoBoneIKConstraint.html
- 読み込みの設定（Animation の欄）は Mirror・Loop Pose・Root の Bake Into Pose・Mask などで、**体格差を直す項目は無い**。https://docs.unity3d.com/6000.4/Documentation/Manual/class-AnimationClip.html

### 3-3. 公式ではない情報【未確認】
- Unity の掲示板（2015-02、投稿者の名前は匿名表示、Unity の社員か不明）：「Humanoid の動きは足首と手首の位置・向きを IK の目標として持っている。体の比率が違いすぎると見た目が悪くなる」。https://discussions.unity.com/t/one-rig-many-bodies/567040

### 3-4. 試作での考え【推測】
- ある試作の Mixamo の試しでは、左手を柄に付ける処理を止めても絵は変わらなかった＝**手の位置ではなく、肩〜ひじの通り道が胴に入っている**可能性。手だけの IK では直らず、**ひじの向き（Hint）**や、手の目標そのものを胴の外へずらすことが要る。
- 対策の順番の案：
  1. **動き集に T ポーズのファイルが付いている物**を選び、それで Avatar を作る（Morro Motion は「全部に T ポーズ入り」、DoubleL は「Avatar は T ポーズで」と明記【事実】）。「基準の姿勢のずれ」を防げる。
  2. 右手（振る手）は動きのまま、左手は柄に IK で付ける。
  3. それでも胴に入る時は、Two Bone IK の Hint でひじを外へ出すか、肩の筋肉の範囲（Avatar の Muscle 設定）を見る。
- **動き集側の対策**：Soft Kitty の斧は「体格の違う人型に合わせる仕組み付き」と書いているが【事実】、中身は「武器を持つ位置の管理」（WeaponHelper.cs）で、腕の通り道を直す物かは【未確認】。**IK のカーブ付き**と明記した動き集は今回見つからなかった【事実】。
- 結局は**買う前に無料の両手の動きで自分のキャラに付けて試す**のが一番確か【推測】（1 の「無料で試せる物」）。

---

## 4. 動画から動きを作るサービス（ほうきを振る自分の動画から作る案）

| サービス | 無料枠 | 有料の一番安い段 | 売るゲームに使えるか（公式） | 書き出し | 出典 |
|---|---|---|---|---|---|
| **DeepMotion Animate 3D** | 【事実】Freemium：月25クレジット（1クレジット＝1秒）、1本20秒まで。FAQ では「月60秒」とも書いてあり食い違い | 【事実】Starter $9/月（年払い）・月180クレジット・1本20秒・30fps。Innovator $17/月で60fps | 【事実】**無料は「個人・非商用」**。料金表の「Commercial License」は Starter 以上に印。「ライセンスの中身は使った段で決まる」 | 【事実】FBX・BVH・GLB・MP4。手の追跡は1秒あたり＋0.5 | https://www.deepmotion.com/pricing-animate3d |
| **QuickMagic** | 【事実】50コイン、1本30秒（30fps）、FBX のみ、15日保存 | 【事実】Basic $14.9/月（年払いなら $11.9/月）・200・1本60秒 | 【事実】**無料は商用「含まれない」**、Basic 以上は「含まれる」。利用規約は「商用は段による」「生成物が著作権の対象になる保証はない」（日付の記載なし） | 【事実】FBX・BVH・Mixamo 形式・UE など。Unity は対応ツールの一覧にあるが専用の書き出しは【未確認】 | https://www.quickmagic.ai/Pricing ／ https://docs.quickmagic.ai/docs/agreement.html |
| **Rokoko Vision（Rokoko Create）** | 【事実】Starter 無料：月30秒、FBX のみ | 【事実】Basic $12/月（年払い $10/月）・月600秒、BVH も（ページ内で食い違いあり） | 【事実】利用規約 2.0.1（2026-07-16）：「ユーザーのコンテンツ（アニメーション含む）の所有権は主張しない」「権利はユーザーが持つ」。ただし Rokoko に**使う権利（永久・世界・無償）を渡す**条項と、匿名化して第三者に使わせる条項あり。【未確認】Vision で作った動きが「ユーザーのコンテンツ」に入ると明記はない・無料の段の商用可否は書いていない | 【事実】FBX。HIK・Mixamo の骨で Unity でも使えると FAQ。**指は今は非対応** | https://www.rokoko.com/pricing ／ https://www.rokoko.com/products/vision ／ https://www.rokoko.com/studio-term-of-use |
| **Move AI（Move One、スマホ1台）** | 【事実】1回だけ30クレジット（期限なし） | 【事実】Starter $18/月・60クレジット（1クレジット＝1人1秒） | 【事実】Move One のアプリの契約：出力の権利は Move AI が持ち、ユーザーに「世界・無償・譲渡や再許諾もできる」利用の許可を渡す。【未確認】段ごとの商用可否（公式の料金説明ページが 404。第三者サイトは「Personal は非商用」と書くが確かめられず） | 【未確認】（公式で読めず） | https://docs.move.ai/knowledge/move-one-pricing ／ https://www.move.ai/move-one-app-eula |

この案についての【推測】：
- 動画からの動きも「骨の回り方」で出てくるので、**胴の厚いキャラに付けた時のめり込みの問題は同じように起きる**。
- 速い振りは動画がぶれて、手首・ひじが飛びやすい。安い段は30fps・1本20〜30秒まで。
- ほうきの「重さ」は出ないので、振り切りの勢いは演じ方次第。誰かが上手に振る必要がある。
- 売るゲームに使うなら、どれも**有料の段**で作る（DeepMotion・QuickMagic は無料は非商用と明記）。
- 試すなら DeepMotion Starter（$9/月・年払い。【未確認】月払いの値段）か QuickMagic Basic（$14.9/月）が安い。ただし試作では、文字から作る AI の動き（Choreographer）のバットが2回とも不合格だった。動画から作る方式は別物だが、AI で骨の動きを推し量る点は同じなので、**撮った動き集より後の案**にする。

---

## 5. 確認できなかったこと

- Soft Kitty の斧が**片手か両手か**（ページに書いていない。動画で確かめる）
- Motion Cast の2つ（大ハンマー・サバイバルホラー）が **Humanoid か**、鉄の棒を両手で持つか
- Bat Psycho Girl、Mace Animation Set、Greatsword Anims、Human Melee が撮った動きか手付けか
- Baseball Core Motions の打撃の数
- Rokoko Vision で作った動きを売るゲームに使ってよいと明記した文（規約に「所有権は主張しない」はあるが、Vision の出力と無料の段への言及は無い）
- Move AI の段ごとの商用可否と書き出しの形式
- DeepMotion の月払いの値段
- Fab の Unreal 向けの物（Hammer Actions など）の値段
- 見本動画の中身の質（見た目の良し悪しは人の目で判断）
- Asset Store の検索は "bat"・"melee mocap"・"two handed"・"club"・"axe mocap"・"hammer" でだけ行った。見落としはありうる

---

## 6. 出典 URL（すべて 2026-10-29 に確認）

Unity Asset Store
- Mocap - Axe Combat Animations：https://assetstore.unity.com/packages/3d/animations/mocap-axe-combat-animations-375822
- Giant Hammer animations (Motion Cast#18 Vol.2)：https://assetstore.unity.com/packages/slug/297883
- Classic 3D Survival Horror animations (Motion Cast#11 Vol.1)：https://assetstore.unity.com/packages/slug/233558
- ANIMSET: 2 HANDED MELEE WEAPON：https://assetstore.unity.com/packages/3d/animations/animset-2-handed-melee-weapon-197400 ／ 販売元 https://protofactor.biz/product/animset-2-handed-melee-weapon/
- Heavy Weapons MoCap Collection：https://assetstore.unity.com/packages/slug/46704
- Boss Mocap Animations Vol.1：https://assetstore.unity.com/packages/slug/325149
- MC Longsword Vol.1：https://assetstore.unity.com/packages/slug/337190
- Spear And Halberd Animset：https://assetstore.unity.com/packages/3d/animations/spear-and-halberd-animset-168429
- Human Melee Animations：https://assetstore.unity.com/packages/3d/animations/melee-warrior-animations-151650
- Hammer Animation Pack：https://assetstore.unity.com/packages/slug/399282
- Mace Animation Set：https://assetstore.unity.com/packages/slug/328461
- RPG_Animations - Two Hand Base：https://assetstore.unity.com/packages/slug/309179
- Greatsword Anims：https://assetstore.unity.com/packages/slug/255817
- Bat Psycho Girl Animations：https://assetstore.unity.com/packages/slug/369568
- Baseball Bat Animation：https://assetstore.unity.com/packages/3d/animations/baseball-bat-animation-382594
- Brutal Zombie Slayer Animation Pack：https://assetstore.unity.com/packages/3d/animations/brutal-zombie-slayer-animation-pack-416310
- Baseball Core Motions：https://assetstore.unity.com/packages/slug/105087
- 検索画面（"bat" など）：https://assetstore.unity.com/ja-JP/listing?f-ec_category=3d+%3E+animations&q=bat

Fab
- Baseball Bat Animations for Unreal Engine：https://www.fab.com/listings/4b116d9d-ae14-462a-aba5-e20c96982366
- Survival Melee Animations and Weapons Pack 2：https://www.fab.com/listings/2650b3f5-662e-4b7b-b036-0e0bbcb8a679
- Fab 標準ライセンス：https://www.fab.com/eula
- Hammer Actions（Epic の掲示板の紹介）：https://forums.unrealengine.com/t/nikoff-hammer-actions-mocap-animation-pack/2706485

販売元
- MoCap Online 商品一覧：https://mocaponline.com/products.json
- Kubold：https://www.kubold.com/store
- ActorCore Weapon Combat：https://actorcore.reallusion.com/3d-motion?themetag=Weapon%20Combat
- Rokoko 無料の武器の動き：https://rokoko.com/resources/motion-library-10-free-fight-and-weapon-animations

Unity 公式の説明書
- 付け替え：https://docs.unity.com/en-us/engine/current/manual/animation-section/animation-mecanim/avatar-creationand-setup/retargeting
- IK：https://docs.unity.com/en-us/engine/current/manual/animation-section/animation-mecanim/avatar-creationand-setup/inverse-kinematics
- GetIKPosition：https://docs.unity3d.com/6000.4/Documentation/ScriptReference/Animator.GetIKPosition.html
- 筋肉の設定：https://docs.unity3d.com/6000.4/Documentation/Manual/MuscleDefinitions.html
- 読み込みの設定：https://docs.unity3d.com/6000.4/Documentation/Manual/class-AnimationClip.html
- Two Bone IK：https://docs.unity3d.com/Packages/com.unity.animation.rigging@1.3/manual/constraints/TwoBoneIKConstraint.html
- 掲示板（公式ではない）：https://discussions.unity.com/t/one-rig-many-bodies/567040

動画から動きを作るサービス
- DeepMotion：https://www.deepmotion.com/pricing-animate3d
- QuickMagic：https://www.quickmagic.ai/Pricing ／ https://docs.quickmagic.ai/docs/agreement.html
- Rokoko：https://www.rokoko.com/pricing ／ https://www.rokoko.com/products/vision ／ https://www.rokoko.com/studio-term-of-use
- Move AI：https://docs.move.ai/knowledge/move-one-pricing ／ https://www.move.ai/move-one-app-eula

---

## 追記（2026-11-12）：1 位の候補「Mocap - Axe Combat Animations」は片手の斧に見える
- 【事実】公式ページ（11/12）：$21.99（税込の表示。検索の一覧は $19.98）、v1.0・2026-04-24・Unity 6000.3.12・12.2MB。
- 【見たこと】見本の動画（https://www.youtube.com/watch?v=Ed6zRRByJFA 、24 秒）を 1.2 秒おきにコマで見た：斧を右手 1 本で振っている（10.0・11.2 秒で右手だけで振りかぶり、21.8・23.0 秒で左手が空いている）。両手で握っているコマは見つからなかった。小さいコマなので、細かい握りは見えていない。
- 【推測】両手持ちのバットには合わない見込み。1 位から外し、両手の物（PROTOFACTOR の 2 HANDED MELEE WEAPON、Motion Cast の Giant Hammer）を先に確かめる。
