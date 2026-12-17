# 物語の見せ方とムービー（カットシーン）演出 調査（2026-10-25）

外部の情報のまとめで、決定事項ではない。規約は調べた時点（2026-10）の物。使う前に公式で確かめて。
前の調査と重ならないようにした：research/RESEARCH_MOVIE_ARTICLES_2026-10-20.md（三分割・イマジナリーライン・広角で顔が歪む・やられ力・字幕 5 文字 1 秒 など）／research/RESEARCH_MOVIE_MOTION_2026-10-20.md（動きの取り方・Kling・Flow Studio）。ここに書いた事はそれらに無い分が中心。

## 先に結論
1. **小島監督の MGSV のやり方＝「ゲームのカメラのまま、切らずにムービーへ入り、終わったらそのままプレイに戻す」**。理由は「世界が続いている感じ（没入）」。ただし本人も「やってみるとしんどい」＝リズムを編集で直せないのが難点。小さなチームなら**短いゲーム中イベント**にだけ使うのが合う【推測】。
2. **ムービーは短く、リズムで決める**。小島監督は『デススト 2』で「飛ばす人が多かった」というデータを見て、長すぎるムービーを短くした（IndieWire の取材の二次報道）。TLOU も「1 つ 1 つの場面が物語・人物・筋のどれかを運ぶ」節約型。
3. **演技は「控えめ・現実寄り」が強い**。TLOU の方針は "Grounded Realism"（地に足のついた現実感）。サラの死の場面は、1 回目の大げさな演技をやめ、「抱き上げる・痛みを助ける」という**体の動作だけに集中させた 2 回目**を使った。表情を作れない 3D キャラにも、そのまま効く考え方【推測】。
4. **4 人協力では長いムービーより「掛け合いボイス（bark＝状況に反応する短い一言）」と「壁の落書き（環境で語る）」が本命**。L4D は状況に合う台詞をルールの表から選ぶ仕組みで、「よく見ている」感じを出した。落書きは「見たい人だけが読む」余白の物語で、繰り返し遊んでも邪魔にならない。
5. **Unity：Timeline＋Signal で足り、Cinemachine 3 は要る時に足す**【推測】。Sequences パッケージは Unity 6.1 でサポート終了予定（公式）なので使わない。

---

## 1. 小島秀夫・コジマプロダクション・MGS

### 1-1. MGS1（1998）：少ない予算・低い性能でどう見せたか
- 【事実】当時の PS1 はプリレンダ（あらかじめ作った映像）のムービーが主流だったが、MGS1 は**ゲームと同じ絵（リアルタイム）**で物語を見せた。声も全編に付いた。出典：Kojima Station の紹介記事 https://www.metalgearinformer.com/kojima-station-discusses-5-groundbreaking-aspects-of-metal-gear-solid-1/ ／ Wikipedia https://en.wikipedia.org/wiki/Metal_Gear_Solid_(video_game)
- 【事実】プレイ中もカメラが状況で変わる（壁に張り付くと先が見える、ダクトの中は一人称）。**スタッフの名前をオープニングのプレイ中に出した**（貨物の搬入口に着くまで）。同上
- 【事実】無線（コーデック）が安い語りの道具になった：スネークが見られない別の場所の出来事を、会話で伝えて世界を広げた。出典：https://www.expositionbreak.com/?p=1021
- 【事実】**レゴで部屋を組み、手持ちのビデオカメラでなめるように撮って、カメラの動きを決めた**（2011 年の USC での対談で本人が話した。動画が X で出回った）。出典：https://www.svg.com/839368/how-lego-helped-kojima-and-his-team-build-metal-gear-solid/ ・ https://retrododo.com/kojima-using-lego-to-create-metal-gear-solid/
  - 【推測】今なら「Unity のエディタ上で一時カメラを手で動かして撮る」が現代のレゴ。絵コンテ（静止画）より先に、**仮のカメラの動きを動画で決める**とズレが減る。

### 1-2. MGS2（2001）：文章で絵を細かく指示する
- 【事実】タンカーの冒頭は小島監督の「スクリプトメント」（脚本と演出指示の中間の文書）で、「レインコートの水滴を全部見せるか」「どこに霧が欲しいか」まで書いた。技術はプログラマに任せた。出典：GameSpot 特集の紹介 https://www.shacknews.com/article/17192/final-hours-of-mgs2
  - 【推測】Kling に渡す文（プロンプト）・Unity の仮ムービーの指示も、同じく**「何が画面のどこに、どう光るか」まで文章で書く**とよい。

### 1-3. MGS4（2008）：長いムービーと少しの操作
- 【事実】ムービー中にボタンを押すと過去の場面がはさまる・カメラを少し動かせる（MGS2 から）・小型ロボで探れる場面がある。出典：https://strategywiki.org/wiki/Metal_Gear_Solid_4:_Guns_of_the_Patriots/Gameplay ・ https://www.gameanim.com/2010/04/23/cinematics-sans-cutscenes/
- 【事実】20 分を超えるムービーへの批判も多い（Giant Bomb のレビュー）。https://www.giantbomb.com/metal-gear-solid-4-guns-of-the-patriots/3030-20669/user-reviews/2200-3480/
- 【未確認】「最長ムービーのギネス記録」は検索の上限で裏取りできなかった。
- 【未確認】MGS4 の絵コンテ・プリビズの作り方を本人が語った記事は見つからなかった。

### 1-4. MGSV（GZ 2014・TPP 2015）：ワンカメ・長回し
- 【事実】プレイ中の肩越しカメラから**カットを切らずにムービーへつなぎ、終わるとプレイヤーのカメラに戻る**。演出上どうしても必要な所以外はほぼワンカメ。理由はオープンワールドで、ロードをはさまず空撮で上がってスネークを映す流れが没入に良いから。「プレイヤーの視点のカメラは 1 つ」を徹底し、楽になるカットバックもあえて使わなかった。本人の言葉「やってみるとしんどいですね」。出典：電撃オンライン https://dengekionline.com/elem/000/000/721/721626/
- 【事実】参考はヒッチコック『ロープ』（全編 1 カットに見せた映画。フィルムが約 10 分しか入らないので、人の背中などにカメラを寄せて継ぎ目を隠した）。出典：https://www.metalgearinformer.com/kojima-on-mgsvs-use-of-the-single-camera-shot/
- 【事実】GZ のオープニングは「1 人のカメラマンが撮った記録」という見立て。ゲーム中の場面の約 9 割がワンカメ。ジープの場面は一発撮り、兵士がヘリに近づく場面は全員を同時に収録できず、ぶつからないよう道筋に印を付けて別々に撮り、数日かかった。出典：https://www.dualshockers.com/hideo-kojima-explains-the-camera-of-metal-gear-solid-v-almost-a-single-scene-from-opening-to-ending/ ・ https://www.siliconera.com/?p=364098
- 【事実】難点：場面と場面の間にカットが無いので、編集でリズムを整えられない。ときどき切って調整した。出典：https://www.metalgearinformer.com/mgsv-the-phantom-pains-tricky-camerawork-is-a-challenge-for-kojima/
- 【事実・評論】1 カメラの制約がかえって構図を工夫させ、主人公に焦点が集まる、という批評。https://www.popmatters.com/hideo-kojima-metal-gear-solid

### 1-5. Death Stranding（2019）・Death Stranding 2（2025）
- 【事実】1 作目のムービーは合計 7 時間超（BBC のドキュメンタリーの紹介）。初期のブロッキング（仮置き）では BB のポッドを段ボール箱で代用していた。Decima エンジン（ゲリラゲームズの技術）をムービー面では開発元と違う使い方をしている。出典：https://www.metalgearinformer.com/?p=34447 ・ https://www.metalgearinformer.com/?p=34799
- 【事実】冒頭のムービーは、ゲームの仕組みをそれとなく教える「ゆるいチュートリアル」も兼ねている（GameSpot の解説動画の紹介。動画本体は未見）。https://www.metalgearinformer.com/?p=34799
- 【事実・二次報道】『デススト 2』：1 作目は「ゆっくり始めて全部説明する」つもりで長くしたが、データで多くの人が飛ばしていたと分かった → 2 では**長すぎると感じたムービーは短くした**。ムービー・遊び・イベントを並べて通しで遊びながら長さを直す。「リズムがとても大事」。モーキャプ収録の後にも配分を直した。それでも「ムービーはゲームの一部」。出典（IndieWire の取材を FRVR が報道）：https://frvr.com/blog/news/hideo-kojima-says-a-lot-of-people-skipped-death-stranding-cutscenes-but-they-are-part-of-the-game/
  - 【未確認】「表情の収録が良くなったので台詞を削った」という話は、元記事（egw.news）が読めず未確認。

### 1-6. 本・考え方
- 【事実】『創作する遺伝子 僕が愛したMEMEたち』（2019）は本と本屋の散文集。MEME＝自分に影響を与えた作品や要素（物語＝ミームが結びつき、新しい創作が生まれる、という見方）。2025-11-28 に『創作する遺伝子 僕の体の70%は映画でできている』（2008 年の映画評集の増補決定版、新潮文庫）。出典：https://www.shinchosha.co.jp/book/101641/ ・ https://www.shinchosha.co.jp/book/101642/ ・ https://www.gamebusiness.jp/article/2025/11/21/25553.html
- 【未確認】本の中の具体的な演出論は読めていない（本文は未入手）。
- 【事実】影響を受けた映画 15 本（『2001年宇宙の旅』『ディア・ハンター』『フルメタル・ジャケット』『ダイ・ハード』『ヒート』など、TSUTAYA の企画）。https://www.slashfilm.com/502147/15-films-that-influenced-metal-gear-solid-creator-hideo-kojima/
- 【事実】MGS3 は本編前に長い前ふりの任務があり、それが失敗した後に 007 風のタイトルと歌が入る構成。https://criticsatlarge.ca/2018/03/load-checkpoint-metal-gear-solid-3-2004.html
  - 【推測】オープニングを「日常（前ふり）→ 異変 → タイトル」の順にするのは MGS3 と同じ型。タイトルを**事件の直後**に出すと効く。
- 【読めず】GDC 2009 基調講演「Solid Game Design」の中身（まとめ記事が 403）。

---

## 2. Naughty Dog（TLOU・Uncharted）

- 【事実】TLOU（2013）：ムービー約 90 分＋ゲーム中のムービー（IGC＝操作を少し残す短い演出）約 2 時間。体はモーキャプ、顔は当時は手付け。演技の方針は **Grounded Realism**。大げさな芝居を避け、疑い・不安・恐れなどの**細かい感情**。参考映画は『ノーカントリー』。「少ない方が良い」で、1 回目の大げさな演技は抑えた。**目が中心**（目をそらす＝内にこもる、まばたき＝区切り）。カメラは「参加する」カメラで役者の近くに置き、動き回って反応を拾い、きついアップで人物を孤立させる。撮影前にプリビズを多くやった。物語は前倒しで作り、約 3 割は変わる前提。出典：David Lam（ムービーのアニメ責任者）講演のまとめ https://www.gameanim.com/?p=5861
- 【事実】緊張を「つかんで、放す」。ずっと山場にせず、息をつく場面を作る（山と谷の構成図を作っていた）。同上
- 【事実】TLOU のプロローグ：最初はジョエルで遊ぶ案だったが「よくある」ので、**娘サラの目線**に変えた（子どもの目で見ると怖さが増す）。事故の瞬間に操作がジョエルへ移る。音は「すべてに理由」：静けさと大きな音（テレビ・爆発）を並べる。光は最初は暖かく柔らかく、危険が増すと影が長く明暗が強くなる。サラの死は 1 回目が大げさ → 2 回目は「抱き上げる・痛みを助ける」という**体の動作に集中**させ、悲しみは自然に出るようにした。出典：Naughty Dog 公式 https://www.naughtydog.com/blog/building_the_last_of_us_opening_scene
- 【事実】Druckmann の台詞の決まり：「台詞は凝らない。短く自然に」。リハーサルで言ってみて直す。出典：https://blog.playstation.com/?p=108015
- 【事実】Uncharted 2（GDC 2010「Active Cinematic Experience」）：派手な場面でも、地に足のついた仲間との絆でプレイヤーに結果を気にさせる。講演は概要しか読めず。https://gdcvault.com/play/1012441/Creating-the-Active-Cinematic-Experience
- 【事実】TLOU2：人間の敵全員に名前があり、仲間の名前を呼ぶ（暴力を現実的に扱うため）。https://blog.playstation.com/?p=217425
- 【事実】HBO のドラマ版は 8〜9 割が手持ちカメラ。ゲームの走り・構え・射撃中の小さな揺れの手持ち感を受け継いだ（撮影監督の話）。https://slashfilm.com/1173761/heres-why-the-last-of-us-uses-so-many-handheld-shots-exclusive
- 【読めず】TLOU2 の GDC のシネマティクス講演（GDC Vault が保守中で読めず）。

---

## 3. 他の会社の例

### God of War（2018、ソニー サンタモニカ）：全編切らないカメラ
- 【事実】**「1.5 人称カメラ」**：一人称の没入と三人称の共感の間。カメラの動きは必ず人物の動きか視線が理由。ドキュメンタリー風（現実にありうるカメラ・手持ち・自然な構図）。24mm の引きから 120mm の寄りへ、人物の動きで隠して変える。フィルムの粒・フレア・ぼけなどの「不完全さ」で、不気味の谷を避ける。切り返しの代わりにカメラが 1 人を追い、引いてもう 1 人の反応を見せる。出典：https://www.gamerevolution.com/features/525735-god-of-war-cinematography-explained
- 【事実】監督自身「大した事ない」と説得したが「完全に間違っていた」と言うほど大変。プロトタイプを見せて 1 人ずつ説得した。実写のプリビズ（人が演じて撮る下見）が役立った（GDC 2019 の講演概要）。https://www.dualshockers.com/god-of-war-podcast-no-cut-camera/ ・ https://gdcvault.com/play/1026025/Keyframes-and-Cardboard-Props-The

### グラブル リリンク（CEDEC 2024、Unity ではなく自社エンジン）：プレイとムービーの差を消す
- 【事実】揺れもの（服・髪）はプレイ中と同じシミュレーション結果をムービーでも使う。会話場面ではライト・ポストエフェクトをプレイ中の値へ自動で寄せる。フェードアウトで区切らず、専用の「遷移シーン」をはさんで戦闘へ。**キャラの振る舞いが急に別人になると没入が壊れる**。音と同じ長さで映像を進め、音ズレを防ぐ。出典：https://www.4gamer.net/games/609/G060981/20240827030/

### FF16（CEDEC 2023）：大規模の工程管理
- 【事実】ムービー合計約 12 時間・349 カット。工程を「ステージ制」にして順番に回す（コンテと演出方針 → レイアウトでモーキャプを入れる → … → 最終確認）。字幕と声のタイミングを作るツールあり。出典：https://dev.classmethod.jp/articles/cedec2023-ff16-cutscene-workflow/

### 龍が如く 維新！（CEDEC 2014）：数時間のムービーを 10 ヵ月
- 【事実】各工程の前に責任者と打ち合わせ、**お金をかける所と決定事項をはっきりさせる**。大きな作り直しを防ぐため早く決める。プロデューサーやディレクターに**早めに見せると承認されやすい**。管理の仕事が作業時間の約 4 割。つまらない作業から自動化（揺れものの自動処理はプログラマ 2 人で約 2 週間）。出典：https://www.famitsu.com/news/201409/05060701.html

### バイオハザード RE（カプコン）
- 【事実】RE2 のカメラは固定・肩越し・一人称を比べて肩越しに決めた。https://www.gameinformer.com/interview/2018/07/05/resident-evil-2s-producers-on-new-areas-and-scarier-zombies
- 【事実】RE4 リメイクは QTE（ムービー中のボタン押し）を大きく減らし、パリィ（はじき）に置き換えた（クラウザー戦など）。https://mp1st.com/news/resident-evil-4-remake-gameplay-changes-include-new-parry-mechanic-to-replace-qtes-quick-dodge-stealth-rework-more
- 【未確認】RE ENGINE のムービー制作そのものの講演は見つからなかった。

### Half-Life 2（Valve）：ムービー無し
- 【事実】約 13 時間、操作を一度も取り上げない。重要な出来事の時だけ短く足止めして見せる。地形と光で目を向けさせる。出典：https://www.bfi.org.uk/features/half-life-2-20-years-valve-shooter ・ https://www.gamesradar.com/shattered-union/

---

## 4. 技法のまとめ（前の調査に無い分）

### 4-1. ゲームとムービーのつなぎ目
| やり方 | 例 | 向く場面【推測】 |
|---|---|---|
| ゲームのカメラのまま切らずに入って戻る | MGSV・God of War | ボスの登場など短いイベント。4 人協力では「全員の画面が同じ場所を向く」必要がある |
| 専用の遷移シーンでフェードなしでつなぐ | グラブル リリンク | ムービー → 戦闘 |
| ムービーの最後のカメラをゲームの構図に合わせて切り替える | （前の調査「カメラはカットの最後まで動かす」） | オープニングの最後のカット |
| 暗転・扉・非常灯で区切る | ― | AI 動画 → Unity（絵の質が違う時） |
| ムービー中にプレイ（操作を残す） | MGS4・TLOU の IGC | 歩きながらの会話 |

- 【事実】TLOU のムービー中、キャラの見た目・揺れもの・光がプレイ中と違うと「別のもの」に見える（グラブル講演と同じ指摘）。
- 【事実】ムービーは見ないと選べず「飛ばす」しかない＝大事な情報を逃す、という問題（"Imposed Cinematography＝押しつけの撮影"）。短い・ルールに沿った演出はムービーと感じられない（RE4 の例）。https://www.gameanim.com/2010/04/23/cinematics-sans-cutscenes/

### 4-2. カット割り・レンズ・被写界深度
- 前の調査（三分割・イマジナリーライン・28mm より短いと広角で顔が歪む）に加えて：
- 【事実】God of War：引き 24mm → 寄り 120mm を人物の動きで隠して変える。カメラの動きには必ず理由（人物の動き・視線）。
- 【事実】TLOU：カメラを役者の近くに、きついアップで孤立させる。レンズの選び方で気分を伝える。
- 【事実】TLOU2 の SIGGRAPH Asia 2020 講演は、リアルタイムのムービーの光と被写界深度の話（内容は未読）。https://naughtydog.com/blog/naughty_dog_at_siggraph_asia_2020

### 4-3. 遊びながら語る・環境で語る
- 【事実】GDC 2010「What Happened Here?」（Harvey Smith・Matthias Worch）：小物・スクリプト・質感・光・構図で「ここで何があったか」をプレイヤーに推理させる。**見逃せる物があるから、見つけた時に意味がある**。https://niemanstoryboard.org/2011/01/14/harvey-smith-on-environmental-storytelling-and-embedding-narrative/ ・ https://gdcvault.com/play/1012647/What-Happened-Here-Environmental
- 【事実】TLOU の「任意の会話」：特定の部屋や物の前で待つと始まる短い会話（全部見るとトロフィー）。場所と物に会話をひも付ける。https://primagames.com/walkthrough/last-us-remastered-all-optional-conversations-i-want-talk-about-it
- 【事実】L4D の落書き：社内の壁に紙を貼り、通りがかった人に書いてもらい、作家が並べて間合いを付けた。目的は「広さ」（大流行の規模・いろいろな人の声）。チュートリアルや説明にはしない。繰り返し遊ぶ協力ゲームなので、読みたい人だけ読む。https://aftermath.site/left-4-dead-graffiti-valve-interview/

### 4-4. 短いムービーで印象を残す
- 【事実】TLOU プロローグは「1 つ 1 つが物語・人物・筋のどれかを運ぶ」。温かい日常を作ってから音・光・視点で奪う。
- 【事実】小島監督も 2 作目では長すぎる物を削った。
- 【事実】演技は大げさにしない、体の動作に集中（TLOU）。

### 4-5. 日本語の台詞・声・字幕
- 【事実】Netflix 日本語字幕の基準：横書き 1 行 13 文字まで・2 行まで・**1 秒 4 文字まで**・最短 0.5 秒・「、」「。」は使わず空白・1 つの字幕に 1 人。https://partnerhelp.netflixstudios.com/hc/en-us/articles/215767517-Japanese-Timed-Text-Style-Guide-v4-0
  - 前の調査の「5 文字で約 1 秒」より少し厳しい。映画向けの基準で、ゲームでは声が付くのでもっと速くても読める【推測】。
- 【事実】ゲームの字幕の指針：1080p で 46px 以上・下か中央・半透明の背景か縁取り・2 行まで・読みやすさを絵作りより優先・設定で変えられるように。話し手の名前を色分けして最初の行に付ける例が褒められている。https://gameaccessibilityguidelines.com/if-any-subtitles-captions-are-used-present-them-in-a-clear-easy-to-read-way/
- 【事実】大量の台詞の収録（CEDEC 2017 Rocket Sound）：台本の管理表・配役・収録の進め方。中身は会員限定で未読。https://cedil.cesa.or.jp/cedil_sessions/view/1751

---

## 5. Unity での作り方

### 前提（ある試作）
- Timeline 6.6.0、Recorder 5.1.7、Netcode for GameObjects 2.13.3 は入っていて、Cinemachine は入っていない。カメラは JU TPS（Asset Store のテンプレート）のもの。

### 公式資料から
- 【事実】Cinemachine 3：Timeline の Cinemachine トラックにショットのクリップを並べる。端どうしを付けるとカット、重ねるとブレンド（なめらかな切り替え）。**最後のクリップの Ease Out（終わりのなじませ時間）でゲームのカメラへブレンド**できる。Timeline が終わるとカメラの選択は通常（優先度）に戻る。https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/concept-timeline.html
- 【事実】手持ちの揺れ：Basic Multi Channel Perlin（パーリンノイズ＝自然な乱れで揺らす部品）。Amplitude Gain（揺れの大きさ）・Frequency Gain（速さ）を動かして強弱を付けられる。https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/CinemachineBasicMultiChannelPerlin.html
- 【事実】爆発などの揺れ：Impulse Source（出す側）＋ Impulse Listener（カメラ側）。https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/CinemachineImpulse.html
- 【事実】Timeline の Signal（合図）：Timeline の途中で「音を鳴らす」「操作を止める・戻す」などを呼べる。公式の例ではムービーの最後で音を鳴らしてゲームへつなぐ。https://unity.com/ja/blog/engine-platform/how-to-use-timeline-signals ・ https://docs.unity3d.com/Packages/com.unity.timeline@1.8/manual/samp-gameplay-demo.html
- 【事実】Sequences パッケージ（ムービーを場面ごとに整理する道具）は **Unity 6.1 でサポート終了予定**。https://docs.unity3d.com/Packages/com.unity.sequences@2.1/manual/features.html
- 【事実】旧版の掲示板の知恵：ゲームのカメラの Inherit Position が入っているとカットがブレンドになってしまう。https://forum.unity.com/threads/cinemachine-timeline-cannot-cut-to-gameplay-camera.1254858/ （Cinemachine 2 の話）

### 協力プレイでのムービー
- 【事実】Arma（Bohemia）の開発者：1 人なら誰でも飛ばせるが、複数人では難しい。プレイヤーから「ホストだけ飛ばせる」「全員一致で飛ばす投票」の案（L4D に投票があるという話はプレイヤーの主張で未確認）。https://forums.bohemia.net/forums/topic/9737-multiplayer-mission-cutscenes/ ・ https://forum.square-enix.com/ffxiv/showthread.php?p=794670
- 【事実】NGO のシーン同期は、クライアントが終わった事をサーバーが知るまで数十〜数百ミリ秒の遅れがある。https://docs-multiplayer.unity3d.com/netcode/1.1.0/basics/scenemanagement/timing-considerations
- 【未確認】Timeline を NGO で同期する公式の手順は見つからなかった。

---

## 6. ゾンビ物の物語・協力ゲームの物語

- 【事実】Telltale『The Walking Dead』：クレメンタイン（少女）が企画の出発点。「プレイヤーが彼女を気にしなければ物語が死ぬ」と毎日心配していた。子どもがいるから集団から離れられない、という理由になる。最初からある関係（兄など）は押しつけになるので、**プレイヤーが自分で絆を作る**形にした。https://pcgamer.com/the-walking-dead-panel-gdc-2013-clementine ・ https://www.gameinformer.com/b/features/archive/2012/12/26/creating-clementine.aspx
- 【事実】L4D の会話の仕組み（GDC 2012、Elan Ruskin）：世界の状態（事実）を何百も見て、何千もの台詞の表から**一番条件の細かい台詞**を選ぶ（合わなければ大まかな台詞）。軽口の最中でも、誰かが襲われたら止める。作家が特別な場合や持ちネタを足せる。Valve の多くのゲームで使用。https://emshort.blog/2012/03/16/gdc-2012-talk-on-dynamic-dialogue/ ・ https://www.gdcvault.com/play/1015528/AI-driven-Dynamic-Dialog-through
- 【事実】掛け合いボイスの書き方の一般論：短く。1 つの内容に 5〜10 通り。必ずきっかけと目的（次に何をするか・体力・成功したか）を持つ。直近 3〜5 個は同じ台詞を出さない。優先度の高い台詞が低い台詞を止める（ハンターが出たら雑談をやめて警告）。https://howtowriteagame.substack.com/p/how-to-write-video-game-barks ・ https://www.gcores.com/articles/130193 ・ https://pulsegeek.com/articles/dialogue-barks-timing-and-cooldown-best-practices/
- 【事実】掛け合いボイスの一番の仕事は「情報」で、味付けはその次。地図や進み具合で台詞の組を差し替えると「状況を分かっている」ように聞こえる（Splinter Cell 作家）。https://kotaku.com/why-video-game-characters-say-such-ridiculous-things-5921878
- 【事実】Back 4 Blood：L4D より物語を広げた。台本の会話は少なく、全部の人物を描き切れていないという評。説明を一気に話す場面は無視しやすいが、長いと邪魔になる心配も。https://en.wikipedia.org/wiki/Back_4_Blood ・ https://www.superjumpmagazine.com/back-4-blood-review-fixing-what-isnt-broken/ ・ https://wireframe.raspberrypi.com/articles/back-4-blood-preview-no-more-room-in-hell-you-say

---

## 7. AI 動画（Kling など）でのムービー

- 【事実・メーカーの宣伝】Kling 3.0 以降：写真 1 枚や複数の角度から人物の見た目を固定できる。参照画像は最大 4 枚（Elements）。前のクリップの最後のコマを次の最初のコマにしてつなぐ。音と口の動きを同時に作る機能と、既存の動画に口パクを足す機能がある。https://kling.ai/blog/kling-video-3-omni-native-lip-sync-audio-guide ・ https://morphic.com/ai-glossary/kling
- 【事実】一貫性の工夫（Kling 公式ガイドと第三者）：人物の説明文を固定して毎回同じ言葉を使う／正面と横の参照写真 3〜4 枚／**元の写真に強い影を入れない**（顔の傷と思われる）／服は無地の方が形が崩れにくい／うまくいった設定を記録する。https://kling.ai/blog/ai-character-consistency-guide ・ https://magichour.ai/blog/kling-30-reference-guide
- 【事実】制作者の型：先に**静止画の絵コンテで人物・小物・つながりを固める** → それから動画。https://ai-for-real-life.beehiiv.com/p/from-testing-ai-tools-to-building-ai-films
- 【事実】ポルトガルの W 杯映像は約 8 割が AI、全カットを編集前提で計画（Kling の事例紹介＝宣伝）。https://kling.ai/blog/BehindVai-Dar-PortugalHow-Kling-Helped-Bring-Portugals-World-Cup-Film-to-Life
- 【事実】権利：Kling の規約が商用を認めても、**実在の人の姿を使う時は本人の権利が別にある**（第三者の解説）。規約本文は読めていない。https://wavespeed.ai/blog/video-model-access/can-i-use-kling-ai-api-for-commercial-projects/
- 【未確認】**日本語の口パクの精度**・**手の崩れ**の独立した検証は見つからなかった（全部メーカーの宣伝）。自分で短く試すしかない。

---

## 読めなかった物・確かめられなかった物
- GDC Vault（保守中で全部読めず）：TLOU2・God of War・Uncharted 2・L4D の講演本体
- 小島監督の GDC 2009 基調講演のまとめ（403）、IndieWire の元記事（二次報道で代用）、egw.news（403）
- 小島監督の本の中身（目次の紹介のみ）
- MGS4 の絵コンテ・プリビズの作り方・ギネス記録
- RE ENGINE のムービー講演
- Kling の利用規約の本文・日本語の口パクの検証
- 検索の回数の上限に達したので、ここで調べるのを止めた（続きが必要なら次の会話で）

---

## 【推測】協力ゾンビゲームに使える順（例）
1. **掛け合いボイスの「ルールの表」**（L4D 型）：状況（ゾンビを見た・味方が倒れた・生存者を見つけた・弾が無い など）×話す人で台詞を選び、直近の台詞は出さない、危ない時は雑談を止める。1 つの状況に 5〜10 通り。
2. **ムービーは短く、体の動作で演じる**。顔のアップを長くしない。通しで見て、長いと感じたカットを削る。
3. **ゲーム中イベントは「切らない」**：ゲームのカメラのまま操作を一時止めて少し寄せ、終わったらそのまま戦闘。協力プレイでは数秒に収める。
4. **環境で語る**：壁の書き込み・メモ・書類を、読みたい人だけ読む余白にする（L4D の落書き型）。
5. **字幕**：1 行 13〜15 文字・2 行まで・半透明の背景か縁取り・1080p で 46px 以上・話す人の名前を色分け。
6. **協力プレイのムービーの飛ばし方**：ホストだけ飛ばせる／全員一致で飛ばす、のどちらかを先に決める。
7. 別のカメラの仕組み（JU TPS など）がある所に Cinemachine を足すと二重になるので、入れる前に作り全体への影響を考える。

## 出典一覧（主な物、上の各項目にも記載）
電撃オンライン（MGSV ワンカメ）https://dengekionline.com/elem/000/000/721/721626/ ／ Metal Gear Informer（ロープ・TPP の難しさ・デススト）https://www.metalgearinformer.com/kojima-on-mgsvs-use-of-the-single-camera-shot/ ・ https://www.metalgearinformer.com/mgsv-the-phantom-pains-tricky-camerawork-is-a-challenge-for-kojima/ ／ DualShockers https://www.dualshockers.com/hideo-kojima-explains-the-camera-of-metal-gear-solid-v-almost-a-single-scene-from-opening-to-ending/ ／ Siliconera https://www.siliconera.com/?p=364098 ／ FRVR（IndieWire） https://frvr.com/blog/news/hideo-kojima-says-a-lot-of-people-skipped-death-stranding-cutscenes-but-they-are-part-of-the-game/ ／ Shacknews（MGS2） https://www.shacknews.com/article/17192/final-hours-of-mgs2 ／ SVG・Retro Dodo（レゴ）／ 新潮社 ／ GameAnim（David Lam） https://www.gameanim.com/?p=5861 ／ Naughty Dog 公式 https://www.naughtydog.com/blog/building_the_last_of_us_opening_scene ／ PlayStation Blog ／ GameRevolution（GoW） ／ 4Gamer（グラブル） ／ クラスメソッド（FF16） ／ ファミ通（龍が如く） ／ Em Short（L4D 会話） ／ Aftermath（L4D 落書き） ／ Nieman Storyboard（環境で語る） ／ Netflix 日本語字幕基準 ／ Game Accessibility Guidelines ／ Unity 公式（Cinemachine 3.1・Timeline Signal・Sequences） ／ Kling 公式ブログ ほか（計 40 件超にあたった）
