# ダンジョンの部屋の変化 2026-11-05

外部の調べ物のまとめ。決定事項ではない。Roblox などの小さいダンジョンの部屋の作り方を調べた。ボスの戦い方は同じ知識庫の research/RESEARCH_BOSS_COMBAT_2026-11-05.md（あれば）を見る。
信頼度：高＝公式・本人、中＝攻略、低＝ファン。※＝検索抜粋のみ。

## 1. 出発画面
- 【事実・中】Dungeon Quest Reborn：地図と難度を選び Play。[攻略](https://allthings.how/dungeon-quest-reborn-beginner-guide-lobby-npcs-gear-and-difficulty/)
- 【事実・中】Blox Fruits：チップで開始。[攻略](https://www.touchtapplay.com/how-to-do-raids-in-blox-fruits/)
- 【事実・中】Anime Vanguards：装備した駒だけ出せる。[攻略](https://allthings.how/anime-vanguards-on-roblox-how-to-get-and-equip-units/)
- 【事実・中】ポケモンのレイド：タイプ・星・影を見せる。[攻略](https://www.ggrecon.com/guides/pokemon-scarlet-violet-tera-raid-battles)
- 【事実・高】MH Rise：キャンプでも装備を替えられる。[任天堂](https://www.nintendo.com/en-gb/News/2021/March/MONSTER-HUNTER-RISE-Guide-Hunting-1945195.html)
- 【事実・中】Hades：難度は出発の窓で選ぶ。[RPG Site](https://www.rpgsite.net/feature/10287-hades-pact-of-punishment-heat-modifiers-and-how-to-maximize-your-rewards)

## 2. 部屋の変え方
- 【事実・高】マリオ：1面1概念。教える→発展→ひねり→締め。[林田氏](https://www.gamedeveloper.com/design/the-secret-to-i-mario-i-level-design)
- 【事実・中】夢をみる島：床スイッチ、罠、横視点。[Game8](https://game8.co/games/LoZ_Links_Awakening/archives/Tail-Cave)
- 【事実・中】知恵のかりもの：岩で穴を埋める。[NL](https://www.nintendolife.com/guides/zelda-echoes-of-wisdom-suthorn-ruins-dungeon-walkthrough)
- 【事実・中】Dungeon Quest：片方だけ正しい分かれ道。[攻略](https://itemlevel.net/dungeon-quest-reborn-complete-dungeon-guide/)
- 【事実・中】Minecraft Dungeons：ボスは固定、道はランダム。[Shacknews](https://shacknews.com/article/117456/minecraft-dungeons-preview-adventure-around-the-block)

## 3. ダンジョンどうしの差
- 【事実・中】Dungeon Quest：ボスの解き方が違う。[攻略](https://itemlevel.net/dungeon-quest-reborn-complete-dungeon-guide/)
- 【事実・低】Dungeon Heroes：10か所でボスと鍵が別。[ファン](https://dungeon-heroes.pages.dev/dungeons/)
- 【推測】骨組みは同じで、題材と解き方を替える。

## 4. 間の取り方
- 【事実・中】Pikmin：敵なしの階はボス階の前後に多い。[wiki](https://www.pikminwiki.com/Rest_sublevel)
- 【事実・中※】Hades：ボス前に店が確定。[攻略](https://primagames.com/gaming/hades-campaign-encounters-guide/2)
- 【事実・中】夢をみる島：中ボス後に妖精とワープ。[Thonky](https://thonky.com/zelda-links-awakening/tail-cave)

## 5. 安い仕掛け
- 【事実・高】[レバー](https://create.roblox.com/docs/ui/proximity-prompts)、[門](https://create.roblox.com/docs/physics/constraints/prismatic)、[消える床](https://create.roblox.com/docs/tutorials/use-case-tutorials/scripting/basic-scripting/fading-trap)は公式手順あり。
- 【事実・中】床スイッチ：Touched は何度も起きる。[DevForum](https://devforum.roblox.com/t/2475005)

## 見つからなかった物
MH の受付画面、Hades の扉の報酬表示の出典、ボス前回復の開発者の話、DQビルダーズ・カービィ・原神の部屋、落石の作り方。

## 調べ物から組んだ小さいダンジョンの型の例【推測】
1. 入口に1画面：ボス、弱い属性、出せる駒、大きな出発ボタン。前回の組のまま1タップで出られる。
2. 部屋ごとに仕掛けを1つ（床スイッチ→落石→レバーの門と中ボス）。1人でも解ける。
3. 主役の敵を近接、遠距離、突進と替える。
4. ボス前に敵なしの休み部屋：全回復、確定の箱、静かな曲。
5. 鍵の演出は10秒以内、2回目は飛ばせる。
6. 部屋を部品にし、次のダンジョンは仕掛けとボスの解き方を替える。

否定的な点：ボス3〜5分なら部屋は計1〜2分しかない。
