# 経験値とレベル曲線の調べ物（2026-11-13）

外部の調べ物のまとめ。決定事項ではない。
Roblox のモンスター育成＋ダンジョン戦闘のゲームの経験値調整のために調べた物。
- 【事実】＝出典にそう書いてあった事。【推測】＝調べ役の見立て・計算。
- 「（抜粋）」＝ページ本体が開けず（403/402）、検索結果の抜粋で確かめた物。数字は版で変わるので、使う前に確かめ直す。
- 攻略サイト・ファンwikiの数字は公式ではない。

---

## 1. 各ゲームの事実

### 1-1. ポケモン
**成長タイプ（次のレベルまでの合計経験値 n = レベル）**
| タイプ | 式 | Lv10 | Lv15 | Lv30 | Lv50 | Lv100 |
|---|---|---|---|---|---|---|
| 速い (Fast) | 4n³/5 | 800 | 2,700 | 21,600 | 100,000 | 800,000 |
| 中速 (Medium Fast) | n³ | 1,000 | 3,375 | 27,000 | 125,000 | 1,000,000 |
| 中遅 (Medium Slow) | 6/5n³−15n²+100n−140 | 560 | 2,035 | 21,760 | 117,360 | 1,059,860 |
| 遅い (Slow) | 5n³/4 | 1,250 | 4,219 | 33,750 | 156,250 | 1,250,000 |
| 60万タイプ (Erratic) / 164万タイプ (Fluctuating) | 区間ごとの式 | — | — | — | — | 600,000 / 1,640,000 |
- 【事実】上の合計値は Serebii の表。第3世代以降は式でなく表を引いている（Bulbapedia、抜粋）。https://www.serebii.net/games/exp.shtml / https://bulbapedia.bulbagarden.net/wiki/Experience
- 【事実】第5世代以降の取得経験値は「自分と相手のレベル差」を使い、**相手よりレベルが低いと多くもらえ、高いと減る**。しあわせタマゴ ×1.5、よその国・ゲームのポケモン ×1.5（Serebii 同ページ）。
- 【推測】三乗の曲線なので、1レベルに要る量は Lv が2倍で約4倍。相手の経験値もレベルに比例して増えるので、体感の「1レベルあたりの戦闘数」は曲線ほどは伸びない。

**育て直しを楽にする仕組み**
- 【事実】がくしゅうそうち（初期）は持たせた1匹が戦闘経験値の半分を得る（Serebii）。
- 【事実】X・Y（2013）でがくしゅうそうちを大事な物に変え、場の1匹は100%、ほかの手持ち全員にもおまけ経験値。切ることもできる。増田順一（GAME FREAK）の理由は「たくさんのポケモンを育ててほしい」（Game Informer）、「ネットやスマホで遊ぶ時間が減ったので、楽に・気持ちよく進めるように」。捕まえても経験値が入るようにした（My Nintendo News 2013-10-15）。https://mynintendonews.com/2013/10/15/masuda-explains-fairy-type-introduction-and-why-raising-pokemon-is-easier-in-x-y/ / https://www.gameinformer.com/b/features/archive/2014/02/14/afterwords-unabridged-pokemon-x-and-y.aspx
- 【事実】剣盾（2019）は常に ON に。理由は「前作でほとんどの人が ON のままだったから」（Niche Gamer 見出し、抜粋）。https://nichegamer.com/pokemon-sword-and-shield-producer-exp-share-is-always-on-because-most-players-had-it-always-on-before
- 【事実】けいけんアメ：XS 100 / S 800 / M 3,000 / L 10,000 / XL 30,000。XL 1個で Lv1→Lv31。Lv1→100 は XL 27〜42 個（タイプで違う）。剣盾はマックスレイド、SV はテラレイドの報酬が主（Bulbapedia・GameWith、抜粋）。https://bulbapedia.bulbagarden.net/wiki/Exp._Candy / https://gamewith.net/pokemon-scarletviolet/article/show/37181
- 【推測】「アメ」は**育て直しを戦闘ゼロで済ませる道**。レイド（協力ボス）の報酬にしたのは、育て直しの手間を協力プレイの理由に変えるため、と読める（開発者の発言は見つからなかった）。

### 1-2. ドラゴンクエストモンスターズ
- 【事実】ジョーカー3：配合で生まれた子は**親が Lv99 でも必ず Lv1**。配合には全員 Lv10 以上が要る。**子の Lv1 の能力＝両親の能力の合計÷4**（game8「配合のメリットとデメリット」）。https://game8.jp/dqmj3/46863
- 【事実】ジョーカー/ジョーカー2：素のレベル上限は50。+値が +5 で上限75、+10 で100。+5 には親のレベル合計21以上、+10 には40超が要る。配合のたびに強い方の +値が +1。スキルポイントは貯めた分の半分を引き継ぐ。ジョーカー2プロ以降は親のレベル合計の条件をなくし、上限75は +4 で届く。親のレベル合計21〜40なら弱い方の +値の半分、41以上なら全部を足す（dragon-quest.org wiki）。https://dragon-quest.org/wiki/Monster_synthesis
- 【事実】DQM3（魔族の王子、2023）：+値の仕組みを廃止。子の初期能力は両親の合計の1/4。**両親が Lv100 だと子の能力上限が基本値の+20%**（例 HP 1500→1800）（Game8 英語版）。https://game8.co/games/DQM-Dark-Prince/archives/438970
- 【事実】DQM3：子は両親のスキルポイントの半分を引き継ぐ。**配合のおすすめレベルは序盤 Lv10、中盤〜終盤 Lv20、クリア後 Lv100**（game8）。https://game8.jp/dqm3/558012
- 【事実】DQM3 のレベル上げ（Game8 英語版、抜粋）：序盤の推奨 Lv10 の場所で1戦 約80〜150。中盤はメタル系で1匹 約5,000〜15,000。終盤メタルキング 約480万、倍率はボーナス玉×2 とトレーニングメダル×1.5 で計 3.5倍。
- 【事実】新作「The Withered World」（2026年の記事）：配合は親が Lv10 以上、ランクが上がるおまけあり（Siliconera 2026-07-23）。https://www.siliconera.com/dragon-quest-monsters-the-withered-world-synthesis-and-details-shared/
- 【推測】DQM の「Lv1 に戻る」は、**能力の1/4引き継ぎ＋スキル半分＋上限アップ**で「戻っても前より強い」と分かるから耐えられる。さらに**配合に必要なのは Lv10〜20 だけ**なので、育て直しの1周が短い。

### 1-3. パルワールド
- 【事実】1.0 の上限は Lv80（0.6.0 で65）。プレイヤーの合計経験値：Lv10 5,510 / Lv15 21,287 / Lv20 56,840 / Lv30 273,624 / Lv50 2,378,134 / Lv80 45,859,908。1レベル分は Lv1 50、Lv10 1,900、Lv30 34,546、Lv50 255,059。**パルは別の表**（Lv80 合計 144,829,235）（palworld.wiki.gg）。https://palworld.wiki.gg/wiki/Level
- 【事実】早期アクセス版の表では Lv50 合計 約1,072万（Game8・allthings.how、抜粋）。版で大きく違う。
- 【事実】2024年、**Lv40 を超えると急すぎる**との不満が集まった。「Lv40〜50 で楽しさが全部消えた」との声、曲線をもっと早くから緩やかに上げてほしいとの提案（VideoGamer, 2024-06-29 更新）。https://www.videogamer.com/news/palworld-players-say-the-xp-curve-is-too-steep-at-higher-levels
- 【推測】Lv10→30 で1レベル分が約18倍、Lv30→50 で約7倍。指数に近い。終わりの急な壁は嫌われる、という実例。

### 1-4. モンスターファーム・デジモン
- 【事実】モンスターファームはレベルが無く、週ごとの修行で能力が伸び、**寿命（週）**が減る。疲れ・ストレスでも寿命が減る（LegendCup FAQ、抜粋）。https://www.legendcup.com/faq-mrds-lifespan-info.php
- 【事実】デジモンストーリー サイバースルゥース：退化すると ABI（上限を上げる値）が増え、退化前のレベルが高いほど多い（Steam の掲示板・攻略記事、公式の数字は見つからなかった）。https://www.gamerevolution.com/guides/364153-digimon-story-cyber-sleuth-hackers-memory-abi-guide-raise-digimons-abi
- 【推測】どちらも「戻す・寿命で終わる」ことを**次の世代を強くする材料**にしている（DQM と同じ考え）。

### 1-5. ロブロックスの人気ゲーム
**Blox Fruits**
- 【事実】上限：通常の経験値は Lv2800 まで、残り200は島の秘密40個（1つ5レベル）で Lv3000（allthings.how・ファンサイト、抜粋）。https://allthings.how/blox-fruits-how-to-get-level-3000-island-secrets/
- 【事実】1レベル分の式はファンサイトの推定で ceil(2×Lv^2.3＋84)、Lv2800 まで合計 約1,438億（rblxguide、公式ではない）。Fandom wiki は合計 約1,128億（抜粋）。https://rblxguide.com/games/blox-fruits/updates/blox-fruits-leveling-guide / https://blox-fruits.fandom.com/wiki/Levels
- 【事実】海1 Lv1〜700、海2 700〜1500、海3 1500〜2550(+)。クエスト1回の経験値：Lv1〜15 は 約250〜500、Lv30〜60 は 約800〜1,200、Lv625〜700 は 約13,000、Lv2350〜 は 約170,000。島が変わるたびに報酬が段で上がる。時間の目安：パス無しで全体 80〜120時間、2倍で 40〜60時間（bloxmeta、数字に食い違いあり）。https://bloxmeta.gg/games/blox-fruits/guides/fastest-leveling-guide
- 【推測】式で Lv1 は 86、Lv10 は 約483。最初の島のクエスト1回（250〜500）で**序盤はクエスト1回≒1〜数レベル**。島ごとに報酬が跳ねるので、**レベル帯ごとに「速い→遅い」をくり返すのこぎり型**。

**Dungeon Quest（ダンジョン周回型）**
- 【事実】1レベル分が**毎レベル13%ずつ増える**（指数）。上限なし。Lv1 は 約84、Lv118 で 約1.36億。Desert Temple 1回 Easy 約774 / Medium 約1,026 / Hard 約1,662（Fandom wiki、抜粋）。https://dungeonquestroblox.fandom.com/wiki/Levels
- 【事実】続編 Reborn：ダンジョンの入場条件 Lv1 / 20 / 40 / 60 / 80。VIP ×1.2、経験値薬 ×2、フレンド1人 +3%（上限30%）。**6分のクリアは12分の倍の速さで上がる**、6分×3回の方が20分×1回より良い（allthings.how）。https://allthings.how/dungeon-quest-reborn-how-to-farm-xp-and-level-up-fast/
- 【推測】Lv1〜 の必要量 84,95,107,121,137,155… なので、**最初の Desert Temple Easy 1回で約6レベル**。入場条件が20刻みなので、1つのダンジョンを約20レベル分周回する作り。

**Pet Simulator 99・アニメ系**
- 【事実】PS99：熟練（Mastery）は各最大99。ペットのレベルを99にする薬がある（Destructoid の更新記事、抜粋）。ペット1匹のレベル曲線の数字は**見つからなかった**。
- 【事実】Anime Vanguards 上限100、Project Mugetsu は 100→185→250 と更新で上限を上げた、Clover Retribution 250（各攻略記事、抜粋）。https://www.sportskeeda.com/roblox-news/anime-vanguards-level-milestones-all-rewards-level
- 「最初の1回の遊びで何レベル」「1時間で何レベル」の信頼できる数字は、Blox Fruits・Dungeon Quest 以外は**見つからなかった**。

**Roblox 公式の指針**
- 【事実】オンボーディング（最初の数分）の文書：**最初のレベルは必要量を低くして、すぐ上がるようにする**。必要量は Configs で再起動なしに調整、Experiments で新規の人を分けて試せる。最初の遊びはお祝いの場面で終える。短期・中期・長期の目標を見える所に出す。成功は Day1 の戻り率で測る。https://create.roblox.com/docs/production/game-design/onboarding
- 【事実】DevForum の議論：「Lv10 に1時間で届かせたいなら、そこまでの合計÷60分＝1分あたりの量」のように**時間から逆算**する（2021）。https://devforum.roblox.com/t/level-up-xp-formula/1542432

---

## 2. ゲームデザインの一般論

### 曲線の型
- 【事実】Pascal Luban（Game Developer, 2018-12-11）：
  - **直線**（毎回 +c）：簡単だが、序盤が遅すぎるか後半が速すぎる。
  - **指数**（毎回 ×Y、例 1.4）：Y の調整が難しい。低いと平ら、高いと後半に届かない。
  - **差が一定ずつ増える型**（二次）：序盤は楽で、着実に重くなり、暴れない。**一番の妥協点**。計算後に手で直す（Supercell の例）。早い段階の壁が長すぎると辞める。https://www.gamedeveloper.com/design/quantitative-design---how-to-define-xp-thresholds-
- 【事実】Raph Koster（AGC 2016 の講演）：レベルは「**1レベルに何回勝てばよいか**」で決めると速さが読める。必要量はいじらず、敵の数・報酬を変えて調整する。DAoC で曲線に小さな**段差**を作ったら、そのレベルでの離脱が 1〜3% → **22%** に（Dave Rickey、質疑）。https://www.raphkoster.com/?p=30047
- 【事実】カジュアルゲームの例（Kladova, Game Developer 2020-08-10）：最初の3〜5回で最初のレベル、30〜60回で 7〜15レベル、その後は上手い人で10回に1回、下手な人で20回に1回。序盤は速く、後は遅く。https://gamedeveloper.com/design/creating-a-casual-game-progression-curve
- 【事実】Villar ら 2013（32実験のまとめ）：進み具合の表示は「初め速く後で遅い」と離脱が減り、「初め遅く後で速い」と増える（同じ知識庫の research/RESEARCH_HOOK_PSYCHOLOGY_2026-11-06 より）。
- 【事実】Roblox のゲームを40時間記録した人：もらえる量が一定で必要量だけ増えると「上手くやってるのに止まっている」と感じ、プレイヤーは自分のせいにする。残りを見せると良い。https://dev.to/jim_l_efc70c3a738e9f4baa7/what-logging-40-hours-of-a-roblox-game-taught-me-about-designing-progression-50j1
- 【事実】WoW：クラシックの Lv60 まで新規で100時間超、最近の拡張は20時間未満。Dragonflight で Lv1〜60 の必要量を平均約57%減らした（各記事、抜粋）。https://www.denofgeek.com/games/world-of-warcraft-dragonflight-leveling-time-estimates

### 何分ごとにレベルを上げるか・同じ所を何回
- 「最初の何分で何レベル」「後半は何分空ける」を数字で示した **GDC 講演は見つからなかった**。上の例（最初の3〜5回、Roblox の「最初は低く」、Kladova の10〜20回に1回）が一番近い。
- 「同じ場所を何回遊ばせるか」の数字も、直接の物は**見つからなかった**。Dungeon Quest Reborn の入場条件（20レベル刻み）と、Blox Fruits の島（25〜150レベル刻み）が実例。
- 【推測】まとめると：①最初の遊び（〜10分）で3〜5レベル、②最初の30分は5〜10分に1回、③その後は1回の周回（数分）に約1レベル、④帯の終わりは2回に1回くらいまで遅くしてよいが、**帯の入口でまた速くする**（のこぎり型）。

---

## 3. 使い方のまとめ（一般論）【推測】
- 決め方は Koster 式：先に「1 つのレベル帯を何回の遊びで抜けるか」を決めて、1 回の経験値を逆算する。直線の必要量のまま敵の経験値を上げると後半ほど速くなるので、少し二次の曲線（例：次まで ＝ round(20 ＋ 4×Lv ＋ 0.12×Lv²)）にして、帯の入口で報酬を段で上げる「のこぎり型」にする。帯の境目に段差を作らない。
- 育て直し（配合・進化で Lv1 に戻る）があるなら、能力の引き継ぎ（両親の合計÷4 など）・追いつきの倍率（手持ちより低い間は多くもらえる）・控えにも配る・協力ボスの報酬の経験値アメ、で「戻っても前より強い」と分かるようにする。数字は外に出して、実際の 1 回の時間と経験値を記録して比べる。

---

## 見つからなかった物
- 経験値の「何分ごと」を数字で示した GDC 講演。
- Pet Simulator 99 のペットのレベル曲線、アニメ系 RPG の「最初の1時間で何レベル」。
- DQM3 で子のレベル上げを特に速くする専用の仕組み（ジョーカー3 で「必ず Lv1」は確認）。
- がくしゅうそうちを常時 ON にした理由の、増田さん本人の長い原文（見出しと要約のみ）。
