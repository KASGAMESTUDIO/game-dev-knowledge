# 調べ物：4人協力アクションの設計と、ラグ対策のネット技術（2026-10-25）

価格・規約・サービスの条件は調べた時点（2026-10）の物。使う前に公式で確かめて。

調べた人：Claude Code。外部の調べ物のまとめであり、決定事項ではない。

---

## 先に結論（5行）

1. **協力の面白さは「1人では解けない瞬間」を作ること**。Left 4 Dead（L4D）は、1人で離れた人を捕まえる敵（特殊感染者）と「全員の緊張度を見て敵の量を波にする AIディレクター」でこれを作った。「倒れた仲間を起こす」「治療中は仲間が守る」「全員そろわないと開かない扉」なども同じ方向の仕掛け。
2. **人数による難易度は「敵の数（出てくる頻度）」で変えるのが主流**。Helldivers 2 は「1人なら4人の1/4の巡回」、Remnant 2 は「1人増えるごとに敵の体力・攻撃を約10%増し」。1人用は AI の仲間で埋める（L4D・Vermintide）か、敵を減らす。
3. **ラグ対策は「全部を正しくする」より「どこにラグを置くか決める」**（Halo Reach の講演の考え方）。自分の操作（移動・振りの動き・音・火花）はすぐ出し、当たりの確定はホストが行う。これは Unity 公式が言う「アクション先出し（Action anticipation）」で、NGO（Netcode for GameObjects）の標準機能だけで作れる。
4. **NGO には「撃った時点まで巻き戻して当てる（ラグ補償）」と「本格的な予測」は入っていない**（公式文書に明記）。必要なら自作になる。PvE（対人でない）なら「クライアントが当たったと言い、ホストが距離などを軽く確かめる（ソフト検証）」で足りる、と公式も書いている。
5. **ホスト移行（ホストが抜けた時に続ける）は NGO のクライアント・サーバー型では標準では無い**。公式の道は「Distributed Authority（分散型）」への切り替えで、大きな構造変更になる。

---

## 用語（最初に一言で）

- **RTT（往復時間）**：自分の合図が相手に届いて返事が戻るまでの時間。いわゆる ping。
- **tick（ティック）**：ネットの「1コマ」。tick rate 30 なら 1秒に30回状態を送る。
- **補間（Interpolation）**：届いた位置と位置の間をなめらかにつなぐこと。少し過去を見せる代わりにガタつかない。
- **クライアント予測（Client-side prediction）**：自分の操作の結果を返事を待たずに先に出し、ずれたら直すこと。
- **ラグ補償（Lag compensation / サーバー巻き戻し）**：撃った人の画面の時点まで敵の位置を巻き戻して当たりを判定すること。
- **ホスト型**：プレイヤーの1人が「サーバー兼プレイヤー」になる形。
- **権限（Authority）**：その物の位置や値を「決めてよい人」。

---

## 第1部：協力ゲームの設計

### 1-1. Left 4 Dead（Valve）— 仲間を必要にする仕掛けと AIディレクター

出典：Michael Booth「The AI Systems of Left 4 Dead」（Valve の講演資料 PDF、本文を読めた）
https://steamcdn-a.akamaihd.net/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf

【事実】（資料に書いてあること）
- 敵の配置を固定すると「全部覚えられて最適解ができ、**協力が死んで競争になる**」。だから敵と物資は手続き的に置く（"Structured Unpredictability"＝決まった枠の中のランダム）。
- 敵の種類と頻度：うろつく一般感染者（多い）／20〜30体の群れ（中くらい）／特殊感染者（中くらい）／ボス（少ない）。
- 群れは **90〜180秒ごと（Normal）** にランダムで出る。**群れの75%は後ろから**来る（前は普段の敵とボスで埋まるため）。群れの大きさは出た直後は小さく、時間が経つほど大きくなる。
- 特殊感染者：見えない場所から出す。足の遅いブーマーは前に、スモーカーは上に出す。
- ボス（タンク・ウィッチ・何もなし）は道のりに沿って配り、同じものが連続しない。**ボスは緊張度の調整の対象外**。
- **緊張度（Survivor Intensity）**：プレイヤーごとの数値。上がるのは「受けたダメージに比例」「ダウンした時」「崖から落とされた時」「近くで敵が死んだ時（距離が近いほど大きい）」。時間で0に戻るが、**敵と交戦中は下げない**。4人の**最大値**を使う。
- 流れ：①Build Up（敵を全部出す。緊張度が山を越えるまで）→ ②Sustain Peak（山を越えて **3〜5秒** 続ける）→ ③Peak Fade（敵を最小にし、戦いが自然に切れるまで待つ）→ ④Relax（**30〜45秒**、または次の安全部屋に十分近づくまで敵を最小）→ ①へ。
- Relax 中は「うろつく敵なし・群れなし・新しい特殊感染者なし」。
- 「**難しさ（振れ幅）は変えず、テンポ（頻度）を変える**」。緊張度の見積もりは雑でも、結果のテンポは良かった。
- AI の仲間（SurvivorBot）：人間の仲間を優先して助ける。**フレンドリーファイアをしない・火炎瓶を使わない**。遠く離れたら**誰も見ていない時に仲間の近くへ瞬間移動**。

出典：Dread Central の論評 https://www.dreadcentral.com/editorials/484927/left-4-dead-made-vital-teamwork-for-the-living-and-undead/ ／ Giant Bomb https://giantbomb.com/wiki/Franchises/Left_4_Dead
【事実（第三者の分析）】スモーカーは離れた1人を引きずって見えない所へ連れて行き、仲間に探させる。ハンターは単独より、他の特殊感染者が仲間を分断した後に飛びかかると強い。まとまっていれば対処しやすい＝「**離れると罰、まとまると報酬**」。

【推測】「倒れた仲間を起こす」仕組みは、L4D の「拘束から助ける」と同じ「1人では解けない瞬間」になる。拘束型の特殊な敵を1種類足すと、この瞬間が自然に増える。

### 1-2. Back 4 Blood（Turtle Rock）— カード

出典：Wikipedia https://en.wikipedia.org/wiki/Back_4_Blood ／ Gematsu（カード紹介映像）https://www.gematsu.com/2021/05/back-4-blood-card-system-trailer ／ Game Developer のインタビュー https://gamedeveloper.com/design/behind-back-4-bloods-ingenious-card-system （本文は読めなかった）／ Inverse https://inverse.com/gaming/back-4-blood-matt-odriscoll-interview-ai-card-system
【事実】ステージの始めに「ゲームディレクター（AI）」が**妨害カード（Corruption Card）**を出す（暗くする・特殊敵を足す・課題を足す）。その後プレイヤーが自分のデッキからカードを出して対抗する。カード無しの Classic モードもあり、初心者向け。
【推測】小さな規模なら「始めに今回の妨害が1つ見える」程度の軽い形でも、AIディレクターの中身を見せる演出として使える。デッキ構築まで作るのは大きい。

### 1-3. GTFO（10 Chambers）— 厳しい協力

出典：Prima Games https://primagames.com/featured/gtfo-developers-warn-their-hardcore-co-op-shooter-isnt-for-everyone ／ CGMagazine https://www.cgmagonline.com/articles/features/rethinking-the-co-op-shooter-with-gtfo ／ 公式自己紹介 https://gtfothegame.com/llms.txt
【事実】「ハードコア向け」と開発者自身が明言。核の考え方は「**情報を少なくして協力を強制する**」。人数が4人より少なくても易しくならない。
【推測】「1人でも遊べる」「スマホの人もいる」ゲームなら、GTFO ほど厳しくしない方がよい。ただし「1人だけが見える情報（例：治療役だけが仲間の残り体力を正確に見られる）」は軽く取り入れられる。

### 1-4. Helldivers 2（Arrowhead）— フレンドリーファイアと人数の調整

出典：Kotaku https://kotaku.com/helldivers-2-friendly-fire-always-on-arrowhead-ps5-pc-1851329269 ／ 80.lv https://80.lv/articles/helldivers-2-s-dev-confirms-friendly-fire-stays-in-the-game ／ GameWatcher（巡回の変更）https://www.gamewatcher.com/news/helldivers-2-players-arent-happy-with-patchs-changes-to-solo-patrol-spawns ／ 非公式Wiki https://helldivers.wiki.gg/wiki/Difficulty
【事実】CEO：「弾が敵を殺せて敵が君を殺せるなら、弾は友も殺せるはず」。フレンドリーファイアは**常にオン、変えない**。補給ポッドも当たれば痛い（全部に同じルール＝システム的な設計）。
【事実】人数の調整：開発は「**1人なら4人の巡回の1/4**」を狙いと説明（以前のバグで1/6になっていたのを直した）。4人の時は変更なし。1人の人からは「難しくなった」と不満が出た。
【事実（未確認の数字）】2人・3人の倍率は公式に出ていない（プレイヤーの推定で「人数に比例」説がある）。
【推測】近接が中心の協力ゲームでは、フレンドリーファイアは**銃だけ小さく**、または無しが無難。面白さに直結するので、作り手が触って決める所。

### 1-5. Deep Rock Galactic（Ghost Ship）— クラスの分担と人数の調整

出典：GamingBolt インタビュー https://gamingbolt.com/deep-rock-galactic-interview-heigh-ho-off-to-plunder-we-go/amp ／ 非公式Wiki（難易度の倍率表）https://deeprockgalactic.wiki.gg/wiki/Hazard_Level ／ 旧版Wiki https://deeprockgalactic.gamepedia.com/Difficulty_Scaling?oldid=7679
【事実】創業者の話の要約：協力ゲームなのでクラス間の厳密な釣り合いには時間をあまりかけず、各クラスがかっこよく大事だと感じられることを優先した。PvP ほど平等は重要でない、という考え。社内の試遊で「最後まで選ばれないクラス」を見つけて直した。
【事実（Wikiの数字、版によって食い違う）】人数1〜4で敵の数・体力・攻撃の倍率が別々に決まっている。1人と2人の間は敵の数の増え方が小さい（1人の時はロボットの相棒 Bosco が付くため、その分を引いている）。2018年の更新で「1人の時は敵の体力と数を下げ、Bosco の蘇生を2回→3回」に。例：Hazard 5 の敵の攻撃倍率 2.60/2.80/3.00/3.20（1〜4人、古い版）。
【推測】キャラごとに得意（射撃・近接・足・治療など）があるゲームは、DRG と同じく**厳密に釣り合わせるより「それぞれが主役になる場面がある」**ことを優先するのが良い。「誰も選ばないキャラ」を試遊で見る。

### 1-6. Vermintide 2 / Darktide（Fatshark）— 近接中心の協力

出典：PC Gamer のプレビュー https://www.pcgamer.com/au/warhammer-end-times-vermintide-preview-building-a-better-mouse-trap ／ GameWatcher（パッチノート、Conflict Director）https://www.gamewatcher.com/2018-20-03-warhammer-vermintide-2-patch-notes-patch-1-04-released ／ Game Informer レビュー https://gameinformer.com/games/warhammer_vermintide_2/b/pc/archive/2018/03/20/a-bloody-good-party ／ Darktide のサーバー https://primagames.com/tips/will-there-be-support-for-mods-in-warhammer-40k-darktide-answered
【事実】見えない AIディレクター（Conflict Director）が群れを出す。レベルを区間に分け、区間ごとに敵の種類（ネズミ／混沌／混合）を決める。難易度で「特殊敵の間隔・精鋭の割合・群れの波」を変える。開発者「敵を1対1の相手としては作らない」（群れで作る）。
【事実】Vermintide 2 はプレイヤーの1人がホストする形（＋コミュニティサーバー）。Darktide は会社のサーバー（専用サーバー）に変えた。理由は「1人の回線に左右されない安定」、代わりに改造（Mod）がサーバーに触れなくなった。1人で遊ぶ時は自分の機械でボット付きでホスト。
【事実（プレイヤーの声・未確認）】Vermintide 2 は人間の人数で難易度が変わらないので、1人＋ボット3人は難しい、という声と反論がある。レビュー：ボットは高難度で弱い。
【読めなかった】Fatshark の近接の当たり判定をネットでどう扱うかの公式説明は見つからなかった。Vermintide 1 で「クライアントの画面には居るのにホストには居ない敵を叩いても当たらない」という**プレイヤーの説明**だけある（https://steamcommunity.com/app/235540/discussions/1/357287304424919176 ）。→ ホストが当たりを決める形だった【推測】。

### 1-7. World War Z（Saber）— 大群

出典：MP1st インタビュー https://mp1st.com/features/saber-interactive-talks-world-war-z-future-projects-and-more-with-mp1st ／ 開発日誌 https://mp1st.com/news/world-war-z-dev-diary-takes-us-behind-the-scenes-of-the-zombie-shooter
【事実】独自の Swarm Engine で「数百体の速いゾンビ」を同時に出す。1つの塊でも小さな群れに分かれても動く。Horde Mode XL で 1,000体超（Epic の記事の要約による。記事本文は 403 で読めなかった）。
【読めなかった】WWZ のネット同期の方法の公式説明は見つからなかった。

### 1-8. Remnant 2（Gunfire Games）— 人数ごとの倍率の実例

出典：PCGamesN（2023-08-10 パッチ）https://www.pcgamesn.com/remnant-2/patch-notes-august-10 ／ 非公式Wiki https://remnant2.wiki.gg/wiki/Multiplayer
【事実】1人増えるごとに敵の体力と攻撃にボーナス。2023年の更新で**1人あたり15%→10%**に下げた。同時に**起こされた後の無敵時間を延ばした**。
【推測】「起こされた直後の無敵」は、蘇生がある協力ゲームならすぐ使える調整の項目。

### 1-9. Payday
【読めなかった】今回は時間の都合で Payday の設計資料には当たっていない。

### 1-10. 意思疎通（ピン）

出典：PC Gamer https://www.pcgamer.com/au/apex-legends-ping-system-is-a-tiny-miracle-for-fps-teamwork-and-communication/ ／ ESA の事例 https://www.theesa.com/trust-and-safety/leading-technologies/electronic-arts/ ／ mein-mmo https://mein-mmo.de/en/the-ping-system-of-apex-legends-is-so-good-that-other-shooters-want-to-copy-it,331956/
【事実】Apex Legends のピンは「何を指したかで意味が変わる（文脈ピン）」＋キャラの声が付く。声のチャットなしでも意思疎通でき、話せない人・言葉が違う人にも役立つ（ESA）。
【事実（又聞き）】Respawn は社内テストで声のチャットを禁止し、偽名で野良を再現して作った、と報道（一次資料は未確認）。
【推測】スマホで遊ぶ人がいる（声で話しにくい）ゲームでは、ピンの優先度が高い。最小は「ボタン1つ＝見ている場所に印＋キャラの声（『ここだ！』『敵だ！』『薬があるぞ』）」。

### 1-11. 上手い人と初心者の混在・ドロップイン参加

【事実】L4D：AI の仲間が人間の席を埋め、参加すると AI と入れ替わる（Valve Wiki の Survivor bot ページ https://developer.valvesoftware.com/wiki/Survivor_bot は 403 で本文を読めず、検索の要約のみ）。入れ替わった人が「体力の少ないボット」を引き継いで死にやすい、というプレイヤーの声あり（Steam 掲示板）。
【事実】Remnant 2：敵の強さは主にホスト（または一番強い人）の強さで決まり、差は3段までに抑える（Dexerto https://www.dexerto.com/gaming/remnant-2-enemy-level-scaling-explained-2248477 、Wiki）。
【事実】Back 4 Blood はカード無しの Classic モードで初心者に配慮（Wikipedia）。
【推測】混在対策の候補：①倒れても仲間がすぐ起こせる（初心者の失敗を仲間が助けられる＝むしろ協力の見せ場）②キャラの得意で役割を分ける（初心者は治療役でも活躍できる）③途中参加は「AIの仲間と入れ替わる」形が一番作りやすい。

---

## 第2部：ネット技術（ラグ対策）

### 2-1. 基本の考え方（Gaffer On Games）

出典：
- https://gafferongames.com/post/what_every_programmer_needs_to_know_about_game_networking/
- https://gafferongames.com/post/snapshot_interpolation/
- https://gafferongames.com/post/state_synchronization/

【事実】
- Quake（1996）以降、1台が正しい状態を持ち（権限）、他は入力を送る形が主流。自分の操作は**クライアント予測**ですぐ出し、サーバーの答えが来たら巻き戻して入力を再生する。
- 補間の待ち時間の目安：**送る間隔の約3倍**（2回続けて届かなくても耐える）。10回/秒なら300ms、**30回/秒なら約150ms**、60回/秒なら約85ms。
- 未来を推測して動かす（外挿）は、ぶつかり等を知らないので物理物には弱い。
- **優先度の貯金（Priority accumulator）**：物ごとに優先度を毎回足していき、大きい順に帯域の予算に入るだけ送る。送れた物は0に戻し、送れなかった物は次に先に送られる（後回しにされ続けない）。例の予算は **256 kbps**。
- 届く間隔のばらつき（ジッター）対策に、受け手が **4〜5コマ（60Hz）** ためてから並べ直す。

### 2-2. Source エンジン（Valve）— ラグ補償

出典：Valve Developer Wiki https://developer.valvesoftware.com/wiki/Lag_Compensation 、https://developer.valvesoftware.com/wiki/Source_Multiplayer_Networking （どちらも直接は 403 で読めず、検索結果の抜粋で確認）
【事実（抜粋）】
- 補間の既定の遅れ（cl_interp）は **100ms**。Valve のゲームは今も最低 100ms を既定にしている。
- サーバーはプレイヤーの位置を **最大1秒** 保存（sv_maxunlag、既定＝最大＝1秒）し、撃った人の「RTT＋補間の遅れ」だけ巻き戻して当たりを判定する。
- 欠点：撃たれた側は「壁に隠れた後に当たった」と感じることがある。

### 2-3. Overwatch（Blizzard）— GDC 2017

出典：GDC Vault（会員限定で本編は見られず、説明文のみ）https://gdcvault.com/play/1024001/-Overwatch-Gameplay-Architecture-and ／ 第三者の詳しい要約 Edgegap https://edgegap.com/blog/game-backend-deep-dive-overwatch-2016-netcode-architecture-rollback ／ GameDev.net の議論 https://gamedev.net/forums/topic/696756-command-frames-and-tick-synchronization?page=1
【事実（要約記事・講演本体では未確認）】
- 1コマ **16ms（約60Hz）**、大会用は **7ms（約128Hz）**。
- クライアントはサーバーより「RTTの半分＋1コマ」先を走る（RTT 160ms なら約96ms 先）。
- 移動・能力・武器（ロケット含む）を**全部予測**するのが既定で、無理な物だけ外す。
- ラグ補償：まず「過去0.5秒ぶんの動きを包む大きな箱」に弾が当たるか見て、当たった物だけ巻き戻す（軽くする工夫）。
- **RTT が約220msを超えたら巻き戻しを止める**（隠れた人が理不尽に死なないよう上限を置く）。
- 回線が悪い時は、サーバーがクライアントに「少し速く進めて」（16ms→約15.2ms）と頼み、入力のためを作る（Time dilation）。
- 各パケットに「まだ確認されていない入力を全部」入れて、1つ落ちても次で取り戻す。

### 2-4. Halo: Reach（Bungie）— GDC 2011「I Shot You First」

出典：Edgegap の要約 https://edgegap.com/blog/game-backend-deep-dive-halo-reach-netcode-host-migration （講演本体は未視聴）
【事実（要約記事）】
- プレイヤーの1人がホスト。「**どこかにラグが無いなら、ホストが決めていない**」＝ラグを消すのではなく、**どこに置くかを設計する**。
- 3種類の送り方：状態（最後に最新値へ追いつけばよい）／出来事（信頼しない・文脈を足す）／操作（入力、1人約20ビット、予測用）。
- 物ごと・相手ごとに優先度（距離・画面に映っているか・脅威・最近触ったか）を付け、高い順に詰める。止まった手榴弾は**約3回/秒**。死体は数秒高い優先度。16人で 2,000以上の物を同期。
- 帯域：素直に全部送ると約20Mbps → Reach は **16人で250kbps**（目標384kbps）。Halo 3 から80%以上減。減らした5つのうち**4つはゲーム設計の変更**（例：ラグドールの同期をやめて10〜12%減）。
- 手榴弾：ボタンを押したら投げる動きをすぐ再生、弾はリリースの瞬間に出し、ホストが約1往復後に確定。**約150msまでは誰も気づかず、カジュアルな人は約200msまで許した**。
- 暗殺（近接の特殊な決め技）は、見た目だけ位置を約0.75秒かけて寄せ、カメラを引いて寄せを隠す。
- アーマーロック（防御）：ホストは往復時間ぶん早めに発動し、押した人の画面で期待どおりの時に出るようにする。

### 2-5. For Honor（Ubisoft）— 近接のネット

出典：GDC 2019「Back to the Future! Working with Deterministic Simulation in For Honor」の告知 https://gdconf.com/news/come-gdc-and-see-how-honors-multiplayer-built-time-travel ／ PCGamesN https://pcgamesn.com/for-honor/for-honor-multiplayer-connection-peer-to-peer ／ PC Gamer 回顧 https://pcgamer.com/the-rise-and-fall-of-for-honor ／ GDC Vault「Deterministic vs Replicated AI」https://gdcvault.com/play/1024035/Deterministic-vs-Replicated-AI-Building （保守中で読めず）
【事実】ホスト無しの「全員が同じ計算をする（決定論的シミュレーション）」＋「時間を巻き戻す」方式。送るのは入力だけ。8人＋約200体のAI。**1対1は良かったが4対4で不安定**になり、後に専用サーバーへ移行（回顧記事）。
【推測】決定論方式は Unity の物理・アニメでは作るのが非常に難しい。「近接は入力の遅れが目立つので、振りかぶり（予備動作）でラグを隠す」点は借りやすい。

### 2-6. 近接攻撃のネット同期の一般論

出典：GameDev.net「Valve のラグ補償の近接版の代案」https://gamedev.net/forums/topic/634003-alternate-solution-to-valves-lag-compensation-for-melee-combat/ ／ Steam 掲示板（Chivalry）https://steamcommunity.com/app/219640/discussions/0/535150948592117885 ／ Roblox 開発者フォーラム https://devforum.roblox.com/t/melee-client-lag-compensation/1211822
【事実（開発者の議論）】
- 巻き戻しだけだと近接では「もう離れたのに当たった」が起きやすい。格闘ゲームのように**振りかぶりの動きでラグを隠し**、相手側の画面では振りかぶりを短くして追いつかせる案がある。
- クライアントで当たりを決めると「先に振った人が有利」、サーバーで決めると「もっさり」する（Chivalry のプレイヤーの議論）。
【読めなかった】Chivalry 2（Torn Banner）・Vermintide の公式の技術記事は見つからなかった。
【推測】PvE（相手が AI の敵）なら「先に振った人が有利」で困る人はいない。**プレイヤーの近接はクライアントで当たりを決め、ホストは距離・角度・振りの時間を軽く確かめる**のが手ざわり最優先で一番良い。敵→プレイヤーの攻撃はホストが決める（敵はホストが動かしているため）。

### 2-7. Unity 公式：NGO のラグ対策（一番大事）

出典：
- 遅延への対処 https://docs.unity3d.com/Packages/com.unity.netcode.gameobjects@2.7/manual/learn/dealing-with-latency.html
- ラグとパケット損失 https://docs.unity3d.com/Packages/com.unity.netcode.gameobjects@2.7/manual/learn/lagandpacketloss.html
- tick と更新頻度 https://docs.unity3d.com/Packages/com.unity.netcode.gameobjects@2.7/manual/learn/ticks-and-update-rates.html
- NetworkTransform https://docs.unity3d.com/Packages/com.unity.netcode.gameobjects@2.7/manual/components/helper/networktransform.html
- クライアント先読み（Client anticipation）https://mp-docs.dl.it.unity3d.com/netcode/2.2.0/advanced-topics/client-anticipation
- 見える物の制御 https://docs.unity3d.com/Packages/com.unity.netcode.gameobjects@2.7/manual/basics/object-visibility.html

【事実】
- 体感の目安：**約200msで多くの人が劣化に気づく**。FPSは **100ms未満**が理想。RTSは500msまで耐える。
- 権限の選び方：サーバー権限（安全・遅い）／クライアント権限（すぐ反応・ずれる可能性）。**PvEなら「ソフト検証」（距離・瞬間移動のチェックだけ）で多くの場合十分**、PvPは完全なサーバー権限が普通。
- `isServer` ではなく `HasAuthority` で書くと、後で権限の形を変える時に楽。
- 低リスクなものはクライアント権限：入力・向き・選択など。送る前に「変わったか」を確かめ、Update でなく tick/FixedUpdate で送る。
- **アクション先出し（Action anticipation）**：入力したら、勝負に関係ない動き・音・エフェクトをすぐ出し、結果はサーバーの確定を待つ。例：手榴弾の投げる腕、**Boss Room の近接の振りは手元ですぐ再生し確定を待つ**。キャンセルされても最悪「動きが空振るだけ」。
- **管理されたずれ（Controlled desyncs）**：最後に同じ結果になるなら、途中の見え方は人によって違ってよい（例：ドアの揺れ・足のIK・勝負に関係ないラグドール）。キル数など大事な数には使わない。
- サーバー巻き戻し（ラグ補償）：考え方の説明はあるが「**NGO は実装していない、自分で作る**」と明記。
- NGO は**完全な予測と照合を持たない**。代わりに `AnticipatedNetworkVariable<T>`／`AnticipatedNetworkTransform`（先に見た目の値を置き、サーバーの値が来たら合わせる。合わない時のなめらか補正あり）。
- tick 既定 **30**（NetworkTransform の説明）。tick を上げると反応は良くなるが負荷が上がる。クライアントの更新頻度が tick より低いと意味がない。
- NetworkTransform：補間は既定オン。種類は Legacy lerp（既定）／Lerp（新規推奨）／**Smooth dampening**（2.3.0 で追加）。最大補間時間は 0.5 が目安。Half float で1軸4→2バイト。四元数の圧縮で回転約4バイト。権限は Server（AI・敵向け）／Owner（プレイヤー向け）。
- 見える物の制御：`CheckObjectVisibility`（距離で判定）＋ tick ごとに `NetworkShow`/`NetworkHide`。見えない物は通信ゼロ。

### 2-8. Boss Room（Unity 公式サンプル）の作り

出典：https://mp-docs.dl.it.unity3d.com/netcode/2.1.1/learn/bossroom/optimizing-bossroom ／ 遅延への対処（上と同じ）
【事実】
- サーバー権限が基本。クライアントは入力（クリック先）を送り、サーバーが位置を返す。「**同期して安全が既定、反応が必要な所だけ例外**」。
- 長く飛ぶ矢は NetworkObject＋NetworkTransform、速い魔法弾は RPC で見た目だけ出す。
- 一時的な出来事は RPC、残る状態は NetworkVariable。
- 位置は x,z だけ、回転は y だけ同期。Half float で 5 バイト減。
- **tick 30**（滑らかで正確だった最小値）。物は事前に作って使い回す（Pool）。
- 通信の設定：切断 10秒、接続試行 10回、接続待ち 1秒、送信待ち行列 256。
- 経路探索はサーバーで計算して位置を同期。
- 同じページの要約：協力ゲームなのでクライアント権限という選択もあり得たが、サーバー側の AI とクライアント側の操作が混ざると同期の問題が出るため、サーバー権限にした。

### 2-9. 敵多数（ゾンビの群れなど）の同期の軽量化

【事実】
- Halo Reach：優先度で詰める・止まっている物は送る頻度を下げる・**ラグドールを同期しない**（2-4）。
- Gaffer：優先度の貯金（2-1）。
- Valheim：全ての物を「ZDO（区域データ）」として同期。各プレイヤーの周り 5×5 区域を読み込み、外れて10秒で消す（Wiki https://valheim.fandom.com/wiki/Zones ）。送信の上限は約 64KB/秒（ホスティング会社の解説 https://supercraft.host/wiki/valheim/better-networking ）。改造作者「素の通信は4人なら持つ、8人で苦しい」（https://thunderstore.io/c/valheim/p/VerdantsAscent/FiresGhettoNetworking/v/1.3.10/ ）。概要 Edgegap https://edgegap.com/blog/valheim-multiplayer-game-backend-deep-dive
- L4D：見えない場所の一般感染者は「数」だけ持っておき、近づいたら作り、離れたら消す（1-1）。
【読めなかった】Valheim の「区域の持ち主（その近くのプレイヤー）がそこの敵を計算する」仕組みの一次資料は見つからなかった（よく言われるが未確認）。WWZ・Back 4 Blood の同期方法の公式資料も見つからなかった。
【推測】NGO で敵を多く出すなら：①敵の位置は x,z と y回転だけ、Half float、tick より低い頻度でもよい ②遠い・見えない敵は NetworkHide か送る頻度を下げる ③倒れた敵のラグドールは同期せず「倒れた位置と向き」だけ送る（Boss Room・Unity 文書の Controlled desync と同じ）④うろつきの細かい動き（揺れ・よろめき）は各端末で勝手に再生（同期しない）。

### 2-10. ホスト移行（ホストが抜けた時）

出典：Unity「Session host migration」https://docs.unity.com/ko-kr/mps-sdk/session-host-migration （韓国語版の要約）／ Multiplayer Services の変更履歴 https://docs.unity3d.com/Packages/com.unity.services.multiplayer@2.2//changelog/CHANGELOG.html ／ Unity フォーラム https://discussions.unity.com/t/host-migration-in-multiplayer-game-which-uses-lobby-relay-and-netcode-for-gameobjects/923073 ／ 分散型の所有権 https://mp-docs.dl.it.unity3d.com/netcode/current/basics/ownership/ ／ 既知の不具合 https://github.com/Unity-Technologies/com.unity.netcode.gameobjects/issues/3803
【事実】（2026-10 調べ）
- セッションのホスト移行は「ホストを選び直す」と「データを移す」の2つ。標準のデータ移行は **Netcode for Entities だけ**。NGO は **Distributed Authority（分散型）** が移行を受け持つ、と公式。
- Multiplayer Services 1.2.0-pre.1（2025年8月）で「ホスト移行」オプションが追加。定期的にスナップショットを取るが、NGO で使うには自分で `IMigrationDataHandler` を書く必要。
- 分散型では、抜けた人の物（Distributable 設定の物）は残った人に自動で渡る。
- NGO 2.7.0 で分散型の所有権要求が時々失敗する不具合報告あり。
- Halo Reach も「良いホストへ途中で移すのは大仕事」と述べている（要約記事）。
【推測】小さなチームの現実案は「ホストが抜けたら全員タイトルに戻し、チェックポイントから**誰かがホストで再開**できる」。本当のホスト移行は構造の大きな変更になる。

### 2-11. 帯域・回線の目安、モバイル回線

【事実】
- Halo Reach：キャラ1体を1人に送るのに戦闘中で約1kbps、各クライアントの受信は最大約45kbps、最低10Hzで成立（Edgegap 要約・2-4）。
- Gaffer の例：予算 256kbps（2-1）。
- Unity Relay（2026-10 調べ）：1セッション最大 **150人**。地域ロックなし、通信はホストが選んだ1地域を通る。地域を省くと品質測定（遅延とパケット損失）で選ぶ。1接続あたりの帯域上限は公開資料で見つからなかった（https://docs.unity.com/en-us/mps-sdk/relay-limitations ）。
- Unity の Network Simulator（Multiplayer Tools）に「家庭のブロードバンド」「モバイル3G」などの設定があり、遅延・パケット損失を作れる（https://docs.unity3d.com/Packages/com.unity.multiplayer.tools@2.2/manual/network-simulator.html ）。4Gの具体的な数値は見つからず。
- IEEE の Wi-Fi 資料：**100ms未満なら通常ラグを感じない**。2.4GHz の Wi-Fi は 5GHz より「ラグがある」割合が高い（25.41% 対 13.13%）（https://mentor.ieee.org/802.11/dcn/18/11-18-1419-04-0000-real-time-mobile-game-network-problem-highlight.docx ）。
- iOS：アプリが裏に回ると通信がすぐ止まる。復帰するまで切断の通知が来ないことがある。`OnApplicationPause(true)` で記録し、復帰時に再接続／再参加を確かめるのが定石（Photon の文書 https://doc.photonengine.com/realtime/v4/troubleshooting/known-issues 。Photon の既定の切断待ちは10秒、2026-10 調べ）。
【読めなかった】4G/LTE でのゲームの RTT・ジッターの信頼できる測定研究（ms の値）は見つからなかった。Opensignal は点数のみ。
【推測】iPhone がホストになると、上り回線が細い・裏に回ると全員が止まる、の2つが危ない。**ホストは PC／Mac（有線か5GHz Wi-Fi）を推奨**し、スマホはクライアント中心にするのが安全。

---

## 当たった情報源（読めた度合い）

読めた（本文）：Booth の L4D 講演資料 PDF／Gaffer 3本／Unity NGO 文書 6ページ／Boss Room 最適化／Edgegap（Overwatch・Halo Reach）
検索結果の抜粋のみ：Valve Wiki（403）／GDC Vault（会員限定・保守中）／For Honor 関連記事／Helldivers 2・DRG・Remnant 2・Vermintide・GTFO・Back 4 Blood・WWZ・Apex の記事とWiki／Valheim の Wiki・改造ページ／Unity のホスト移行・Relay・Network Simulator・分散型／Photon の iOS 文書／IEEE 資料
読めなかった：Valve Wiki の本文（403）、Epic の B4B/WWZ ゾンビ記事（403）、Game Developer の B4B インタビュー本文、GDC の講演動画すべて、Chivalry 2・Vermintide の公式近接ネット記事、4G の測定研究、Payday
