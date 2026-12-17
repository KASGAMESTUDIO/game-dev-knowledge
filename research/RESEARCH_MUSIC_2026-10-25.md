# 調べ：ホラー／アクションゲームの音楽（作曲と使い方）— 2026-10-25

外部の調べ物のまとめ（作成：Claude Code）。決定事項ではない。
価格・規約は調べた時点の物。使う前に公式で確かめて。
関係する前の調べ：research/RESEARCH_SOUND_DESIGN_2026-10-25.md（2-6「適応音楽」、L4D・Alien の要点はそちらにもある）

---

## 先に結論（5行）

1. 名作ホラーの共通点は **「普段は音楽をほとんど鳴らさない」→「危険が近づくと層が増える」→「見つかったら別の曲（追跡）」→「逃げ切ったら小さく戻る」**。Alien Isolation・Dead Space・MGS2 はこの形がはっきり書かれている（【事実】）。
2. 小さなチームのホラーには **「同じテンポ・同じキーで作った 3 層を同時に鳴らし、音量だけ変える（縦の重ね）」＋「見つかった瞬間だけ短い合図の音（スティンガー）を鳴らして追跡の層へ」** が一番安く確実。曲の切り替え（横のつなぎ）は小節待ちで最大十数秒遅れるので、追跡の始まりには向かない（【事実】CEDEC 2023）。
3. Suno Pro は **ステム（楽器ごとの音）を最大 12 本に分けられる**（50 クレジット／回）。1 曲を分ければ層どうしのずれが起きにくい。**商用利用は「プランの枠内で正規にダウンロードした曲」に限る**、Pro は **月 20 ダウンロード**（2026-09-03 から）。（【事実】Suno 公式、2026-10 調べ）
4. Unity 標準だけで作れる。要は **`AudioSource.PlayScheduled`（音の時計 dspTime で開始を予約）で層を同時スタート**、**層の音量は Mixer のグループ音量か自前の等パワーのフェード**で動かす。Snapshot 同士の切り替えは途中で音が痩せる報告がある（【事実】公式文書＋フォーラム）。
5. 4 人協力なので、**音楽は各プレイヤーの手元で、その人の状況で変える**（L4D・ロストプラネット2 と同じ考え）。

---

## 0. 言葉の説明（最初に一言）

- **適応音楽（adaptive music）**：ゲームの状況に合わせて変わる音楽。
- **縦の重ね（vertical layering）**：同じ長さ・同じテンポの楽器の層を同時に鳴らし、音量で足したり引いたりする。すぐ反応できるが、雰囲気を大きくは変えられない。
- **横のつなぎ（horizontal resequencing）**：曲を区間に切り、小節の区切りで別の区間・別の曲へ移る。大きく変えられるが、区切りまで待つので遅れる。
- **ステム（stem）**：曲を楽器ごと（ドラム、ベース、弦など）に分けた音のファイル。
- **スティンガー（stinger）**：状況が変わった瞬間に、今の音楽の上に重ねて鳴らす短い合図の音（例：MGS の「！」）。
- **トランジション（transition）**：曲から曲へ移る時に挟む短いつなぎの部分。
- **ドローン（drone）**：低い音などを長く伸ばし続ける音。
- **dspTime**：Unity の音の処理の時計。画面のフレームとは別に正確に進む。
- **LUFS**：人の耳に合わせた「平均の大きさ」の単位。数字が 0 に近いほど大きい。

---

## 1. 適応音楽の作り方（考え方）

### 1-1. 縦の重ね・横のつなぎ・その組み合わせ
- 【事実】縦は「同じ時間軸の層を足し引き」、横は「区間をつないだり分岐したり」。多くの作品は両方を使い、**大きな状態の変化は横、細かい緊張度は縦**で担当する。スティンガーやトランジションは区間の継ぎ目を隠すために使い、Wwise/FMOD は「次の拍・次の小節・出口の印」に合わせて切り替えられる。
  https://sounddesign.irpr.agency/glossary/horizontal-resequencing/ ／ https://abratabia.com/web-game-audio/dynamic-game-music.php ／ https://etheses.whiterose.ac.uk/27365/1/Chapters/Chapter%203/Chapter%203.html
- 【事実】CEDEC 2023（バンダイナムコの講演レポート）：
  - 縦の遷移はメロディとコードが変わらないので流れが途切れず、指示にすぐ反応できる。弱点は「変えられる雰囲気の幅が狭い」「差分を作る手間」。
  - 横の遷移は「大きく劇的に変えられる」が「拍や小節の区切りを待つので遅れる」。**BPM120・8小節区切りだと最大16秒の遅れ**。
  - その対策が **プリエンド**（変化の前に挟む短い部分）。1小節ごとに次へ移れるよう用意。ACE COMBAT 7 はプリエンドの1小節をさらに8分割して **遅れを最大0.15秒** にした。
  - ブループロトコルは、敵が自分より弱い時は縦（リズムとピアノに厚み）、同等以上なら全く別の曲（横）にして「戦闘開始の知らせ」も兼ねた。
  https://dev.classmethod.jp/articles/cedec2023-interactive-music/
- 【事実】SCARLET NEXUS（CEDEC 2021）：探索・戦闘・イベントの3曲を **テンポ・コード進行・構成をそろえて作り、3本同時再生して音量を入れ替える**。CRI ADX の 0.0〜1.0 のつまみ1本で、0.0＝戦闘、0.5＝探索、1.0＝イベント。秒数は書かれていない。
  https://www.gamebusiness.jp/article/2021/09/08/19036.html
- 【事実】Winifred Phillips（GDC 2021）：横の区間は「数小節〜多数の小節」。切り替え位置は拍ごと・小節頭・指定の点。**つなぎ目を目立たせるか隠すかを先に決める**。Sackboy の例では7区間を進行で進め、合唱の層を足し引きし、アイテムを取った時の短いメロディは別の層で上に重ねる（どの区間とも和音が合うように作る）。
  https://www.gamedeveloper.com/audio/horizontal-resequencing-and-dynamic-transitions-for-game-music-composers-from-spyder-to-sackboy-gdc-2021- ／ https://www.gamedeveloper.com/game-platforms/hybrid-horizontal-vertical-structure-for-game-music-composers-from-spyder-to-sackboy-gdc-2021-
- 【事実】Wwise の利用者の Q&A：スティンガーは「鳴らしっぱなし」が基本で、終わりを知るには工夫が要る。長いスティンガー（約15本）が警戒状態に移っても鳴り続けて困った例があり、**状態が変わったらスティンガーを止める仕組み**が要る。
  https://www.audiokinetic.com/qa/9331/how-do-i-detect-the-end-of-a-stinger-started-by-a-stinger ／ https://blog.audiokinetic.com/qa/7833/kill-off-stingers-when-switching-to-certain-states

### 1-2. 作品ごと

**DOOM (2016)／Mick Gordon**
- 【事実】Gordon 本人：ゲーム音楽は「細かい部品に分けたパズル」で、**エンジンがプレイヤーの状況（探索・敵が多い戦闘・少ない戦闘・ボス・体力が少ない）に合わせてつなぐ**。重く、グルーヴ寄り、歪んだシンセが入る、などに変わる。7・8・9弦ギター、旧ソ連のシンセ、テープ、歪みを使用。
  https://bethesda.net/ko-KR/news/inside-the-doom-score-mick-gordon-interview
- 【事実】最初の依頼は「ギター禁止」。1本のサイン波を4系統のエフェクト（ペダル、テープエコー、サンプラー、スプリングリバーブ、小型アンプ）に通して重低音のうなりを作った。その後、旧作のチェーンソー音と9弦ギターの音を混ぜた音をきっかけにギターを増やした。
  https://www.thumbsticks.com/mick-gordon-crafted-doom-soundtrack/
- 【読めなかった】GDC 2017「DOOM: Behind the Music」の本編（GDC Vault）。戦闘の層の数・BPM の一次資料は見つからず。
- 【推測】ホラーに応用できるのは「状況の種類ごとに部品を分ける」考え方。メタルの音そのものはホラーの静けさと合わない場面が多い。

**バイオハザード RE:2（2019）の Mr.X（タイラント）**
- 【事実】不気味な音楽と重い足音が、**近づくほど大きく強くなる**。（Wikipedia の記述）
  https://en.wikipedia.org/wiki/Mr._X_(Resident_Evil)
- 【事実】足音は本物の足音でなく複数の音を混ぜて作った。**足音はおとりではなく、聞こえたら本当に近くにいる**（門井ディレクター。PC Gamer の見出しと二次記事より。本文は読めず）。上の階にいると上から聞こえる、別の部屋だと残響が多い。
  https://www.pcgamer.com/uk/resident-evil-2s-director-talks-mr-xs-ai-scary-footsteps-and-the-dmx-mod/ ／ https://invertmouse.itch.io/clea/devlog/66966/mr-xs-lessons
- 【読めなかった】追跡テーマの作曲者インタビュー・実装の仕組み（何で始まり何で止まるか）の一次資料は見つからず。
- 【推測】「追ってくる敵専用のテーマ＋距離で音量」は、ボスや特別なゾンビに 1 本だけ用意するのに向く。

**The Last of Us（Gustavo Santaolalla）**
- 【事実】本人の言葉で「音の数を節約し、静けさを生かす」作風。ロンロコ（アンデスの小さな弦楽器）がエリー、6弦ベースがジョエルの声のようになった（最初からの狙いではない）。オーケストラはバイオリン抜きで低い楽器中心、という評。
  https://www.techradar.com/news/inside-the-music-of-the-last-of-us-2-with-composer-gustavo-santaolalla ／ https://www.classicalmpr.org/story/2013/07/03/gustavo-santaolalla-the-last-of-us-on-top-score ／ https://en.wikipedia.org/wiki/Gustavo_Santaolalla
- 【事実】Part II の戦闘音楽は **Mac Quayle** が担当。歪んだドローン、強い打楽器、ギター、こすったチェロ、弓で弾くコントラバスを混ぜ「電子か生か分からない音」。3日間の打楽器録音を切り刻んで加工。**PlayStation 側のチームがゲームに合わせて編集・組み直した**。層の数・テンポは書かれていない。
  https://composer.spitfireaudio.com/en/articles/behind-the-additional-music-of-the-last-of-us-part-ii
- 【推測】「感情の場面＝少ない音のメロディ」「戦闘＝リズムとドローン」と役を分けると、Suno でも作り分けやすい。

**メタルギアソリッド（MGS2：日比野則彦／ハリー・グレッグソン＝ウィリアムズ）**
- 【事実】ゲーム中の警戒音楽は **日比野則彦**、ムービーの音楽は主に **グレッグソン＝ウィリアムズ**。日比野は **発見・警戒（アラート）・回避（エヴェイジョン）・注意（コーション）・潜入** の5状態の曲を書いた。**まずアラートの曲を作り、そこからテンポを変え、層や楽器を抜いてキャラクターの緊張度に合わせた**。状態は敵の AI と発見の有無で切り替わる。メモリが一番の制約で、サンプルを短くした。グレッグソン＝ウィリアムズの素材は ProTools でステムに編集され、日本側で短くしたりループにしたりできた。
  https://www.gamedeveloper.com/audio/creating-the-iconic-soundtrack-for-metal-gear-solid-2-sons-of-liberty
- 【読めなかった】状態間のつなぎ方（何秒・何小節）・テンポの数値。日本語の日比野インタビュー（警戒BGMの仕組み）も見つからず。
- 【推測（一般的な知識）】MGS の「！」の音は、音楽とは別のスティンガーとして発見の瞬間を知らせる型。**「強い曲を先に作り、引き算で静かな版を作る」** は Suno のステムでもそのままできる。

**Dead Space（Jason Graves／Don Veca）**
- 【事実】作曲は偶然性の音楽（aleatoric：音の高さやタイミングを奏者の自由にまかせる書き方）。弦・金管の一部は「好きな音を弾いてよい」形で録り、環境に混ぜた。**各セクションを別々に録り、4つの層にまとめ、状況で調整**。ゲーム内の音楽は約3時間、5か月かけて録音。
  https://en.wikipedia.org/wiki/Music_of_the_Dead_Space_series
- 【事実】Don Veca の **恐怖の発信点（fear emitter）**：見えない印を環境や敵に置き、そこから「怖さの量」を出す。**1つの発信点に最大4層の音楽**、近づくと層が変わる。ループの環境音楽は **短く地味に** して繰り返しに気づかれにくくした。小さな音を3D空間で少しずつ高さ・大きさを変えて鳴らす仕組み（creepy ambi-patch）で繰り返し感を消した。
  https://www.gameinformer.com/b/features/archive/2009/12/11/feature-noises-in-the-dark-exploring-the-sounds-of-dead-space.aspx
- 【事実】Dead Space 3 では世界のあらゆる物に **恐怖の値 0〜1** があり、音楽・主人公の息・不協和な音の強さを変える。
  https://www.killscreen.com/dead-space-3s-fear-system-most-horrifying-audio-youll-ever-not-see/
- 【事実】Graves：「Dead Space の音楽は質感（テクスチャー）がすべて」。
  https://bloody-disgusting.com/news/119907/exclusive-interview-jason-graves-talks-the-music-of-dead-space-2-part-1/

**Alien: Isolation（The Flight／Christian Henson）**
- 【事実】危険がない時は **ほぼ無音＋たまに短い一発の音楽**。潜入中は脅威に近づくほど強い層が入り、戦闘は別の仕組み。ゲーム内の音楽は The Flight、ムービーは主に Christian Henson、Creative Assembly の音チームが仕組みに合わせて組み込んだ。ゴールドスミスの約3分の曲を権利取得し、9分の素材にふくらませ、無調のサンプル集も自作。
  https://www.denofgeek.com/?p=389964 ／ https://www.mcvuk.com/development-news/alien-isolation-soundtrack-was-based-on-just-three-cues/
- 【事実（前の調べの再掲、検索要約）】音楽は「ステルス」「脅威」「エイリアンまでの距離（障害物込み）」の数値で動き、3本のステレオを1つの6chファイルにまとめて実行中に混ぜる。https://www.audiotechnology.com/?p=29542 （本文は403で読めず）
- 【事実】エイリアンが近づくと弦の震える音（トレモロ）が増え、環境音は引いて、自分の息や物音が目立つ（PC Gamer。本文は読めず検索要約）。https://www.pcgamer.com/the-audio-of-alien-isolation
- 【読めなかった】Bloody Disgusting の The Flight インタビュー本文（403）。

**Left 4 Dead（Mike Morasky ほか）**
- 【事実】音楽の多くは **15〜20秒未満の短いループを複数、ランダムな順で** 鳴らす。オーケストラは試したが合わず、ホードの銃声・ゾンビ音とぶつかるので控えめにした。
  https://www.audiogang.org/valve-gang-summer-summit-2010-wrapup/
- 【事実（二次情報）】特殊感染者は音楽の短い合図か専用の効果音で登場を知らせる。ウィッチ＝不協和なピアノと泣き声、タンク＝重い金管。音楽は AI ディレクター（敵の出し方を自動で決める裏方）が足す。
  https://www.fandom.com/articles/left-4-dead-at-10
- 【事実（前の調べの再掲、二次情報）】音楽はクライアント側で、各プレイヤーの体験に合わせる（押さえ込まれた本人だけがその曲を聞く）。https://techraptor.net/content/10-years-of-left-4-dead
- 【事実】ロストプラネット2（CEDEC 2010 資料）もプレイヤーごとの BGM 制御に触れている。https://cedec.cesa.or.jp/2010/archive/files/C10_P0083/C10_P0083.pdf （中身は詳しく読めていない）

**Bloodborne**
- 【事実】GDC 2016 の講演（Penka Kouneva ほか）：サントラ約130分、作曲6人（日米3人ずつ）、約2年半。弦中心＋金管、ソロ、弦楽四重奏、独唱、合唱、ピアノ／チェレスタ、打楽器。弦は 12/10/8/8/6 人、ホルン6、トロンボーン4、合唱は各パート8人。本編はオーケストラ5回（18時間）、合唱3回（9時間）。
  https://www.gamespark.jp/article/2016/04/03/64887.html ／ https://gdcvault.com/play/1023339/The-Gothic-Horror-Music-of
- 【事実】キーワードは「死闘」と「ホラー」。オルガン・木管・トランペット等は使わないと決めた。
  https://blog.playstation.com/archive/2015/05/18/the-story-behind-bloodbornes-nightmare-inducing-soundtrack
- 【事実（評論）】探索中は音楽がほぼ無く、拠点とボス戦だけで鳴る。だから鳴った時の衝撃が大きい。（開発者の言葉ではない）
  https://www.thesoundarchitect.co.uk/?p=21164 ／ https://www.gamedeveloper.com/audio/the-sound-of-dark-souls
- 【読めなかった】GDC 講演の本編（不協和音・音の壁の具体的な技法）。

---

## 2. ホラー音楽の技法

- 【事実】**三全音（トライトーン）**：「悪魔の音程」と呼ばれる不安な音程。**短2度・半音の動き**（ジョーズ）。**クラスター（隣り合う音を固めた和音）**で調がはっきりしない響き（リゲティ）。**メロディを避け、音を薄く**：メロディは終止で安心させてしまうため。
  https://www.icancompose.com/how-to-compose-horror-music/ ／ https://splice.com/blog/music-production-elements-horror-themes
- 【事実】**長く伸ばす高い弦と低いドローン**は、続けるほど緊張が増す。**心臓の鼓動のようなベース**（遊星からの物体X）。**コル・レーニョ**（弓の木の部分で弦を叩く。骨のようなカチカチ音）、**スル・ポンティチェロ＋トレモロ**（駒の近くを細かく弾く。ざらついた不気味な音）、**ウォーターフォン**（水の入った金属の楽器。ホラー映画の定番）。**オルゴール・チェレスタ・童謡**を怖い場面で使う。
  https://www.thomann.de/blog/en/learn/create-spooky-sounds/ ／ https://splice.com/blog/music-production-elements-horror-themes
- 【事実】心理の研究（Blumstein ら、Biology Letters 2012）：動物の悲鳴のような **非線形の音（ノイズ、急な音程の跳び）** を加えた音楽は、より興奮させ、より嫌な感じと評価された。**ただし穏やかな映像と一緒だと「興奮」の効果は消え、「嫌な感じ」だけ残った**。100本以上の映画の分析ではホラーに耳障りな悲鳴や無調の音が多い。
  https://sites.lifesci.ucla.edu/eeb-blumstein/wp-content/uploads/sites/104/2016/10/ScienceNews-BioLet.pdf ／ https://www.livescience.com/20918-animal-cries-music.html
- 【事実】GDC「Creating a Horror Score on a Shoestring Budget」（Spencer Bambrick・Gina Zdanowicz、Evil Nun）：少人数の偶然性の書き方と特殊奏法。追跡場面の息づかいは身内に録ってもらった。本編は GDC Vault の会員向けで読めず、紹介記事のみ。
  https://gdcvault.com/play/1027024/Creating-a-Horror-Score-on ／ https://www.wshu.org/culture/2021-08-24/gina-zdanowicz-and-spencer-bambrick-create-horror-on-a-budget
- 【事実】**静けさ**：Santaolalla「静けさを生かす」、Alien「危険がない時はほぼ無音」、Bloodborne「探索に音楽なし」（上の各出典）。
- 【推測】ホラーの「息をひそめる」部分は **音楽をほぼ鳴らさず、低いドローン1本＋環境音**。見つかった時との差（コントラスト）が「解放」の強さになる。

---

## 3. AI 作曲（Suno）をゲームに使うコツ

### 3-1. 権利・規約（Suno 公式）
- 【事実】Suno 利用規約（2026-08-10 更新、2026-09-03 から有効。2026-10 調べ）：
  - Pro/Premier は、出力について **Suno が持つ権利をユーザーに譲る**。ただし **著作権が成立することは保証しない**。
  - **商用利用は「自分のプランの月のダウンロード枠内で、正規の方法でダウンロードした出力」だけ**。その権利は永続で、枠を使い切った後・解約・ダウングレード後も消えない。
  - 無料・Basic は個人の非商用だけ。**リミックス（他人の曲の改変）は商用不可**。
  - 出力で **他の AI を学習させる・競合製品を作るのは禁止**。Suno が付ける透かし・メタデータの削除は禁止。録音で抜き出すのも禁止。
  - 他の利用者に同じか似た出力が出ることがある。
  https://suno.com/terms
- 【事実】ダウンロード枠（2026-09-03 から。2026-10 調べ）：**Pro＝月20、Premier＝月60**。Suno Studio の作業は枠の対象外（Premier の Studio）。試用のダウンロードは商用不可。ステムがダウンロード数に入るか・繰り越しの有無は公式ヘルプに書かれていない。
  https://help.suno.com/en/articles/13876865 ／ https://www.aimusicpreneur.com/ai-tools-news/suno-download-caps-free-pro-premier-september-2026/
- 【事実（二次情報）】2025年11月に Warner が Suno と和解、UMG と Sony は係争中。米国著作権局は AI だけで作った作品を登録しない。
  https://blog.dubspot.com/ai-music-licensing-explained-2026
- 【推測】**採用する曲は Pro の枠でダウンロードした物だけを使い、ダウンロード日とプランを記録**しておくのが安全（曲の一覧に）。月20の枠は「層×状態」の数を考えると足りなくなりうる。ステムが枠を使うかは実際に1回試して確かめる。

### 3-2. ステム（楽器ごと）に分ける
- 【事実】Suno の Get Stems（Pro/Premier。2026-10 調べ）：**Auto Split＝最大12本、50クレジット／回**。**Split from Mix＝1楽器＋残り、10クレジット／本**。Advanced Split（約100種の楽器から選ぶ）は Premier だけ。
  https://help.suno.com/en/articles/13925185
- 【事実】2026-06-11 の更新で、ステムは元の音を切り分けるのでなく **最新モデルで各ステムを作り直す** 方式になり、にじみが少ないとされる。
  https://blog.suno.com/blog/stem-separation-updates
- 【事実（ヘルプの検索要約。ページ本文では確認できず）】形式は MP3・WAV・**テンポ固定の WAV（Tempo-Locked WAV）**・MIDI。
  https://help.suno.com/en/articles/6141441
- 【推測】「作り直す」方式なので、**ステムを全部重ねても元の曲と完全に同じにはならない可能性**がある。長さ・頭の位置がそろっているかを波形で確かめる必要がある。

### 3-3. ループとつなぎ目（第三者のガイド。公式ではない）
- 【事実（第三者）】プロンプトに「場面・ジャンル・テンポと拍子・楽器」＋「loopable」「no vocals」。Instrumental をオンにし BPM を指定。やり直す時は BPM・キー・長さ・楽器の行を同じにして比べる。
  https://sorceress.games/blog/mint-an-ai-game-music-generator-loop-bed-2026 ／ https://sorceress.games/blog/loop-how-to-make-game-music-browser-bed
- 【事実（第三者）】安定した部分を **20〜40秒** 切り出す。継ぎ目でプチッと鳴るなら1拍・1小節ずらす。大きな盛り上がりや落ちはループを壊すので避ける。延長は「同じグルーヴで少し変化」の指示で控えめに。
  https://jackrighteous.com/fr/blogs/guides-using-suno-ai-music-creation/suno-45-plus-loop-builder
- 【事実（第三者）】AI はループでなく「1曲」を返すことがあるので、終わり→頭のつながりは自分で聞いて確かめる。
  https://www.itechguides.com/?p=859830 ／ https://geekchamp.com/how-to-create-background-music-for-games-with-ai/
- 【推測】ループの切り出しは **小節の頭から小節の頭まで**、長さは「BPM から計算した小節の長さ × 小節数」にぴったり合わせる（例：BPM 90・4/4 なら1小節＝2.667秒、16小節＝42.67秒）。フェードは継ぎ目では入れず、**波形がゼロをまたぐ位置**で切る方がゲームのループには向く。

---

## 4. Unity 標準での鳴らし方

- 【事実】`AudioSource.PlayScheduled(time)`：dspTime の時計の決まった時刻に再生。フレームに左右されず、**曲をつなぐ時の推奨の方法**。**100〜200ms 先**を予約すると準備が間に合う。過去の時刻を渡すとすぐ鳴り、過ぎた分は飛ばされる。2つのクリップをすき間なくつなぐには `SetScheduledEndTime` も使う。公式の例は **BPM140、16拍ごとの区間（約6.86秒）、AudioSource 2つを交互に使い、1秒前に次を予約**。
  https://docs.unity3d.com/6000.0/Documentation/ScriptReference/AudioSource.PlayScheduled.html
- 【事実】Snapshot は `TransitionTo(秒)` で補間。`AudioMixer.TransitionToSnapshots` は複数の Snapshot を重みで混ぜられ、「状態が連続的なゲーム」向け。
  https://docs.unity3d.com/ScriptReference/Audio.AudioMixerSnapshot.html
- 【事実】Unity だけで縦の重ねをするなら **全層を別々の AudioSource で同時に鳴らし、それぞれ別の Mixer グループへ送り、グループ音量を動かす**（フォーラムの助言）。
  https://discussions.unity.com/t/how-do-we-make-a-normalized-cross-fade-with-snapshots/672798
- 【事実】Snapshot 同士のクロスフェードは **途中で合計音量が下がる**（1秒の切り替えで0.5秒の時点が小さくなる）報告。"Squared Snapshot Transition" で改善するという案もあるが効かなかった人もいる。公式の等パワーの切り替えは無い。対策は **自前で平方根（または cos/sin）の音量カーブ** をつけるか、0〜1 の値を `20*log10(v)` で dB にして動かす。
  https://discussions.unity.com/t/how-do-we-make-a-normalized-cross-fade-with-snapshots/672798
- 【事実】解説記事の目安：戦闘へ **1.5秒**、探索へ戻る **2.0秒**、クロスフェード既定 **2秒**、cos/sin のカーブ、ポーズ中も進めるなら `Time.unscaledDeltaTime`。ダッキング（Duck Volume）は Send を **0dB**（初期値 −80dB では効かない）、Attack 数〜数十 ms、**Release 300〜800ms**。`SetFloat` で触ったパラメータは `ClearFloat` するまで Snapshot が効かない → 設定画面の音量は親グループに置く。重なる戦闘エリアはカウンターで管理。
  https://uhiyama-lab.com/en/notes/unity/unity-audio-mixer-dynamic-music/
- 【事実】読み込み方式：**Streaming は最小メモリ**（ディスクから少しずつ）、Compressed In Memory は再生のたびに展開、Decompress On Load は起動時に展開して CPU が軽い。長い曲は Vorbis 圧縮、Quality は「劣化が聞こえるまで下げて少し戻す」。ADPCM は音楽には雑音が目立つ。
  https://docs.unity3d.com/ScriptReference/AudioClipLoadType.html ／ https://docs.unity3d.com/6000.0/Documentation/Manual/AudioFiles-compression.html
- 【事実（前の調べの再掲）】MP3 はループに問題が出るので避ける。同時のストリーミングは CPU に注意。https://gamedevbeginner.com/unity-audio-optimisation-tips/
- 【推測】3層を同時に Streaming にすると iPhone で同時ストリーム3本になる。**層は Compressed In Memory（Vorbis）、長い単発の曲だけ Streaming** が無難。PlayScheduled の前に `LoadAudioData` で読み込みを済ませておく。実機で確かめる必要あり。

### ラウドネス（音の大きさの基準）
- 【事実】家庭用ゲーム機は **−24 LUFS**（Sony ASWG-R001 が採用、Microsoft・Nintendo も同意）。スマホは出力で変わる：**本体スピーカー約 −16 LUFS**、静かな所のヘッドホン −24、うるさい所では実行中の圧縮で **−18（Sony のモバイル目標）〜 −16**。
  https://audiomediainternational.com/mobile-loudness-an-adaptive-approach/
- 【推測】iPhone 中心なら全体を −18 前後に合わせ、**音楽は効果音・声より下**（ダッキングで声・ゾンビの気づきの音を通す）。数値は実機で測って決める。

---

## 5. 読めなかった・見つからなかった物（正直に）
- GDC Vault の本編（DOOM: Behind the Music／Bloodborne／Shoestring Budget）：会員向けで読めず。紹介文・レポートのみ。
- RE2 の Mr.X 追跡テーマの作曲者・仕組み：一次資料なし。
- MGS の状態間のつなぎ方の秒数・テンポ、日比野氏の日本語インタビュー：見つからず。
- TLOU の音楽の実装（何で層が変わるか）：一次資料なし。
- Alien Isolation の audiotechnology 記事・Bloody Disgusting のインタビュー：403 で本文読めず。PC Gamer の記事も本文が取れなかった。
- L4D のホード接近の合図（太鼓など）の仕組み：公式資料なし。
- Suno のステムがダウンロード枠に入るか：公式に記載なし。
- ハリー・グレッグソン＝ウィリアムズの MGS での「適応」の関与：ムービー音楽が主で、警戒音楽は日比野氏（上記）。

---

## 6. 使う時の注意（一般論・【推測】）

- 層をそろえるため **テンポ・キー・長さは 1 曲から作ったステムで統一** する。別々に作った曲は重ねるとずれやすい。
- 声や敵の気づきの音が聞こえることを最優先にし、音楽はダッキングで下げる。
