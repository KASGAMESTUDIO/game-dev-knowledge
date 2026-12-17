# 調べ物：サバイバルホラー／TPS のレベルデザインと緊張のペース配分（2026-10-25）

外部の調べ物のまとめ（作成：Claude Code）。決定事項ではない。
価格・規約は調べた時点の物。使う前に公式で確かめて。
ここでは素材作りではなく「**どう並べると怖くて面白いか**」だけを扱う。

---

## 先に結論（5 行）

1. **緊張の波は「仕組み」で作る**：Left 4 Dead の AI ディレクター（敵の出し方を自動で決める裏方）は「山を 3〜5 秒保つ → 敵を減らして 30〜45 秒休ませる」。Alien: Isolation も「怖さの量（メナス＝脅威の度合い）がたまったら怪物を通気口へ引っ込める」。**敵の数を一定にせず、休みの時間を必ず作る**のが一番効く。
2. **地図は「行き来できる輪（ループ）＋鍵＋近道」**：バイオ RE:2 の警察署は「メトロイドヴァニア型（鍵や道具で前に通れなかった所が開いていく地図）」を開発者自身が狙いと言っている。病棟は「ナースステーションを中心に輪になった廊下」が本物の病院にもあり、ゲームの輪とそのまま重ねられる。
3. **作る順番は「灰色の箱 → すぐ歩く → 壊して作り直す」**：見た目より先に、廊下幅・扉・隠れる物の高さを人の大きさで決める（Unity の目安：廊下は最低 2m、扉 1.25×2.5m、低い遮蔽物 1.0〜1.25m）。
4. **道は光で示し、暗さは「暗く感じる」程度に止める**：L4D は暗すぎてゾンビの輪郭が見えず不評 → 明るい霧に変えたら面白くなった（開発者談）。「見えにくいゾンビ」は**黒で隠すのではなく、輪郭は遠くから少し見える**ようにする。
5. **安全部屋・弾・回復は「次の山の直前」に置き、ジャンプスケア（突然驚かす演出）は少なく**。長く溜めた後の 1 回だけが効く。

---

## 0. 調べ方と読めなかった物（正直に）

- 読んだ・確かめた情報源は下の各節に URL 付きで書いた（**約 30 件**）。一次資料（作り手本人の資料）として中身まで読めたのは、Valve の Mike Booth 講演資料（PDF）、Game Developer の Alien: Isolation AI 解説 2 本、The Level Design Book の各ページ、Game Watch の RE:2 開発者インタビュー、Shacknews の L4D 開発者談、Gamereactor の Dead Space 開発者談。
- **読めなかった物**
  - GDC Vault（講演動画の倉庫）：会員限定・メンテナンス中で本文は読めず。TLOU2「Interactive Pacing」、Hitman の講演は**概要文だけ**。
  - 元祖 TLOU の GDC「Level Design in The Last of Us」：該当講演を特定できず（2014 年の「Casting Shadows」概要のみ）。
  - MapCore の TLOU レベルデザイン連載・Bloody Disgusting の RE 記事：403 で本文読めず（検索の抜粋のみ）。
  - Valve 開発者 Wiki「Left 4 Dead Design Theory」：ロボット確認画面で止まったので読まず（抜粋のみ）。
  - YouTube（Game Maker's Toolkit の TLOU2・Hitman 回）の文字起こし：配布先が 403。
  - CEDEC（日本の開発者会議）のカプコンのレベル講演：見つからず。
  - Amnesia（Frictional Games）の作り手ブログ本文：見つからず、二次記事の発言のみ。
  - **Web 検索の上限（1 回の作業で 200 回、ほかの調べ役と共有）に途中で達した**。そのため TLOU2 の Downtown 解説（Michael Barclay）、RE2 の Mr.X とレベルの関係、GTFO の作り手発言などは追えていない。

---

## 1. 実例と作り手の考え

### 1-1. バイオハザード RE:2 の警察署（行き来・鍵・近道）

- 【事実】プロデューサーの神田剛氏は本作のポイントとして「メトロヴァニアスタイル」を挙げ、隅々まで探索して突破口を見つける原作の遊びを大切にしたいと語った。平林良章氏は「3 人称視点＋メトロバニア的体験のミックス」と説明。銅像を理由なく押す原作の仕掛けは「議論を山ほど重ねた」末に、署内に自然に置く形へ変えた。カメラを肩越し 3 人称にしたのは「噛まれる場面」を描きやすく、ゾンビの怖さを出せるから。
  出典：Game Watch 開発者インタビュー https://game.watch.impress.co.jp/docs/news/1127703.html
- 【事実】警察署（RPD）の安全部屋は 5 つ（共通 2・レオンのみ 2・クレアのみ 1）。**メインホールだけは追跡者 Mr.X が入れる唯一の安全部屋**。レオン側では Mr.X が廊下を巡回するので、休憩室が実質の拠点になる。
  出典：TheGamer https://www.thegamer.com/resident-evil-2-every-safe-room/
- 【事実（批評・抜粋）】新しい道が既に通った場所へ輪のように戻ってくるので、往復が少なくても地図が大きく感じる／目印（ランドマーク）で迷いにくい／「警察署なのに妙な鍵や隠し通路がある」違和感が不安をあおる／メモが隠し要素のヒントになる。
  出典：Bloody Disgusting（本文 403、検索抜粋）https://bloody-disgusting.com/video-games/3655219/horror-resident-evil-baked-right-level-design-resident-evil-25/
- 【事実（批評）】下水道から警察署へ輪になって戻る構成で「場所を自分のものにした」感覚が生まれる。地図が「戻る価値のある場所」を印で教える。
  出典：The Ringer https://www.theringer.com/2019/01/29/video-games/resident-evil-2-remake-video-game ／ Game Informer https://www.gameinformer.com/e3-2018/2018/06/13/list-2-details-that-could-make-resident-evil-2-the-perfect-remake
- 【事実（原作の批評）】原作 RE2 では「2 つのヒューズ箱のどちらかに電気をつなぐと窓にシャッターが降りる → 後で反対側の窓からゾンビが入ってくる」＝**プレイヤーの選択で後の道の危険度が変わる**。
  出典：Shacknews https://shacknews.com/cortex/article/4161/resident-evil-2-classic-1998
- 【推測】応用できる核心は 3 つ：①**拠点（安全部屋）を地図の真ん中近くに置き、そこから輪で各病室へ**、②**近道は「向こう側から開ける扉」で後から開く**（一方通行の扉）、③**安全部屋でも 1 か所だけ「安全でない」例外**を作ると緊張が切れない。

### 1-2. バイオハザード 4 の村（開けた場所での包囲）

- 【事実（批評）】RE4 は狭い廊下と曲がり角をやめ、**広い場所＋肩越しカメラ**に変えた。村は「一番無防備に感じる」場所。構えると動けないので、走りながら撃てない。家に逃げ込むと村人が窓や扉から入ってくる（**隠れ家が安全でない**）。はしごを倒しても立て直される → 上へ逃げ続けるしかない。最上階に散弾銃・手榴弾・弾、屋根は囲まれにくい高所。終わりは鐘が鳴って村人が去るだけ＝「勝った」でなく「生き延びた」感覚。
  出典：Kotaku（Kevin Wong, 2014）https://kotaku.com/the-cruel-brilliance-of-resident-evil-4s-village-fight-1639485771
- 【推測】「見つかったら一気に追い詰められる」型のゲームはまさにこの形。**見つかった後に逃げ込める「高い所・狭い入口の部屋」と、そこでもしばらくしか持たない仕掛け**（扉が破られる等）があると、緊張→解放が強くなる。

### 1-3. The Last of Us／Part II（戦闘部屋＝エンカウンターの設計）

- 【事実】TLOU2 の元レベルデザイナー Evan Hill の GDC 2022 講演の概要：急いで進む人と、じっくり寄り道する人の**両方に合うペース**を作る方法。「飛ばせる・見逃せる寄り道は無駄ではなく、各自が自分の体験を調整できる」。中身は会員限定で未読。
  出典：GDC Vault 概要 https://gdcvault.com/play/1027629/Game-Narrative-Summit-Interactive-Pacing ／ 80.lv https://80.lv/articles/a-deep-dive-into-level-design-behind-the-last-of-us-part-ii
- 【事実】Part II 共同ディレクター Anthony Newman：「レベルを開けて作ったので、戦闘を丸ごと見逃す人もいる」。Neil Druckmann：エリーが小柄で身軽なので、上下に広い（縦の）レベルと戦闘になった。
  出典：EGM https://egmnow.com/players-may-completely-miss-some-encounters-in-the-last-of-us-part-ii/
- 【事実（ファン分析・抜粋）】最初の対人戦闘は練習用：高低差なし・色数を絞る・敵は左右にしか動かず回り込んでこない。配置がプレイヤーを片側へ回り込ませるよう誘い、頭上の電線が目印になる。
  出典：MapCore（本文 403、抜粋）https://www.mapcore.org/articles/development/level-design-in-the-last-of-us-part-three-r50/
- 【事実（個人の分析）】TLOU2 の予告編の場所を再現した人の記録：上から見た地図で端・障害物・道を洗い出す／駐車場を目印にして縮尺を決めた／**建物は実物より小さくした**（本物らしさは残しつつ移動距離を減らす）／目立たない「導く線」を背景に織り込む／Unity の 3 人称操作で歩いて距離を確かめた。
  出典：Game Developer（Ovidiu Mantoc, 2018）https://www.gamedeveloper.com/design/level-design-study-the-last-of-us-part-ii-gameplay-trailer-level

### 1-4. Dead Space（リメイク）の船内

- 【事実】リメイクは船全体を**読み込み画面なしで行き来できる 1 つの船**にした（制作者 Philippe Ducharme）。原作のスクリプト（決まった驚かし）は 1 回しか起きないので、戻り道でも怖さを保つ「インテンシティ・ディレクター（緊張の自動調整役）」を作った。
  出典：Vice https://www.vice.com/en/article/dead-space-remake-interview ／ NME https://www.nme.com/news/dead-space-remake-has-an-ai-director-with-hundreds-of-random-scares-3329023
- 【事実】システムデザイナー Dan Kim：「中身の整理・出現・ペースを管理する仕組み」。**1,200 以上の出来事**（音・明かり・霧・敵の出現を重ねる）。**何も起きない「偽の遭遇」（死体があるだけ等）も緊張づくりに使う**。激しい戦闘の後は次を軽くし、戻り道で同じ場所に同じ敵が出続けないようにする。
  出典：Gamereactor https://www.gamereactor.eu/dead-space-remake-developer-explains-how-their-new-intensity-director-will-scare-even-seasoned-players-1226793/ ／ Dexerto https://www.dexerto.com/gaming/new-dead-space-gameplay-intensity-director-1958580/
- 【事実】迷った時に道を光らせる機能（Locator）がある。
  出典：GameSpot ほか（上記検索結果、要旨）

### 1-5. Alien: Isolation（1 体の怪物で緊張を保つ）

- 【事実】AI は 2 層：全体を見る「ディレクター」（プレイヤーの位置を常に知っている）と、怪物本体（自分で探す）。ディレクターは「メナス・ゲージ（怖さのたまり具合）」を持ち、**怪物が近い・音が聞こえる・姿が見える**ほど速くたまる。上限に達すると怪物を隣の区域や**通気口へ引っ込めて休ませる**（バックステージ）。通気口では、プレイヤーが向かいそうな方の通気口を選ぶ。
  出典：Game Developer「The Perfect Organism」https://www.gamedeveloper.com/design/the-perfect-organism-the-ai-of-alien-isolation
- 【事実】音には強さと反応の境目がある。歩き方は「しゃがみ・歩き・走り」の 3 段階で、走りが一番うるさい。銃声が最も強く、遠い音には走って調べに行き、強い音は通気口から引き出す。**聞いた記憶は時間で薄れる**。ロッカーや扉の開け閉めには反応しない。隠れ場所（狭い隙間）は怪物から見えにくく作ってある。調べに行く場所はデザイナーが置き、スイッチの真上に立たないよう**ドーナツ形の探索範囲**にしている。難易度が上がると引っ込む時間が短くなる。
  出典：Game Developer「Revisiting the AI of Alien: Isolation」https://www.gamedeveloper.com/design/revisiting-the-ai-of-alien-isolation
- 【事実】リードデザイナー Gary Napper：画面上の印は出さず、怪物の動き・音・動作だけで状態を読ませる。
  出典：Bloody Disgusting https://bloody-disgusting.com/news/3279615/alien-isolation-dev-on-staying-true-to-the-film-and-evoking-total-fear/
- 【推測】「見えにくく音で気づく敵」「物を投げて音で寄せる」型のゲームとほぼ同じ骨組み。**音の記憶が薄れる時間**と**休ませる仕組み**を、そのまま調整項目にできる。

### 1-6. Amnesia（Frictional Games）

- 【事実（二次記事の発言）】戦闘を外し、怖さに直接つながらない物は削った。Thomas Grip：「残酷なムービーを見るのは怖くない、むしろ安心させる」。怪物を近くではっきり見せすぎると想像力を壊す。敵の種類を多く作れなかったので、少ない敵を「どこにでもいる」と感じさせた。
  出典：Game Developer https://www.gamedeveloper.com/game-platforms/road-to-the-igf-thomas-grip-of-frictional-games-talks-i-amnesia-i- ／ DSOGaming https://www.dsogaming.com/news/frictional-games-dev-on-alien-isolation-horror-game-suffers-from-two-major-horror-design-issues ／ Siliconera https://www.siliconera.com/amnesia-rebirth-interview-letting-players-frighten-themselves/

### 1-7. Left 4 Dead（4 人協力・セーフルーム・クレッシェンド）

**Valve の Mike Booth の講演資料（AIIDE 2009）を直接読んだ。一番数字が多い一次資料。**
出典：https://steamcdn-a.akamaihd.net/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf

- 【事実】**敵や物の固定配置は繰り返し遊ぶと覚えられ、緊張が消え、協力が崩れて競争になる**。複数の仕掛けを用意しても「A が無ければ B か C」と覚えられる → 「構造のある予測不能さ」（完全なランダムでも均一でもない）で配置する。
- 【事実】**フロー距離**＝スタートの安全部屋から各地点までの道のり。これで「この場所は一行の前か後ろか」を判断。プレイヤーの周りだけ敵を出し入れする（Active Area Set）。
- 【事実】敵の種類と頻度：ふらつくゾンビ（高頻度）、**大群＝20〜30 体（中頻度、普通難易度で 90〜180 秒ごと）**、特殊ゾンビ（中）、ボス（低）、強い武器（低）、消耗品（中）。
- 【事実】**大群の 75% は後ろから**（前方は既にふらつくゾンビや特殊と戦っているので）。ブーマー（遅い）は前方に、スモーカーは上に出す。どの湧き場所も**プレイヤーから見えない所**。
- 【事実】ボスは逃げ道に沿って一定間隔＋ばらつきで、Tank・Witch・何もなしを配り、同じボスは続けない。
- 【事実】武器・回復の置き場所は**デザイナーが候補を多く置き、実際に出すものをディレクターが選ぶ**（置き場所が予想できること自体が良い／物の置き方に物語を込められる）。
- 【事実】**緊張の推定**：被弾量・倒れた・崖から落とされた・近くでゾンビが死んだ（近いほど大）で上がり、時間で下がる（ただし交戦中は下がらない）。
- 【事実】**4 段階のペース**：
  - Build Up（盛り上げ）：緊張が山の境目を超えるまで敵をフルに出す
  - Sustain Peak（山を保つ）：**山の後 3〜5 秒**フルのまま
  - Peak Fade（山を下ろす）：敵を最小にし、今の戦いが自然に終わるまで待つ（休みの時間を戦闘で食わないため）
  - Relax（休み）：**30〜45 秒**、または次の安全部屋へ十分進むまで最小のまま。休み中はふらつくゾンビも 0
- 【事実】「難しさ（振れ幅）は変えず、頻度（ペース）を変える」。緊張の推定は大ざっぱでも結果のペースは機能した。
- 【事実】キャンペーンは 5 つのマップを安全部屋でつなぐ。途中に「クレッシェンド（大きな音を出す装置を動かすと大群が来るイベント）」。L4D の病院では**エレベーターのボタンを押すと壁や廊下から大群**。L4D2 では、押入れや角に籠もる戦法を弱めるため、**走り抜けて終点で止める「動くクレッシェンド」**を加えた。
  出典：Wikipedia https://en.wikipedia.org/wiki/Left_4_Dead ／ L4D Wiki https://left4dead.fandom.com/wiki/Crescendo_Event
- 【事実】美術の Randy Lundeen：初期は暗すぎて**中景・遠景のゾンビの輪郭が見えず**、不意打ちばかりで不満が出た → **明るい色の霧**に変えたら遠くから見えて楽しくなった（現実味は少し減った）。
  出典：Shacknews https://shacknews.com/article/56603/left-4-dead-developer-illuminates
- 【事実（抜粋）】Valve の Wiki：光と環境の手がかりがプレイヤーを導く主な手段。人は明るい所へ寄り、暗い所を避ける。
  出典：https://developer.valvesoftware.com/wiki/Left_4_Dead_Design_Theory（本文は未読）

### 1-8. GTFO（4 人協力・静かに進む）

- 【事実（レビュー）】区域ごとに静かに倒して弾を節約しないと、後の**警報付きの扉**で来る大群に弾が足りない。警報扉は全員で守りながら解除する。強い明かり・動き・音で眠っている敵が起きる。
  出典：KeenGamer https://www.keengamer.com/articles/previews/gtfo-preview-no-nonsense-online-co-op-challenge/ ／ UTD Mercury https://utdmercury.com/14514/life-arts/video-game-review-gtfo/?print=true ／ NME https://www.nme.com/reviews/gtfo-review-3122718
- 【推測】「鍵の扉は全員集合」型の協力ゲームと相性が良い。**扉を開ける＝わざと騒ぎを起こすクレッシェンド**にすると、静→動の切り替えが 4 人で共有できる。

### 1-9. Hitman（サンドボックス＝箱庭）

- 【事実（講演概要）】IOI の GDC Europe 2016：最終段階のユーザー調査で「楽しいが学習が急すぎ、最初のパリは広さが理解できない」と分かった → 箱庭の中身は変えず、**導き方（チュートリアルと一本道の案内）**を足した。2019 年の講演はレベルを「社会的な空間」として作る話。本文は未読。
  出典：GDC Vault https://gdcvault.com/play/1023849/Level-Design-in-HITMAN-Guiding ／ GDC news https://gdconf.com/news/what-makes-hitman-2-levels-tick-find-out-gdc-2019s-level-design-workshop
- 【推測】病院を「本物の職場」として作る（受付・ナースステーション・検査室・職員通路）と、プレイヤーは現実の知識で道を予想できる（The Level Design Book も同じ趣旨、下の 2-1）。

### 1-10. MGSV の拠点（見張れる場所と開けた場所）

- 【事実】「プロスペクト（見晴らし＝開けて身をさらす場所）とリフュージ（隠れ場＝囲まれていて外が見える場所）」の理論。開けた場所は緊張、隠れ場は安心と観察。**交互に並べると、隠れ場から隠れ場へ走る遊びになる**。目標の近くに隠れ場を置くと、大事な場面の前に一息つける。
  出典：Game Developer（Justin Reeve, 2018）https://www.gamedeveloper.com/design/prospect-and-refuge
- 【事実（プレイヤー談）】入口が 2 つしかない拠点は選択肢が少なく不評、崩れた建物から偵察できる拠点は好評。
  出典：GTPlanet https://www.gtplanet.net/forum/threads/metal-gear-solid-v-ground-zeroes-the-phantom-pain.262974/post-11457128

---

## 2. 原則

### 2-1. 導線（道の示し方）

- 【事実】The Level Design Book（以下 LDB）：「ゲームの中のすべてが道案内」。目印（ランドマーク）／**光**（L4D の例。入口・出口を照らす）／**色の対比**（暗いオレンジの中の明るい青い扉）／看板（ただし背景と思われて見落とされやすい）／視線と構図（人は上を見ない。鳥を飛ばすなど動きで目を上げさせる）／パンくず（物を点々と置く。やりすぎると誘導臭い）。**まず控えめにして、試遊で迷った所だけ強くする**。
  出典：https://book.leveldesignbook.com/process/blockout/wayfinding
- 【事実】LDB：現実の建物に似た間取りは、日常の知識で先を予想させる。「最短の道（欲求線）」と実際の道がずれていたら直す。CS の扉のような見通しの悪い曲がり角は迷わせるのではなく**緊張を足す**。
  出典：https://book.leveldesignbook.com/process/layout/flow
- 【事実】LDB の明かりは 4 段：①全体光 ②**道案内の光**（主要な出口ほど目立たせる上下関係を作る） ③遊びの光（戦いの場所・回り込み道を予告） ④細部と雰囲気（前の段を壊さない所で止める）。暗い壁は「重要でない」の合図になる。
  出典：https://book.leveldesignbook.com/process/lighting
- 【事実】LDB：「暗く感じさせるが、本当に暗くはしない」が基本。真っ暗は道が分からず不満になる。輪郭は**リムライト（縁を照らす光）**で見せる。暗さを地のテクスチャに焼き込まない。懐中電灯が主役のホラーでは、緊張の高い場面だけ真っ暗を使うことはある。
  出典：https://book.leveldesignbook.com/process/lighting/darkness

### 2-2. ブロックアウト（灰色の箱で先に作る）の手順

- 【事実】LDB の 5 手順：①ざっくり間取りを描く（契約ではない） ②床と人の大きさの人形と壁（人の 1.5〜2 倍の高さ）を置き、壁と床の色を変える ③**すぐに重力・当たり・本来の速さで歩く**（エディタで飛び回るのは不可） ④最初の試遊はたいてい失敗する前提で、部屋を消す・分ける ⑤繰り返して美術へ。
  - 入口・廊下は人形の**2 倍以上の幅**。扉は壁の隙間、窓は腰高の壁の隙間でよい。階段より坂が楽。
  - グリッドは人の幅から（Unity なら 1m か 2m）。作り込みや自動生成は控える。**エンジンの中で作る**（3D ソフトでなく）。
  - 一番多い問題は縮尺。広すぎたら部屋を消して詰める。
  出典：https://book.leveldesignbook.com/process/blockout
- 【事実】レベルの形（タイポロジー）：一本道の廊下（坂を下る・明るい→速く進む、横の小部屋・暗い→遅くなる）／ぐるっと回れる中央遮蔽物のある部屋（戦闘向き）／**ハブ＆スポーク（中心から枝が出る。戻るたびに中心を変えないと単なる往復）**／**ループバック（一本道が元の所へ戻る。一本道なのに自由に感じる。都合よすぎるとわざとらしい）**／ハブを開けるごとに近道が開く。
  出典：https://book.leveldesignbook.com/process/layout/typology
- 【事実】鍵と扉は「ミッショングラフ（何が何を必要とするかの矢印図）」を間取りより先に描く。鍵は物・能力・知識（暗証番号）・出来事のどれでもよい。「固い条件（必ずその方法）」と「柔らかい条件（強い敵が塞ぐ等、上手なら抜けられる）」。迷路に見えても実際の選択は 1 本、ということがある。
  出典：Boris the Brave https://www.boristhebrave.com/2021/02/27/lock-and-key-dungeons/

### 2-3. メトリクス（人の大きさを基準にした寸法）

| 項目 | 数値 | 出典 |
|---|---|---|
| Unity の人の箱 | 幅 1.0m × 高さ 1.8m（または 2.0m）、目の高さ 1.5〜1.7m | LDB metrics |
| 室内の壁 | 厚さ 0.1m × 高さ 3.0m | 同 |
| 廊下の最低幅 | **2.0m**（人の幅の 2 倍以上。それでも狭く感じる） | 同 |
| 扉 | **1.25m × 2.5m**（廊下より狭く、枠の分を残す） | 同 |
| 階段 | 1 段 高さ 0.1〜0.15m 前後、傾き 30〜35°、12〜16 段ごとに踊り場 | 同 |
| 高い遮蔽物（頭まで隠れる） | **1.75m 以上** | LDB cover（Uncharted 4 の値） |
| 低い遮蔽物（腰） | **1.0〜1.25m** | 同 |
| 遮蔽物にならない | 0.5m 以下（ひざ） | 同 |
| **本物の病院の廊下（日本・一般病床）** | 片側に部屋 **1.8m 以上**／両側に部屋 **2.1m 以上**（療養病床の両側は 2.7m 以上） | 厚労省資料・医療法施行規則の解説（下記、2026-10 調べ） |
| 本物の病室 | 患者 1 人あたり **6.4㎡ 以上**（内法） | 同 |

- 病院の数値の出典：東海北陸厚生局資料 https://kouseikyoku.mhlw.go.jp/tokaihokuriku/r7-1-19.pdf ／ 厚労省 2002 年資料 https://www.mhlw.go.jp/shingi/2002/01/s0128-7p.html （文字化けが多く区分は検索抜粋で補った。正確には e-Gov の医療法施行規則 16 条を確認）
- 【事実】LDB：寸法は「現実の人」でなく「ゲームの人」に合わせる。カメラの高さを早く決める。格子模様の**寸法テスト用の地図**を作って歩く。「寸法は役に立つが魔法ではない」。
  出典：https://book.leveldesignbook.com/process/blockout/metrics
- 【推測】本物の病棟の両側廊下 2.1〜2.7m は、LDB の最低 2m とほぼ同じで「狭く感じる」側。**4 人＋肩越しカメラ**では、メイン廊下 3〜3.5m、緊張させたい裏の廊下 2〜2.2m（本物どおり）と**わざと差を付ける**のがよいと考える。TPS はカメラが壁に寄るので、天井は 3m 前後を下限に。

### 2-4. 視線の誘導・見通し

- 【事実】LDB：窓で特定の景色を切り取る、細かい物の集まりで目を止める、動きと対比で目を引く。
  出典：https://book.leveldesignbook.com/process/blockout/wayfinding
- 【事実】Alien: Isolation は画面上の印なしで、音と動きで敵を読ませる（1-5）。
- 【推測】「見えにくいゾンビ」は、**遠景で輪郭だけ見える（L4D の霧の教訓）→ 近づくと暗がりで見失う**の順だと「怖いが理不尽ではない」。

### 2-5. ゲーティング（鍵・能力で道を止める）

- 【事実】RE:2 はメトロイドヴァニア型（1-1）。Boris the Brave の「固い条件／柔らかい条件」（2-2）。LDB：ハブの近道は進むごとに開ける。
- 【推測】キャラごとに得意が違う協力ゲームなら**「能力の鍵」**が作れる：足の速いキャラだけ間に合う時限扉、治療の速いキャラがいると早く済む救助、近接の強いキャラが板を壊す道など。ただし 1 人プレイでも通れる「柔らかい条件」にすること。

### 2-6. ペーシング曲線（緊張→休み）

- 【事実】LDB：レベルは「ビート（小さなまとまり：1 つの場所・出来事）」を並べて作る。HL2 Episode 2 と L4D は、横軸＝時間（分）、縦軸＝緊張度（0〜100% などの**感覚値**）のグラフで計画した。**静かに始める**（HL は約 6 分の電車）、高低を交互に（高いままだと疲れる）、ボス後の安全地帯はご褒美、**最後は最大の山でなくてもよい**。「教える→試す→ひねる」。計画書は早めに古くなるので試遊が本番。
  出典：https://book.leveldesignbook.com/process/preproduction/pacing
- 【事実】L4D の数値：山を保つ 3〜5 秒、休み 30〜45 秒、大群 90〜180 秒ごと（1-7）。
- 【事実（批評）】溜めすぎると落ち着いて退屈、放出しすぎると慣れて何にも怖がらなくなる。
  出典：Game-Wisdom https://game-wisdom.com/critical/jumpscare-horror-game-design
- 【推測】たとえば歩きが 3.0m/秒なら、休み 30〜45 秒＝**約 90〜135m 歩く分**。部屋の間隔・廊下の長さを決める目安になる。

### 2-7. セーフ部屋（安全部屋）

- 【事実】L4D：マップ同士を安全部屋でつなぎ、回復・弾・仲間の復活の場にする（1-7）。RE:2：5 か所、1 か所だけ追跡者が入れる（1-1）。
- 【事実】MGSV の理論：大事な場面の前に隠れ場を置くと一息つける（1-10）。
- 【推測】協力プレイでは安全部屋が「作戦会議の場」にもなる。扉を閉めると始まる、のような**はっきりした入口の区切り**（光の色・音楽が変わる）を付ける。

### 2-8. ジャンプスケア（突然驚かす演出）の是非

- 【事実（批評・発言）】ジャンプスケアは安っぽいと言われがちだが、**緊張を溜めた後の放出**として使うと効く。予測できるようになると、環境ではなく「次の驚かし」を待つようになり怖さが消える。Alan Wake 2 の物語デザイナーは「プレイヤーがどこにいて、前後に何をするか分かっている」場所にだけ置いた。
  出典：Punished Backlog https://punishedbacklog.com/game-design-discussion-gotcha-game-mechanics/ ／ Inverse https://www.inverse.com/gaming/2023-horror-games-jump-scares-alan-wake-2 ／ TechNovore https://thetechnovore.com/2026/05/22/why-indie-horror-games-need-to-stop-relying-on-jump-scares/
- 【事実】Dead Space リメイクは「何も起きない偽の遭遇」も混ぜる（1-4）。L4D は固定の仕掛けは覚えられると言う（1-7）。
- 【推測】4 人協力は会話で恐怖が薄まりやすいので、**固定のジャンプスケアは各ステージ 1〜2 回まで**、残りは「出るかもしれない」場所（死体・物音・揺れるカーテン）を多く置き、実際に出すかは毎回変える方が長持ちする。

### 2-9. リソース（弾・回復）の配置

- 【事実】L4D：候補をデザイナーが多数置き、実際の出現はディレクターが選ぶ。置き場所は棚・銃ラックなど**物語に合う場所**（1-7）。
- 【事実】RE4 の村：最上階（逃げ込んだ先）に散弾銃・手榴弾・弾＝**追い詰められた先にご褒美**（1-2）。
- 【事実】GTFO：静かに進めば弾が残り、後の警報扉の大群に回せる（1-8）。
- 【事実】LDB：使われていない遊び方を促すため、一時的に弾を減らすなどして行動を誘導できる。
  出典：https://book.leveldesignbook.com/process/combat/encounter
- 【推測】隠れて進むホラーでは「静かに進む＝弾が残る」「見つかる＝弾を使う」の釣り合いが手ざわりの芯になる。**回復は安全部屋の手前と、寄り道（救助など）の報酬の場所**に。

### 2-10. 戦闘部屋（エンカウンター）の作り方

- 【事実】LDB：戦闘は始まり（敵は気づいていない／待っている／向かってくる）・中盤（波の数・決まった出来事）・終わり（終わったと分かる）を持つ物語。足場（作戦を立てる時間）の型：①**プレイヤーが不意打ちできる**（敵が気づいていない） ②**敵が待ち伏せ**（中央を越えると始まる。驚きはすぐ慣れるので厳しくしすぎない） ③高台から見下ろして一方通行で降りる。
- 【事実】同時に出す敵の種類：1 種類＝練習か休み、**2 種類＝標準**、3 種類＝読みにくい、4 種類以上＝乱戦。
  出典：https://book.leveldesignbook.com/process/combat/encounter
- 【事実】遮蔽物は少なめが良いことが多い（視線と情報を遮るから）。隠れて進むレベルは「敵がさらされ、横道が無防備」、撃ち合いのレベルは「敵が遮蔽物の後ろ、中央が開けている」。
  出典：https://book.leveldesignbook.com/process/combat/cover
- 【推測】ゾンビものなら「普通」「走る」「特殊」のうち **1 部屋 2 種類まで**が読みやすい。

### 2-11. 協力プレイ用の広さ・分断

- 【事実】L4D：緊張の推定に「倒れる・崖から落とされる」を入れ、特殊ゾンビは「掴む・引き離す」役（1-7）。L4D2 は籠城戦法を弱めるため走り抜け型を追加。
- 【事実（プレイヤー談）】Insurgency: Sandstorm の協力モード：少しだけ開けた一本道は仲間が近くにいて交互に遮蔽物を進める。開けすぎると仲間の位置が分からない。
  出典：Focus 公式フォーラム https://forums.focus-home.com/post/90733
- 【事実（記事）】協力は「同じ 1 人用を並んで遊ぶ」でなく、役割の補い合い・共有の課題がいる。
  出典：Bugnet https://bugnet.io/blog/how-to-design-a-co-op-experience
- 【推測】**メイン廊下は 4 人が 2 列で動ける幅（3m 以上）、戦闘部屋は 2 つ以上の入口（後ろからの大群用）、分断は一時的にだけ**（片側の扉が閉まって 20〜30 秒別行動→合流）。「全員集合の扉」は合流点として自然に使える。

### 2-12. 病院・建物を「本物らしく」かつ遊びやすく

- 【事実】病棟の看護拠点（ナースステーション）は病室の中心が理想だが、受付などは階段・エレベーター脇が便利、という設計上の悩みがある。佐賀県医療センター好生館の計画では、**スタッフステーションを中心に 4 床室と個室を交互に並べ**、職員と病室の距離を縮めた。山陽小野田市の病院計画は「行き止まりがなく分かりやすい患者の動線」を重視。
  出典：医学書院（抄録）https://webview.isho.jp/journal/detail/abs/10.11477/mf.1541902529 ／ 好生館 https://koseikan.jp/information/latest/2010/20100916_file2.pdf ／ 山陽小野田市 https://www.city.sanyo-onoda.lg.jp/uploaded/attachment/6027.pdf
- 【事実】TLOU2 の再現例：建物は実物より小さくして移動距離を減らした（1-3）。LDB：現実の建物に似た間取りは予想しやすい（2-1）。
- 【推測】本物の病棟は**ナースステーション中心の輪（回廊）**になりやすく、これが RE:2 型の「拠点から輪で回る」とそのまま一致する。本物どおりの**職員用の裏通路・リネン室・汚物処理室・非常階段**は、近道・隠れ場・クレッシェンドの場所に向く。行き止まりのない病院の動線は、ゾンビから逃げる輪にもなる。

### 2-13. 環境で語る（エンバイロメンタル・ストーリーテリング）

- 【事実】LDB：環境で語るのは**過去の出来事**（今起きていることは演出で）。問いは「この部屋で、この人たちに、何があったか」。物語に要る事実だけを並べ、**プレイヤーが使う情報**にする（読むだけの情報は弱い。Emily Short の言葉）。細部の詰め込みすぎは逆効果。
  出典：https://book.leveldesignbook.com/process/env-art/storytelling
- 【事実】L4D：物の置き方に物語を込める（壁に立てかけた銃など）（1-7）。RE:2：メモが隠し要素のヒント（1-1）。

---

## 3. 作る順のまとめ（一般論・【推測】）

- ミッショングラフ（何が何を必要とするか）→ 緊張グラフ（山と休み）→ 寸法テスト用の地図 → 灰色の箱で本来の速さで歩く → 道案内の光 → 敵や物資の出し方を仕組みにする、の順で作ると手戻りが少ない。
- 迷った所・退屈な所は試遊で見つけて、そこだけ導線や山を強くする（2-1「まず控えめに」）。

---

## 付録：情報源一覧（本文に出した物）

一次資料（作り手本人）：Mike Booth 講演 PDF（Valve）／Game Watch RE:2 インタビュー（カプコン）／Gamereactor・Vice・NME の Dead Space 開発者談／Shacknews の Randy Lundeen 談（Valve）／Bloody Disgusting の Gary Napper 談／EGM の Newman・Druckmann 談／GDC Vault 概要（Hill、IOI）
解説・教科書：The Level Design Book（metrics・blockout・pacing・typology・flow・wayfinding・lighting・darkness・combat・encounter・cover・storytelling）／Game Developer（Alien AI 2 本、Prospect and Refuge、TLOU2 予告編研究、Discomfort Zone）／Boris the Brave
批評・ファン：Kotaku（RE4）／TheGamer・The Ringer・Game Informer・Shacknews（RE2）／Bloody Disgusting（RE、抜粋のみ）／MapCore（TLOU、抜粋のみ）／GTFO レビュー各種／GTPlanet（MGSV）／ジャンプスケア関連記事
病院：厚生局・厚労省資料、医学書院抄録、好生館・山陽小野田市の病院計画
