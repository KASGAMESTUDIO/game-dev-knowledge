# モンスター育成ゲームの「技」の作り方（2026-11-01 に調べた）

外部の調べ物のまとめ。決定事項ではない。モンスター育成・配合・協力のボス戦（自分のモンスターを直接動かすアクション）があるゲームの、技の設計のために調べた。
出典は公式ではなく Wiki・攻略サイトが多い。数値は作品・版・更新で変わる。使う前に確かめ直す。1つの出典しかない物は（出典1つ）と書いた。

## 【事実】必殺技（ゲージ技）のある作品
- Pokémon UNITE：ポケモンごとに「ユナイトわざ」が1つだけ。Lv8か9で覚える。ふつうの技のような時間待ち（クールダウン）ではなく、ゲージがたまると撃てる。ゲージは自然に少しずつたまり、敵を倒す・ゴールを決めるでも増える。使うと空になる。覚える前からゲージはためられる。2回押すと別の動きになるユナイトわざもある
  - 出典：https://bulbapedia.bulbagarden.net/wiki/Unite_Move 、https://gamewith.net/pokemon-unite/article/show/19906
- 妖怪ウォッチ：魂ゲージ（ソウルメーター）がたまると「ひっさつわざ」。使うと0、戦いの中で少しずつたまる。弱った（とりつかれた）敵をたたくと大きく増える。使うときに短いタッチのミニゲーム（なぞる・連打）が入る。攻撃だけでなく回復・強化の必殺技もある。2 では横の仲間のゲージも使う、より強い必殺技あり。対戦ではゲージ0から始まる
  - 出典：https://primagames.com/eguides/yo-kai-watch-eguide/game-basics/yo-kai-battles 、https://www.gamerguides.com/yo-kai-watch/the-basics/basic-gameplay/battle-system 、https://en.wikipedia.org/wiki/Yo-kai_Watch_2
- モンスターハンター ストーリーズ2・3：モンスター（オトモン）で攻撃を当てると「絆ゲージ」がたまる。2人の同時攻撃で大きく増える。満タンで「ライド」（乗る）→ そのオトモン固有の「絆技」（大技）。2人とも満タンなら合体の「ダブル絆技」。2ではゲージを絆技でなくふつうのスキルに使うこともできる
  - 出典：https://twinfinite.net/guides/monster-hunter-stories-2-kinship-gauge-how-fill/ 、https://game8.co/games/Monster-Hunter-Stories-3/archives/586335
- Cassette Beasts：2体を一時的に合体（フュージョン）させると、2体の技を両方使え、合体だけの「フュージョンパワー」技もある。合体がやられると2体とも失う
  - 出典：https://wiki.cassettebeasts.com/wiki/Fusion 、https://www.cassettebeasts.com/2021/04/09/collecting-stickers/
- ロブロックスのカイジュウ系（Kaiju Universe ほか）：ふつうの連続攻撃＋数字キーの技（1〜5）＋必殺（V）＋ガード（F）＋ほえる、という型の紹介あり。口からのビームの技、ゲージ（リソース）を使う大技の紹介もある。ただし出典の質が低く、どのゲームの話か確定できない → 未確認
  - 出典：https://itemlevel.net/kaiju-universe-zombie-gigan-guide-roblox/ 、https://deltiasgaming.com/?p=163780 、https://progameguides.com/roblox/how-to-get-mecha-king-ghidorah-in-kaiju-universe-roblox/
- 必殺技を持たない例：Pokémon Legends: Z-A はリアルタイム戦闘で、技は PP ではなく時間待ちで回る（ボタン4つに4技）。6体を入れ替える。メガシンカは戻ってくるが、ゲージの仕組みは調べ切れず → 未確認
  - 出典：https://bulbapedia.bulbagarden.net/wiki/Pok%C3%A9mon_battle_(Legends:_Z-A) 、https://www.rpgsite.net/preview/18322-pokemon-legends-z-as-shift-to-fully-real-time-battles-with-timed-cooldowns-allows-for-unconventional-tactics 、https://stevivor.com/previews/pokemon-legends-z-a-preview-real-time-battles-royale/

## 【事実】技の数と分け方
- モンスターファーム：技は「ちから技」（ちからで強くなる）と「かしこさ技」（かしこさで強くなる）の2種類。技を出すとガッツを使う（DS版では1技20〜60）。ガッツをためて大技を待つ戦い方がある
  - 出典：https://monster-rancher.fandom.com/wiki/Category:Techniques 、https://www.magicgameworld.com/?p=127486 、https://legendcup.com/faq-mra1-techs.php
- Pokémon UNITE：ふつうの技2つ＋ユナイトわざ1つ＋通常攻撃。Lv1・3で覚えた技を、Lv4〜7ごろに「2つのうちどちらか」に置きかえる（選ばなかった方はその試合では覚えられない）。2つ目も Lv6〜9ごろに同じ。さらに後のレベルで強化。技にタイプ（属性）が無い（GameWith のみ）
  - 出典：https://bulbapedia.bulbagarden.net/wiki/Move_(UNITE) 、https://gamewith.net/pokemon-unite/article/show/29240
- Pokémon Legends アルセウス：同じ技を「はやわざ」（速いが弱い）と「ちからわざ」（約25%強いが遅い）で出し分け。どちらも PP を2使う。技を「極める」と使えるようになる（レベルアップや「極めの種」）
  - 出典：https://progameguides.com/pokemon-legends-arceus/agile-and-strong-style-explained-in-pokemon-legends-arceus/ 、https://www.thesixthaxis.com/2022/01/28/pokemon-legends-arceus-strong-agile-style-fighting-guide/
- パルワールド：アクティブスキル（自分で出す・属性あり・時間待ち・威力）と、パッシブスキル（いつも効く・最大4つ）と、パルごとの「パートナースキル」（連れていると・乗ると効く。例：乗っていると水の攻撃が強くなる）の3層
  - 出典：https://palworld.wiki.gg/wiki/Passive_Skills 、https://www.pcgamesn.com/palworld/fighting-element-type-chart 、https://gamewith.net/palworld/43492
- Creatures of Sonaria（ロブロックス）：かみつき（左クリック）＋数字キー1〜6のアクティブ能力。能力の型は「時間待ちの瞬間技」「ゲージ（容量）を使うブレス・ビーム」「移動の技」「かんだときに状態異常を付ける・防ぐパッシブ」。能力は種族に付いていて、別に覚えない（Bloxodes のみ）
  - 出典：https://bloxodes.com/wiki/creatures-of-sonaria
- 二ノ国（白き聖灰の女王）：イマージン（使い魔）は技を最大8つ覚え、戦闘で使う分は別の枠に入れる。満杯なら1つ消して覚えかえる
  - 出典：https://primagames.com/news/ni-no-kuni-familiar-basics-gaining-new-tricks-and

## 【事実】技の覚え方
- 修行・特訓で覚える：モンスターファーム1は、修行の場所に合う能力の合計が 250・500 をこえると、4週目に新しい技を覚えるか決まる。モンスターファーム2は「修行（エラントリー）」＝お金がかかる1か月の特別な特訓で技を覚える
  - 出典：https://monster-rancher.fandom.com/wiki/Naga_Techniques 、https://memoxwashere.altervista.org/monster-rancher-2-dx-complete-guide/
- 戦って覚える：デジモンワールド1は、ほかのデジモンと戦って技を覚えるのが一番多い。かしこさ（Brains）の特訓でも覚えられるが遅い。進化しても技が残るかは調べ切れず → 未確認
  - 出典：https://www.grindosaur.com/en/games/digimon/digimon-world/techniques 、https://www.video-games-museum.com/en/faqs/Playstation/26214-Digimon-World.pdf
- 使って覚える：Cassette Beasts は使うほど技が増え、技は「シール」ではがして貼りかえられる。レア技シールは宝箱・お店でも
  - 出典：https://www.cassettebeasts.com/2021/04/09/collecting-stickers/ 、https://godisageek.com/reviews/cassette-beasts-review/
- ポイントを振る：ドラクエモンスターズ（ジョーカー〜）はレベルアップでスキルポイントをもらい、スキル（技のまとまり）に振ると技を覚える。ダークプリンスでは「とくせい」の才能ポイント。種（スキルのたね）でも +3
  - 出典：https://dragon-quest.org/wiki/Monster_synthesis 、https://game8.co/games/DQM-Dark-Prince/archives/436710
- アイテムで覚える：パルワールドは「スキルの実」でアクティブスキルを覚える（出典1つ）。二ノ国は宝石を食べさせると技を覚える（宝石の属性が合う必要あり）
  - 出典：https://gameservercheck.com/en/wiki/skills-and-breeding-the-pals-in-palworld 、https://primagames.com/news/ni-no-kuni-familiar-basics-gaining-new-tricks-and
- 進化・変身で変わる：二ノ国は変身（Lv10〜20ごろ）で形ごとに属性の強さ・育ち方・技の並びが変わる。最初の形では攻撃技を覚えない種もいる
  - 出典：https://primagames.com/news/ni-no-kuni-familiar-metamorphosis 、https://primagames.com/news/ni-no-kuni-familiar-spotlight-sleepeafowl
- 試合ごとに育つ：Pokémon UNITE は試合の中でレベルが上がり、技を選んで置きかえる（前の節）
- 種族に最初から付く：Creatures of Sonaria（前の節）

## 【事実】配合・タマゴで技を子に引きつぐか
- ドラクエモンスターズ ジョーカー：配合の子は親のスキルを3つまで引きつぐ。親がそのスキルに振ったポイントの半分、振っていないポイントの1/4 を子がもらう（ファンの攻略・Wiki）。新しい種族のスキルは0から。ジョーカー3 も親から引きつぐ
  - 出典：https://dragon-quest.org/wiki/Monster_synthesis 、https://ngelmuiku.blogspot.com/2011/06/dragon-quest-monsters-joker-skill-guide.html 、https://gematsu.com/2016/01/dragon-quest-monsters-joker-3-details-monster-synthesis
- ドラクエモンスターズ3 ダークプリンス：配合の子は両親のスキル・ポイントを引きつぐ。上限 3つ・ポイント50%という攻略サイトあり（出典1つ）。決まった組み合わせで特別なスキル・とくせいが生まれる
  - 出典：https://samurai-gamers.com/dragon-quest-monsters-the-dark-prince/synthesis-guide/ 、https://game8.co/games/DQM-Dark-Prince/archives/437725
- ポケモン：「タマゴわざ」＝片方の親から遺伝で受けつぐ技。ふつうは他の方法で覚えられない技が多い。第6世代から両親どちらからでも。性別不明はメタモンとしか育てられず受けつがない。SV では「ものまねハーブ」でも受けつぐ
  - 出典：https://bulbapedia.bulbagarden.net/wiki/Egg_Move
- モンスターファーム2（合体）：同じ種族のままなら親1の技の一部（2/3 説と 60% 説、食いちがう）を子が受けつぐ。種族が変わると種族をまたぐ技・特別な技は受けつがない。能力は両親の能力の順番から受けつぐ
  - 出典：https://legendcup.com/faqmr2combining.php 、https://legendcup.com/combocalc-mr2.php
- パルワールド：配合で受けつぐのはパッシブ（いつも効く）だけで、0〜4個ランダム（数は出典で食いちがう）。アクティブ技は受けつがず、後からスキルの実で覚える（出典1つ）
  - 出典：https://palworld.wiki.gg/wiki/Passive_Skills 、https://allthings.how/palworld-1-0-how-breeding-and-trait-inheritance-work/ 、https://gameservercheck.com/en/wiki/skills-and-breeding-the-pals-in-palworld
- Dragon Adventures（ロブロックス）：遺伝の「特性」（1〜10段階、良い特性4つ・悪い特性2つまで。例：丈夫な翼膜・厚い皮）を、同じ特性の親どうしで段階を上げる。属性も配合で選べる（例：火と水→風、闇と光→深淵。属性の薬でも変えられる）。技そのものを受けつぐかは見つからず → 未確認
  - 出典：https://dragon-adventures.pages.dev/ 、https://www.sportskeeda.com/roblox-news/dragon-adventures-elements-guide
- Creatures of Sonaria（ロブロックス）：特性は能力値の当たり外れ（ふ化・成長で決まる）で、技（能力）は種族で決まる。能力の遺伝は見つからず → 未確認
  - 出典：https://bloxodes.com/wiki/creatures-of-sonaria
- デジモン（V-pet・ワールド系）の配合・遺伝、Loomian Legacy・Doodle World の技の覚え方 → 信頼できる出典が見つからず未確認

## 【事実】アクション寄りの作品と属性
- Pokémon UNITE：ポケモンにも技にもタイプ（相性）が無い（GameWith のみ）
  - 出典：https://gamewith.net/pokemon-unite/article/show/29240
- パルワールド：属性あり。火→草・氷に強く水に弱い。火→草→地→電気→水→火の輪。弱点を突くと約2倍、いまひとつで約半分。自分と同じ属性の技はおまけで約+20%。技の属性とパルの属性は別でもよい
  - 出典：https://www.pcgamesn.com/palworld/fighting-element-type-chart 、https://afkgaming.com/gaming/palworld/palworld-pal-element-chart-type-strengths-and-weaknesses
- Creatures of Sonaria：属性の表ではなく、かむと毒・出血などの状態異常を付ける型（Bloxodes のみ）
- 二ノ国：形ごとに属性への強さが変わる。宝石の属性と使い魔が合わないと技を覚えない
- Pokémon Legends: Z-A のリアルタイム戦闘でのタイプ相性の扱い → 未確認

## 【推測】ほかのゲームにも使えること（調べ役の見立て）
- 必殺技は「ゲージがたまったら1回」の型が、アクションでもターン制でも多い（UNITE・妖怪ウォッチ・モンハンストーリーズ）。ゲージは「自然に少し＋当てる・活躍で多く」がふつう。使えば0。時間待ち（クールダウン）のふつうの技とは分けてある
- 技の数はアクションでは少ない（UNITE は通常＋2＋必殺、Z-A は4）。スマホの指で押せる数に合わせている。育成ゲームは覚えている数が多くても、戦闘で持ちこむ数を絞る（二ノ国の枠、Cassette Beasts のシール枠）
- 2軸の分け方は昔から使われる：ちから／かしこさ（モンスターファーム）、速い弱い／遅い強い（アルセウス）。近接／遠距離も同じように「育て方でどちらが伸びるか」につなげやすい
- 遺伝は「全部」ではなく「一部を、弱めて」が多い（ドラクエのポイント半分、モンスターファームの一部、パルワールドはパッシブだけ）。これで配合の意味を出しつつ、1代で最強にならない
- アクションのチーム戦（UNITE）は相性を捨てて分かりやすさを取った。逆に属性を残す作品（パルワールド）は「弱点約2倍」くらいの分かりやすい差と、輪の形の相性表にしている
- 子ども向け・スマホでは「必殺技を出すときに演出・ミニゲーム」（妖怪ウォッチ）が気持ちよさに効く。ただしアクション戦闘で長い演出は流れを止める

## 追記（2026-11-01）：親が消える配合で「まちがえて後悔」を減らす仕組み（DQM）
- 【事実】DQMジョーカー2：1つの組み合わせから最大3種類の子の候補が「配合結果」として表示され、その中から1つを選んで配合する（例：スライム×コドラ → ドラゴスライム／リザードキッズ／タマゴロン）。出典：https://game.watch.impress.co.jp/docs/news/353909.html , https://game.watch.impress.co.jp/docs/news/348128.html
- 【事実】DQMJ3：配合は両親ともレベル10以上。性別の概念がなく、好きな組み合わせで配合できる。レベル1の子の能力は両親の能力の合計を4で割った値（攻略サイト）。出典：https://game8.jp/dqmj3/46863
- 【事実】DQM3（魔族の王子）：未使用のスキルポイントの半分を子が引きつぐ。「引き継ぎでスキルポイントを損することはない」とされる。特別なスキルの組み合わせは配合時に選ぶ（攻略サイト）。出典：https://game8.jp/dqm3/562751
- 【推測】親が消えても後悔しにくいのは、(1) 配合の前に生まれる子が見えて選べる、(2) 子が親の強さ・技を引きつぐので「失う」より「強くなる」と感じる、の2つが効いている。生まれる前の候補を「？」で見せる作品があるかは未確認
