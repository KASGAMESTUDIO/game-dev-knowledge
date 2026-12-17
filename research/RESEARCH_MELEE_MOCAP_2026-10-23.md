# 近接攻撃の「振り」を撮った動きに替える候補調べ（2026-10-23）

外部の調べ物のまとめ。決定事項ではない。価格・規約は調べた時点（2026-10）の物。使う前に公式で確かめて。

調べた日：2026-10-23。値段はすべてこの日に公式ページで見た USD（税込み表示のことがある）。買っていない・ログインしていない。

記号の意味：
- **【事実】** 公式ページ（Unity Asset Store の商品ページ・販売元のサイト）に書いてあったこと
- **【未確認】** 公式ページに書いていない、または読めなかったこと
- **【推測】** Claude の考え。確かめていない

言葉の言い換え：
- モーションキャプチャー（mocap）＝人が実際に動いて撮った動き。手付け（キーフレーム）＝アニメーターが1コマずつ作った動き
- Humanoid（ヒューマノイド）＝Unity の「人型の骨」の共通形式。これなら自分のキャラにそのまま付け替えられる
- Root Motion（ルートモーション）＝動きの中に「体ごと前へ進む量」が入っているもの。In-place＝その場で動くもの

---

## 1. 結論（推奨3つ）

**大事な発見**：Unity Asset Store と主な販売元を探した範囲では、**「金属バットを両手で振る」専用の、撮った動きの集まりは見つからなかった**。バットを振る専用の物はあるが、手付けか（Fab の野球バット集・Female Clown）、野球の打撃用（BaseBall Actions）だった。なので、バットは「両手の重い武器（大剣・長柄の武器）の撮った動き」で代用する形になる。

| 順位 | 名前 | 値段（10/23） | 理由 |
|---|---|---|---|
| 1 | **Mixamo（無料）の「Two Hand Club Combo」「Heavy Weapon Swing」「Pro Melee Axe Pack」など** | 無料 | Mixamo から取るだけで試せる。両手のこん棒の連続攻撃、方向別の被弾（前後左右）、ボクシングの打撃・被弾が揃う。お金を払う前に「撮った動きに替えると良くなるか」を見て決められる |
| 2 | **Spear And Halberd Animset（Kubold）** | $49.99 | 両手の長い武器の**撮った動き176個**（販売元の記載）。販売元が「大剣・大斧にも合う」と書いている。点滴スタンド・槍にほぼそのまま、バットにも代用候補。Kubold は販売元のサイトに「mocap の動き集」と明記 |
| 3 | **Fighting Animset Pro（Kubold）** | $80 | 素手の**撮った動き230個以上**（パンチ・キック・被弾・ノックアウト・起き上がり・ガード・回避）。素手で戦うキャラの連続パンチ・蹴り・強い一撃をまとめて揃えられる。ただし 2016年から更新なし |

安く試したい時の別案：**2H Sword MoCap 01（Morro Motion）$15**。両手剣の撮った動き23個。古い（2018年）が値段が安く、バットの「重い両手の振り」を試すには一番安い。

【推測】iPhone で重くなるか：動きの数が増えても、実際に読み込むのは使う動きだけなので、どれを選んでもほぼ変わらない。重さの差は「何個入れるか」より「何個 Animator に登録するか」で決まる。
【推測】JU の Animator への組み込み：どれも Humanoid なので、JU の「Two hand attack 1〜4」の中身（動きのファイル）を差し替える形で入る。JU は自分でキャラを動かすので、**その場で動く版（In-place）**を使うか、Root Motion を切って使うのが安全。Mixamo は「In Place」にチェックして取れる。

---

## 2. 一覧表（Unity Asset Store・販売元サイト）

### 2-1. 両手の武器（バット・点滴スタンド・槍に使えそうな物）

| 名前 | 販売元 | 値段（10/23） | 動きの数・種類 | Humanoid | Root Motion | 撮った／手付け | 最終更新・対応Unity | プレビュー動画 |
|---|---|---|---|---|---|---|---|---|
| Spear And Halberd Animset | Kubold | $49.99 | 【事実】176個。槍・ハルバード・薙刀・棒、大剣・大斧にも合う。左足前／右足前の2つの構え。操作の仕組み（コード）は入っていない | 【未確認】（ページに書いていない。Kubold の他の商品は Humanoid と明記） | 【未確認】 | 【事実】mocap と明記 | 【事実】v1.0・2020-05-26・Unity 2017.4.30 で提出 | https://www.youtube.com/watch?v=-VfzVMIWW7U ／ https://www.youtube.com/watch?v=sR4LfIPj10I |
| 2H Sword MoCap 01 | Morro Motion | $15 | 【事実】両手剣の攻撃23個。T-pose入り | 【事実】二足の人型用（"bipedal humanoid"） | 【未確認】 | 【事実】motion capture と明記 | 【事実】v1.04・2018-04-23・Unity 2017.3.0 | https://www.youtube.com/watch?v=7c_5MGiM-Bw |
| Spear MoCap 01 | Morro Motion | $10 | 【事実】両手で槍を持つ動き18個 | 【事実】二足の人型用 | 【未確認】 | 【事実】motion capture と明記 | 【事実】v1.04・2018-04-13・Unity 2017.3.0 | https://www.youtube.com/watch?v=2sJnH2UVblI |
| Spear MocapAnimPack | RIB Studio | $49.99 | 【事実】170個＋向きの補正32個。槍の構え2種・見回り・近接・拾う・つなぎ・被弾・死亡・回避など | 【未確認】 | 【未確認】 | 【事実】mocap で撮影と明記 | 【事実】v1.0・2022-10-12・Unity 2021.2.7 | https://www.youtube.com/watch?v=Cj5KoBSWf2E ／ https://www.youtube.com/watch?v=aeaFNrwJC9Y |
| Human Melee Animations（旧名 Melee Warrior Animations） | Kevin Iglesias | $23 | 【事実】合計310ファイル。片手（剣・こん棒等）攻撃5、両手攻撃4、長柄攻撃4、被弾2、死亡6、受け流し、パンチ3、キック2、移動一式。男女版あり | 【事実】Humanoid | 【事実】移動系は Root Motion とその場の両方 | 【未確認】（書いていない。【推測】手付け） | 【事実】v2.1・2026-06-19・Unity 6000.0.59、Built-in/URP/HDRP | https://www.youtube.com/watch?v=yVVvo1iNrYU |
| 2Handed Hammer AnimSet | wemakethegame | $69.99 | 【事実】81個以上。攻撃9・**連続攻撃12**・被弾9・ダウン6・回避など | 【事実】Humanoid版あり | 【事実】Root Motion とその場の両方 | 【事実】**手付け**（"Dynamic Keyframe animation"） | 【事実】v1.13・2024-10-24・Unity 2020.3/2022.3 | https://www.youtube.com/watch?v=9XMyRKXDhe4 |
| Massive GreatSword AnimSet | wemakethegame | $69.99 | 【事実】80個以上。攻撃13・連続攻撃13・被弾4・ダウン2など | 【事実】Humanoid版あり | 【事実】両方 | 【事実】**手付け** | 【事実】v1.03・2024-11-27・Unity 2020.3/2022.3 | https://www.youtube.com/watch?v=w2M3Gu3NlMQ |
| RPG Character Mecanim Animation Pack | Explosive | $119.99 | 【事実】1437個。片手（剣・メイス・槍等）・両手（斧・剣・槍・杖等）・素手。方向別の被弾あり | 【事実】Humanoid | 【事実】Root Motion 使用 | 【未確認】（"professional animations" とだけ） | 【事実】v7.2.2・2026-01-20・Unity 2022.3/6000.0/6000.3 | https://www.youtube.com/watch?v=3uCGkeJHhJY |
| Female Clown | RamsterZ | $19.99 | 【事実】85個（攻撃9・よろめき4・死亡2・移動21など）。**バットを振る前提**で作られ、ハンマー等にも使える | 【未確認】 | 【未確認】 | 【未確認】（販売元ページは「熟練アニメーターの手作り」と紹介されていると検索結果にあり。公式で未確認。【推測】手付け） | 【事実】v1.0・2024-09-26・Unity 2022.3.4 | https://www.youtube.com/watch?v=0UYxFxgVmNc |
| Longsword Animset Pro | Kubold | 販売停止 | 【事実】mocap 205個だが、**Asset Store から取り下げ済み（deprecated）**で買えない | — | — | 【事実】mocap | 2019-11-28 | — |

### 2-2. 片手の武器（警棒）

| 名前 | 販売元 | 値段（10/23） | 動きの数・種類 | Humanoid | Root Motion | 撮った／手付け | 最終更新・対応Unity | プレビュー動画 |
|---|---|---|---|---|---|---|---|---|
| 1H Weapons MoCap 01 | Morro Motion | $15 | 【事実】片手武器の攻撃22個。T-pose入り | 【事実】二足の人型用 | 【未確認】 | 【事実】motion capture と明記 | 【事実】v1.04・2016-10-18・Unity 4.5〜5.3 | https://www.youtube.com/watch?v=tox4fzdjaDU |
| Human Melee Animations | Kevin Iglesias | $23 | 上の表と同じ（片手攻撃 右5・左5） | 【事実】Humanoid | 一部 | 【未確認】 | 上と同じ | 上と同じ |
| 警棒専用の動き集 | — | — | 【事実】検索した範囲では**見つからなかった**（警棒の「形」だけの商品はある） | — | — | — | — | — |

### 2-3. 素手（連続パンチ・蹴り・強い一撃）

| 名前 | 販売元 | 値段（10/23） | 動きの数・種類 | Humanoid | Root Motion | 撮った／手付け | 最終更新・対応Unity | プレビュー動画 |
|---|---|---|---|---|---|---|---|---|
| Fighting Animset Pro | Kubold | $80 | 【事実】230個以上。立ち・しゃがみ移動、パンチ、**キック**、必殺技、**被弾**、ノックアウト、起き上がり、ガード、回避、ジャンプ。「攻撃をつないで連続攻撃を作れる」 | 【事実】Humanoid | 【未確認】 | 【事実】mocap と明記 | 【事実】v1.0・2016-06-14・Unity 5.3.4 | https://www.youtube.com/watch?v=b35iYNGwWns |
| PUNCH PRO（Asset Store版） | MoCap Online | $69.99 | 【事実】145個。ジャブ・クロス・フック・アッパー（強打・空振り版あり）、**全方向からの被弾**、ガード、回避、KO | 【事実】Humanoid | 【事実】その場が基本、Root Motion も選べる | 【事実】販売元サイトで「Vicon スタジオで俳優が演技」と明記 | 【事実】V2.0・2020-05-07・Unity 2017.4.36 | 公式ページに動画リンクあり（Asset Store 上は埋め込みなし） |
| Punch Pro（MoCap Online 自社サイト・Unity版） | MoCap Online | **$44.99（通常 $89.99 のセール中）** | 【事実】上と同じ145個 | 【事実】Humanoid | 【事実】同上 | 【事実】同上 | 【事実】V-2.0 | https://mocaponline.com/products/punch |
| Ninja Pro（自社サイト・Unity版） | MoCap Online | **$69.99（通常 $139.99）** | 【事実】177個（388ファイル）。キック高中低、ジャブ・フック・バックハンド、ダウンからの起き上がり、転がり等 | 【未確認】（Unity版の記載は一般的な説明のみ） | 【事実】全部 Root Motion とその場の両方 | 【事実】mocap と明記 | 【事実】ページ更新 2026-10-23 | https://mocaponline.com/products/ninja |
| Punch Perfect: Fighting MoCap Animations | New Game Studio | $39.95 | 【事実】123個。ボクシングの足さばき16・パンチ10・パンチ＋踏み込み80・頭の回避8・被弾6 | 【事実】人型ならどれでも可と記載 | 【未確認】 | 【事実】mocap（経験のある選手を撮影）と明記 | 【事実】v1.1.0・2026-09-07・Unity 2022.3〜、Unity 6.4 で確認済みと記載 | https://www.youtube.com/watch?v=-wLFTN3i-gk |
| AA Boxing Additional Motion Animations | activeanimation | $69.99 | 【事実】121個。ボクシングの被弾（頭・胸・上半身、左右別）・よろめきが多い | 【事実】Humanoid | 【未確認】 | 【事実】motion capture と明記 | 【事実】v1.0・2023-09-20・Unity 2022.3.7 | https://www.youtube.com/watch?v=ZhCvr9EMeUc |
| Fighting MoCap 01 | Morro Motion | $15 | 【事実】格闘23個 | 【事実】二足の人型用 | 【未確認】 | 【事実】motion capture と明記 | 【事実】2016-10-17・Unity 4.5/5.0 | https://www.youtube.com/watch?v=I5viKIKJxEg |
| Melee Combat Strikes（itch.io） | Rapa Motion | $39.99〜 | 【事実】116個。ジャブ・フック・強いフック・アッパー・前蹴り・横蹴り・回転攻撃・スーパーマンパンチ・被弾 | 【未確認】（Mixamo・Unity の骨に合うと記載、Unity Humanoid とは書いていない） | 【未確認】 | 【事実】mocap と明記 | 【未確認】 | https://rapamotion.itch.io/meleestrikes |
| Heavy Fighter Mecanim Animation Pack | Explosive | $34.99 | 【事実】65個 | 【事実】Humanoid | その場版あり | 【未確認】 | 【事実】v2.4・2025-05-07・Unity 2022.3/6000.0 | https://www.youtube.com/watch?v=UARUHR75njQ |
| MuayThai AnimSet | wemakethegame | $59.99 | 【事実】91個以上。連続攻撃11など | 【事実】Humanoid版 | 【事実】両方 | 【事実】**手付け** | 【事実】v1.03・2024-11-27 | https://www.youtube.com/watch?v=G-B_87VSqzw |

### 2-4. バット「専用」として見つかった物（参考・撮った動きではない）

| 名前 | 場所 | 内容 | 撮った／手付け |
|---|---|---|---|
| 野球バットの近接戦闘集（Fab） | Fab（Unreal 向け） | 【検索結果の要約】片手・両手、その場108個＋Root Motion 108個、2連・3連攻撃。UE4 の骨 | 販売元の記載で**手付け**（検索結果の要約。Fab のページは読み込めず、値段・販売元は未確認） |
| Female Clown | Unity Asset Store | 上の表 2-1 参照 | 【推測】手付け |
| BaseBall Actions | Unity Asset Store（$25） | 【事実】野球の打撃・守備28個。戦闘用ではない | 【未確認】 |
| 3D Animation Action game | Unity Asset Store（$20） | 【事実】バット等の形入り、攻撃5・連続攻撃。2016年・Unity 5.0 | 【未確認】 |

### ライセンス（使ってよい範囲）の要点（2026-10 調べ）

- **Unity Asset Store の物**：【事実】Asset Store の標準の利用規約（Standard Unity Asset Store EULA）で、「Single Entity（1つの会社・個人）」と「Multi Entity」が選べる（Kevin Iglesias・Kubold のページで確認）。【未確認】他の商品のページでは規約の種類を個別には読めていない。【推測】Asset Store で売っている物はゲームに入れて売ってよいが、動きのファイルそのものを配るのは不可、という標準の形。
- **MoCap Online の自社サイト**：【事実】標準の商用ライセンスは「売上100万ドル・利用者100万人まで、名前の表示は不要」（無料の剣パックのページに記載）。それを超える時は拡張ライセンスが必要。Asset Store 版を買えばこの上限ではなく Asset Store の規約になる【推測】。
- **Mixamo**：【事実（検索結果に出た Adobe の FAQ の要約）】動きは商用・ゲームに使用料なしで使える。Adobe ID（無料）が必要。Adobe のページ本体は今回読み込めなかった（403）。

---

## 3. Mixamo（無料）で使えそうな動き

Mixamo の公開カタログ（ログイン無しで見られる検索の仕組み）で数えた。【事実】名前と数はそこで確認。【未確認】撮った動きか手付けか（Adobe のページで確認できなかった。【推測】大半は撮った動き）。

**パック（まとめ取り）で関係あるもの**
- **Pro Melee Axe Pack**（47個）：Standing Melee Attack Downward／Horizontal／Backhand／360 High・Low、**Standing Melee Combo Attack Ver.1〜3**、Standing Block、**Standing React Large From Left／Right／Gut** など。両手で振る重い武器に近い
- **Great Sword Pack**（52個）：Great Sword Slash／Attack／High Spin Attack／Jump Attack／Impact（被弾）など
- **Sword and Shield Pack**（49個）、**Pro Sword and Shield Pack**（51個）、Lite 版（17個）
- **Capoeira Pack**（39個）：蹴り技が多い

**単品の動きで目を引くもの**
- バット・こん棒：**Two Hand Club Combo**、**One Hand Club Combo**、**Heavy Weapon Swing**、Bash、Smash、Baseball Hit／Strike（野球の打撃）
- 片手剣：One Hand Sword Combo、Stable Sword Inward／Outward Slash
- 素手：Punch Combo、Combo Punch、Quad Punch、Jab Cross、Body Jab Cross、Hook、Uppercut、Elbow Punch、Mma Kick、Flying Knee Punch Combo、Hurricane Kick ほか（"boxing" で117件、"kick" で115件）
- **方向別の被弾**：Standing React Small／Large From Front／Back／Left／Right、Hit To Body、Medium／Big Hit To Head、Receive Uppercut To The Face など（"hit reaction" で47件）
- 槍・警棒：専用の動きはほぼ無い（"spear" は Bayonet Stab くらい、"baton" は2件のみで無関係）

---

## 4. 確認できなかったこと

- **金属バット専用の撮った動き集は見つからなかった**（Unity Asset Store・MoCap Online・MoCap Central・Kubold を確認）。
- Unity Asset Store の検索画面は機械では読めず、商品ページを1つずつ見た。見落としがあり得る。
- Kubold の Spear And Halberd と Fighting Animset Pro が Unity 6 でそのまま読み込めるか（提出は 2017／2016年版）。【推測】中身は FBX なので読み込めるはず。
- Kevin Iglesias、Explosive、RamsterZ、Female Clown が撮った動きか手付けか。
- Mixamo の動きが撮った動きかどうか（Adobe のページが読めなかった）。
- Fab の野球バット集の値段・販売元（ページが読めなかった）。
- 各パックの「方向別の被弾」が何方向あるか（明記されていた物だけ表に書いた）。
- 動画の中身の質（見た目の良し悪しは人の目で判断する）。

---

## 5. 出典URL（すべて 2026-10-23 に確認）

Unity Asset Store 商品ページ
- Spear And Halberd Animset：https://assetstore.unity.com/packages/3d/animations/spear-and-halberd-animset-168429
- Fighting Animset Pro：https://assetstore.unity.com/packages/3d/animations/fighting-animset-pro-64666
- Longsword Animset Pro（取り下げ済み）：https://assetstore.unity.com/packages/3d/animations/longsword-animset-pro-92239
- 2H Sword MoCap 01：https://assetstore.unity.com/packages/3d/animations/2h-sword-mocap-01-28605
- 1H Weapons MoCap 01：https://assetstore.unity.com/packages/3d/animations/1h-weapons-mocap-01-28551
- Spear MoCap 01：https://assetstore.unity.com/packages/3d/animations/spear-mocap-01-28609
- Fighting MoCap 01：https://assetstore.unity.com/packages/3d/animations/fighting-mocap-01-30573
- Spear MocapAnimPack：https://assetstore.unity.com/packages/3d/animations/spear-mocapanimpack-234022
- Human Melee Animations：https://assetstore.unity.com/packages/3d/animations/melee-warrior-animations-151650
- 2Handed Hammer AnimSet：https://assetstore.unity.com/packages/3d/animations/2handed-hammer-animset-154725
- Massive GreatSword AnimSet：https://assetstore.unity.com/packages/3d/animations/massive-greatsword-animset-251438
- RPG Character Mecanim Animation Pack：https://assetstore.unity.com/packages/3d/animations/rpg-character-mecanim-animation-pack-63772
- Heavy Fighter Mecanim Animation Pack：https://assetstore.unity.com/packages/3d/animations/heavy-fighter-mecanim-animation-pack-23665
- Female Clown：https://assetstore.unity.com/packages/3d/animations/female-clown-287065
- BaseBall Actions：https://assetstore.unity.com/packages/3d/animations/baseball-actions-228381
- 3D Animation Action game：https://assetstore.unity.com/packages/3d/animations/3d-animation-action-game-71626
- PUNCH PRO（MoCap Online）：https://assetstore.unity.com/packages/3d/animations/punch-pro-mocap-animation-pack-46996
- Punch Perfect: Fighting MoCap Animations：https://assetstore.unity.com/packages/3d/animations/punch-perfect-fighting-mocap-animations-313584
- AA Boxing Additional Motion Animations：https://assetstore.unity.com/packages/3d/animations/aa-boxing-additional-motion-animations-package-265195
- MuayThai AnimSet：https://assetstore.unity.com/packages/3d/animations/muaythai-animset-262994

販売元のサイト
- Kubold（「mocap の動き集」と明記）：https://www.kubold.com/store
- Kubold（Sword Animset Pro 等の取り下げの説明）：https://www.kubold.com
- MoCap Online Punch：https://mocaponline.com/products/punch
- MoCap Online Ninja：https://mocaponline.com/products/ninja
- MoCap Online 無料の剣パック（ライセンス上限の記載）：https://mocaponline.com/products/tc-sword
- MoCap Central（剣・生活動作のみで近接の鈍器は無し）：https://mocapcentral.com
- Rapa Motion Melee Combat Strikes：https://rapamotion.itch.io/meleestrikes

Mixamo
- 公開カタログ（検索の仕組み、ログイン不要）：https://www.mixamo.com/api/v1/products?type=MotionPack
- Adobe Mixamo FAQ（今回は 403 で本文を読めず、検索結果の要約のみ）：https://helpx.adobe.com/creative-cloud/faq/mixamo-faq.html

参考（読み込めなかった）
- Fab 野球バット近接集：https://www.fab.com/listings/4b116d9d-ae14-462a-aba5-e20c96982366
