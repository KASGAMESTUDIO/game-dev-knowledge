# 調査：短い縦動画のフックと心理（2026-11-06）

外部の調べ物のまとめ。決定事項ではない。前の調査は `research/RESEARCH_SNS_2026-11-04.md`、`research/RESEARCH_SNS_BASURAGNEWS_2026-11-05.md`。そこに書いた事は繰り返さない。
プラットフォームの指標・規約は調べた時点の物（2026-11 調べ）。使う前に公式で確かめて。

書き方：【事実】＝読めた物に書いてあった／【計算】＝数字からの計算／【推測】＝Claude の見立て／【未確認】＝確かめられなかった。

根拠の質（高い順）：
- **A** 査読のある論文・メタ分析（ただし多くは短い動画そのものの研究ではない）
- **B** プラットフォームの公式の定義・ヘルプ
- **C** プラットフォームの広告向け資料（自社の宣伝でもある。古い物が多い）
- **D** 作り手の内部資料・本人の話（1 人の経験）
- **E** ツール会社の調査（自社の商品の宣伝でもある）
- **F** ブログ・まとめ

## 結論
1. **「最初の 3 秒」は公式の物差しになった**。Instagram は最初の 3 秒で飛ばされた割合を Skip Rate として見せる。ただし「3 秒で 70% 残せ」のような合格点は公式には無い。出回る数字はほぼツール会社の物。
2. **「短い動画の最初の何秒が完走を決めるか」を確かめた査読論文は見つからなかった**。1〜3 秒の話は、公式の物差し＋広告の研究＋作り手の経験からの類推。
3. 心理学で一番使えるのは**好奇心の隙間**と**はらはら（サスペンス）**。有名な**ツァイガルニク効果（途中の物をよく覚える）は 2025 年のメタ分析で否定に近い**。「途中だとまた手を付けたくなる」の方（オブシアンキナ効果）は残った。
4. 視聴データの研究では、**はらはらは離脱を減らし、驚きはほとんど効かなかった**例がある。落ちを最後の驚きだけに頼らず、途中から「まずいぞ」と分かる形にする方が根拠に合う。
5. 動画は 1 本も再生して見ていない（道具が無い）。下の分解は記事・題・説明からの読みで、中の映像の話は【推測】が多い。

## 1. 最初の 1〜3 秒：数字と質

| 中身 | 質 | 注意 |
|---|---|---|
| 【事実】Instagram：Reels の Insights に維持率のグラフと **Skip Rate（最初の 3 秒で飛ばされた割合）** を追加、View Rate と入れ替え（2025-08 の報道）。公式の言葉として、線は必ず下がるが平らなほど良い。合格点は書かれていない。[Social Media Today](https://www.socialmediatoday.com/news/instagram-adds-retention-insights-reels/758464/) | B（報道経由） | Instagram 本体のページは読めていない |
| 【事実】YouTube：Shorts の「Stayed to watch」＝スワイプせず見続けた割合、「Engaged views」＝最初の数秒より先まで見た回数（ループは除く）。何秒かは書かれていない。[YouTube Help](https://support.google.com/youtube/answer/9314355?hl=en&co=GENIE.Platform%3DAndroid) | B | 合格点は公式に無い。「70% 以上」等は第三者の目安 |
| 【事実】YouTube：Shorts の再生数は 2025-03-31 から「再生や再再生が始まった回数」、2026-08-24 からは全形式で再生開始の時点で数える。収益は Engaged views のまま。[YouTube Help](https://support.google.com/youtube/answer/2991785?hl=en) | B | **公開の再生数は「見られた」の証拠にならない**。自分の動画は Stayed to watch を見る |
| 【事実】TikTok の広告ガイド：フックは最初の 6 秒、伝えたい事は 3 秒以内、画面の字は 1 秒に 5〜10 語。[TikTok](https://ads.tiktok.com/help/article/creative-best-practices) | C | 広告向け。「63%」の数字は TikTok のページで確認できず【未確認】 |
| 【事実】Facebook（Nielsen と）：動画広告の価値の最大 47% が最初の 3 秒、最大 74% が 10 秒で届く。3 秒見た人の 65% が 10 秒、45% が 30 秒まで見る。字幕付き広告は視聴時間が平均 12% 長い（社内試験）。[Meta](https://www.facebook.com/business/news/updated-features-for-video-ads) | C | 広告で、Reels 以前の古い話（2016 年前後【未確認】）。「価値」が何かは書かれていない |
| 【事実】Facebook IQ（2016-04）：フィードで 1 つの物を見るのはスマホで平均 1.7 秒、0.25 秒見ただけでも記憶に残った。[Social Media Today](https://www.socialmediatoday.com/news/facebook-releases-new-guide-to-help-advertisers-maximize-video-ad-performan/450818) | C（二次で読んだ） | 10 年前のフィード |
| 【事実】TikTok 利用者 347 人の実データ 920 万本：**55% は最後まで見られず、多くは半分より前で飛ばされた**。視聴時間は時刻の差から推定。[Zannettou ら CHI 2024](https://arxiv.org/pdf/2301.04945) | A | 最初の何秒かは調べていない |
| 【事実】MrBeast の社内文書：最初の 1 分が最重要。例では 6,000 万人のうち 2,100 万人が 1 分以内に離れた（【計算】35%）。1 分→3 分は説明より見せる、3 分と 6 分に見せ場、段々に賭けを上げる（花火 1 ドル→1 万ドルの例）、終わりは突然に、終わりを予告しない。（2024 年に流出したと報じられた社内文書の要約。元の文書へのリンクは載せない） | D | 流出物で本物の確認なし。平均 13 分超の長い動画の話。秒数は写せない。考え方だけ |
| 【事実】OpusClip：8,254 本の分類。見本の多い型はどれも平均 1,000 回前後、上位の型は 3〜77 本しかない。[OpusClip](https://www.opus.pro/research/best-video-hooks-youtube) | E | 指標は再生数だけ、チャンネルの大きさも揃えていない。**型の順位は信じない** |
| 【事実】OpusClip「離脱の 50〜60% は最初の 3 秒」「字幕で 15〜25% 上がる」「2〜4 秒に 1 カット」。[OpusClip](https://www.opus.pro/blog/ideal-youtube-shorts-length-format-retention) | E | データの出どころも測り方も書かれていない。**仮説として扱う** |
| 【事実】ゲーム紹介の X アカウントの例：VHS で始まる切り抜きが約 1,370 万回、同じゲームの説明から入る公式映像は 129 回。実写の前置きを付けた別のゲームは約 1.1 万回。報告のあった 8 本の中央値は 1,000 回あたり約 7 件のウィッシュリスト。[How To Market A Game](https://howtomarketagame.com/2026/05/07/2026-tips-for-making-your-tweets-go-viral/) | D | 数字は開発者の報告で本数が少ない。出した場所も違う |

【事実】Mosseri の「3 秒」発言は一次の物が見つからなかった。Reels の順位の話（見られた時間・いいね・送信）は前の調査（research/RESEARCH_SNS_2026-11-04.md）のとおり。

## 2. 心理学：本当に使える物と、言わない方がいい物

| 考え方 | 確かな事 | 再現の状況 | 動画への使い方【推測】 |
|---|---|---|---|
| **好奇心の隙間**（Loewenstein 1994） | 【事実】知っている事と知りたい事の差に気づくと好奇心が起きる。Kang ら 2009：好奇心は答えの見当が **5 割くらいの時に最大の山型**、答えを知るために限りある物や待ち時間を使った。[論文](https://www.cmu.edu/dietrich/sds/docs/loewenstein/WickCandleLearning.pdf) | 2009 の研究はクイズの文字。動画での確認ではない | 全く読めない・完全に読める、の両方が弱い。「たぶんこうなるが、確かでない」所に置く |
| **じらし**（Ruan・Hsee・Lu 2018） | 【事実】7 研究：情報を一度に渡すより、**分からなくしてから明かす方が体験が良い**。ただし人はふだん一度に欲しがる。[JMR](https://doi.org/10.1509/jmr.15.0346) | 独立の再現は未確認 | 字で全部言わず、次の 2 秒で明かす |
| **好奇心の強さ** | 【事実】Hsee & Ruan 2016：好奇心で電気ショックまで受ける。Lau ら 2020：好奇心を満たす決断と空腹を満たす決断に同じ脳の部位。[Lau ら](https://ideas.repec.org/a/nat/nathum/v4y2020i5d10.1038_s41562-020-0848-3.html) | 実験室の話 | 投稿の話題としては面白いが、効果の強さの証拠にしない |
| **ツァイガルニク効果** | 【事実】Ghibellini & Meier 2025 のメタ分析：よく使う指標で**途中の物と終えた物の覚えやすさの比は 0.99（37 文献、元の論文を除く）＝差なし**。作者の結論は普遍的ではない。[論文](https://www.nature.com/articles/s41599-025-05000-w) | **再現が難しいと論文に明記** | 「途中だと頭に残るから」は理由にしない |
| **オブシアンキナ効果** | 【事実】同じ論文：中断された作業を再開する率は 66.79%（20 文献）。 | 残った | 前後編や「続きは次」には弱い支え。ただし実験は作業で、動画ではない |
| **はらはらと驚き** | 【事実】Ely ら 2015（理論）：はらはら＝次の瞬間に考えがどれだけ動きそうか、驚き＝どれだけ動いたか。[JPE](https://doi.org/10.1086/677350) Simonov ら 2022（Twitch の CS:GO 実データ）：**はらはらが 1 標準偏差増えると離脱 0.27 ポイント減、驚きの効果はほとんど無し**。[CEPR](https://ideas.repec.org/p/cpr/ceprdp/17353.html) | 1 研究・競技の配信。効果の大きさは小さい | 最後の 1 発より、途中で「どっちに転ぶ」が続く形 |
| **広告を見続けるか** | 【事実】Teixeira ら 2012（58 人、28 本）：**驚きは注意をつかみ、喜びは注意を保つ**。1 秒を超える驚きは難しい。長い喜びより短い喜びの連続。**最後の驚きは、その前に飛ばされたら無意味**。[HBS](https://www.library.hbs.edu/working-knowledge/creating-online-ads-we-want-to-watch) 2010（31 本、約 2,000 人）：視線の散り方で飛ばしを予測できる。[Marketing Science](https://doi.org/10.1287/mksc.1100.0567) | 広告。2012 は解説記事で読んだ | 最初に短い驚き、そのあと小さい笑いを刻む |
| **期待の裏切りと笑い** | 【事実】Suls の 2 段階：前提が崩れ、解けた時に可笑しい。Samson 2008：解けない絵は別の脳の反応。Dai 2017：解けないばかばかしさでも笑う。[Dai ら](https://frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2017.00498/text) Warren & McGraw 2016（6 研究）：「不一致」だけでは緩すぎ、**おかしいが無害**の方が笑いを分ける。[JPSP](https://experts.arizona.edu/en/publications/differentiating-what-is-humorous-from-what-is-not/) | 「笑い＝予測誤差」と数式で確かめた研究は見つからず【未確認】。無害説も完全ではない | 大破壊でも誰も傷つかない形が要る |
| **倍々の見誤り** | 【事実】人は指数の増え方を直線のように小さく見積もる。Wagenaar & Sagaria 1975 以来。図を見せるだけでは直りにくい（Levy & Tasoff 2016）。Lammers ら 2020 は途中の段階を計算させると改善。[Levy & Tasoff](https://personal.lse.ac.uk/levymr/papers/LevyTasoff.pdf) [PNAS](https://doi.org/10.1073/pnas.2006048117) | 複数の研究で確認 | **決まりを知っていても毎回「もう？」となる**。倍々で増えていく型の動画が見続けられる理由の候補。途中の段階を 1 つずつ見せる作りとも合う |
| **目標に近いほど頑張る** | 【事実】Kivetz ら 2006：コーヒーのスタンプで、特典に近づくほど買う間隔が短い。Nunes & Drèze 2006：最初に 2 個押してあるカードの方が完了しやすい。[Columbia](https://business.columbia.edu/sites/default/files-efs/pubfiles/1200/goalgradient.pdf) | 直接の再現は見つからず【未確認】。見る人の話ではない | 見ている人にも効くかは【推測】。ゴールと今の距離を見えるようにする根拠としては使える |
| **進み具合の表示** | 【事実】Villar ら 2013（32 実験）：一定の速さの表示は効かず、**初め速く後で遅いと離脱が減り、初め遅く後で速いと増える**。[Google Research](https://research.google/pubs/where-am-i-a-meta-analysis-of-experiments-on-the-effects-of-progress-indicators-for-web-surveys/) | アンケートの話。分析への批判あり | 倍々の棒グラフは最初ほとんど動かない＝悪い形。**最初から棒を出さない** |
| **損失回避** | 【事実】Ruggeri ら 2020：19 か国 4,098 人でプロスペクト理論の 94% の項目が再現。[Nature HB](https://research.vu.nl/en/publications/replicating-patterns-of-prospect-theory-for-decision-under-risk/) 一方 Gal & Rucker は一般原理ではないと批判（解説で読んだ）。[Kitces](https://www.kitces.com/blog/loss-aversion-pain-loom-larger-than-gain-gal-rucker-journal-psychology/) | 割れている | 見る人は何も失わないので当てはまりが悪い。「登場人物が失う」物語として使う程度 |
| **慣れと中断** | 【事実】Nelson ら 2009：楽しさは時間で薄れ、途中で切ると戻る。テンポの速い複雑な物では弱い。[JCR](https://acawiki.org/Enhancing_the_Television-Viewing_Experience_Through_Commercial_Interruptions) | 1 論文 | 同じ調子を続けず、一度止める（スローを挟む等） |
| **ネタバレ** | 【事実】Leavitt & Christenfeld 2011 は「ネタバレで面白くなる」としたが、後の 2 研究は逆で**減る**。[Levine](https://wordpressua.uark.edu/whlevine/?p=122) | **割れている** | 「先に結末を見せても大丈夫」は言えない。行き先は見せ、落ちは隠す |
| **終わりの印象** | 【事実】Alaybek ら 2022（174 の効果量）：体験の評価は山場と終わりで決まり（r=0.58）、長さはほぼ関係ない。[OBHDP](https://ideas.repec.org/a/eee/jobhdp/v170y2022ics0749597822000334.html) | メタ分析。動画そのものではない | 最後の 1 文に力を入れる |
| **広がる理由** | 【事実】Berger & Milkman 2012（NYT 約 7,000 本）：**畏れ・怒り・不安など高ぶる感情**ほど広がり、悲しみは広がらない。[論文](https://cssh.northeastern.edu/pandemic-teaching-initiative/wp-content/uploads/sites/43/2020/09/What-Makes-Online-Content-Viral.pdf) Tellis ら 2019（広告、109 ブランド）：物語・驚き・動物が共有を増やす。**ブランドが早い・長い・途中に何度も出ると共有が減る、最後なら減りにくい**。情報の訴えは逆効果。[解説](https://phys.org/news/2019-06-hidden-secrets-viral-youtube-ad.pdf) | Tellis は解説記事で読んだ | 畏れを感じる大きな場面＋落ちの笑い。作品名は最後だけ |
| **図形に心を見る** | 【事実】Heider & Simmel 1944。2020 年代の再現では意味づけが起きたが、2004 年の再現では生き物と見た人は 35% 未満。[LMU](https://epub.ub.uni-muenchen.de/1682/) | **割れている** | 単純な形のキャラが何かを「欲しがる」のは自動では伝わらない。目当ての物へ手を伸ばす等の動きで見せる |

## 3. バズった型の例

再生数は確認できた物だけ。動画の URL は YouTube の公開情報（oEmbed）で題と投稿者を確かめた物。「なぜ見続けるか」は【推測】。

| 型 | 実例 | なぜ見続けるか | 使い方【推測】 |
|---|---|---|---|
| **規則で自動的に壊れていくシミュレーション** | [はねるたび大きく速くなる玉](https://www.youtube.com/watch?v=GPJqda-ThrY)（【事実】5 か月で 94.5 万回超）、[はねる音が曲になる玉](https://www.youtube.com/watch?v=rgjeRfHFjms)（同 3,800 万回超）、[枠が小さくなる四角](https://www.youtube.com/watch?v=mUns7QevB2g)。[Know Your Meme](https://knowyourmeme.com/memes/will-the-ball-escape-ball-bouncing-brainrot) | 題が規則そのもの。結末は読めるが「いつ」が読めない。音が速さを知らせる | 音で速さを聞かせる |
| **はしご（安い→高い）** | MrBeast の「$1 vs」、[型の解説](https://1of10.com/blog/breaking-down-the-1-vs-100-000-000-viral-concept)、社内文書の花火の例。【事実】本人は 2025 年にこの型をやめたと発言。[UNILAD Tech](https://www.uniladtech.com/social-media/youtube/mrbeast-dollar-videos-081656-20250108) | 次の段が必ず上と分かり、最上段が見たい | 比べる物の段を飛ばさない。最上段の匂わせを早めに |
| **大きさ比べ** | [Powers of Ten（1977）](https://www.youtube.com/watch?v=0fKBhvDjuy0)、[The Deep Sea](https://neal.fun/deep-sea/)（【事実】スクロールすると今の深さの数字が出る。[Laughing Squid](https://laughingsquid.com/the-deep-sea/)） | 数字が進むだけで次が見たい。人の大きさを基準に残す | 大きな場面でも人の大きさの物を手前に置く |
| **カウントダウン・時計** | [$456,000 Squid Game In Real Life!](https://www.youtube.com/watch?v=0e3GPea1Tyg)、[タイタニックの実時間の沈没](https://openculture.com/2016/04/watch-the-titanic-sink-in-real-time-in-a-new-2-hour-40-minute-animation.html)（ゲームの宣伝で作られた 2 時間 40 分） | 終わる時刻が決まっている。「あと何」が頭を離れない | 減る数字を 1 つ置く。増える数字ばかりにしない |
| **失敗の繰り返し** | [Mark Rober のリス迷路 1.0](https://www.youtube.com/watch?v=hFZFjoX2cGg)、そり事故の切り抜きで売れた [Sledding Game](https://everything-pr.com/indie-games-viral-tiktok)（【事実】報道で 5 日 10 万本超、数字はまとめ記事経由） | 同じ目標に何度も挑み、失敗の形が毎回違う。失敗そのものが笑い | 失敗の回数を数字で見せる |
| **同じ手順×違う物** | [Will It Blend? iPhone](https://www.youtube.com/watch?v=qg1ckCkm8YI)、[Hydraulic Press Channel](https://en.wikipedia.org/wiki/Hydraulic_Press_Channel)。【事実】どちらも見る人からお題を募る | 手順が同じなので説明が要らず、変わる所だけ見る。次のお題が気になる | 次のお題の募集は続ける価値あり |
| **ループ** | Jake Fellman の Minecraft の 3D 短編。【事実】本人によるとループで 48 時間 1,500 万回、普段は 300〜400 万回。始めと終わりの止まったコマを合わせる。[vidIQ](https://vidiq.com/es/blog/post/double-youtube-watch-time-looping-shorts) | 終わりに気づかず 2 周目へ | 1 人の話で、短い動画の例。1 分を超える長めの動画では効きにくい【推測】 |
| **問いの連鎖** | [Vsauce](https://www.youtube.com/watch?v=jHbyQ_AQP8c)（【事実】問いが次の問いを開く語り口。[NPR](https://www.npr.org/transcripts/516704705)）、[Kurzgesagt](https://www.youtube.com/watch?v=JyECrGp-Sw8)（【事実】まず資料を読み専門家に確認。[公式](https://kurzgesagt.org/youtube/)） | 答えが次の疑問を生む | 答えの字幕の直後に次の疑問を置く |
| **言葉なしの 3D 連続もの** | Skibidi Toilet（【事実】Source Filmmaker、台詞なしで、2023-02 に Short で開始。[Know Your Meme](https://knowyourmeme.com/memes/skibidi-toilet)） | 言葉が要らず、次の回の展開が気になる。ただし「終わり方が理由」とは確認できず | 3D で語りなしでも連続ものは成り立つ |
| **言葉なしの実演** | [Primitive Technology](https://www.youtube.com/watch?v=P73REgj-3UE)（語りなしで道具や家を作る）、Khaby Lame（動きと表情だけ。[Africa Briefing](https://africabriefing.com/how-khaby-lame-became-tiktoks-silent-superstar/)） | 次の工程が絵で分かる。翻訳が要らない | 字を消しても話が分かるかを試験にする |
| **ゲーム開発者** | 開発の 1 分まとめ・バグ紹介は前の調査（同上）。今回の追加：冒頭を一番強い絵にする（1 節の最後の例） | 説明の前に絵で分かる | ロゴや説明から入らない |

## 4. 語りなし（音なしでも見られる）の字幕

- 【事実】Netflix の日本語字幕の基準：**1 秒 4 文字まで、横書き 1 行 13 文字まで**。[Netflix](https://backlothelp.netflix.com/hc/en-us/articles/215767517) 映画用の丁寧な基準で、短い動画の字幕は速くてよい余地がある【推測】
- 【事実】Szarkowska & Gerber-Morón 2018：英語・ポーランド語・スペイン語の 74 人で、**1 秒 12〜20 文字でも読めて絵も追えた**。日本語の話ではない。[PLOS ONE](https://omicsdi.org/dataset/biostudies-literature/S-EPMC6007935)
- 【事実】Verizon Media・Publicis 2019（米国 5,616 人、宣伝側の調査）：人前では 69% が音を切る、自宅などでも 25%。「字幕があると最後まで見やすい」は 80% だが本人の答えで、実測ではない。[3Play Media](https://www.3playmedia.com/blog/verizon-media-and-publicis-media-find-viewers-want-captions/)
- 【未確認】「85% は音なしで見る」は出どころが分からず、昔の Facebook の話。Reels の音ありの割合の公式の数字は見つからなかった。TikTok の Creative Center には音なしの広告は 15% 飛ばされやすいとある（検索の抜粋で読んだ）。**音なしで分かる作りにし、音ありの人にはご褒美を足す**のが無難
- 【事実】大事な所を目立たせる（学習の研究）：Alpizar ら 2020 の 29 実験で d=0.38。余計な物を減らす効果も Mayer の実験でくり返し確認。[メタ分析](https://rex.libraries.wsu.edu/esploro/outputs/journalArticle/A-meta-analysis-of-signaling-principle-in/99900601052901842) 学習の話で娯楽では未確認
- 【事実・二次】Reels 広告の安全域は上 14%・下 35%・左右 6% とする記事が多い。普通の投稿には公式の数字が無いという指摘も。Shorts の値も二次で、記事ごとに違う。[例](https://www.inro.social/tools/instagram-reels-safe-zone-checker) **実機で見て決める**
- 【未確認】テンポの Lang らの研究（1999）は書誌だけ確かめ、結果は読めなかった。「○秒に 1 カット」の確かな数字は見つからなかった

## 5. 比べ方
- Instagram は非フォロワーに先に出す Trial Reels があるらしい（【事実・二次】2024-12 開始、対象や時間は記事ごとに違う）。[TechCrunch](https://techcrunch.com/2024/05/31/instagram-tests-trial-reels-that-dont-display-to-a-creators-followers) 最初の 3 秒だけ変えた 2 本で比べられる
- 見る数字：Instagram は Skip Rate・維持率の線・送信、YouTube は Stayed to watch。公開の再生数では比べない。1 本の差は偶然もある

## 6. 見つからなかった物・読めなかった物
- 最初の何秒が完走率を決めるかを測った査読論文
- 公式の合格点（Skip Rate、Stayed to watch）
- Mosseri の「3 秒」の一次の発言、Reels の音ありの割合の公式の数字、Reels と Shorts の公式の安全域
- Kobayashi & Hsu の山型の研究、Menon & Soman 2002 の中身（書誌だけ）、Lang 1999 の結果、目標勾配の直接の再現
- 動画の中身（全部）。Indie Game Luke の [100 本の分析](https://www.youtube.com/watch?v=Pg_cZsMgBD0) は題と投稿者だけ確かめた
- Skibidi Toilet の本人の URL、Jake Fellman の動画の URL、タイタニックの動画の URL、$1 vs の本人の URL
- ログイン、投稿、ファイルのダウンロード、Unity と Blender の操作はしていない
