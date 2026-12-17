# 調べ物：ゾンビの気づき方（Roblox とほかのゾンビゲーム）（2026-11-15）

価格・規約は調べた時点（2026-11）の物。使う前に公式で確かめて。

外部の調べ物のまとめ。決定事項ではない。Roblox の協力ゾンビ拠点防衛の試作のために調べた。調べ役2つの報告のまとめ。**数字の多くはファン Wiki・攻略・掲示板**。開発元の数字は NMRIH2 と B4B の仕組みの説明だけ。先に同じ知識庫の research/RESEARCH_ENEMY_AI_STEALTH_2026-10-25.md（TLOU・Blacklist・L4D、あれば）を読むこと。ここではそれ以外を書く。

## 1. Roblox
- 【未確認】HUSH [Zombie Extraction]：感染者は目が悪く耳が良い。足音・消音なしの銃・窓を割る音で寄る。しゃがむと足音が小さい。近接は静か。ドアを閉めると視線が切れる。発電機は90秒うるさい。**画面左下に音のメーター（SILENT / LOW / AUDIBLE の3段階）**。距離の数字はなし。https://allthings.how/hush-zombie-extraction-on-roblox-the-quarantined-town-looter-explained/
- 【未確認】3008：店員は夜だけ襲う。明かりについての攻略が食い違う。https://www.pockettactics.com/roblox/3008
- 【未確認】Doors の Figure：目が見えず足音で気づく。しゃがむと聞こえない。https://www.droidgamers.com/guides/doors-figure-entity-guide/
- 【未確認】Pressure：半透明の物ごしでも見える敵がいる。「ロッカーの前にライトを消せ」。https://urbanshade.org/Pandemonium
- 【事実】Zombie Uprising の更新ログ：道探しの改良（先回り）だけで、気づきの仕組みは書かれていない。https://devforum.roblox.com/t/ussf-zombie-uprising-updates-and-roadmap/564488
- 【事実】Zombie Raid の更新ログ：飛ぶゾンビは一番高い所の人をねらう。中心から1500 stud 以上で消える。https://devforum.roblox.com/t/zombie-raid-died-kill-update-log/3917386
- 見つからなかった：Apocalypse Rising 2・Project Delta・Those Who Remain・Dead Rails・Hunters の仕組み、どのゲームも stud の数字。
- 【推測】Roblox のホラーで遊ぶ人は「しゃがむと静か・ライトを消す・ドアで視線を切る・銃はうるさい」に慣れている。

### Roblox の作りの制約
- 【未確認】視線チェックを毎フレームすると一番重く、ping が 60〜400ms に上がった（10体・4人）。間引いて結果を使い回すと軽い。https://devforum.roblox.com/t/npc-line-of-sight-check-causing-high-ping/3785384
- 【未確認】0.5秒ごとに考える・線は短く・ゾンビ同士は調べない・サーバーの体は部品を少なく。https://devforum.roblox.com/t/how-to-fully-optimize-zombies/754652
- 【未確認】通信の遅れで、サーバーのゾンビは少し前の位置を追う。手元では「離れているのにかまれた」が起きやすい。直し方：速さ×ping だけ先をねらう。https://devforum.roblox.com/t/zombie-npc-enemy-lagging-behind-player-when-chasing/3894482
- 【事実】公式の「NPC の目と耳」機能は見つからず。2026-04 の発表でも賢い NPC は作っている途中。https://about.roblox.com/newsroom/2026/04/roblox-studio-going-agentic
- 【推測】サーバーは音を「聞けない」。音で気づかせるなら「この場所で、この大きさの音が出た」という出来事をスクリプトで作る。
- 【事実（報道）】遊ぶ人の約80%がスマホ。https://www.pocketgamer.biz/80-of-roblox-users-are-on-mobile-contributing-46-of-robux-revenue

## 2. ほかのゾンビゲーム
- 【事実・攻略 B42.19】Project Zomboid の銃の音の範囲（マス）：散弾銃 約200・狩猟ライフル 約170・M16 約150・拳銃 約60〜120・釘打ち 約15〜20。最後に聞いた音の方へ100マス歩く。**明かりはゾンビを呼ばない。夜に明かりで窓ごしに「見える」のが問題**。カーテンは姿を隠すが音は止めない。https://pzfans.com/what-attracts-zombies-to-bases/
- 【未確認】Zomboid：板1枚だけの窓は「防ぐ数より音で呼ぶ数が多い」。https://ggrecon.com/guides/project-zomboid-boarding-windows-barricades-how-to-board-up
- 【未確認】7 Days to Die の熱マップ：炉1回で約6%など。100%で叫ぶゾンビが出る。熱は冷める。ブラッドムーンの群れは位置を最初から知り、30〜50ブロックの所に出る。https://www.bisecthosting.com/blog/7-days-to-die-heatmap-guide-screamer-scout-horde-heat-level-values
- 【事実】DayZ 1.13：感染者が銃声を聞く距離を10%短くした（数字なし）。https://www.dualshockers.com/dayz-update-1-13-patch-notes-for-july-28-pc-and-console/
- 【事実】Back 4 Blood 開発日記：うろつき → 見る・聞く・撃たれるで警戒。目のある種類は視野の扇＋近くの「必ず気づく円」。音の円と聞こえる範囲が重なると音の所へ行き、誰もいなければうろつく。叫ぶ種類は警戒するとどこでも叫ぶ。ふつうのゾンビは一番近い人をねらい、選び直し続ける。https://turtlerockstudios.com/news/b4bai
- 【未確認】B4B：鳥の群れ・車の警報で群れが来る。定期的な群れは少ない。https://www.sportskeeda.com/esports/how-alert-birds-back-4-blood
- 【未確認】Dying Light：夜のボラタイルの視野は75度。地図に扇で出る。https://dyinglight.fandom.com/wiki/Volatile
- 【未確認】State of Decay 2：目は弱く耳が良い。https://www.tomsguide.com/us/state-of-decay-2-tips,review-5437.html
- 【事実】World War Z（GDC 2019）：きちんと考えて動くのは50体だけ、残りは見た目だけ。https://gpuopen.com/gdc-presentations/2019/gdc-2019-agtd4-high-zombie-throughput-in-modern-graphics.pdf
- 【事実】No More Room in Hell 2 公式ブログ（2026-04）：視野を220度→150度に狭めた。見失った相手を覚える時間を短くした。最後に見た所で立ち止まる。一番倒しやすそうな人をねらう。同時の数に上限と下限。https://www.nmrih2.com/2026/04/24/691/
- 見つからなかった：PZwiki の正式な数字（403）、DayZ の構えごとの距離、L4D の気づく距離、CoD の公式資料、気づきの見せ方の GDC 講演。

## 3. タイプ分け
- A 本格的な隠密サバイバル：Zomboid・DayZ・7DTD のふだん（長く遊ぶ前提、数字が細かい）
- B 軽い隠密から群れへ：B4B・Days Gone・SoD2・Dying Light の夜（音などのきっかけで群れ）
- C 最初から全員向かってくるウェーブ戦：CoD ゾンビ・7DTD のブラッドムーン・WWZ
- 【推測】Roblox で遊ぶ人とスマホには、A は細かすぎる。**短い協力の拠点防衛は「中は C、外は B」**。気づきは目に見える合図（音のメーター・頭の上の印）で出す。

## 4. 他のゲームにも使える事
- 音は「出来事（場所・大きさ）」として作り、近くのゾンビを呼ぶ。視線は近くの数体だけ、0.2〜0.5秒ごと
- 銃声は「熱」としてためて冷ます（7DTD・Zomboid）。AI 監督が次の波の大きさに使う
- 明かりは「呼ぶ」より「見つかりやすくする」（Zomboid）
- 気づいた事は印・うなり声で見せる。スマホでは、うすい合図は伝わらない
- Roblox では通信の遅れを見込む：かむ前に構え（0.3〜0.5秒）、届く距離は短め、少し先をねらう

## 追記 2026-11-18：協力ゾンビゲームの画面（HUD）の型と、ボタンを減らす決まり
- 【事実】Epic「Designing for Mobile in Fortnite」：ボタンを増やすより、場面で変わるボタンにする。しゃがむ＋跳ぶ＋のぞく＋撃つのような同時の操作を作らない。https://dev.epicgames.com/documentation/fortnite/designing-for-mobile-in-fortnite
- 【事実】Activision（CoD Mobile）：弾が切れたら自動で装填。装填の絵は弾が満タンでない時に押せる。自動で走る。https://blog.activision.com/call-of-duty/2019-10/Getting-a-Grip-on-the-Call-of-Duty-Mobile-Controls
- 【事実】York 大学の実験：弾は景色の中の表示（ダイエジェティック）の方が上手に遊べたが、体力は画面の表示の方が上手に遊べた。https://www.yorku.ca/mack/ieee_gem2015.html
- 【推測（各ゲームの画面の作りの記憶。画面写真での確認はまだ）】よく使われる場所の型：左上＝目的の札（Back 4 Blood）、上の真ん中＝何波目か・のこりの数（Killing Floor 2）と方角の帯＋距離（Helldivers 2）、左＝仲間の札（名前・体力・持ち物、倒れたら赤。L4D2）、右＝武器と弾、景色の中＝守りの体力・仲間の輪郭
- 【教訓】ある試作で、いつも出す物を4つまで減らしたら「簡素すぎ・伝わらない」と言われた。**ボタンは減らしてよいが、画面の情報は「決まった場所の札」として残す**方が伝わる
