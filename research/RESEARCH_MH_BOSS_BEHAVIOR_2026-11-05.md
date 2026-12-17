# モンスターハンター型の大型ボスの動きの調査（立ち回り・予兆・ひるみ/怒り/疲れ・序盤モンスター・巨体の当たり）2026-11-05

外部の調べ物のまとめ。決定事項ではない。ある Roblox の試作の大型ボス（頭・甲羅・背の水晶・4本足の亀型）を MH 型に作り直すために調べた。ほかのボスにも使える。
名前と絵はまねしない。使うのは仕組みと数字の考え方だけ。
関連（ここでは繰り返さない）：同じ知識庫の research/RESEARCH_BOSS_COMBAT_2026-11-05.md、research/RESEARCH_ENEMY_BOSS_GORE_2026-10-25.md（あれば）。

## 読み方と、調べられなかった事
- 【事実】は出典にそう書いてあった事、【推測】は調べ役の見立て。信頼度は 高＝公式・本人／中＝ゲームのデータを抜き出した資料・よく更新される攻略／低＝プレイヤー投稿。
- MHRise の数字は [mhrice](https://mhrise.mhrice.info/monster.html)（ゲームのデータを抜き出した一覧。Capcom の公式ではない）。表は読み取りで列がずれる所があり、Volvidon の怒り・回転中の行だけ HTML で確かめた。ほかの4体は確かめの余地がある。
- 見つからなかった物：
  - 旋回の速さ、攻撃の間の止まる秒数、隙の秒数（MH の公式資料も、データの整理も。[Diablos のページ](https://www.monsterhunterwiki.org/wiki/Diablos_(MHWorld))の始動・持続・硬直の列は 0 で使えない）
  - モンスターの AI や動きを扱う GDC / CEDEC の講演（CEDEC 2025 は辻本氏の基調講演と、中止された最適化の講演のみ。[gamebiz](https://gamebiz.jp/news/407904)、[Game*Spark](https://www.gamespark.jp/article/2025/07/09/154837.html)）
  - 咆哮や音の設計についての開発者の話
  - 体の押し出しの仕様、足の下を歩けるかの公式の説明（下の5節は間接の証拠だけ）
  - Gammoth の予兆と足踏みの秒数、Radobaan・Dodogama が壁に当たった時の動き、Lagombi の滑り
  - Great Izuchi・Great Jagras の開発者の話
  - Capcom の Sunbreak アニメーション記事は URL が 404 で本文を読めなかった（[Capcom の記事の URL](https://news.capcomusa.com/2023/04/07/animating-the-monsters-of-sunbreak)）。「始動の動きで何が来るか分かる」という話は検索の抜粋のみで、低扱い。

## 1. 攻撃の合間の動きと、攻撃の選び方
- 【事実・中】MHW の AI は THK（Think Table）というファイルで、**場面ごとに別の表**になっている（戦闘中・探索中・目つぶし中・怒り始め・プレイヤー発見など）。全体で共有する表もある。怒りの倍率は AGR、道順の目印は SOBJ という別のファイル。[Nexus のMod説明（検索の抜粋）](https://www.nexusmods.com/monsterhunterworld/mods/6783)
- 【事実・中】その表の条件には、**目標との距離（3D・2D・高さ）、目標の角度（左回り・右回りの範囲）、怒り中か、怒りの残り時間、疲れの残り時間**があり、分かれ道は `random(chance)` の**確率**で書く。[Leviathon Language Reference](https://github.com/Ezekial711/MonsterHunterWorldModding/wiki/Leviathon-Language-Reference)
- 【事実・低】Mod 作者の注意：距離の条件のあとに距離を詰める動きが続く事が多く、抜くと AI が回り続けたり落ちたりする。つまり「遠い→近づく」が攻撃とセットで入っている。[Nexus の投稿（検索の抜粋）](https://www.nexusmods.com/monsterhunterworld/mods/6783?tab=posts)
- 【事実・低】MH は技の途中で取り消す事が少なく、目標を追う動きも控えめ、という批評。[HotPocketHPE](https://hotpockethpe.neocities.org/essays/mhcohost)
- 【事実・中】Volvidon の転がりは左右の張り付きと後ろの張り付きを払う種類がある（横・後ろに立つ人への技が別にある）。[検索の抜粋、Rise の攻略](https://game8.co/games/Monster-Hunter-Rise/archives/318624)。Radobaan の攻撃は頭の向きへ転がるのが主で、横の突進と尾の払いが例外。[GamerGuides](https://gamerguides.com/monster-hunter-world/guide/walkthrough/bestiary/radobaan)
- 【推測】MH の秒数は取れなかった。「向きを変える→止まる→技→長めの硬直」を技の表の順に並べ、距離×角度の組ごとに候補を2つ持ち、確率で選ぶ形にすれば、同じ作りになる。

## 2. 地面の印なしの予兆
- 【事実・高】藤岡氏：序盤のモンスターは教える役で、攻撃は単純で予兆が分かりやすい。突進なら「よけて、それから攻撃する」と伝わる。[Vice](https://vice.com/en/article/the-developers-of-monster-hunter-explain-what-its-like-to-build-monsters)
- 【事実・中】体の予兆の例（MH3U の攻略）：
  - Volvidon：かがむ＝舌、丸まる＝飛びかかり、頭を引く＝吐く、泡立つ＝蒸気。[GamerGuides](https://gamerguides.com/monster-hunter-3-ultimate/guide/the-monsters/fanged-beasts/volvidon)
  - Uragaan：頭をゆっくり上げる＝あごの叩きつけ、体を震わせる＝ガス。[GamerGuides](https://www.gamerguides.com/monster-hunter-3-ultimate/guide/the-monsters/brute-wyvern/uragaan)
- 【事実・中】Volvidon は**転がる方向へ傾いてから**転がる。[検索の抜粋、SegmentNext](https://segmentnext.com/how-to-defeat-volvidon-in-monster-hunter-rise)
- 【事実・中】音の予兆：Barroth は汽笛のような鋭い音のあと、直線に突進。[Fextralife（検索の抜粋）](https://monsterhunterrise.wiki.fextralife.com/Barroth)
- 【事実・中】咆哮はハンターを短く止める。強い咆哮は長く、Rise には耳栓で消せない段もある。怒り中だけ強い段になるモンスターもいる。[Earplugs（Rise）](https://monsterhunterrise.wiki.fextralife.com/Earplugs)、[Earplugs（Wilds）](https://monsterhunterwiki.org/wiki/Earplugs_(MHWilds))
- 【事実・高】疲れは大量のよだれ、弱った時は足を引きずって逃げる。体の様子で状態を見せる。[MH4U 公式マニュアル](https://game.capcom.com/manual/MH4U/en/page-47.html)
- 【事実・中】腹の大きさでも状態が分かる（Great Jagras）。[Push Square](https://www.pushsquare.com/news/2018/02/guide_monster_hunter_world_great_jagras_-_how_to_beat_it_weaknesses_and_strategies)
- 【推測】Roblox の子どもは床の赤に慣れている（既存の調査）。床の印を全部なくすのは賭け。**軽い技は体と音だけ、一番重い技だけ弱い印を残す**案から試す。

## 3. ひるみ・転倒・部位破壊・怒り・疲れと肉質
### 肉質
- 【事実・中】肉質は 0〜100 で、当たった傷が通る割合。**物理 45 以上、属性 20 以上が弱点**。肉質×切れ味の補正が **25 以下だと弾かれる**。[Kiranico](https://mhworld.kiranico.com/guide/understanding-monster)
- 【事実・中】状態で肉質が変わる：Tetranadon は膨らんだ胴が 40→45、Barroth は泥で属性の効き方が変わる（火 40→0、水 0→50）。[Tetranadon](https://mhrise.mhrice.info/monster/092_00.html)、[Barroth](https://mhrise.mhrice.info/monster/044_00.html)
- 【事実・中】壊すと、その部位が柔らかくなる事がある。[Game8（検索の抜粋）](https://game8.co/games/Monster-Hunter-Wilds/archives/500405)

### MHRise の数字（mhrice）
| モンスター | 体力 | 頭の肉質（斬/打） | 頭のひるみ | 足のひるみ | 部位破壊 | 怒りの値（下位） | 怒り秒 | 疲れ秒 | 動き 怒り/疲れ | 攻撃 怒り |
|---|---|---|---|---|---|---|---|---|---|---|
| [Great Izuchi](https://mhrise.mhrice.info/monster/098_00.html) | 3000 | 80/80 | 180 | 前脚160 | 頭360・尾320 | 400 | 90 | 60 | ×1.1/×0.9 | ×1.1 |
| [Volvidon](https://mhrise.mhrice.info/monster/062_00.html) | 3800 | 55/50 | 180 | 前脚130 | 背中300 | 300 | 60 | 120 | ×1.1/×0.9 | ×1.3 |
| [Tetranadon](https://mhrise.mhrice.info/monster/092_00.html) | 4500 | 65/70 | 300 | 脚500 | 頭300・甲600・胴400 | 1000 | 90 | 60 | ×1.1/×0.9 | ×1.1 |
| [Barroth](https://mhrise.mhrice.info/monster/044_00.html) | 3800 | 22/25 | 300 | 脚190 | 頭500・脚380・尾520 | 450 | 130 | 60 | ×1.1/×0.85 | ×1.1 |
| [Diablos](https://mhrise.mhrice.info/monster/007_00.html) | 4500 | 不明（MHW で 45/63） | 230 | 脚220 | 頭350・胴350・尾500 | 550 | 90 | 90 | ×1.05/×0.92 | ×1.2 |

- 【事実・中】足を引きずる体力は 16〜25%（下位は 18〜25%）。同じ出典。
- 【推測】ひるみの値を体力で割ると、頭 4.7〜7.9%、足はおおむね 3.4〜5.3%（Tetranadon の足 11% は例外）。部位破壊はひるみの 1〜2 倍。体力はクエストで倍率が掛かるので、割合は目安。
- 【推測】「怒りの値」は受けた傷の合計と読めるが、出典に定義は無い。読みが正しければ体力の 8〜22%ごとに怒るので、**怒りは一度きりでなく何度も入る**。今の案の「体力半分で怒る」より波が多い。

### 流れ
- 【事実・中】ひるみは部位の値を削り切ると起きる。角・尾を壊すと必ずひるみ、足・腕はときどき。ひるむと短く倒れる事がある。怒りは「しばらく戦うと」起きる。[Kiranico](https://mhworld.kiranico.com/guide/understanding-monster)
- 【事実・中】足を続けて叩くと隠れた値が溜まり転ぶ。**しばらく足を叩かないと値は戻る**。[Samurai Gamers](https://samurai-gamers.com/monsterhunterworld/hidden-mechanics/)
- 【事実・高】行動でスタミナが減り、切れるとよだれを垂らし攻撃が弱まる。食べて回復する。[MH4U 公式マニュアル](https://game.capcom.com/manual/MH4U/en/page-47.html)
- 【事実・中】Diablos の突進の表には技ごとのスタミナの列がある（30〜60、列のずれの可能性あり）。[wiki](https://www.monsterhunterwiki.org/wiki/Diablos_(MHWorld))
- 【事実・中】疲れると一部の技が失敗する：Volvidon の吐きつけ。[GamerGuides](https://gamerguides.com/monster-hunter-3-ultimate/guide/the-monsters/fanged-beasts/volvidon)
- 【事実・低】怒りと疲れは同時に起きず、怒りが終わった時に疲れへ移る、というプレイヤーの話。[Steam](https://steamcommunity.com/app/582010/discussions/0/3410929406907564527)

## 4. 序盤・重いモンスターの動き
- 【事実・中】Great Jagras：動きは遅く、前足が主。腹がふくれると危険になる。胸を壊すと吐いて弱い状態に戻る。[Push Square](https://www.pushsquare.com/news/2018/02/guide_monster_hunter_world_great_jagras_-_how_to_beat_it_weaknesses_and_strategies)。転がりは背の方へ少し傾くのが合図で、続けて出す事もある。[Great Jagras の攻略の検索抜粋](https://samurai-gamers.com/monsterhunterworld/great-jagras-monster-guide/)
- 【事実・中】Kulu-Ya-Ku：岩を持って飛びかかる以外は、つつきと突進だけ。ひるむと岩を落とす。[検索の抜粋](https://www.pcgamer.com/monster-hunter-world-monster-guide-where-to-find-them-and-how-to-beat-them/)
- 【事実・中】Great Izuchi：突進・3回転・粘る唾・尾。**尾が地面に刺さって抜く間が隙**。子分は2匹。[Gamepressure](https://www.gamepressure.com/monster-hunter-rise/the-great-izuchi/zbea50)
- 【事実・中】Tetranadon：丸呑みで膨らみ、遅いが攻撃が強い。胴を叩くと元に戻る。[Samurai Gamers](https://samurai-gamers.com/monster-hunter-rise/tetranadon-monster-guide/)、[検索の抜粋](https://www.gamepressure.com/monster-hunter-rise/tetranadon/z1ea56)
- 【事実・中】Volvidon の転がり：直線で、横へ動けばよけられる。[検索の抜粋](https://segmentnext.com/how-to-defeat-volvidon-in-monster-hunter-rise)。転がり中に叩くと倒れる。[GamerGuides](https://gamerguides.com/monster-hunter-3-ultimate/guide/the-monsters/fanged-beasts/volvidon)
- 【事実・中】**データの裏付け**：Volvidon の「転がり中」は別の部位で、ひるみ値 **10**（ほかの部位は 110〜300）、肉質 **75/75**（ほかは 30〜55）。HTML で確かめた。[mhrice](https://mhrise.mhrice.info/monster/062_00.html)
- 【事実・中】Uragaan の転がり：ほぼ直線で、止まり切ってから武器を出す。[GamerGuides](https://www.gamerguides.com/monster-hunter-3-ultimate/guide/the-monsters/brute-wyvern/uragaan)。転がり中に当てると倒れて腹を見せる、転がりのあと必ず倒れる、という記述もあるが作品ごとに割れる。[Gaming Instincts](https://www.gaminginstincts.com/?p=30888)。後の作品は曲がる転がり、追う転がりが足され、**読みにくい技は上位へ回す**形。[Samurai Gamers](https://samurai-gamers.com/monster-hunter-generations/uragaan/)、[GamerGuides](https://gamerguides.com/monster-hunter-3-ultimate/guide/the-monsters/brute-wyvern/steel-uragaan)
- 【事実・中】Radobaan：背の骨を叩き落とすと転がりが遅くなり、途中で止まり、横に倒れる。[GamerGuides](https://gamerguides.com/monster-hunter-world/guide/walkthrough/bestiary/radobaan)
- 【事実・中】突進→激突：Barroth は壁を背にして誘うと **1〜2秒**の隙。[Fextralife（検索の抜粋）](https://monsterhunterrise.wiki.fextralife.com/Barroth)。Diablos は壁に角が刺さり数秒止まる。[PowerPyx](https://www.powerpyx.com/monster-hunter-world-diablos-large-monster/)
- 【事実・中】Gammoth：頭・鼻・4本足が壊せる。足の雪のよろいを壊せる。鼻を前へ叩きつける。[Gammoth (MHGen)](https://monsterhunterwiki.org/wiki/Gammoth_(MHGen))、[GamerGuides](https://gamerguides.com/monster-hunter-generations/guide/the-bestiary/fanged-beasts/gammoth)
- 【推測】読みやすい理由は三つ：予備の動きが大きい、進む線が直線、終わりに見て分かる隙がある。

## 5. 巨体の当たりとカメラ
- 公式の説明は見つからなかった。間接の証拠だけ：
  - 【事実・中】Uragaan のあごは下にいるハンターに当たる、足の近くに居ろという攻略。[GamerGuides](https://www.gamerguides.com/monster-hunter-3-ultimate/guide/the-monsters/brute-wyvern/uragaan)
  - 【事実・中】Radobaan は体の下から攻めると少し守られる、という攻略。[GamerGuides](https://gamerguides.com/monster-hunter-world/guide/walkthrough/bestiary/radobaan)
  - 【事実・低】Wilds で体の下に入ると、カメラが体の中に入り、モンスターが消えて見える、という投稿。[Steam](https://steamcommunity.com/app/2246340/discussions/0/599646660884204532)
  - 【事実・低】MH 以外（Conan Exiles）では、突進が相手の位置へ入り込む、体の当たりで壁へ押し込まれる不具合の報告。[Funcom](https://forums.funcom.com/t/large-enemies-getting-player-stuck-inside-of-them/148181)
- 【推測】上の話から、足の間や腹の下には入れる作りが多いと読める。ただし押し出しの強さは不明。
- 【事実・中】Wilds のカメラ：距離の初期値 4、攻略は 10 を勧める。カメラを目標から大きく外すと追尾が切れる（どちらも検索の抜粋）。[Game8](https://game8.co/games/Monster-Hunter-Wilds/archives/500227)、[Icy Veins](https://icy-veins.com/monster-hunter-wilds/news/monster-hunter-wilds-more-settings-you-should-change)
- 【事実・低】最大にしても画面に収まらないモンスターがある、という不満。[Steam](https://steamcommunity.com/app/2246340/discussions/0/501693855099276963)
- 【事実・中】Rise の注目カメラは押すと近くのモンスターへ向く。[ggrecon](https://ggrecon.com/guides/monster-hunter-rise-lock-on)

## 6. Roblox の前例
- 【事実・中】[Monsterblox Hunter: sunstar crystal](https://www.roblox.com/games/17654630194)：MH を元にした開放世界の狩りで、アルファ版。多くが未完成と作者が書く。
- 【事実・低】「Roblox Monster Hunter World Test」という試作が、ある作者のプロフィールに並ぶ。説明に MHW のモデルを使うとあり、**権利の面でまねしない**。[プロフィール](https://www.roblox.com/users/124725993/profile/)
- 【事実・中】近い物：Kaiju Universe は自分が怪獣になる遊びで、MH 型ではない（検索の抜粋のみ）。How to Train Your Dragon の Red Death 戦は島でのボス戦で、狩りの流れの話は無い。[DevForum](https://devforum.roblox.com/t/creator-spotlight-generalgory-on-making-toothless-fly-in-how-to-train-your-dragon/3907262)
- 人気のある完成した「動き回る巨大ボスと MH 型で戦う」Roblox ゲームは**見つからなかった**。検索の範囲が狭いので、無いとは言い切れない。

## 例：亀型の大型ボスに当てはめた調整の出発点【推測。秒数は MH の値でなく、3〜5分の戦いへ縮めた案】
1. **攻撃の選び方**：距離（近・中・遠）×角度（前・横・後ろ）の表にして、各マスに候補2つと確率。遠いマスには必ず近づく動きを入れる。後ろのマスには尾か後ずさりの技を1つ。
2. **部位の値**：ひるみは頭で全体力の約6%、足で約4%。部位破壊はひるみの2回分。足は何秒か叩かないと値が戻る作りにして、続けて叩いた人に転倒を渡す。
3. **肉質**：頭80、足50、背の水晶45、甲羅25以下。甲羅は弾く音と火花で「ここは違う」と見せる。壊れた部位は上げる。
4. **怒り**：動き×1.1、攻撃×1.2 まで。新しい技は足さない。MH は60〜130秒。3〜5分の戦いなので約30秒で試す。
5. **疲れ**：動き×0.85〜0.9。転がりなど大技でスタミナを減らし、切れたら15秒ほど、水晶の光が弱まり一部の技が失敗する。MH は60〜120秒。
6. **転がりと激突**：曲がらない直線にする。始める前に傾きと音。転がり中は別の部位にして、ひるみ値を普段の約1/10、肉質75。当たると倒れて腹を見せる。水晶の柱にぶつけると MH の1〜2秒より長い約3秒止める。

## 否定的な意見【推測】
- 秒数の根拠は MH から取れなかった。ここは子どもの試遊で決めるしかない。
- 足の下に入れる作りは、Roblox の普通のカメラだと体の中へ入りやすい。カメラの対策なしに入れると MH の不満をそのまま持ち込む。
- 同じ部位を狙う遊びは、スマホの小学生には難しい。頭・足へ自動で向く助けが要るかもしれない。
