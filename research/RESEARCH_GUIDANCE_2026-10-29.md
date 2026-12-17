# 「次にどこへ行くか」の示し方：ほかのゲームの調べ（2026-10-29）

外部の調べ物のまとめ。決定事項ではない。
問い：進む方向を矢印などで見せるか、画面の隅に次にやる事を出すか。調べ役（Claude）が Web 検索 約 30 回。開けなかったページは検索の要約だけを使い、そう書いた。プレイ動画は見ていない。画面の位置は文章で確かめた物だけを事実にした。

## 表

| ゲーム | 画面の中の目印 | 目的の文 | ほかの案内 | 条件 |
|---|---|---|---|---|
| World War Z | あり（公式パッチに marker の修正）。いつも出ているかは未確認 | あり（公式パッチに objective display の修正）。位置は未確認 | ミニマップのオレンジの矢印、仲間は青い丸、マーク（ping） | 未確認 |
| Left 4 Dead 1/2 | 目的地の目印なし | 未確認。ヒントは覚えたら二度と出ない | 光（大事な光を数個・車のライト）、仲間の青い輪郭が壁ごしに見える | 輪郭は仲間が隠れた・遠い時 |
| Back 4 Blood | あり（任務・ホードの出どころ）。濃さを設定で 0〜100% | 位置は未確認。α版で「上の角に目的を」の要望 | ping | 目的が始まってから |
| RE2 Remake | なし（地図だけ） | 未確認 | 地図の部屋の色（赤＝まだ何かある・青＝調べ終わり） | 地図はポーズして開く |
| RE4 Remake | 地図に目的地の印（消せないという不満） | 「HEAD FOR THE LAKE」のような短い指示文 | 黄色いペンキ | 指示文は場面が変わる時 |
| The Last of Us Part II | ふだんはない | 未確認 | 補助機能：L3 でカメラが進む方を向く | 初期はオフ。押した時だけ |
| Dead Space Remake | ロケーター（床に光の線） | 未確認 | 2D の地図 | ボタンを押した時だけ |
| GTFO | ほぼない | 未確認 | 壁・扉の区画の札、端末で探して ping | 声で連携が前提 |
| Deep Rock Galactic | 名前と距離の付いた目印 | あり（右上に主・副目的） | 3D の地図、コンパス、照明弾 | 多くの印はレーザーポインターを持った時だけ |
| Dying Light 2 | 目的の印・ウェイポイント | 近くに来た時だけ出す設定あり | HUD を細かく選べる | 近づいた時・感覚を使った時 |
| Vermintide 2 | 目的のアイコン（近づかないと薄くならない不満） | バナー | タグ付け | 透明度の設定なし（プレイヤーの発言） |

## 主な出典と事実
- World War Z：ミニマップのオレンジの矢印が行く方向、仲間は青い丸（https://gamesbeat.com/world-war-z-hands-on-more-to-do-than-just-shooting-zombie-swarms/）。公式パッチノートに marker・objective display の修正（https://support.saber.games/hc/en/world-war-z-aftermath/articles/january-16-2025-patch-notes-26 ／ …/december-8-2023-hotfix-36）。「何をすべきか全部言うので連携が要らなく感じる」というレビューの批判は出どころ未特定＝未確認
- Left 4 Dead 開発者コメンタリー：大事な光を数個置くだけで人は集まった／車のライトが導く小道具に最適／分かれ道で相談が遅くいらいらさせた → 一本道に（https://left4deadwiki.com/wiki/Developer_Commentary_(Left_4_Dead)）。光が多すぎると行き先を伝えられない（https://www.l4d.com/blog/post.php?id=2129）
- Back 4 Blood：パッチ 1.12 でウェイポイントの前倒し表示を修正、ホードの出どころの印を追加、濃さの設定（Fandom の要約のみ）。α版の記事：一本道でも次が分かりにくい時がある、上の角に目的を（https://www.dualshockers.com/back-4-blood-accessibility-builds-upon-left-4-dead/）
- RE4R：地図の印・指示文への不満と反論（https://steamcommunity.com/app/2050650/discussions/0/3790380616231127272/）
- TLOU2：Navigation Assistance（L3 で進む方を向く）、初期オフ（https://www.playstation.com/en-us/games/the-last-of-us-part-ii/accessibility/）
- Dead Space：1 作目は地図が読まれず、発売 1 か月前にロケーターを足した。賛否あり（https://gamedeveloper.com/design/video-designing-i-dead-space-i-s-immersive-user-interface）
- GTFO：手取り足取りしない、仲間の会話を求める（https://www.pcgamer.com/communicate-or-die-in-hardcore-horror-shooter-gtfo）
- Deep Rock Galactic：右上に目的、印は名前と距離、多くはレーザーポインター時だけ（https://deeprockgalactic.wiki.gg/wiki/HUD）
- Dying Light 2：クエスト表示を近づいた時だけにできる（https://gamesradar.com/dying-light-2-customizable-ui-and-accessibility-options-revealed）

## 一般論
1. 黄色いペンキ論争（2023、RE4R から）：景色がリアルなほど目立たずに導くのが難しく、詰まる人を出さないよう目立つ方へ寄りがち（https://gamesradar.com/debate-over-resident-evil-4-remakes-yellow-paint-resurfaces-as-devs-explain-just-how-much-players-really-need-realism-is-less-immersive）
2. Level Design Book：光・色の対比・目印・視線で導く。看板は見落とされやすい。まず控えめに、試遊で迷った所だけ強く（https://book.leveldesignbook.com/process/blockout/wayfinding）
3. 暗いゲーム（CANARI）：戻り道で迷った人がやめた → 部屋を小さく、大きな目印を置いた（https://www.gamedeveloper.com/design/navigation-and-wayfinding-in-a-quot-dark-game-quot-part-1）
4. 【要約のみ】ミニマップの矢印は注意をミニマップへ引き、ウェイポイントからウェイポイントへ考えずに歩くようになる（TCD 修士論文 2020）
5. Rockstar（GDC_NOTES_I）：人は光へ引っぱられるとは限らない。引っぱるのは目的と謎

## 見立て（4 人協力ホラー TPS・スマホの場合）
- 「条件付きの両方」：目的の文は短く（変わった時に数秒大きく → 小さく残す／消す、ボタンで出し直し）。画面の中の目印は、ボタンを押した時だけ（TLOU2・Dead Space 型）か、しばらく進めない時だけ
- いつも出ている距離付きの目印（WWZ・B4B 型）は分かりやすいが「追うだけ」「連携が要らない」批判があり、緊張も削りやすい【推測】。スマホの小さい画面ではゾンビを隠しやすい【推測】
- ふだんは光・看板・仲間の輪郭で導く。協力プレイの迷子対策は「仲間が見える」ことが一番効く【推測】
- 決め方：「ミニマップの印だけ／目的の文だけ／文＋押した時の目印」の 3 案を設定画面で切り替えて、触って比べる
