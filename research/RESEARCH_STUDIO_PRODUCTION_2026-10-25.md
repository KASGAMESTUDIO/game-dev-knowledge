# 大手スタジオの制作の進め方と品質の上げ方（調査 2026-10-25）

外部の調べ物のまとめ（作成：Claude Code）。決定事項ではない。
価格・規約は調べた時点の物。使う前に公式で確かめて。

---

## 先に結論（5行）

1. 大手の多くは「**本番の量産に入る前に、完成品質の一部（1面・1ミッション）を作り切って、それで続けるか決める**」。名前はバーティカルスライス／Cerny の「publishable first playable（そのまま売れる最初の1面）」。リスクは全部この前の段階で潰し、量産はそれを複製する作業にする。
2. 「面白いか」は**作り手の議論ではなく、人が遊ぶのを黙って見て決める**（Valve「設計は仮説、プレイテストは実験」）。何を見るかを先に決め、言葉より行動を信じ、数人ずつ何度も回す（Microsoft の RITE 法＝1人ごとに直す、Nielsen＝5人で問題の約85%）。
3. 品質の高いスタジオほど**書類は最小限**（小島：設定資料は誰も読まないので人から人へ／Naughty Dog：プロデューサー無し・70行ほどの表だけ・カードを壁に貼る）。代わりに**監督が細部を自分で見る**（宮崎・小島とも「現場を離れない」）。
4. 少人数で AAA 級に近づいた例（MGS1＝約20人・2年、Hellblade＝約15〜20人・1000万ドル未満、Death Stranding＝約80人・3年でエンジン借用）は共通して「**長さと範囲を削る、エンジン・道具は借りる／買う、見せ場の品質に集中する**」。
5. 2026年の業界調査では生成AIを仕事で使う人は36%、ただし52%が「業界に悪影響」と答えている。大手の使い方は**発想出し・下調べ・コード補助・試作**が中心で、完成品の絵や物語そのものには慎重（カプコンは「アイデア出し」に限定と報道）。

---

## 1. 大手の工程（段階ごとに何を決め、何を作るか）

### 1-1. 一般的な段階
【事実】複数の解説で、おおむね次の順。名前と区切りはスタジオごとに違う。
- **コンセプト**：何のゲームか、誰向けか、売り（柱）を決める。企画書・絵。
- **プリプロダクション（量産前の試作期）**：試作を何度も作り直して「核の遊び」を見つける。ここは締め切りで管理しない混沌とした期間とされる。
- **バーティカルスライス（縦に切った一部）**：ゲーム全体のうち1面・1ミッション・1試合分だけを、**見た目・手ざわり・性能まで完成に近い品質**で作る。「目標の絵・手ざわり・性能を本当に出せるか」の証明。出資者（パブリッシャー）に見せる場面が多い。
- **量産（プロダクション）**：スライスで決めた作り方でステージや敵を増やす。
- **アルファ**：機能が全部入り、最初から最後まで遊べる（品質はまだ荒い）。「主要な仕組みが揃っていないアルファは、遅れたバーティカルスライスにすぎない」という指摘あり。
- **ベータ**：中身が全部入り、安定性と仕上げに集中。外部テスターも入る。
- **ゴールド（マスター）**：発売する版。
- 遅れやすいのは「アルファ→ベータ」「ベータ→ゴールド」の2か所。
- 出典：https://www.wayline.io/blog/setting-game-development-milestones-concept-launch ／ https://pctechmag.com/2026/06/unity-production-milestones-what-each-stage-should-deliver/ ／ https://www.slideshare.net/slideshow/digibury-sony-game-developemen-porcess-mark-linott/34714689 （Sony の Gate の資料。中身は未読）

### 1-2. Cerny の「Method」（Naughty Dog・Insomniac の土台）
【事実】Mark Cerny（PS4/PS5 の設計者、クラッシュ・バンディクーの制作に関与）が DICE 2002 で発表。
- プリプロとプロダクションは「昼と夜ほど違う」。プリプロは予定表で管理しない。
- プリプロの出口は **「publishable first playable」＝そのまま出せるほど磨いた最初の1面**。それが弱ければ中止かやり直し。
- 目的は「**リスクを全部プリプロに集める**」こと。そうすると量産では冒険しなくて済む。
- クラッシュの面作りの型は、この試作の繰り返しの4周目で見つかった。
- 出典：https://mobilefreetoplay.com/why-games-fail-pre-production/ ／ https://www.slideshare.net/slideshow/the-cerny-method/71184108 ／ https://en.wikipedia.org/wiki/Mark_Cerny
- 【未確認】DICE 2002 の元スライド・文字起こしは見つからず、二次資料で確認。

### 1-3. Gate（審査）の基準
【事実】はっきり公開された「合格基準の表」は見つからなかった。読めた範囲での共通点：
- スライスの合格＝「狙った見た目・手ざわり・性能が出ている」「これを量産できる作り方が分かった」。
- アルファの合格＝「全機能が入り通しで遊べる」。ベータ＝「中身が全部入り、広くテストできる安定性」。
- 【推測】段階の名前より「その時点で何が証明されたか」で通すのが大手の実態に近い。

---

## 2. コジマプロダクション／コナミ（MGS時代）

### 2-1. MGS1（1998）の作り方
【事実】
- 中心チームは**約20人**。小島監督は「全員の仕事と体調が分かる」少人数を好んだ。開発は**約2年**。最初はプログラマー1人で、全員揃ったのは1996年9月。
- **レゴと人形で各エリアを立体で組み、手持ちカメラ（3CCDカメラ）でのぞいて、カメラの位置・敵の配置・カット割りを決めた**。MGS2 でもタンカーとビッグシェルの大きさ決めにレゴを使った。（これ以前の MG1/MG2 は方眼紙に地図を描いていた）
- モーションキャプチャは使わず、アニメ経験のある人が手付けで映画風の動きを作った。
- 制作費は約1000万ポンド（約1700万ドル）＋宣伝約800万ドル。
- 小島監督の言葉の趣旨：「プレイヤーが世界を本物だと信じなければ作る意味がない」→ 机1つまで個別にデザインするなど小物を作り込んだ。
- 出典：https://en.wikipedia.org/wiki/Metal_Gear_Solid_(video_game) ／ https://www.timeextension.com/news/2022/10/konami-staff-had-to-gift-kojima-lego-so-he-could-finish-metal-gear-solid-maps ／ https://www.brothers-brick.com/2011/10/11/video-game-designer-hideo-kojima-uses-lego-to-build-levels

### 2-2. 仕様書・企画書
【事実】
- MGS2 の企画書「Grand（Great）Game Plan」（1999年1月）が『The Document of MGS2』に収録され、英訳が出ている。中身は**細かい仕様書というより「続編の魂」を伝える売り込み文書**と評されている。当初の筋（イラン・イラクの核査察）は中東情勢で約半年後に捨てた。
- 出典：https://gamehistory.org/gallery/metal-gear-solid-2-great-game-plan-design-document/ ／ https://www.engadget.com/2006/08/15/mgs2-design-secrets-translated/ ／ https://tcrf.net/Prerelease:Metal_Gear_Solid_2:_Sons_Of_Liberty
- 【事実】MGSV 期のインタビュー（Game Informer 2015）で小島監督は、設定資料（バイブル）を作ったことはあるが「誰も読まない」ので、長くいる中心メンバーから**人から人へ伝える**ようにしたと話している。遊びと物語は**並行して**考え、その後チームと議論。無線の会話は話題を作家チームに渡して書かせ、**後で自分が確認**する。
- 出典：https://gameinformer.com/b/features/archive/2015/07/09/hideo-kojima-the-full-interview.aspx
- 【事実】プロジェクトを途中まで作って人に渡すやり方は MGS4 ではうまくいかず「最初から全体の構想を持つ方が楽」と発言。Peace Walker はチームに混乱があり小島監督が戻った。
- 出典：https://www.gematsu.com/2011/11/kojima-we-have-no-idea-when-well-make-metal-gear-solid-5 ／ https://www.mcvuk.com/development-news/kojima-returned-to-mgs-work-due-to-adev-issuesa/
- 【事実】MGS4 は約4年。前半2年は PS3 が分からないまま「実験と試行錯誤」、後半2年でハードを使いこなした。出典：https://www.gematsu.com/2008/07/kojima-talks-metal-gear-solid-4-development

### 2-3. FOX Engine とツールへの投資
【事実】
- MGS4 完成後に「世界最高のエンジン」を目指して開発開始。GDC 2013「Photorealism Through the Eyes of a FOX」で公開（小島・田合淳二・照明担当・CGアートディレクター）。
- 講演の要点：**物理的に正しい絵＝良い絵ではない。最後は画家の目（アーティストの判断）**。ただし現実をよく観察することが前提。
- 小島監督は後に「MGSV はエンジンから作ったので時間がかかった」と述べ、Death Stranding は Guerrilla の Decima エンジンを借りて**約80人・約3年**で作った（クレジットでは Guerrilla 側も70人以上が関与）。
- 出典：https://www.mcvuk.com/development-news/gdc-13-kojima-photorealism-requires-artists-eye/ ／ https://gdcvault.com/play/1019121/Photorealism-Through-the-Eyes-of ／ https://gamingbolt.com/death-stranding-was-made-in-3-years-by-a-team-of-just-80-people/amp ／ https://videogameschronicle.com/news/more-than-70-guerrilla-developers-worked-on-death-stranding
- 【未確認】FOX Engine の投資額、「遊びを決める会議」の具体的な形式・頻度は、今回の検索では一次資料が見つからなかった。元スタッフの詳しい証言も見つけられていない（MGS 関連書籍・ファミ通の過去号に当たる必要あり）。

---

## 3. Naughty Dog

### 3-1. 組織と書類
【事実】DICE 2010 の Richard Lemarchand（アンチャーテッド2の共同リードデザイナー）の講演：
- **「プロデューサー」という肩書きの人がいない**。2人の共同トップも人の管理だけをする人ではない（片方はネットワークのコードを書いていた）。
- 自分で役割と仕事を選び、手を挙げた人が責任を持つ。昇進は「すでにその役をやっている人」を後から認める。
- 趣旨：**細かく口を出す管理は品質の敵**。
- プリプロは自由な発想・絵・遊びの試作で、普通の締め切りは無い。出口は「マクロ設計」の表1枚（面・仕組み・敵・物語）。アンチャーテッド2では**約70行**。どうせ変わる細部に時間をかけない。
- 量産では「面」がマイルストーン。面の細かい設計は直前に仕上げる（ジャスト・イン・タイム）。
- 作った本人が品質も判断する。サインオフ（正式な承認）の手続きは無い。書類は必要最小限。
- 出典：https://www.gamedeveloper.com/game-platforms/dice-2010-naughty-dog-s-lemarchand-on-why-the-studio-has-no-producers
- 【事実】Druckmann（2016 LA Times）：「書類はすぐ古くなる」。最初から完成台本は作らず、**カードを壁に貼り**、絵描きがカードをスケッチにする。出典：https://www.pressreader.com/usa/los-angeles-times/20160528/282084866051373
- 【未確認】「全員がデザイナー」という言い回しそのものは出典を確認できなかった（考え方としては上の講演と一致）。

### 3-2. TLOU2 の規模とプレイテスト
【事実】
- 開発約70か月（2014年本格開始〜2020年5月マスター提出）。Naughty Dog 本体約350人、14スタジオ計約2,100〜2,169人。
- 物語の区切りをカードで壁に並べ、物語を進めない区切りは削った。脚本はスタジオ全体に発表して強度を試した。
- 初期のプレイテストで「エリーがアビーを許す理由が分からない」と分かり、ジョエルのギターの一瞬を足した。製作の半分以上の期間、結末は「殺す」だったが、人物に正直でないとして変えた。
- 当初オープンワールド案→物語のため直線的に。マルチプレイは削って本編の規模に回した。最後の数か月は磨き（ポリッシュ）に使った。
- 約60のアクセシビリティ設定。当事者の協力者と作った。
- 長時間労働（クランチ）が報じられ、Druckmann は従業員とのバランスを取れなかったと認めている。
- 出典：https://en.wikipedia.org/wiki/Development_of_The_Last_of_Us_Part_II
- 【事実（二次報道）】Wired の報道として、**感情の山場でテスターの顔を撮影・分析し、反応が強くなるよう場面を調整**したと伝えられている。出典：https://www.kitguru.net/?p=471804 （Wired 原文は読めず）
- 【未確認】「何百回のプレイテスト」という回数は、信頼できる出典で確認できなかった。アンチャーテッド4では社内テスター約40人（60人目標）という報道あり（https://wccftech.com/uncharted-4-tested-40-people-e3-gameplay-amazing/amp/ ）。これは QA（不具合探し）の人数で、プレイテストの回数ではない。

---

## 4. カプコン（RE ENGINE・バイオRE2）

【事実】
- RE ENGINE の設計目標は「**1つのエンジンで複数タイトル**」と「**イテレーション（試して直す繰り返し）を速くして生産性を上げる**」。エンジンを作品ごとに書き換えるのを禁止。
- ゲームの処理は全部 C# で書く。30〜40万行でもフルビルド10秒未満（講演者の見積もりでは C++ なら約100倍）。編集ツールと実行部分を分け、実行が落ちても編集データは守られる。実機での遠隔編集もできる。
- 出典：https://cgworld.jp/feature/201910-re2019-01.html （カプコン主催 RE:2019 の講演レポート。CEDEC AWARDS 2020 エンジニアリング部門最優秀賞）／ https://www.capcom.co.jp/ir/english/news/html/e200909.html
- 次世代の REX ENGINE では『バイオ7』からアセットとコードの規模が約5倍になったことへの対処を挙げている。出典：https://automaton-media.com/articles/newsjp/20231027-269719/
- RE2 リメイク：門井ディレクターはバイオ7の経験と RE ENGINE で「効率よく細部を足せる」ことを時期の理由に挙げた。怖い場面と落ち着く場面を交互に置く。原作の固定カメラから自由に探索できる形へ。出典：https://www.syfy.com/syfy-wire/resident-evil-2-remake-horror-gore-zombie-evolution
- 【未確認】「RE2 は800人」という報道（https://www.tweaktown.com/news/63925/resident-evil-2-remake-being-made-800-developers/index.html ）は一次資料で確認できず。RE2 開発体制の CEDEC 講演も今回は見つからなかった。
- 【事実】2025年1月、カプコンの技術ディレクター阿部一樹氏が、ゲーム内の架空の小物（テレビ等）の**アイデア出しと、その良し悪しの評価**を生成AI（Gemini・Imagen）で試していると発言。ゲーム性・物語・キャラデザインには使っていないと報道。試作段階。出典：https://automaton-media.com/en/game-development/capcom-is-experimenting-with-generative-ai-to-help-generate-the-hundreds-of-thousands-of-ideas-needed-for-game-development/

---

## 5. フロムソフトウェア（宮崎英高）

【事実】
- 『ELDEN RING』期：コンセプト・ゲームデザイン・アート・レベルデザイン・モーション・テキストなどを**可能な限り自分で指揮**。方向性が固まった後のレベルデザインは、マップが大きいこともありスタッフに任せる部分が増えた。出典：https://www.famitsu.com/news/202201/27249109.html
- 任せる時は「どう結論するか」だけでなく**自分の理屈・考え方・思考の過程も共有する**よう気を付けた（報道の要約）。出典：https://gamebanshee.com/kw3a8 ／ https://gamingbolt.com/dark-souls-director-explains-storytelling-approach-and-why-he-likes-working-on-multiple-projects-at-once
- 会社のトップに就く条件が「制作現場を離れないこと」だった。出典：https://www.4gamer.net/games/260/G026038/20140611091/index_2.html
- DARK SOULS III はプロトタイプ込みで約2年。出典：https://www.famitsu.com/news/201506/22081483.html
- 【未確認】「手ざわり」の決め方・プロトタイプの作り方を具体的に語った記事は今回見つけられなかった。

---

## 6. 任天堂（遊び先行・試作）

【事実】
- **スプラトゥーン**：最初の試作は白と黒の**豆腐のような四角**がインクを撃ち合って陣地を取るだけ。作るのが簡単だったから四角にした。最初から4対4のオンラインで遊べたことが採用の大きな理由。その後ウサギ→イカ（インクの中を泳ぐ遊びに合うから）。見た目は遊びが決まってから。出典：https://kotaku.com/splatoons-squids-started-out-as-blocks-of-tofu-1706016092 ／ https://iwataasks.nintendo.com/interviews/wiiu/splatoon/0/1/ （証明書エラーで直接は読めず、二次報道で確認）／ https://nintendowire.com/news/2018/03/21/splatoon-prototype-shown-off-gdc/
- **ゼルダ BotW**：GDC 2017 で、物理と「化学」（火・水・風などの関係）の仕組みを**2Dの見下ろし試作**で先に確かめたことを公開。出典：https://zeldauniverse.net/2017/03/09/zelda-team-discusses-breath-of-the-wilds-development-and-2d-zelda-prototype-at-gdc/
- **マリオ64**：最初の試作は平らな地面でマリオ（とルイージ）を動かすだけ。宮本氏は「マリオを自由に動かせること」が良さで、ゲームでなくてもいいと一時思ったと発言。出典：https://www.mariowiki.com/List_of_Super_Mario_64_beta_elements ／ https://iwataasks.nintendo.com/interviews/wii/mario25th/2/3
- 【推測】共通点は「**見た目より先に、いちばん安い形で核の遊びを触って確かめる**」。

---

## 7. Valve（プレイテスト文化・L4D）

【事実】GDC 2009「Valve's Approach to Playtesting」（Mike Ambinder、実験心理学者）のスライドを読んだ：
- 目標は面白いゲームで、**設計を仮説、プレイテストを実験**とみなし、結果で評価して繰り返す、という考え方。
- プレイテストの目的は「面白さ」。**不具合探しでも、バランス調整でもなく、フォーカステスト（好みの聞き取り）では断じてない**。
- 「早く・頻繁にデータを取る」「何が一番いいかは自分たちには分からない（プレイヤーが知っている）」。発売後も統計・掲示板で続ける。
- 方法と長所短所：
  - 直接観察：**言うことより、することが大事**。ただし観察者がいると偏る。必ず「この回で確かめたい設計の狙い」を持って見る。
  - 声に出しながら遊んでもらう（think-aloud）：「なぜ」に強いが不自然になる。
  - 質問（Q&A）：順番は「アンケート→個別→集団」。集団は他人の意見に引っぱられる。人は自分がなぜそうしたか分からない。
  - 統計（死んだ場所・面の時間・同士討ち等）：全体の傾向が見える。平均は極端な例を隠す。TF2 の死亡地点ヒートマップの例。
  - 比較実験：2条件を比べて仮説を確かめる。
  - アンケート：L4D 風の例として「敵ごとの難しさを1〜7で」「武器の好きな順位」。
  - 生体計測（心拍・発汗・視線・表情・脳波）：客観的だが高くて邪魔。
- 出典：https://cdn.fastly.steamstatic.com/apps/valve/2009/GDC2009_ValvesApproachToPlaytesting.pdf
- 【事実】L4D の AI ディレクター（敵や物資の出方を遊びの様子に合わせて変える仕組み）は、開発者 Mike Booth が**数か月、チームの遊びを観戦モードで見ながら数値をその場で調整**して仕上げた。最初は「すごく面白い回」と「すごく簡単な回」がばらついた。狙いは「生存者がやっとの思いで次のセーフルームにたどり着く」緊張。出典：https://en.wikipedia.org/wiki/Mike_Booth ／ https://en.wikipedia.org/wiki/Left_4_Dead
- 【事実】GDC 2011 では、発汗などから緊張度を推定して敵の出方を変える L4D2 の実験版で、アンケート上の楽しさが2倍になったと報告。出典：https://www.pcgamer.com/2011/03/03/breaking-watch-portal-2-eye-tracking-now/ ／ https://www.engadget.com/2013-05-07-valve-measures-players-sweat-when-they-play-left-4-dead.html

---

## 8. プレイテストの方法（何人に・何を見て・どう記録するか）

【事実】
- **Microsoft の RITE 法**（Age of Empires II で考案、2002年ごろ）：直し方が明らかになった問題は**参加者1人を見ただけでもすぐ直し**、次の人で確かめる。AoE2 では10人を1人ごとに直しながら回し、その後6人を変更なしで回して確認した。出典：https://en.wikipedia.org/wiki/RITE_Method ／ https://measuringu.com/rite-method/
- **Nielsen の「5人」**：1人で問題の約31%、3人で約65%、5人で約85%が見つかるという計算。6人目以降は同じ問題の見直しが増える。ただし利用者が同じ種類の人である前提（違う層は層ごとに数人）。出典：https://www.nngroup.com/articles/5-test-users-qual-quant/ と二次解説 https://monolytics.app/blog/how-to-test-usability-usability-testing-with-5-users/
- **Microsoft Studios の Halo 3**：マジックミラー越しに観察、死亡地点などのテレメトリ（遊びの自動記録）、地図上の「死に場所の集中」、途中で出る質問（楽しい？イライラした？）。結果、自分を撃ってしまう銃の角度を変える・落下死の多い道に柵を足す等の修正。ベータは約82万人。出典：https://www.npr.org/transcripts/14649338 ／ https://www.slideshare.net/slideshow/data-driven-games-user-research-gurchi-2012/12870641 ／ https://fortune.com/2007/06/13/beta-convinces-microsoft-that-halo-3-will-light-a-fire-under-xbox-360
- **Ubisoft**：プレイテストは QA ではない。見るのは画面表示（UI）・目的が伝わるか・楽しさ。心理・人間工学・テレメトリ（ヒートマップ・移動経路）・視線計測・**遊び中に「困った」を押すとその前10秒の映像が残る記録ボタン**。パリのラボでは2時間超のセッション。出典：https://montreal.ubisoft.com/en/ubisoft-montreals-playtest-how-does-it-work-and-how-to-participate/
- Far Cry Primal の獣に乗る機能は、ユーザーリサーチの結果で後から足された。出典：https://gameinformer.com/b/news/archive/2016/03/15/far-cry-primals-beast-riding-was-added-late-in-development-because-of-ubisofts-user-research-group

【推測】「面白いか」の測り方のまとめ：
- 遊んでいる最中の**行動**（どこで止まる・どこで死ぬ・笑う／声が出る・やめたがるか）を一番重く見る。
- 後の**アンケートは数値で**（1〜7の段階、順位付け）。自由回答は理由を知るために使う。
- 「もう1回やりたいか」「どこが一番良かった／嫌だったか」は多くの現場で聞かれる定番。

---

## 9. 小さいチームで AAA 級に近づける方法

### 9-1. Hellblade（Ninja Theory「インディペンデント AAA」）
【事実】
- チーム**約15人（GDC 2018 では約20人）**、ほとんどの職種が1人ずつ。経験豊富な AAA 経験者。自己資金で開発。
- 予算は**1000万ドルを大きく下回る**（大作は5000万ドル超）。狙いは「**大作の半分の長さ・半分の値段**」。損益分岐は約30万本（大作は約500万本）。
- **会議室に安い照明と洋服掛けでモーションキャプチャの場所を作った**。
- プリプロのデモ（スライス）で、どのアイデアが効くかを本格制作前に確かめた。
- 3年で約50万本売れて黒字。
- 出典：https://www.engadget.com/2015-09-16-ninja-theory-hellblade-indie-game.html ／ https://www.gdcvault.com/play/1024922/Breaking-Through-Psychosis-and-the ／ https://www.thesixthaxis.com/2017/11/22/hellblade-turns-a-profit-after-half-a-million-sales/ ／ https://www.siliconera.com/2014/08/19/ninja-theorys-hellblade-developed-less-15-people/
- 【未確認】GDC 講演本体（動画・スライド）は読めず、概要と二次記事で確認。

### 9-2. その他
- 【事実】**Signalis**：2人（Yuri Stern と Barbara Wittmann）、2014年開始。イラスト出身の2人が絵と機能を全部担当。持ち物の枠を「6」を軸に設計し、ほかの数も試して決めた。出典：https://en.wikipedia.org/wiki/Signalis ／ https://www.vice.com/en/article/signalis-game-rose-engine-interview
- 【事実】**Cronos: The New Dawn**（Bloober Team）：社内に独立した制作チームが2つあり、経験を共有。SH2 リメイクの音チームを移した。予算は1億ズウォティ未満（約2740万ドル）とCEO。出典：https://mp1st.com/news/bloobers-silent-hill-2-team-to-start-pre-production-on-new-project-audio-team-moving-to-cronos-the-new-dawn ／ https://en.generacionxbox.com/cronos-the-new-dawn-cost-much-less-than-you-imagine-according-to-bloober-team/
- 【未確認】Still Wakes the Deep の開発人数は見つからず（スタジオ全体は2025年で55人）。出典：https://en.wikipedia.org/wiki/The_Chinese_Room
- 【事実】MGS1（約20人・2年）、Death Stranding（約80人・3年・エンジン借用）は上の2章を参照。
- 【推測】共通する工夫：①長さと範囲を削る（Hellblade は「半分」と明言）、②エンジン・道具を自作しない（小島監督自身が FOX 自作の時間を挙げている）、③見せ場（顔・音・照明など）に予算を集中、④最初にスライスで勝ち筋を確かめる。

### 9-3. AI を制作に使う最新事例（2025〜2026）
【事実】
- GDC 2026 業界調査（2,300人超）：仕事で生成AIを使う人36%（ゲームスタジオ内では30%、パブリッシャー・宣伝等では58%）。会社として使っている52%。**業界に悪影響と答えた人52%（前年30%、前々年18%）、良い影響は約7%**。使い道は調べ物・発想81%、日常業務とコード補助が各47%、試作35%。道具は ChatGPT 74%、Gemini 37%、Copilot 22%。出典：https://gdconf.com/article/gdc-2026-state-of-the-game-industry-reveals-impact-of-layoffs-generative-ai-and-more/ ／ https://www.gamingonlinux.com/2026/01/gdc-2026-report-36pct-of-devs-use-genai-28pct-target-steam-deck-and-8pct-target-linux/
- GDC 2025 業界調査：会社で導入52%、個人で使う36%。よく使う用途はコード補助・コンセプトアート・3Dモデル生成。出典：https://www.gamedeveloper.com/business/gdc-2025-state-of-the-game-industry-devs-weigh-in-on-layoffs-ai-and-more
- カプコンのアイデア出し AI は4章参照。
- 【推測】大手の傾向は「**裏方（発想・下調べ・コード・試作）には使い、完成品の顔・物語・キャラデザインは人が決める**」。作り手の反発も強まっているので、宣伝・応募では AI の使い方の説明が求められる場面が増えると考えられる。

---

## 10. 書籍の紹介（読んだのは紹介・書評のみ）

- 【事実】『Blood, Sweat, and Pixels』（Jason Schreier, 2017）：10本のゲームの制作の裏話。主題は「ゲーム作りは非常に難しく、予定が読めない」「地震の中でビルを建てるよう」という開発者のたとえ、そしてクランチ（締め切り前の長時間労働）。出典：https://www.npr.org/2017/09/05/547367445/-blood-sweat-and-pixels-review
- 【事実】『Game Anim』（Jonathan Cooper。アサシンクリード、TLOU 等）：ディズニーの12原則をゲームに読み替え、第2版でゲームアニメの**5つの基本＝Feel（手ざわり：反応・慣性・手応え）、Fluidity（つながり：混ぜ・移り変わり・止まり方）、Readability（読み取りやすさ：ゲームカメラでのポーズ・シルエット・重心）、Context（文脈）、Elegance（仕組みの簡潔さ）**を挙げる。出典：https://www.routledge.com/Game-Anim-Video-Game-Animation-Explained/Cooper/p/book/9780367707651 ／ https://www.gameanim.com/?p=52801
- 【事実】『The Art of Game Design』（Jesse Schell）：約100個の「レンズ」（ゲームを見る問いの組）。第9章「ゲームは繰り返しで良くなる」。出典：https://lostgarden.com/2009/02/19/review-of-the-art-of-game-design-by-jesse-schell/
- 【読めなかった】Noclip のドキュメンタリーは今回字幕・説明まで当たれていない。Reddit・開発者の X は今回は使っていない。

---

## 11. 読めなかった・確認できなかったもの（正直な一覧）

- 小島監督の「遊びを決める会議」の形式、FOX Engine の投資額、MGS 元スタッフの詳しい証言（日本語の書籍・ファミ通過去号が必要）。
- TLOU2 の「何百回のプレイテスト」の回数（信頼できる出典なし）。Wired 原文。
- RE2 リメイクの開発体制の CEDEC 講演、800人説の一次資料。
- 宮崎氏の手ざわり・試作の具体的な話。
- Hellblade の GDC 講演本体、Cerny の DICE 2002 原資料、Iwata Asks スプラトゥーン本文（証明書エラー）。
- Still Wakes the Deep・Cronos の制作人数。

---

## 12. 小さなチームへの応用（一般論・【推測】）

- 量産の前に「1 部屋・1 面を完成品質まで仕上げる」区切りを作り、見た目・手ざわり・性能をそこで揃えてから増やす。
- 毎回のプレイテストで「今回確かめたい狙い」を 1 行決め、遊ぶ人の言葉より行動（どこで止まったか・何回死んだか・声が出たか）を記録する。
