# 巨大ボス戦の調査（最初のボス・部位破壊・読みやすさ・闘技場・Roblox の作り）2026-11-05

外部の調べ物のまとめ。決定事項ではない。
子ども向けの Roblox ゲームの、最初の巨大ボス（大きな四つ足の怪物）を作る前に調べた。ほかのゲームのボス戦にも使える。
関連：research/RESEARCH_ENEMY_BOSS_GORE_2026-10-25.md（MH の部位など）、gdc_notes/GDC_NOTES_B 13番（Boss Up）、research/rigging-animation-knowledge.md（巨大キャラの5原則・大型ボス）。

## 読み方と、調べられなかった事
- 【事実】は出典にそう書いてあった事。【推測】は調べ役の見立て。信頼度は 高＝本人・公式／中＝よく更新される wiki・攻略記事／低＝プレイヤー投稿・SEO 的な記事。
- **Fandom の本文は直接読めなかった**（WebFetch が HTTP 402。Zelda 系の wiki・Zelda Dungeon は 403）。Fandom の数値は**検索ツールが返した抜粋**で、ページ全文は確かめていない。信頼度は「中」でも一段割り引く。Roblox のゲームは更新で数値が変わるので、使う前に確かめる。
- YouTube の説明欄は読んでいない。GDC の God of War III 巨人の講演（X9AVP2aqtFw）は字幕を取っていない。題名と概要だけ確認（[Game Developer](https://gamedeveloper.com/design/video-designing-titans-the-moving-levels-in-i-god-of-war-iii-i-)）。
- 見つからなかった物：
  - 上位 Roblox ゲームのボスの大きさ（スタッド）
  - 上位 Roblox ゲームの予兆の秒数
  - 上位 Roblox ゲームで「ボスをすり抜けられるか・押し出されるか」の説明
  - ダメージ数字の見せ方の開発者の話
  - Dragon Adventures のボス（出てこなかった）
  - Bugmon のボス（記事に記述なし）
  - World//Zero 最初のダンジョンのボスの信頼できる資料
  - Great Izuchi・Great Jagras の開発者の話
  - 第一ボスの「何発で倒れるか」の MH の数値
  - 子ども向けの予兆の秒数の研究

## 1. 最初のボスの難しさ
- 【事実・中】Whispy Woods（星のカービィ）は**6回当てると終わり**、基本の攻撃は**2種類**（空気弾・リンゴ）。リンゴは吸って撃ち返せるので、**攻撃が反撃の弾になる**。[WiKirby](https://wikirby.com/wiki/Whispy_Woods)
- 【事実・高】桜井氏は、残機・飛行・広い攻撃範囲で難しさを下げたのは意図的で、「初心者にやさしくする」必要があると説明。物足りない人がいるのは承知の上。ボス個別の話は無い。[Nintendo Life](https://www.nintendolife.com/news/2023/09/random-kirbys-dream-land-is-all-about-being-kind-to-beginners-says-sakurai)
- 【事実・高（既存ノート）】ボスは「覚えた技を試す」場。新しい技は気が散らない状況で教える。論理と腕前を同時に要求しない。乱数の多い攻撃は危険。[Boss Up（GDC）](https://www.youtube.com/watch?v=48Ymh4Ge5j8)
- 【事実・中】Roblox の入門ボスの開発者は目標を**約1分30秒**に置き、遊んだ人は「体力が多すぎる、1〜2分で飽きる」と指摘。一方で招いた人の多くは、予兆があっても避けられなかった。開発者本人の投稿。[DevForum](https://devforum.roblox.com/t/looking-for-feedback-on-my-boss-fight/3055468)
- 【事実・中】パルワールド最初の塔ボス：制限時間は多くの攻略で10分、新版で5分という記述もあり食い違う。推奨 Lv.12〜15、体力は約30,550 とされる。[allthings.how](https://allthings.how/palworld-how-to-beat-hard-mode-zoe-and-grizzbolt/)、[Nodecraft](https://nodecraft.com/support/games/palworld/general/palworld-tower-bosses-in-order)
- 【事実・中】Blox Fruits の序盤ボス The Gorilla King：Lv.25、体力は約950〜1,000、1発約27.7。復活は2分と3〜4分で記述が割れる。[Fandom](https://blox-fruits.fandom.com/wiki/The_Gorilla_King)
- 【事実・中】Great Jagras の基本体力 2,200（MHW のデータ）。[poedb](https://mhw.poedb.tw/ita/monster/Great%20Jagras)
- 【事実・低】長すぎる例：FFXV のアダマンタイマイは体力500万以上（[GamerGuides](https://gamerguides.com/final-fantasy-xv/guide/walkthrough/chapter-15-end-of-the-road/adamantoise)）。1時間以上という話は AI チャットの FAQ なので当てにならない。
- 【推測】プレイヤーの体力の何発で倒れるかは、第一ボス共通の数字が見つからなかった。

## 2. 部位破壊
- 【事実・中】MH Wilds：同じ部位を叩くと傷（傷あと・赤い光）が出る。壊すと**通知が出て素材が手に入る**。傷の報酬と部位破壊の報酬は別で、同じ部位にはふつう二度傷が付かない。[GamerGuides](https://gamerguides.com/monster-hunter-wilds/guide/getting-started/gameplay/focus-mode-and-wounds-monster-hunter-wilds)、[Mobalytics](https://mobalytics.gg/mhw/guides/wounds-explained)
- 【事実・低】MHW：部位ごとに体力があり、壊すと必ずひるむ（プレイヤーの説明）。[Steam](https://steamcommunity.com/app/582010/discussions/0/2979655949473804881)
- 【事実・中】Great Jagras：頭→たてがみ、前脚→爪、胸→皮と部位に合う素材（ただし壊せる部位の記述は資料で食い違う）。[GameWith](https://gamewith.net/monsterhunterworld-iceborne/article/show/10052)、[Fextralife](https://monsterhunterworld.wiki.fextralife.com/Great_Jagras)
- 【事実・中】**Roblox の前例：Blox Fruits の Leviathan**。本体を含め4つの部分があり、**ほかを全部壊すまで本体はダメージを受けない**。部分ごとに10%以上与えれば報酬が確定（お金・うろこ）。本体の報酬はさらに大きい。[Fandom](https://blox-fruits.fandom.com/wiki/Leviathan)
- 【事実・中】Colgera（ティアキン）：フェーズごとに3つの弱点を壊す。[Prima Games](https://primagames.com/tips/how-to-beat-colgera-in-tears-of-the-kingdom)
- 【事実・中】Cryo Regisvine（原神）：根の核を壊すと動けなくなる。[Game8](https://game8.co/games/Genshin-Impact/archives/304659)
- 【事実・中】Gohma（風のタクト）：よろいを外さないと弱点が無い。[Zelda Wiki](https://zeldawiki.wiki/wiki/Critical_Point)（検索の抜粋。落石の回数は確かめられず）
- 【事実・低】アダマンタイマイ：足を叩くと無防備になる、というプレイヤーの話。頭が地面に落ちる隙がある。**足→倒れる→頭という形**。登る話は資料に無い。[Steam](https://steamcommunity.com/app/637650/discussions/0/1694917906672665099)、[GamerGuides](https://gamerguides.com/final-fantasy-xv/guide/walkthrough/chapter-15-end-of-the-road/adamantoise)
- 音の資料は見つからなかった。

## 3. 巨大ボスの読みやすさ・当たり
- 【事実・中】ワンダと巨像：弱点は淡い光。傷（小ダメージ）と印（大ダメージ）で見た目が違う。剣の光で場所が分かる。Valus の弱点の数は資料で割れる。[Push Square](https://www.pushsquare.com/news/2018/02/guide_shadow_of_the_colossus_boss_guide_-_how_to_find_and_kill_all_16_colossi)、[RPG Site](https://www.rpgsite.net/feature/6708-shadow-of-the-colossus-walkthrough-guide-part-1-how-to-defeat-the-first-second-and-third-colossi)
- 【事実・中】Colgera：トゲを撃つと弱点が見える＝**ボスの攻撃が攻める合図**。[Prima Games](https://primagames.com/tips/how-to-beat-colgera-in-tears-of-the-kingdom)
- 【事実・中】Anemo Hypostasis：特定の技の間だけ核が出る。[Fandom](https://genshin-impact.fandom.com/wiki/Anemo_Hypostasis)
- 【事実・中】風のタクトの Gohma：目が赤から青に変わる窓で撃つ（色で「今」を知らせる）。[Zelda Wiki](https://zeldawiki.wiki/wiki/Gohma)（検索の抜粋）
- 【事実・中】Zorah Magdaros（MHW）：背中に登ってマグマの核を壊す。核は時間で光って噴く。動くので登り直しになる。[Game8](https://game8.co/games/Monster-Hunter-World/archives/292660)
- 【事実・高（既存ノート）】予兆は**影＝どこ、動き＝いつ**の組み合わせ。進み具合は体力バーでなく壊す部位の残り数でも良い。[Boss Up](https://www.youtube.com/watch?v=48Ymh4Ge5j8)
- 【事実・高】Roblox 公式：ボーンは見た目だけで、当たりの形は変わらない。[Rigging](https://create.roblox.com/docs/art/modeling/rigging)
- 【事実・高】Roblox 公式：大きく複雑な物は透明な部品で当たりを作る。[Improve performance](https://create.roblox.com/docs/performance-optimization/improve)
- 【事実・中】Roblox Dig：戦う範囲が輪で決まる。**シャベルは輪の中でしか当たらず**、ボスの攻撃範囲も輪で決まる。体との衝突の問題を、範囲で避けている形。[Beebom](https://beebom.com/dig-bosses-guide)
- 【推測】足元に入り込むと巨体の中で迷子になりやすい。通れない壁より「押し出すか、攻撃が足へ吸い付く」方が子どもには優しいが、前例の資料は無いので触って決める。

## 4. 闘技場
- 【事実・高（既存ノート）】闘技場はそのボス専用に作る。隠れ場所の有無も攻撃の設計の一部。[Boss Up](https://www.youtube.com/watch?v=48Ymh4Ge5j8)
- 【事実・中】Vigil Games の戦闘デザイナー：部屋は独自の仕掛けを持ち、戦う前に仕掛けを予告する。[Game Developer](https://www.gamedeveloper.com/design/tips-from-a-combat-designer-the-art-of-boss-design)
- 【事実・中】ワンダと巨像の最初の2体は平らで広い土地で、登り方に集中させる。[Wikipedia](https://en.wikipedia.org/wiki/Shadow_of_the_Colossus)
- 【事実・中】Dungeon Quest：Crystal Golem は**緑の印に岩を置いて叩きつけを防ぐ**。ほかに安全な床が数枚だけの市松の床、落ちた歯車を盾にする部屋など、攻略に床や小物を使う。[itemlevel](https://itemlevel.net/dungeon-quest-reborn-complete-dungeon-guide/)
- 【事実・低】闘技場の危険がボスより目立つと不公平、という一般論。[Bugnet](https://bugnet.io/blog/how-to-design-a-boss-arena)
- 【事実・低】戦いの進み具合で闘技場が変わる例（Abyss Watchers の炎）。[mygamedesign](https://mygamedesign.com/how-do-you-design-boss-phases-that-tell-a-story-through-combat/)
- 水晶の闘技場そのものの前例は見つからなかった。

## 5. Roblox の具体
| ゲーム | 体力 | 出現 | 報酬の条件 | 信頼度 |
|---|---|---|---|---|
| [Blox Fruits Dough King](https://blox-fruits.fandom.com/wiki/Dough_King) | 1,111,500 | 500体倒した後、道具で呼ぶ。7分30秒で消える | 10%以上で資格 | 中 |
| [Blox Fruits Rip Indra True Form](https://blox-fruits.fandom.com/wiki/Rip_indra_True_Form) | 425,000 | 聖杯で呼ぶ。10〜15分で消える | 未確認 | 中 |
| [King Legacy Sea King](https://king-legacy.fandom.com/wiki/Sea_King) | 1,575,000 | 1時間ごと | 宝箱3段階をランダム | 中 |
| [GPO 海獣](https://grand-piece-online.fandom.com/wiki/Sea_Serpent) | 不明 | 海域で発生 | 5%以上で報酬の抽選 | 中 |
| [GPO Great Kraken](https://grand-piece-online.fandom.com/wiki/Great_Kraken) | 人数で増える | 2人以上 | 未確認 | 中 |
| [Dig](https://beebom.com/dig-bosses-guide) | 25,000〜350,000 | 自然発生 1.5〜3.1時間。倒すと呼べる道具 | お金・経験は確定、特別品は確率 | 中（2025-07） |
| [Pet Sim 99 Chest Mimic](https://sportskeeda.com/roblox-news/news-pet-simulator-99-combine-o-matic-update-35-autumn-event-world-titanic-pilgrim-turkey) | 不明 | 15分ごと | 贈り物 | 中 |
| [Catch a Monster](https://catchamonsterhub.com/guides/boss-guide) | 不明 | 15分ごと | 複数人だと1人に抽選（[攻略の検索抜粋](https://progameguides.com/roblox/catch-a-monster-boss-locations-spawn-times/)、低） | 中/低 |

- 【事実・高】Bugmon の開発者インタビュー：協力して倒し、**捕獲できる人はランダム**。「次は君が」という協力を狙う。[ASCII](https://ascii.jp/elem/000/004/382/4382591/2/)
- 【事実・中】Sonaria の 2022 年イースターでは、回復役が与えたダメージは報酬に数えない。[Fandom](https://creatures-of-sonaria-official.fandom.com/wiki/Easter_Event_2022)
- 【事実・中】Anime Vanguards：75%・50% で仕掛けが起きるなど、体力の区切りで出来事。[Fandom](https://animevanguards.fandom.com/wiki/Raids)
- 【事実・高】公式：Humanoid の無い Model の動くスキンメッシュは、動くたびにまとまりを作り直し重い。Humanoid を入れると解決するが、メモリを見て判断。[公式](https://create.roblox.com/docs/performance-optimization/improve)
- 【事実・中】攻撃の当たりは、サーバーで持つ案が多い（不正に強いが遅れを感じる）。折衷案はクライアントで判定、サーバーで確認。[DevForum](https://devforum.roblox.com/t/how-do-i-handle-boss-fight-hitboxes-client-or-server/3557455)
- 【事実・中】範囲攻撃は `.Touched` より `GetPartsInPart` やレイ。[DevForum](https://devforum.roblox.com/t/what-hitbox-method-should-i-use-for-boss-fights/2834829)
- 【事実・中】1モデルに動く部品が2000超あると、サーバーが重いという例。[DevForum（検索抜粋）](https://devforum.roblox.com/t/should-npc-animations-with-hitboxes-and-animation-events-be-server-sided-or-localized/3044494)
- 【事実・中】体力バーは CollectionService の印で探して、画面の UI に出す作りが相談されている。段に分けたバーの例もある。[DevForum](https://devforum.roblox.com/t/how-do-i-make-a-boss-health-bar/3159725)、[段のバー](https://devforum.roblox.com/t/how-do-i-make-overlaping-healthbar/3294944)

## 6. 予兆の長さと攻撃の種類
- 【事実・中】Dig は赤い印に加えて、音かアニメの合図。Dungeon Quest は赤い丸・線、緑の安全地帯。**Roblox の子どもが慣れている形は「床の赤」**。[Beebom](https://beebom.com/dig-bosses-guide)、[itemlevel](https://itemlevel.net/dungeon-quest-reborn-complete-dungeon-guide/)
- 【事実・低】予兆の秒数の案：軽い攻撃 450〜650ms、中 650〜900ms、重い 900ms 以上（[gamineai](https://gamineai.com/blog/enemy-telegraph-shape-language-top-down-boss-fights-fast-visual-consistency-audit-2026)）。必殺級 0.5〜1.5秒、入門ボスの反撃の隙 2.0秒以上（[Build a Boss](https://buildaboss.top/en/guide/build-a-boss-beginner-guide)）。どちらも実測でなく、SEO 的な記事。
- 【事実・中】子どもの音への単純反応は、5歳 465ms → 15歳 190ms、16歳で大人並み（56人の小さな研究。予兆の研究ではない）。[scite 抄録](https://scite.ai/authors/i-rosen-EpOEGW)
- 【事実・中】7〜8歳の伸びが最も大きい（女性550人の研究）。[Human Movement](https://hummov.awf.wroc.pl/An-assessment-of-reaction-time-development-in-females-using-polynomial-regression,183300,0,2.html)
- 【事実】攻撃の種類の数：Whispy 2種類（[WiKirby](https://wikirby.com/wiki/Whispy_Woods)）。ほかの第一ボスの正確な数は確かめられなかった。
- 【推測】単純反応は「見てから動き始める」だけの時間。実際は判断・指の移動・通信の遅れが足され、スマホの子どもには 1.2〜1.5 秒が出発点だと思う（既存の表 0.8〜1.2 秒より長め）。ただし数字の裏付けは無く、子どもの試遊で決める。

## まとめ（一般論）【推測】
- 壊した部位は見た目（割れる・光が消える）と通知で分かるようにし、残り数を体力バーの近くに出す。最初の 1 分は攻撃を 1 種類ずつ見せ、怒った後は新しい技でなく速さだけ上げる。
- 子ども向けなら予兆は床の赤＋ボスの動き＋音の 3 つで長め（1.0〜1.5 秒）から試し、報酬は確定＋確率の二段にして取り合いにしない。
