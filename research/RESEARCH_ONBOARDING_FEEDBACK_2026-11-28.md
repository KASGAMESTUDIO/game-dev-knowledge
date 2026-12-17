# 初めての人に伝える：操作の案内・開かない扉・回復の合図・鍵の持ち主・決まり・音の気づき（2026-11-28）

外部の調べ物のまとめ。決定事項ではない。4 人協力のゾンビ TPS の初見テストで出た指摘をきっかけに調べた、ほかのゲームにも使える【事実】。道案内そのものは RESEARCH_GUIDANCE_2026-10-29。

## 操作の案内（Interaction prompt）の位置
- Alien: Isolation の分析：調べられる物は小さな白い点・光・ボタンの案内で、十分近くてまっすぐ見ている時に使える。合図の言葉をそろえるのは大作でも難しい https://jbsiraudin.github.io/blog/interactors
- Dishonored：使える扉には目を引く作り・光・ボタンの案内・操作の名前。使えない扉は留め具・補強材でふさぐ https://www.gamedeveloper.com/design/why-good-interactive-language-matters
- L4D2 の Instructor：物の上か画面固定を選べる、画面外は矢印、見える距離・消える秒数・出す回数の上限・最初に見た時に自動・1 人だけに見せる https://developer.valvesoftware.com/wiki/Env_instructor_hint 。方針は「まず照明と地図の作り、普段と違う所だけ画面のヒント」 https://developer.valvesoftware.com/wiki/L4D2_Level_Design/Instructor_Hints （WebFetch は 403、ブラウザで読めた）
- 案内の出しすぎはプレイを遅くする（RE5） https://www.gamedeveloper.com/design/watch-your-game-prompts-
- Dead Space：大事な UI は床から約 1.5m、青白＝使える・赤＝鍵・橙＝飾り（gdc_notes/GDC_NOTES_C）
- 【未確認】RE2/RE4 リメイク・TLOU2 の「物の上のボタンの印→近いと押すボタン」は公式の文で確かめられず（Game UI Database は 403）

## 開く扉・開かない扉
- Liz England「The Door Problem」：開く＝緑・開かない＝赤？／ゴミを積む・取っ手を外す／いずれ開く扉と絶対開かない扉の伝え分け https://lizengland.com/blog/the-door-problem/
- Hidden Folks（GDC）：手の絵で教えると子ども扱い、叩いた時に開く向きへ少し揺らして解決。問題は「違う時に何も返さない」（gdc_notes/GDC_NOTES_F）
- RE2 リメイクの地図：鍵の扉に鍵の種類の印、部屋は赤＝物が残る・青＝取り尽くし https://www.pcgamesn.com/resident-evil-2/resident-evil-2-remake-capcom-map
- TLOU2：探索中は扉が開いたまま＝通った所が分かる、キャラが取っ手に手を伸ばす https://gamerant.com/the-last-of-us-2-doors-longest-to-get-right/

## 回復の合図
- L4D：救急キットは時間がかかり立ち止まる。体力は 3 色で移動の速さと連動 https://bit-tech.net/reviews/gaming/pc/complete-guide-to-left-4-dead/5/
- RE Village：回復は数秒の動き、重傷は画面のゆがみ・赤いふち・文字 https://www.gamepressure.com/resident-evil-village/wounds-how-to-heal/z5e664
- Dead Space リメイク：台詞が体力で 2 通り https://exputer.com/news/games/dead-space-remake-dialogue/
- 【推測】どの作品も回復を「時間・体・表示」の 2 つ以上で重ねている

## 鍵を持つ敵の伝え方
- RE Requiem（2026）：食料庫の鍵はゾンビのコックが持ち、ファイルの手がかりで知る https://www.videogameschronicle.com/guide/resident-evil-9-requiem-defeat-chef-pantry-key/
- Dead Island 2：配達員の鍵は配達員のゾンビが持つ https://gamerguides.com/dead-island-2/guide/walkthroughs/bel-air/dead-island-2-mailman-key-location
- RE4 リメイクの黄色い印：テストの人は本物らしい小物を見落とす https://kotaku.com/resident-evil-4-remake-design-crate-signposting-obvious-1850238136
- Three Clue Rule：結論 1 つに手がかり 3 つ https://thealexandrian.net/wordpress/1118/roleplaying-games/three-clue-rule

## 決まりを最初に教える
- RE4 リメイクのアシュリー：体力の棒なし、倒れたら起こす、倒れ中にもう一度か担がれて遠くで失敗。「AI が自分で守れると守る気がしない」 https://gameinformer.com/exclusive-feature/2023/02/02/why-capcom-changed-ashley-in-resident-evil-4
- Celia Hodent（GDC16）：一度に 3 つほど、文字だけは残らない、やって覚える、使える瞬間に、覚える間は罰しない、常に要る情報は HUD https://celiahodent.com/gamers-brain-ux-onboarding/
- Andersen ら CHI 2012（4.5 万人）：チュートリアルが効いたのは一番複雑なゲームだけ（最大 +29%） https://grail.cs.washington.edu/projects/game-abtesting/chi2012/

## 敵が音を聞くことの伝え方
- Far Cry 6：足音を聞いた敵は調べに来る、疑いのメーターは序盤に紹介、動きと台詞が段階で変わる、「理不尽に見つかった」から公平さへ https://news.ubisoft.com/en-us/article/1coXQaIzFcbrESiapwUQJK/improving-stealth-in-far-cry-6
- Days Gone：石を投げる狙いの線で寄って来る敵を強調 https://www.playstation.com/en-au/editorial/your-survival-guide-to-the-threat-filled-world-of-days-gone/
- Splinter Cell: Chaos Theory：自分の音と周りの音のメーター https://en.wikipedia.org/wiki/Tom_Clancy%27s_Splinter_Cell:_Chaos_Theory
- TLOU2：Awareness Indicators・Enhanced Listen Mode（範囲 10〜30m・1〜5 秒） https://www.playstation.com/en-us/games/the-last-of-us-part-ii/accessibility/
- MGSV：平常→好奇→警戒→全面警報、音で好奇 https://www.gamepressure.com/mgs5thephantompain/enemies-states-of-alert/z27b18
- Fortnite：効果音を印で見せる補助 https://www.ggrecon.com/guides/how-to-see-footsteps-in-fortnite/

## 建物の中の行き先・地図の縁の名前・暗い所の札（11/28 追記）
- Alien: Isolation の医療区画：目的の文が「人に会う→カードを探す→回診の部屋」と小さく進み、回診の部屋は壁のホワイトボードに書いてある https://www.gamepressure.com/alien/help-dr-kuhlman/zb6a1c
- Outlast：明かりのついた扉・血の跡と構内放送で行き先を示す https://sourcegaming.info/2024/03/18/level-with-me-male-ward-outlast
- WoW：行き先はミニマップの縁に金の矢印、名前はマウスを乗せた時だけ https://warcraft.wiki.gg/wiki/Minimap 。GTA のレーダーには名前が出ない https://gta.wiki/w/Radar 。Fortnite の印は種類と距離 https://www.dexerto.com/fortnite-battle-royale/fortnite-adds-ping-system-inspired-apex-legends-how-world-markers-work-411289/
- 【推測】縁の印に長い名前を付けるゲームは見つからなかった。名前は目的の文か、近づいた時に出す
- Robert Yang（GDC 2018）：入口の大事さで明るさに差をつけ、同じ種類の物は同じ照らし方に https://www.blog.radiator.debacle.us/2018/03/gdc-2018-how-to-light-level-slides-and.html
- L4D の落書きは物語用で、遊び方の説明には使わない（読むのが遅い） https://aftermath.site/left-4-dead-graffiti-valve-interview/
- 日本の非常口の札：緑の地＝非常口、白の地＝方向。緑は炎の中で一番目立つ https://trafficnews.jp/post/136049
