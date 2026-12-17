# 銃撃の手ざわり（ガンプレイ）調査 2026-10-25

価格・規約は調べた時点（2026-10）の物。使う前に公式で確かめて。

外部調査のまとめ。決定事項ではない。
近接の当たった感じ（ヒットストップ等）は同じ知識庫の research/RESEARCH_HIT_FEEL_2026-10-10.md にあるので、ここでは**銃**に絞った。

## 先に結論
1. 「銃が気持ちいい」は 1 つの仕掛けでなく、**反動・音・弾の行き先・敵の反応・画面の揺れを全部同時に**合わせた結果（Witchfire 開発者、Kill Screen の Nuclear Throne 評）。どれか 1 つだけ強くしても効かない。
2. 照準補助は **2 種類を分けて考える**：①カメラが敵の上で遅くなる（減速）②外れかけた弾を当たりにする（弾の吸い寄せ）。研究（CHI 2014）と開発者（Witchfire・Halo）の両方で、**②の方が気づかれにくく効果が高い**。
3. 反動は「見た目（銃・腕が跳ねる）」と「カメラ（狙いが上がる）」を分ける。**横の反動は縦より早く戻す**と連射が扱いやすい（Witchfire）。弾そのものはランダムにずらさず真っすぐ飛ばす方が「外れたのは自分のせい」と納得される（Uncharted 3、Battlefield 6）。
4. 弾の少なさの緊張は「敵の数に対して弾を少なく」だけでなく、**隠れた救済**（Gears の「マガジン最後の数発を強くする」、RE4 の「持っている銃・持ち弾に合わせて落とす弾を変える」）とセットで作られている。
5. ゾンビを撃つ気持ちよさは「**体力バーなしで、見た目で弱りが分かる**」（Dead Space リメイク）＋「頭が弾ける等のまれな大当たり」（RE2）＋「よろけ→近接で締める」（RE4・Doom）の 3 つが柱。

---

## 1. 照準補助（aim assist ＝ 狙いを手伝う仕組み）

### 1-1 仕組みの種類
- 【事実】Halo では「magnetism（磁力。friction＝摩擦とも）」＝照準の近くに敵がいる間、**向きを変える速さを下げる**。敵が動くと照準が少し追いかける。コントローラーだけで、マウスには無し。半径は武器ごとに違い、ズーム中は小さくなり、遠い敵には弱まる。別に「auto-aim（弾の吸い寄せ）」＝照準が少しずれていても弾の向きを敵へ曲げる。これが完全に効く時は**照準が赤くなる**（red reticle range＝赤くなる距離＝その武器の実質の射程）。ファンWikiのまとめで、数値は載っていない。
  出典：https://www.halopedia.org/Aim_assist ／ https://www.halopedia.org/Red_reticle_range
- 【事実】Halo 5 の宣伝映像（The Sprint）で開発者は、補助は気づかれないように作り、当たった時にプレイヤーが自分の腕だと感じられるようにする、という趣旨を話している（同ページの要約）。
- 【事実】Halo: Spartan Assault（タッチ版）は「スティックを敵の方向へ倒すと許容範囲内なら吸い付き、スティックを外すまで固定」。同上。
- 【事実】Witchfire（The Astronauts、元 Bulletstorm の人たち）の解説が一番具体的：
  - 「stickiness（ねばり＝減速）」はコントローラーだけ。外側の大きな円に敵が触れると減速が始まり、内側の小さな円で最大。手が一瞬かかっただけで遅くならないよう、**背骨など主要な骨だけ**を判定に使う。
  - 「bullet magnetism（弾の吸い寄せ）」はマウスでも使う。理由は、速い敵に当たったように見えて外れると**ゲームのバグに見える**から。**銃に付く**（敵側の当たり判定を大きくするのではない）。大きい円＝着弾点を敵の方へ寄せる（それでも外れることはある）／中くらいの円＝その中に敵の体があれば当たり／**一番小さい円＝頭などの急所が入っていれば急所へ寄せる**。弾は曲げずに真っすぐ（遮蔽物の向こうに当たらないように）。
  - 補助は**その武器の有効射程まで強くなり、射程を超えると急に弱まる**。数値は非公開。
  出典：https://www.theastronauts.com/2019/02/witchfire-aim-assist
- 【事実】Overwatch 公式：敵ごとの「窓」と自分の照準の「窓」が重なると補助が働く。設定は ①強さ（敵の窓の上で遅くなる量＋回転補助）②窓の大きさ（シーズン20で初期値 100%→**60%** に変更）③Ease In（重なり始めにどれだけゆっくり効かせるか。0＝すぐ最大、100＝最小）。シーズン20で基本の補助を**距離に応じて 6〜8% 強化**、Ease In を「弾が飛ぶ型・即着弾型・近接型」の 3 つに分けた。
  出典：https://news.blizzard.com/en-us/article/24252008/weekly-recall-thanks-for-the-aim-assist
- 【事実】Apex Legends：シーズン22で PC のコントローラーの補助を**約 25% 弱化**（家庭用機どうしは 0.6 のまま、PC は 0.4→0.3 と報じられた）。家庭用機から PC ロビーへ入る場合は 18% 弱化。日本語公式ヘルプ系の攻略では「効く範囲は敵の左右に体 1 つ分」「高倍率スコープでは効かない」。
  出典：https://esports.gg/news/apex-legends/apex-legends-aim-assist-getting-nerfed-on-pc-in-season-22 ／ https://game8.jp/apex-legends/488678
- 【事実（非公式）】Fortnite：v10.40 で「照準と敵の距離で強さが変わる」方式にし、構えた瞬間に敵へ寄せる機能（構えの連打で悪用された）を削除。後のホットフィックスで外側の引き寄せが腰撃ち 0.5→0.6、構え 0.4→0.6 に上がったと報じられた（Epic は未発表）。
  出典：https://upcomer.com/controller-changes-coming-to-fortnite-in-patch-v10-40-including-aim-assist ／ https://fortnitenews.com/fortnite-buffs-controller-aim-assist/
- 【事実】Destiny 2 の隠しステータス「エイムアシスト」は当たる範囲を広げる（弾が敵へ曲がる）。ズームと有効射程で変わる。パッチで「Rangefinder の補助の落ち方に掛かる 20% の係数を外す」と公式に書かれた。
  出典：https://progameguides.com/destiny/destiny-2-targeting-mods-aim-assist-explained/ ／ https://twinfinite.net/news/bungie-states-aim-assist-change-is-coming-for-rangefinder-in-a-future-destiny-2-update/

### 1-2 研究（論文）
- 【事実】Vicencio-Moreira ほか「FPS の照準補助の効果（とその無さ）」CHI 2014：5 種類の補助を Unreal の 3D で試験。射的場では全部効いたが、ゲームらしい地図では効果が落ちた。**弾の吸い寄せ と area cursor（照準の当たる範囲を広げる）**が幅広く効いた。他の効いた手法は「補助していると気づかれすぎた」。
  出典：https://surfnet.cpsc.ucalgary.ca/papers/351 （DOI 10.1145/2556288.2557308。本文は読めず、要旨のみ）
- 【事実】Bateman ほか CHI 2011：area cursor と target gravity（照準を敵へ引く）は上手い人と下手な人の差を縮めた。sticky targets（減速）は有意な効果なし。下手な人は補助で楽しさが増し、補助を知った後も「みんなで遊ぶには良い」と答えた。
  出典：https://prism.ucalgary.ca/handle/1880/50672 （要旨のみ）

### 1-3 「強すぎる補助」の失敗例
- 【事実】Uncharted 3 発売後「照準がねばりすぎる」と苦情。Naughty Dog は「照準は 2 と同じ、感度を上げた。敵の動きが速くなった」と説明。同時に、2 では弾が銃口から一定量ずれて出たが、3 では**弾は真っすぐ出る**（反動は別）とも説明。ファンの試遊会では「補助がねばりすぎ」「少し倒すと妙な加速」が指摘された。
  出典：https://www.engadget.com/2011-11-03-naughty-dog-responds-to-uncharted-3-aiming-concerns.html ／ https://pushsquare.com/news/2011/11/naughty_dog_discusses_aiming_issues_with_fans_teases_remedy
- 【事実】Uncharted 1 は最初自動ロックオンを計画したが、試作で面白くならず捨てた（ポストモーテム）。Uncharted 4 では逆に**手の不自由な人向けの設定**として「強く吸い付くロックオン」を入れ、Lost Legacy では強さを 10 段で選べる。
  出典：https://gamedeveloper.com/design/postmortem-naughty-dog-s-i-uncharted-drake-s-fortune-i- ／ https://www.mcvuk.com/development-news/games-do-more-than-entertain-the-disabled-how-naughty-dog-made-uncharted-4-more-accessible/
- 【推測】「強い吸い付き」は標準にすると嫌われ、「設定で選べる補助」にすると喜ばれる。「タッチの補助 オフ・弱・中・強」のように選ばせるのは正しい方向。

### 1-4 モバイル（タッチ）の射撃 UI
- 【事実】Call of Duty: Mobile 公式：「シンプル」＝**照準が敵の体に乗ると自動で撃つ**（腰撃ちの自動射撃の距離を制限できる）、「アドバンス」＝発射ボタンで撃つ。武器ごとに「タップで構えて撃つ」「タップで腰撃ち」を選べる。照準補助は**構えている時に**働く。ジャイロ（スマホの傾き）で照準も可（構え中だけにもできる）。ボタンの位置・大きさ・透明度を変えられる。
  出典：https://blog.activision.com/call-of-duty/2019-10/Getting-a-Grip-on-the-Call-of-Duty-Mobile-Controls
- 【事実】自動射撃の欠点として「弾を多く使う」がレビューで指摘された。
  出典：https://mobilesyrup.com/2019/06/10/call-of-duty-mobile-preview-e3-2019/
- 【事実】Warzone Mobile では、タッチの吸い付きは「敵の上を通ると付くがすぐ外れる」、コントローラーの方が強い、という個人の検証。
  出典：https://www.ggrecon.com/articles/warzone-mobile-aim-assist-is-stronger-if-you-use-a-controller
- 【事実】Tomb Raider: Guardian of Light のタッチ移植（Feral）：発射ボタン＝狙いを止めないと撃てないので不採用／照準を向けると自動で撃つ＝楽だが**試験者がすぐ弾切れ**で不採用／敵を長押しで撃つ＝操作感が合わず不採用／右スティックを 3 段階にする方式＝採用（ただし調整が大変）。
  出典：https://tombraider.com/news/collaborations/bringing-guardian-of-light-to-mobile
- 【事実】タッチの 2 本スティック設計の記事：**指を離しても約 200 ミリ秒は撃ち続ける**（一瞬離れても射撃が切れない）、武器切り替えボタンを押した後も 200 ミリ秒撃ち続ける、スティックは最初に触れた場所を中心にする、切り替えボタンは発射の親指が届く所に大きく。
  出典：https://www.gamedeveloper.com/design/virtual-dual-stick-controls-usability
- 【事実】PUBG Mobile は左側にも発射ボタンを置き、片手で狙ってもう片手で撃てる。発射ボタンが親指に付いてくる「浮く発射ボタン」も選べるが誤射が増える。批評では「タッチで狙う・撃つ・横移動を同時にするのは無理」。
  出典：https://www.androidcentral.com/best-advanced-touchscreen-controls-pubg-mobile ／ https://www.pocketgamer.com/articles/076689/r/
- 【事実】PUBG Mobile の補助は「遠距離武器では弱める」「頭から体へ弾を寄せてしまう欠点がある」と解説されている（攻略記事）。
  出典：https://sportskeeda.com/esports/aim-assist-pubg-mobile-all-need-know
- 【推測】「弾が少ない」のが前提のゲームでは、CoD Mobile 型の自動射撃は弾の消費と相性が悪い（Feral の試験結果と同じ）。入れるなら「単発のハンドガンだけ」「設定でオン」に限る。

## 2. 反動・拡散・構え（ADS＝照準をのぞいて構えること）

- 【事実】Witchfire：反動は 2 つの目的＝現実らしさ＋**照準を戻すこと自体を腕前にする**。縦の跳ね上がりと横の跳ね上がりがあり、**横は縦より早く戻す**（連射の最後は縦だけが残る＝扱いやすい）。構えて撃つ時は「銃は固定物、動くのは手」。カメラは撃つたびに少し揺らす。マズルフラッシュ（銃口の火）は一瞬目をくらませ、撃つたびに狙い直させる。銃口の煙は現実より早く消す。着弾の煙は銃口の煙より長く濃くして無意識に区別させる。構え中は被写界深度・周辺ぼかし・暗い縁（ビネット）で中心を見やすく（オフにできる）。
  出典：https://www.theastronauts.com/?p=5075
- 【事実】Destiny 2：家庭用機（コントローラー）では反動が「銃を生々しく、本物で、しっかりしたものに感じさせる中心」。ただし PC（マウス）で同じ反動にすると「マウスで銃を追いかけ回す」ことになるので**大きく作り変えた**（PC リードの David Shaw）。
  出典：https://www.pcgamesn.com/destiny-2/destiny-2-no-recoil-pc ／ https://mein-mmo.de/en/destiny-2-kein-waffen-rueckstoss-pc,162451
- 【事実】Battlefield 6：「反動・カメラの揺れ・連射速度を改善して、各武器が固有の感触を持つように」（EA 公式）。後のアップデートで**ランダムな弾のずれを大幅に減らし、銃ごとの決まった反動パターン**へ。引き金を引き続けると広がりを大きくして、指切り（短く区切って撃つ）を促す。GDC 2026 で DICE の Jac Carlsson が「Game Feel Is the Message」を講演（内容は未確認、紹介文のみ）。
  出典：https://www.ea.com/games/battlefield/battlefield-6/news/battlefield-labs-gunplay-and-movement-philosophy ／ https://pcgamer.com/games/fps/battlefield-6-is-overhauling-its-gunplay-next-week-and-its-adding-one-thing-weve-all-asked-for-years-on-end/ ／ https://schedule.gdconf.com/session/battlefield-6-game-feel-is-the-message/915257
- 【事実】CS:GO は銃ごとの弾の並び（パターン）が固定なので、上手い人は覚えて打ち消せる。ランダムな拡散にしていたら成功しなかっただろう（PC Gamer 編集長の評）。
  出典：https://www.vice.com/en/article/why-video-game-guns-feel-good
- 【事実】RE2 リメイクの「フォーカス」：動かずに構え続けると**照準の輪が縮み**（拡散が減る）、次の 1 発が少し強くなる。武器ごとに縮み方が違う。動くと広がる。RE4 リメイクも同じ仕組みで、縮むのが遅いハンドガンはよろけを取りにくい、とプレイヤーが分析。
  出典：https://www.imfdb.org/wiki/Resident_Evil_2_(2019) ／ https://steamcommunity.com/app/2050650/discussions/0/3826415117585080307
- 【事実】TLOU2 の照準の揺れ（ゆらぎ）は意図的で、強化で減り、アクセシビリティ設定でオフにできる（プレイヤー投稿）。Naughty Dog の Derek Mattson が GDC で TLOU2 の射撃の改善（カメラとキャラの見え方の差・武器の手ざわり・当たり判定・入力遅延）を講演し、**弾はカメラの照準位置から出す**（弓だけは両方の組み合わせ）と別インタビューで説明。講演本体は会員限定で読めなかった。
  出典：https://steamcommunity.com/app/2531310/discussions/0/591767669138588605 ／ https://www.gdcvault.com/play/1034215/A-Second-Shot-Improving-Ranged ／ https://gamespot.com/articles/how-the-last-of-us-part-2-solved-the-tricky-problem-of-third-person-bows-and-arrows/1100-6516109/
- 【事実】Splinter Cell: Blacklist の GDC 講演「Modernizing Splinter Cell's Gunplay」は三人称の射撃の細かい仕組みとデータを扱う（紹介文のみ。GDC Vault が保守中で読めなかった）。
  出典：https://gdcvault.com/play/1020354/Modernizing-Splinter-Cell-s
- 【事実】Unity フォーラムの手法：反動を**子のカメラ**にだけ掛け、親が狙いを持つ＝見た目だけの反動。大きい武器ほど反動大・連射遅めにすると、反動が狙いに影響しないことに気づかれにくい。
  出典：https://discussions.unity.com/t/where-to-look-to-try-and-implement-fps-weapon-recoil-recovery/1702238
- 【事実】Cinemachine Impulse：振動の元・発生源（長さ・強さ・届く距離）・カメラ側の受け手の 3 部品。撃つ処理から GenerateImpulse() を呼べば 1 発ごとの揺れになる。
  出典：https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/CinemachineImpulseSource.html
- 【事実】Halo 3 のスナイパーは近距離でも強すぎたが、射程・威力・精度・ヘッドショットは変えたくなかったので、**撃つ間隔だけ 0.5→0.7 秒**に変えた（GMTK まとめ）。
  出典：https://gmtk.substack.com/p/how-game-designers-solved-these-11
- 【推測】反動の数値（何度上がるか）を公開している一次資料は見つからなかった。数は「触って決める」しかない。

## 3. 発射の見せ方（銃口の火・薬莢・揺れ・振動）と銃声

- 【事実】Vlambeer（Nuclear Throne）の銃の気持ちよさは「1 つの部品でなく小さな効果の積み重ね」：大きすぎる銃声、大きい弾、爆発で画面が揺れる、撃たれた死体が群れに突っ込む、武器ごとに違う音。
  出典：https://www.killscreen.com/nuclear-throne-is-hotter-than-a-smoking-gun.md
- 【事実】「Juice it or lose it」（2012）と Jan Willem Nijman「The art of screenshake」（2013）が「手ごたえ（juice）」の元祖講演。撃つ方向と反対へカメラを蹴る、画面の揺れ等。揺れは 0.1〜0.3 秒で弱めながら消す、大きすぎると酔う（一般的なチュートリアル）。講演の項目表は読めなかった（再現記事が 404）。
  出典：https://gamedeveloper.com/design/squeezing-more-juice-out-of-your-game-design- ／ https://gamedevacademy.org/?p=11497
- 【事実】銃声の層（音の重ね方）：**トランジェント**（最初の鋭いアタック＝「パン」の芯）／**ボディ**（銃らしさの本体、1 層だけ選ぶならこれ）／**メカ**（遊底などの機械音。**主発射音の直前に少し置くと銃が大きく感じる**）／**パンチ・低音**（80Hz 付近を足す例）／**テール**（周りに響いて消える残響。エンジン側で付けてもよい）。弱く聞こえる時はどれかの層が欠けているか、ぶつかっている。三人称・他人の銃は「近くの細部」と「遠くの響き」を分ける。
  出典：https://designingsound.org/2010/04/chuck-russom-special-gun-sound-design/ ／ https://www.liortega.com/post/first-person-shooter-gun-sound-design
- 【事実】「良い音の銃ほど使われる」。Black の銃声の作り方が例。リロード音・持ち替え音も体験の一部（Game Developer 記事）。
  出典：https://gamedeveloper.com/design/tools-of-destruction-creating-the-perfect-shooter-firearm
- 【事実】CoD: Black Ops Cold War：DualSense の振動と引き金の重さを**武器ごとに調整**、撃つたびに小さく振動。オフにもできる（競技プレイヤーは反応速度のため切る）。
  出典：https://www.pushsquare.com/news/2020/11/call_of_duty_black_ops_cold_war_personalises_ps5_haptic_feedback_for_every_gun
- 【事実】Battlefield 6 は「発射ボタンを押してから弾が出るまでの遅れを減らす」を目標に挙げた。TLOU2 の講演も「入力遅延」を扱う。
  出典：上記 EA 公式・GDC 紹介文

## 4. 命中の手ごたえ（ヒットマーカー・敵の反応・部位破壊）

- 【事実】ヒットマーカー（当たった時に照準に出る×印と音）は CoD4 で有名になった。CoD のキャンペーンの多くは使っていない。筆者は「対戦では有用、一人用では人工的」と主張。CoD Cold War では音の変更に不満が出て選べるようにした。
  出典：https://www.pcgamer.com/games/fps/hit-markers-are-an-fps-crutch/ ／ https://pcinvasion.com/hit-marker-sound-effect-black-ops-cold-war
- 【事実】Dead Space リメイク「peeling（皮むき）システム」：骨から外へ、内臓・肉・腱・脂肪・皮を作り、戦闘中に塊ではがれる。目的は**体力バーなしで傷つき具合を見せ、弱った所を狙おうと思わせる**こと（Gameplay Tech Lead の Pierre-Vincent Belisle の説明の要約）。切断しない武器にも大きな手ごたえを与える。（EA の URL は dead-space-2 だが内容はリメイク）
  出典：https://www.ea.com/seed/news/inside-dead-space-2-new-necromorph-nightmare
- 【事実】Dead Space（2008）の「戦略的切断」：頭を撃っても即死しない。手足を切って動けなくするのが最短。頭を狙う習慣の逆を突いた。
  出典：https://www.gamingnexus.com/News/9037/Dead-Spaces-Strategic-Dismemberment-described ／ https://www.engadget.com/2008-06-24-scared-stiff-why-should-we-care-about-dead-space.html
- 【事実】Dead Island 2「FLESH」：皮・脂肪・筋肉→骨・内臓と層を通ってダメージが進む。全ゾンビ種を同じ作りにして、どこにでもダメージを入れられる。手続き型（決まった傷の絵を貼るのではない）。目的は「殻を叩いているのでなく、**中身の詰まった塊**を叩いている感じ」。武器ごとに傷の形が違う。
  出典：https://wccftech.com/dead-island-2-shows-off-its-impressive-procedural-dismemberment-in-new-gameplay-footage/amp/ ／ https://www.trueachievements.com/n50987/dead-island-2-interview-dambuster-studios （Game Informer の本インタビュー本文は読めず、二次記事経由）
- 【事実】Doom Eternal「壊れるデーモン」：肉と装甲がはがれて骨が見える。ほとんど見た目だけだが、**弱点を狙うと大ダメージ＋その攻撃を封じる**。「傷つくほど弱って見える」（UX 分析）。Doom: The Dark Ages では弱点狙いをやめ、「最初のよろけに近接を当てると敵の攻撃手段を 1 つ封じる」に変えた。
  出典：https://doomwiki.org/wiki/Destructible_demons ／ https://uxdesign.cc/the-user-experience-of-doom-eternal-af2ce5afa8f8
- 【事実】Doom（2016）のグローリーキル（弱った敵を近接でとどめ）：「**数百ミリ秒**に厳しく制限。プレイヤーを止めないため」（CTO Robert Duffy）。弱った敵は光ってよろける。とどめで体力・弾が多く落ちる。
  出典：https://bethesda.net/en-AU/news/the-guts-and-gore-of-doom-glory-kills
- 【事実】RE2 リメイク：頭が**陥没・破裂する「クリティカル」**＝もう起き上がらない合図。発生条件は非公開。プレイヤーの推測で「普通のハンドガンで 1 発あたり約 5%、フォーカス最大で上がるかも」。何発頭に当てても起き上がることがある。ショットガンの方が確実（Game Developer 記事）。
  出典：https://www.gamerevolution.com/?p=487315 ／ https://steamcommunity.com/app/883710/discussions/0/1780513643853254657 ／ https://www.gamedeveloper.com/design/a-design-examination-on-resident-evil-2-remake
- 【事実】RE4 リメイク：開発者（平林良章）は「どの距離でもハンドガンで体の部位を狙い、怯んだ敵を近接で仕留めるのが好き」。原作の弱点は残した。速くするのでなく「柔軟に」。よろけはダメージの閾値（しきい値）で起きる、とプレイヤー分析（ランダムという意見もある）。
  出典：https://news.xbox.com/en-us/2023/03/10/talking-resident-evil-4-updated-combat/ ／ https://steamcommunity.com/app/2050650/discussions/0/3826415117585080307
- 【推測】TLOU2 の「撃たれた部位ごとの反応」について開発者の一次資料は見つからなかった（SIGGRAPH の「Enemy Hit Reactions in The Last of Us」は題名だけ確認、中身なし：https://history.siggraph.org/?p=144999 ）。

## 5. リロードの気持ちよさ

- 【事実】Gears of War のアクティブリロード：ボタンを良い所で押すと速く終わる＋小さい枠なら威力アップ、外すと弾詰まり。Bleszinski「戦闘の最中に良い仕組み。フリースローのように落ち着きが要る」「他社も遠慮なく使って」。失敗は「対戦での威力アップは安っぽかった」。何もしない待ち時間を小さな賭けに変える（記者の評）。E-Day では合図を画面中央へ移した。
  出典：https://www.destructoid.com/cliff-bleszinski-devs-should-feel-free-to-use-gears-of-wars-active-reload/ ／ https://motherboard.vice.com/en/article/jm55zx/a-decade-later-the-original-gears-of-war-demands-to-be-called-a-classic ／ https://techradar.com/gaming/the-coalition-says-active-reload-is-an-iconic-feature-that-has-been-updated-for-gears-of-war-e-day-and-some-weapons-also-have-additional-reload-mechanics
- 【事実】Gears の隠し救済「magic bullets」：上級者が強化リロードするので敵を硬くしたら、初心者が負けすぎた。そこで**マガジンの最後の数発を密かに強く**した。初心者は撃ち切るので恩恵を受け、上級者は早めにリロードするので受けない（GMTK まとめ）。
  出典：https://gmtk.substack.com/p/how-game-designers-solved-these-11
- 【事実】Mass Effect 3 はリロードを技で中断できる時点を、弾の表示の赤いバーで正確に見せた（フォーラム情報）。多くのゲームでは**弾は動きが終わる少し前に補充される**。プレイヤーからは「マガジンが入った瞬間に補充してほしい」という声。
  出典：https://tropedia.fandom.com/wiki/All-or-Nothing_Reloads ／ https://forums.elderscrollsonline.com/en/discussion/comment/4547420
- 【推測】リロードの「入った瞬間」を音（カチッ）と弾数の表示で同時に返すと、短くても気持ちいい。

## 6. 弾の少なさと緊張（サバイバルホラーの弾薬設計）

- 【事実】RE2：緊張は「敵の数に対して弾や回復を少なく」で作れる。さらにレオンとクレアで持つ武器を変えて得意不得意の差を作った。弾は火薬から作る。弾が足りずボスを倒せないことも、逆に武器庫状態になることもある（Game Developer 記事・Bullet Points Monthly）。
  出典：https://www.gamedeveloper.com/design/a-design-examination-on-resident-evil-2-remake ／ https://www.bulletpointsmonthly.com/2019/01/25/mastering-the-imperfect-arsenal
- 【事実】RE4 の隠れた難易度（ゲームランク）：上手い人には敵を強く・弾を少なく、何度も死ぬ人には易しく。落ちる弾は**持っている武器・持ち弾の量**で変わる、とプレイヤーの観察（未確認の部分あり）。
  出典：https://www.engadget.com/2015-06-03-resident-evil-4-difficulty.html ／ https://steamcommunity.com/app/2050650/discussions/0/6620894968764778577
- 【事実】Dying Light 2 に銃を足した時の考え方：**銃声はゾンビを呼ぶほどうるさい**＋弾は作れず、群れのいる危ない場所に置く（フランチャイズディレクター Tymon Smektała）。
  出典：https://mp1st.com/news/techland-talks-dying-light-2-upcoming-updates-finding-the-secret-sauce-and-more-interview ／ https://videogames.si.com/features/dying-light-2-firearms-update-reloaded-edition
- 【事実】Dying Light 1 では武器がすぐ壊れる問題を、耐久を上げるのでなく**敵の体力を下げて**解決（経済を守るため）。GTFO は「敵を倒しても何ももらえない。資源を使って倒す」。
  出典：https://gmtk.substack.com/p/how-game-designers-solved-these-11 ／ https://rog.asus.com/us/articles/gaming/scarcity-leads-to-brilliance-in-the-smash-hit-action-horror-game-gtfo/
- 【事実】MGSV の「リフレックスモード」（見つかった瞬間に時間がゆっくりになり、撃って黙らせる猶予）。オプションで切れて、使わずにクリアすると評価が上がる。
  出典：https://www.metalgearinformer.com/metal-gear-solid-v-will-reward-you-for-not-using-reflex-mode/

## 7. 読めなかった・見つからなかった物（正直に）
- GDC Vault の講演本体（TLOU2 射撃改善、Splinter Cell、Battlefield 6、Destiny 関係）は 403／保守中で読めず、紹介文だけ。Destiny の「銃の手ごたえ」GDC 講演そのものは見つからなかった。
- Gears of War・Halo の照準補助の数値（角度・半径・減速率）は一次資料が見つからない。Halo は Wiki に「武器ごとに違う」とあるだけ。
- CoD Mobile・PUBG Mobile の照準補助の中身（数値・アルゴリズム）を開発者が説明した資料は無かった。
- CEDEC の「銃を撃つ気持ちよさ」の講演レポートは見つからなかった（CEDEC 2021 の銃器の専門家セッションはあるが中身未確認）。
- Game Informer の Dead Island 2 FLESH の本インタビュー本文、Art of Screenshake の項目表、照準補助の総説 PDF（BISEC 2025）は読めなかった。
- 調査途中で Web 検索の回数上限に達し、日本語の RE2 開発者インタビュー（ゾンビの肉が削れる表現）は探せなかった。続きが必要なら次の依頼で。

---

## Unity（JU TPS 3 などの TPS テンプレート）で作る時の案の順【推測】

前提（今の作り。読んだだけで触っていない）：JU の `Weapon.cs` に `Precision`（拡散）・`LossOfAccuracyPerShot`（撃つたびの精度低下）・`RecoilForce` / `RecoilForceRotation`（銃の見た目の反動）・`CameraRecoilMultiplier`・`MuzzleFlashParticlePrefab`・`BulletCasingPrefab`。カメラ側は `JUCameraSystemLib` の `CameraRecoilSensibility`（0〜2、初期 0.5）と `RecoilRotateCamera`（初期 false）。

新しい調整の値はすべて「今・大きく・小さく」の 3 案を遊んで比べて選ぶ前提の**案**。

| 順 | やること | 根拠 | つまみ名（案）と単位 | はじめの 3 案（案） |
|---|---|---|---|---|
| 1 | **弾の吸い寄せ（照準が赤い時だけ、着弾点を胴へ／頭が近ければ頭へ少し寄せる）**。カメラは動かさない。弾は真っすぐのまま | Witchfire、CHI 2014/2011（気づかれにくく効く）、Halo の赤い照準 | `ShotMagnet.BodyConeDeg`（度：照準からの角度。この中に体があれば当たり）／`ShotMagnet.HeadConeDeg`（度：この中に頭があれば頭へ）／`ShotMagnet.MaxDistance`（m） | 体 1.0／2.0／3.0 度、頭 0.3／0.6／1.0 度、距離 25m |
| 2 | **反動を「見た目」と「カメラ」で分け、横は縦より早く戻す** | Witchfire、Destiny、Unity フォーラム | `Recoil.PitchDegPerShot`（度/発：カメラが上がる量）／`Recoil.YawRandomDeg`（度：左右のぶれ幅）／`Recoil.RecoverSeconds`（秒：縦が戻るまで）／`Recoil.YawRecoverRatio`（倍：横の戻りの速さ＝縦の何倍）。JU の `CameraRecoilSensibility`・`RecoilRotateCamera` を先に確かめる | ハンドガン 0.6／1.2／2.0 度、UMP 0.25／0.4／0.6 度、横の戻り 1.5／2／3 倍 |
| 3 | **フォーカス（止まって構えると照準の輪が縮む）**。JU の `Precision`・`LossOfAccuracyPerShot`・`OnMovePrecision` で近いことができるか確認 | RE2/RE4 リメイク | `FocusAim.SecondsToFull`（秒：最小になるまで）／`FocusAim.MinSpreadDeg`（度） | 0.6／1.0／1.5 秒 |
| 4 | **当たった・頭・倒した を音と照準で分けて返す**（照準の色・ヘッドショット音と重ならないように） | CoD のヒットマーカー、Witchfire（外れたと感じるとバグに見える） | `HitMarker.ShowSeconds`（秒）／`HitMarker.HeadColor`／`KillConfirm.SoundDelay`（秒） | 0.08／0.12／0.2 秒 |
| 5 | **タッチ：指を離しても少し撃ち続ける**（UMP の連射が指のずれで切れない） | 2 本スティック設計記事 | `TouchFire.ReleaseGraceSeconds`（秒） | 0／0.1／0.2 秒 |
| 6 | **リロードは「マガジンが入った瞬間」に弾を補充し、音と弾数表示を同時に** | Mass Effect 3・プレイヤーの声 | `Reload.CommitAt`（割合：動きの何割で補充） | 0.6／0.7／0.85 |
| 7 | **隠れた救済：マガジン最後の数発を少し強く**（協力プレイの初心者向け。上級者は気づかない） | Gears の magic bullets | `MagicBullets.Count`（発）／`MagicBullets.DamageMul`（倍） | 0（なし）／3 発×1.2 倍／3 発×1.5 倍 |
| 8 | **落ちる弾を持ち物に合わせる**（ハンドガンしか無い人に UMP 弾を出さない、少ない種類を優先） | RE4 | `SupplyPickup.PreferLowestAmmo`（オン/オフ）／`SupplyPickup.LowAmmoBoost`（倍） | オフ／1.5 倍／2 倍 |
| 9 | **体力バーの代わりに、撃たれた所に傷・血が積もる**（頭・胴・足で見え方を変える） | Dead Space リメイク、Dead Island 2、Doom Eternal | `WoundDecal.MaxPerZombie`（枚）／`WoundDecal.SizeM`（m） | 4／8／16 枚 |
| 10 | **頭の大当たり（まれに頭が弾ける＝もう起きない合図）** ※見た目の表現 | RE2 リメイク | `HeadCritical.Chance`（割合）／フォーカス最大時の倍率 | 0.05／0.1／0.2 |
| 11 | **よろけ→近接で締める流れを銃にもつなぐ**（「数発でよろける」と近接のとどめをつなぎ、とどめは数百ミリ秒で終える） | RE4、Doom | `ShotStagger.FinisherWindowSeconds`（秒：よろけ中に近接が特別になる長さ） | 0.8／1.2／1.8 秒 |
| 12 | **銃声の層を見直す**（トランジェント・ボディ・メカを直前に・低音・テール）。効果音は候補を並べて聞き比べて選ぶ | 音響デザイナーの解説 | `GunAudio.MechLeadMs`（ミリ秒：メカ音を前に出す量） | 0／10／25 ms |
| 13 | **コントローラーの振動を 1 発ごとに小さく、武器で変える**（オフ設定も） | CoD Cold War | `PadRumble.ShotStrength`（0〜1）／`PadRumble.ShotSeconds`（秒） | 0.2／0.35／0.5、0.05 秒 |

注意（Claude の見立て）：
- 1 の「弾の吸い寄せ」は、カメラの吸い付き（照準が勝手に動く）とは別物。「吸い付きはしない」と決めたゲームでも、「カメラは動かさず、外れかけた弾だけ当てる」の違いを説明すれば入れられることがある。
- 2 の反動は Mac（マウス）と iPhone（タッチ）とコントローラーで感じ方が違う（Destiny の例）。入力ごとに倍率を分けるつまみ `Recoil.InputScale`（マウス／タッチ／パッド）も候補。
- 7・8 は難易度の作りに関わる。面白さの判断なので、遊んで決める。
