# 敵の種類の作り分け・ボス戦・ゴア（損傷表現）・エフェクトの調査（2026-10-25）

- 外部の調べ物のまとめ（Claude が調べた）。決定事項ではない
- 価格・規約は調べた時点の物。使う前に公式で確かめて
- 表記：**【事実】**＝出典で確かめた事／**【未確認】**＝読めなかった・裏が取れなかった事／**【推測】**＝Claude の考え
- 出典の強さ：［一次］＝開発者本人の講演資料・公式／［報道］＝メディアの記事・インタビュー／［個人］＝フォーラム・ファンの測定
- 近接・ヒットストップ・被弾リアクション・カメラシェイク・巨大キャラの動き、ボスの旋回・攻撃選択・フェーズの実装、爆発・煙・破片・デカールの素材とモバイルの上限は、ここでは深く書かない（別の調べ物の範囲）。ゾンビの肌・目・血の見た目は `research/RESEARCH_ZOMBIFY_2026-10-23.md` を見る

---

## 先に結論

1. **敵は「役割」で作り分け、役割は「音」で先に知らせる**。L4D は特殊感染者を「拘束（スモーカー・ハンター）／範囲（ブーマー）／ボス（タンク）／避けて通る障害（ウィッチ）」に分け、出す前に鳴き声で知らせる。Valve の講演資料では「山の後 3〜5 秒は全力、その後 30〜45 秒は最小限の敵」という緩急の数字が出ている。
2. **ボスは「遊びのルールを1つ変える」と記憶に残る**。MGS3 ザ・エンドは「狙撃戦＝探す遊び」、サイコ・マンティスは「コントローラーを2Pに挿し替える」。RE2 のタイラントは「倒せない・足音が隣の部屋から聞こえる・音楽が変わる」で圧をかける。
3. **ゴアは iPhone では「傷の数を絞って、穴を開けて中に肉の部品を入れる」が現実的**。L4D2 は楕円の範囲を消して傷の部品をはめる方式で、**同時に2か所まで**・旧方式の 13% のメモリで済ませた（一次資料）。Dead Island 2 の FLESH（皮・脂肪・筋肉・骨の層を削る）は iPhone には重すぎる。
4. **日本（CERO）では「切り口の黒塗り」が今の線引き**。2026年の『バイオ レクイエム』日本版は頭部欠損まで通ったが、断面と中身は黒塗り（2026-10 調べ）。ゴアをどこまで入れるかは、作品の方針と出すストアの区分を先に決めてから。
5. **エフェクトは Particle System（Shuriken）で作る**。VFX Graph はモバイルと URP では今も「プレビュー」扱い。マズルフラッシュは 1〜2 フレームしか映らないので、4〜8 枚の絵をランダムに出すだけで足りる。

---

## 1. 敵の種類の作り分け

### 1-1. Left 4 Dead（Valve）：役割と緩急の数字
- 【事実・一次】Valve の Michael Booth の講演資料「The AI Systems of Left 4 Dead」（2009）を読めた（PDF の文字を取り出して確認）（[Valve PDF](https://steamcdn-a.akamaihd.net/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)）
  - 敵は「普通の感染者の群れ／特殊感染者（Special）／ボス感染者（Boss）」の3段
  - **緊張度（Survivor Intensity）**：プレイヤーごとの数値。受けたダメージに比例して上がり、ダウン・崖から落とされる・近くで敵が死ぬ（近いほど大きく）でも上がる。時間で 0 へ下がるが、**敵と戦っている間は下げない**
  - 緩急は4段：**Build Up**（山の線を越えるまで敵を全部出す）→ **Sustain Peak**（山を越えてから **3〜5 秒** は全部出し続ける）→ **Peak Fade**（今の戦いを終わらせる間、最小限）→ **Relax**（**30〜45 秒** か、次の安全部屋へ十分進むまで最小限）→ Build Up に戻る
  - 4人のうち**一番高い緊張度**を見て決める
  - 特殊感染者は「1体ずつばらばらの間隔」で、**プレイヤーから見えない場所**に出す。**スモーカーはプレイヤーより高い場所**を選ぶ
  - **群れの 75% は後ろから**出す（前にはうろつく敵と特殊・ボスがいるので）。ブーマーのゲロを浴びた人の近くにも出す
  - 「敵の配置を固定すると覚えられて、協力が崩れて競争になる」＝ランダム配置の理由
- 【事実・一次の写し】L4D2 の設定ファイル（ディレクター用スクリプト）には、特殊感染者の同時上限（MaxSpecials）・種類ごとの上限（SmokerLimit など）・特殊の再出現間隔（SpecialRespawnInterval）・群れの最大間隔（MobSpawnMaxTime。難易度で 180〜240 秒前後）などの「つまみ」がある（[Valve Developer Wiki](https://developer.valvesoftware.com/wiki/L4D2_Director_Scripts)）。**ページ本体はロボット対策で読めず、検索結果の要約だけ**。既定値の一覧は【未確認】
- 【事実・個人】タンクの体力：Easy 3000／Normal 4000／Advanced・Expert 8000（[Steam のMOD更新履歴](https://steamcommunity.com/sharedfiles/filedetails/changelog/2280431319?p=2)）。対戦モードは通常の 1.5 倍という書き込みあり（未確認）
- 【事実・報道/個人】特殊感染者は**出る前に鳴き声が鳴る**ので、姿が見えなくても「何が来るか」分かる。ブーマーは湿った咳。タンクが出ると専用の音楽と重い足音（[Prima Games のタンク解説](https://primagames.com/eguides/left-4-dead-eguide/essentials/the-infected/the-tank)、[TechRaptor](https://techraptor.net/content/10-years-of-left-4-dead)）。ファンWiki は有料の壁で読めなかった
- 【推測】役割の分け方（L4D2 まで含めて）：
  | 役割 | L4D の例 | 何をさせるゲームか |
  |---|---|---|
  | 拘束（1人を捕まえる） | スモーカー・ハンター・ジョッキー・チャージャー | 仲間が助けに行く＝協力を強制 |
  | 範囲（場所を悪くする） | ブーマー（群れを呼ぶ）・スピッター（酸の床） | 立ち位置を動かす |
  | ボス（全員で止める） | タンク | 火力を集中・逃げながら撃つ |
  | 避けて通る | ウィッチ（起こさなければ無害） | 静かに歩く・明かりを消す |

### 1-2. The Last of Us：感染の段階＝見た目と音で強さが分かる
- 【事実・報道】段階が進むほど強く、見た目も変わる：ランナー（人に近い・速い・群れ）→ ストーカー（暗がりで待ち伏せ）→ クリッカー（目が見えず音で探す・カチカチ音）→ ブローター（菌が鎧になる・胞子の袋を投げる）。湿った所ではシャンブラー（[Nerdist](https://nerdist.com/article/the-last-of-us-zombies-explained-cordyceps-fungus-hbo-naughty-dog/?r_page=2)、[PlayStation 公式コスプレガイド PDF](https://secure.cdn.us.playstation.com/the-last-of-us-part-i/cosplay-guides/the-last-of-us-part-i-cosplay-guide-infected.pdf)）。段階の日数は資料によって違う
- 【事実・報道】クリッカーのカチカチ音は声優 Misty Lee と音響リードの Phil Kovats が**声で演じたもの**。収録中に偶然出た音を監督が気に入った（[The Mary Sue（Polygon の引用）](https://themarysue.com/?p=664807)）
- 【推測】「段階が進む＝見た目が人から離れる＝強い」を1目で読ませる作り

### 1-3. RE2 のタイラント（Mr.X）：倒せない追跡者
- 【事実・報道】ディレクター門井一憲氏ら（[ファミ通](https://www.famitsu.com/news/201812/05168299.html)）：
  - 近くにいる圧のため**足音をあえて聞かせる**。聞こえる範囲は基本**隣の部屋**、階が違っても聞こえることがある。足音がしてドアを開けるといない、も狙い
  - 近づくと**音楽が変わる**
  - 署内を歩き回って探す。安全だと思われているメインホールにも出る
  - 一般ゾンビは「走らせたら負け」として走らせない。怯まず近づき、何度も起き上がる。弾は意図的にギリギリ
- 【事実・報道】見失うと適当な道順で歩き、音を聞くか遠くに見つけると追う。しばらく見つからないと感覚が鋭くなる（[PC Gamer の門井氏インタビュー（検索要約）](https://www.pcgamer.com/uk/resident-evil-2s-director-talks-mr-xs-ai-scary-footsteps-and-the-dmx-mod/)。本文は読めず）

### 1-4. Dead Space：切る場所が決まっている体
- 【事実・報道】「戦略的な部位切断」は最初から中心のアイデア。**スラッシャーの腕が頭の上まで伸びているのは、切る機会を作るため**。敵ごとに「どこを切るか」がパズル（Ben Wanat、[GameRevolution](https://www.gamerevolution.com/originals/443251-dead-space-creative-director-necromorph-design)）
  - 床を這うリーパーは低くて横長の的、壁を伝う小型ラーカー、大型のブルート。人の面影を残すと「自分もこうなる」怖さが出る
  - 通気ダクトは敵の逃げ道・出入り口として AI の仕組みにも使った
- 【事実・報道】Schofield 氏：「通った後に手足と破片の山が残る」。血・音・切断そのものの怖さに時間をかけた（[Engadget 2008](https://www.engadget.com/2008-06-24-scared-stiff-why-should-we-care-about-dead-space.html)）
- 【事実・報道】リメイク（2023）は「皮をはがす（peeling）」仕組みで、切らない武器にも手応えを出した（[EA 公式](https://www.ea.com/seed/news/inside-dead-space-2-new-necromorph-nightmare)、検索要約）

### 1-5. Days Gone・Dying Light・Helldivers 2：数と時間帯
- 【事実・報道】Days Gone は「1体ずつ強い」でなく**数**で個性を出した。大群は 50〜500 体、生き残りはその場に残る。墓地跡に約100体・道路に約300体の例。昼は洞窟で寝ていて音で起きる。爆発する樽・狭い通路で分けて削る（[PlayStation Blog](https://blog.playstation.com/?p=210452)、[VideoGamer](https://www.videogamer.com/days-gone-hordes-can-total-up-to-500-freakers/)）
- 【事実・報道】Dying Light（最新作 The Beast）：夜は真っ暗で懐中電灯は数メートル。夜は狩る側から狩られる側になる（ボラタイル）。恐怖は「数を出す」より**敵のいない時間と不気味な音**で作る。出す時と数を意図して決めている（[Xbox Wire 2025](https://news.xbox.com/en-us/2025/07/18/dying-light-the-beast-interview/)）
- 【事実・報道】Helldivers 2：重装甲の敵（チャージャー・バイルタイタン）は「火力を吸って、対戦車武器を持たせる」役。**同時に出すぎて逃げ回るだけになった（endless kiting）**ので、出現率を下げ、**同時に重なる山を散らし**、代わりに**雑魚（chaff）を増やして大型を支える**形にした（[PCGamesN](https://www.pcgamesn.com/helldivers-2/heavy-spawn-changes)、[TechRadar](https://www.techradar.com/gaming/consoles-pc/the-latest-helldivers-2-patch-reduces-the-spawn-rate-of-chargers-and-bile-titans-on-higher-difficulties)）

### 1-6. モンスターハンター：役割が先、見た目が後
- 【事実・報道】藤岡要氏：まず「このモンスターの役目」（最初の1体・操作を教える・物語）を決め、次に見た目と動き。ゲーム側と絵の側を何度も往復する。住む場所との関係から形を作る。動きはほぼ手付け、水族館や動物園で観察（[GameBanshee](https://www.gamebanshee.com/k4ak6)、[Nintendo Life](https://nintendolife.com/news/2015/02/monster_hunter_4_ultimate_director_discusses_monster_design_and_animation)）
- 【事実・報道】驚き・激怒・疲れなどの**感情を見せることが、次の動きの手がかり**になる（同上）

### 1-7. まとめ：作り分けのコツ【推測】
- **役割1つ＝音1つ＝シルエット1つ**。見えなくても音で、遠くからでも形で分かるようにする（L4D・クリッカー・タイラント）
- **体の形が攻略を教える**（Dead Space の長い腕）。弱点は「大きく・目立つ・光る」所に置く
- **同時に出す強い敵は少なく、雑魚で支える**（Helldivers の失敗と修正）。L4D の Relax（30〜45秒）のような「何も来ない時間」も作る

---

## 2. ボス戦の設計

### 2-1. MGS：遊びのルールを変えるボス
- 【事実・報道/百科】**ザ・エンド**（MGS3）：森で狙撃してくる老スナイパー。サーマルゴーグル・指向性マイクで探す、オウムが飛ぶのが手がかり、背後から近づく、迷彩を奪う、など倒し方が多い。**戦闘前に車椅子の彼を撃てば戦わずに済む**、**現実の1週間待つと老衰で死ぬ**（[Wikipedia](https://en.wikipedia.org/wiki/The_End_(Metal_Gear))）。Naughty Dog のデザイナーが「一番仕組みが豊かなボス戦」と評した、と Game Developer の記事。力比べでなく**知恵比べ**にすると緊張が増す（[Game Developer](https://gamedeveloper.com/design/7-memorable-boss-fights-that-every-developer-should-study)）。小島監督は本当は2週間かける狙撃戦を考えていた（[Tom's Guide FR](https://www.tomsguide.fr/metal-gear-solid-3-hideo-kojima-voulait-faire-durer-ce-combat-2-semaines-dans-la-vraie-vie/)）
- 【事実・百科】**サイコ・マンティス**（MGS1）：コントローラーを床に置かせて振動させる、メモリーカードの他のコナミ作品を読む、画面が消えたように見せる。**コントローラーを2Pに挿し替えると心が読めなくなる**。映画『フューリー』（1978）から着想、「心を空にする」を表す手段として考えた（[Wikipedia](https://en.wikipedia.org/wiki/Psycho_Mantis)）
- 【推測】共通点は「**そのボスの間だけ、いつもと違う操作・見方をさせる**」こと。iPhone なら「画面を傾ける」「振動」「端末の時計」「マイク」なども使えなくはないが、4人協力では全員が同じ体験をする工夫が要る

### 2-2. RE のボス：倒せない圧と、倒せる山場
- 【事実・報道】1-3 のタイラント参照。足音（隣の部屋まで）・音楽の変化・安全地帯への侵入
- 【事実・報道】Mr.X は殴られると長い動きで止まるので、角に誘ってすり抜ける遊びになる（[GamingBolt（検索要約）](https://gamingbolt.com/resident-evil-2s-mr-x-is-excellent-but-nothing-beats-alien-isolations-xenomorph)）

### 2-3. 予兆（テレグラフ）の秒数
- 【事実・報道】Mike Stout（Game Developer）：予兆の役目は「来るぞ、避けられるか？」を伝えること。予兆が無いと不公平。手段は**アニメーション（長い振りかぶり）・音（逆再生の吸い込み音など）・エフェクト（銃口に光が集まる）・声（攻撃名を叫ぶ）・振動**を組み合わせる。秒数の数字は書かれていない（[Game Developer](https://gamedeveloper.com/design/enemy-attacks-and-telegraphing)）
- 【事実・報道】God of War（2018）：敵の攻撃前に**黄色（防げる）／赤（防げない）の輪**を出す。Sucker Punch はこれを『ゴースト・オブ・ツシマ』の青と赤の光に取り入れた。Naughty Dog は「カメラを引いて複数の敵を見やすく、シェイクを減らし、その分を音とアニメで補った」点を評価（[PlayStation Blog](https://blog.playstation.com/?p=370399)）
- 【事実・個人】反応時間の研究値として、**音への反応 140〜160ms、目で見た反応 180〜200ms**（学生の研究資料の引用。[Staffordshire大 学生資料 PDF](https://gradex.staffs.ac.uk/wp-content/uploads/2025/05/5480_Artificact-Development-Presentation-Joey.pdf)）→ **音の予兆は目より早く伝わる**
- 【事実・個人】Elden Ring は「わざと遅らせる攻撃」で慌てた回避を誘う、と不満の声（[Steam 討論](https://steamcommunity.com/app/1245620/discussions/0/3729575504108842499/?l=danish)）。予兆が短すぎて覚えないと避けられない、という批判も
- 【事実・個人】一般の人の反応には 0.3 秒以上、初心者は 3 秒近く要る、という note の記事がある（とれぱな23 氏）
- 【未確認】フロム作品・MH の予兆のフレーム数の公式資料は見つからなかった
- 【推測】秒数の目安（iPhone・4人協力・初心者もいる前提）：
  | 攻撃の強さ | 予兆 | 合図 |
  |---|---|---|
  | 弱い（当たっても軽い） | 0.4〜0.6 秒 | 振りかぶりだけ |
  | 強い（大ダメージ） | 0.8〜1.2 秒 | 振りかぶり＋うなり声＋振動 |
  | 必殺（即ダウン・範囲） | 1.5〜2.5 秒 | 上に加えて画面・床の印、名前を叫ぶ |

### 2-4. 段階（フェーズ）・ひるみ・体力
- 【事実・個人】モンハン（World）：**部位ごとに体力があり、減らし切るとひるむ／転ぶ**。決まった回数ひるませると部位が壊れる。頭を打撃で叩くとスタン（気絶）が溜まり、1回気絶すると次の気絶に要る量が上がる（[Steam 討論](https://steamcommunity.com/app/582010/discussions/0/2979655949473804881)。プレイヤーの測定）
- 【事実・個人】モンハン（World）の多人数の体力：1人 1.0 倍、2人 約1.6〜1.7 倍、3〜4人 約2.5〜2.6 倍という測定（同 2.2 倍という反論もある）。強さ・攻撃力は変わらず、体力・部位の耐久・状態異常の効きが変わる（[Steam 討論](https://steamcommunity.com/app/582010/discussions/0/3181232619046271915)、[Nexus Mods](https://www.nexusmods.com/monsterhunterworld/mods/6438)）
- 【事実・報道】MH4U のゴア・マガラは「狂竜化」で攻撃が大きく変わり、プレイヤーは危険を察して戦い方を変える（[Nintendo Life](https://nintendolife.com/news/2015/02/monster_hunter_4_ultimate_director_discusses_monster_design_and_animation)）
- 【推測】フェーズの切替は体力の割合で決め、切替中は無敵＋咆哮にするのがよくある形
- 【推測】4人協力ではタンク型（全員で止める）とモンハン型（部位を壊して弱らせる）の混ぜ方が良さそう。**4人の時の体力は1人の 2.5 倍前後**から試す（4倍にすると長すぎる）

### 2-5. ボス戦のカメラ・音楽・演出
- 【事実・報道】タイラント：近づくと音楽が変わる（ファミ通）。L4D：タンクが出ると専用の曲と足音（Prima）
- 【事実・報道】God of War：カメラを引くと複数の敵を見やすい（PlayStation Blog）
- 【事実・報道】Game Developer の7つのボス戦：物語で怒りを溜めてから強い武器で晴らす（マザーブレイン）、闘技場の仕掛けを使う隠し攻略（ドレイゴン）、視点を変える（Battletoads）、少ない操作でも各ボスの動きの速さと予兆を作り込む（パンチアウト）（[Game Developer](https://gamedeveloper.com/design/7-memorable-boss-fights-that-every-developer-should-study)）
- 【推測】ボスの登場は「足音・声だけ先 → 姿を見せる → 名前（タイトル）→ 曲」の順。曲はフェーズで層を足す

---

## 3. ゴア（損傷表現）

### 3-1. 有名な仕組み
- 【事実・一次】**L4D2 の傷**（Alex Vlachos, GDC 2010。PDF の文字を取り出して確認）（[講演 PDF](https://alex.vlachos.com/graphics/Vlachos-GDC10-Left4Dead2Wounds.pdf)）：
  - L4D1 の傷は5種類だけで、必ず死ぬ傷だった
  - 制約：Xbox 360 でメモリが限界、**体の元のモデルは増やさない**、傷の部品は多くの感染者で使い回す
  - 一般感染者の一番単純な体でも **2万4千通り以上**の見た目の組み合わせ
  - 方法：**体のポーズに合わせた楕円の範囲の中の画素を消し（穴を開け）、そこに傷の部品（肉・骨のモデル）をはめる**。縁は投影したテクスチャで不規則にし、**血の層**を足す（遠くまで飛ばないようグラデーションを掛ける）
  - 最初の試作の問題：切り口がくっきりしすぎて不自然、傷の部品の縁が浮く、服や肌に血が無い
  - **同時に有効な傷は2つまで**。1体あたり最大 54 種類の傷。傷1つのメモリは旧方式の **13%**。頂点の処理 15 命令・画素の処理 7 命令
  - 頭・半身・上半身の傷もある
  - Hacker News の紹介では「内側の傷は通常の描画の約 1.5 倍の重さ」「死に方は 156 倍に増えた」（[Hacker News](https://news.ycombinator.com/item?id=6970828)）
- 【事実・報道】**Dead Island 2 の FLESH**：皮・筋肉・骨・内臓をモデル化し、同じ場所を同じ武器で打つと層が進む（刃物なら皮→筋肉→骨）。完全に手続き的にその場で作る（[TrueAchievements](https://www.trueachievements.com/n50987/dead-island-2-interview-dambuster-studios)、[Wccftech](https://wccftech.com/dead-island-2-shows-off-its-impressive-procedural-dismemberment-in-new-gameplay-footage/amp/)、検索要約）。GDC 講演は見つからなかった
- 【事実・報道】**Soldier of Fortune（2000）の GHOUL**：体の **26 か所**を撃ち分けられ、場所ごとに傷と痛がり方が違う。続編の GHOUL 2.0 は 36 か所（[GameSpot](https://gamespot.com/articles/soldier-of-fortune-feature-preview/1100-2698344/)）
- 【事実・報道】**RE2（2019）**：ゾンビはゆっくり来てじっくり見られるので、**撃った所に弾痕が残る**よう作り込み、撃たれた時の揺れを複数用意（[Game Watch](https://game.watch.impress.co.jp/docs/interview/1139977.html)、[電撃オンライン](https://dengekionline.com/elem/000/001/846/1846340/)。どちらも本文は読めず検索結果の要約）
- 【事実・報道】**Dead Space リメイク**：切った体は本当に分かれる、皮をはがす仕組み、事故・犯罪現場の写真を大量に研究（EA 公式、検索要約）
- 【事実・報道】**RE7**：破壊はシミュレーションを動きに焼き込み（ベイク）、壊れる所だけ分割して他は簡易メッシュに（[CGWORLD CEDEC2017](https://cgworld.jp/feature/201709-cedec2017-capcom-2.html)、検索要約。本文は読めず）
- 【未確認】TLOU2 のゴアの道具は GDC「Character Technology of The Last of Us Part II」で扱われたが、GDC Vault が保守中で中身は読めなかった（[GDC Vault](https://gdcvault.com/play/1027376/Character-Technology-of-The-Last)）

### 3-2. 年齢区分（CERO・App Store）
- 【事実・一次】CERO：年齢区分は A／B／C／D／Z の5つ。暴力表現の審査項目に「出血描写」「**身体の分離・欠損描写**」「死体描写」「殺傷」「恐怖」がある。上限を超える「禁止表現」がある作品には区分を出さない（[CERO 公式](https://www.cero.gr.jp/publics/index/17/)）（2026-10 調べ）。禁止表現の細目（倫理規定の別表3）は読めていない
- 【事実・報道】日本版バイオの変化（[Game*Spark 2026-03](https://www.gamespark.jp/article/2026/03/02/163430.html)）：
  - RE4（2005）：頭部欠損なし、欠損した手足は灰色に塗る
  - RE:2（2019）：壊れた頭は墨のような黒塗り、腹を撃って上半身が落ちる表現はカット、欠損した手足は全体が黒
  - **レクイエム（2026）**：頭部欠損あり・首がはねられる表現も。顔の一部の損壊もあるが**穴の奥・脳は黒塗り**。手足は**切り口だけ黒**で肌色は残る。爆発で胴体が分かれる（断面は黒）
- 【事実・報道】『アサシン クリード シャドウズ』は Z でも手足の切断が認められなかった、と報道（[VGC](https://videogameschronicle.com/news/assassins-creed-shadows-is-being-censored-in-japan)、検索要約）
- 【事実・報道】Apple の App Store は 2025年7月に 13+／16+／18+ を追加。暴力の質問が細かくなり、**リアルで生々しい暴力は 18+** の扱いという解説（2026-10 調べ）（[9to5Mac](https://9to5mac.com/2025/07/24/apple-notifies-developers-of-new-app-store-age-rating-system/)、[Capgo の解説](https://capgo.app/blog/app-store-age-ratings-guide/)）。Apple の公式定義は読めていない
- 【推測】iPhone 版だけなら CERO の審査は要らない（App Store は自己申告の質問票。2026-10 調べ）。ただし家庭用機に出すなら CERO が要る。**黒塗りの断面にしておけば後で日本の家庭用機に出しやすい**

### 3-3. Unity で現実的にやる方法（軽い順）【推測を含む】
| 方法 | 中身 | iPhone の重さ | 出典・メモ |
|---|---|---|---|
| ① 血のデカール | 撃った所・床に血の絵を貼る | 軽い | URP Decal。数と寿命に上限 |
| ② シェーダーで傷を描く | 当たった位置を数か所覚えて、その周りだけ色・凹凸を変える | 軽い〜中 | 【推測】L4D2 の「楕円の範囲」の考えを色だけに使う。MaterialPropertyBlock で1体ごとに |
| ③ 部位を隠して部品をはめる | 腕・頭の骨を小さくするか、シェーダーで範囲を消し、断面の部品を付ける | 中 | L4D2 方式（一次資料）。「骨を 0 に縮める」方法は今回出典で確かめられなかった【未確認】 |
| ④ 体を切ってその場で分ける | 実行時にメッシュを切る | 重い | Asset Store に Animus Digital の Dismemberment（WebGL 不可・マルチスレッド）、Gore Systems for URP（Alembic 必須）など（2026-10 調べ）（[Asset Store](https://assetstore.unity.com/packages/slug/132866)、[同](https://assetstore.unity.com/packages/slug/272351)）。iPhone での動作は未確認 |
| ⑤ 層を削る（FLESH 型） | 皮・肉・骨の層 | とても重い | iPhone には向かない |
- 【推測】iPhone 向けなら①＋②を土台に、ボスや特別な敵だけ③。L4D2 と同じく**同時に有効な傷は1体2つまで**が目安

---

## 4. エフェクト（VFX）

### 4-1. 道具の選び方
- 【事実・一次】Unity の VFX Graph は compute shader が必須で、**モバイルは「プレビュー」扱い**、OpenGL ES 非対応（[Unity マニュアル VFX Graph 17](https://docs.unity3d.com/Packages/com.unity.visualeffectgraph@17.0/manual/System-Requirements.html)）（2026-10 調べ）。モバイルでは Particle System を使うのが無難
- 【事実・個人】Unity 社員の 2020 年の回答：標準の Particle System は同じ物をたくさん出す時の負担が小さい。GPU の弱い端末では Shuriken の方が速いことがある（[Unity Discussions](https://discussions.unity.com/t/is-vfx-graph-always-better-than-the-particle-system/816576)、検索要約）
- 【事実・一次】Unity のモバイル指針：モバイルは**画素を塗る量（フィルレート）で詰まる**。パーティクルは重なり（オーバードロー）を減らし、一番単純なシェーダーで。半透明が画面を覆う面積を小さく（[Unity マニュアル](https://docs.unity3d.com/2019.1/Documentation/Manual/MobileOptimisation.html)）

### 4-2. 血しぶきの作り方
- 【事実・報道】80.lv：血しぶきの4つの方法（[80.lv](https://80.lv/articles/four-methods-for-creating-blood-splatter-effect-explained)）
  - **フリップブック**（連番の絵を1枚にまとめて順に出す）：軽いがテクスチャが大きい、見る角度と再生速度に制限。遠くや単純な用途向け
  - **テクスチャの閾値**：灰色の絵の明るさを順に読んで形を広げる。遅い再生にも強い
  - **SequenceMesh**：流体を毎コマ立体にして焼き込む。角度の制限なし、頂点が多すぎるとメモリで落ちる
  - **VAT（頂点アニメーションのテクスチャ）**：長い動きに強いが GPU が重く、**低性能のモバイルには向かない**
- 【事実・個人】Back 4 Blood の VFX アーティスト：板ポリでもメッシュを多用、**フリップブックには全部「動きのベクトル」の絵を付けた**（コマの間を滑らかにつなぐ）（[realtimevfx.com](https://realtimevfx.com/t/justin-cherry-realtime-vfx-reels-2021-back-4-blood/18495)、検索要約）

### 4-3. マズルフラッシュ・着弾
- 【事実・個人】realtimevfx.com のプロの回答（[realtimevfx.com](https://realtimevfx.com/t/wondering-how-good-muzzle-flashes-are-made/13540)）：
  - 本物らしい作りなら**1発の光は 1〜2 フレームしか映らない**。短く詰めるほど迫力
  - Battlefield 1・Just Cause 4 は**板ポリ（ビルボード）だけ**
  - 中心の丸い炎＋前・横へ伸びる細長い炎＋火花・煙・光は別の発生源
  - 絵は **4枚か8枚**を作ってランダムに。炎は 50% の確率で出す、小中大をランダムに選ぶ
  - キャラに付けると速く振り向いた時に変、世界に置くと置いていかれる → **両方を短い寿命で混ぜる**
  - 一人称と三人称は別の発生源にする
- 【事実・個人】着弾は「1枚の絵の繰り返し」だと弱い。ゲームでは**控えめにする方が遊びやすい**（[realtimevfx.com](https://realtimevfx.com/t/trying-to-develop-my-first-showreel/4701)）
- 【事実・報道】市販の着弾セットの考え方：**跳ね返り／めり込み／貫通**の3状態 × 口径（ピストル・ショットガン・ライフル）× 材質（[Unreal フォーラムの商品紹介](https://forums.unrealengine.com/t/bullet-impact-vfx-system-modular-ballistics-vol-1/2842699)、検索要約）

---

## 5. 読めなかった物・調べ切れなかった物（正直に）

- Valve Developer Wiki（ディレクター用スクリプトの既定値）・L4D ファンWiki・TweakTown：ロボット対策や有料の壁で読めず。検索結果の要約だけ使った
- GDC Vault（TLOU2 キャラ技術）：保守中で読めず
- PC Gamer（Mr.X）・CGWORLD（RE7 の破壊）・Game Watch（RE2）：本文が取れず要約だけ／時間切れ
- フロム作品・モンハンの予兆のフレーム数、L4D 特殊感染者の体力の公式値：公式資料が見つからなかった
- AI and Games・Back 4 Blood・CEDEC の敵設計講演：**この回の Web 検索の上限（会話全体で200回）に達したため調べられなかった**。続きが必要なら次の会話で
- 出典数：開いて読めた物 約25件、検索結果の要約だけの物 約15件
