# ロブロックスのかせぎ方と、年上の人にも遊ばれる育成ゲーム（2026-11-01 に調べた）

外部の調べ物のまとめ。決定事項ではない。価格・規約は調べた時点の物。使う前に公式で確かめて。
モンスター配合（育成）型の Roblox ゲームを、高校生・大人にも遊んでもらい、収益も出すために調べた（2026-11 調べ）。規約・料率・条件はよく変わる。使う前に create.roblox.com と DevForum で確かめ直す。
例として、やさしい売り方の方針（Robux ガチャなし・買わせる画面なし・期間限定であおらない・毎日の義務なし・閉じている間の損なし）を守る前提で書いた。連続ログインの報酬のように、方針はゲームごとに見直してよい。

## 【事実】公式のかせぎ方（2026-11 時点）

### Game Pass（一度買えばずっと使える）
- 自分のゲームで売れば、払われた Robux の 70% が作った人に入る。ほかの人のパスを売ると 10% の紹介料
  - 出典：https://create.roblox.com/docs/en-us/production/earning-on-roblox
- 地域ごとの値段（Regional Pricing）が 2025-04 にパスから始まった。今は「Managed Pricing」（値段の自動調整＋地域ごとの値段）を Creator Hub で一度オンにするだけ。VPN の人には一番高い値段が出る。地域で値段がちがうと、交換・おくり物で差額をもうける人が出る危険がある
  - 出典：https://create.roblox.com/docs/production/monetization/managed-pricing 、https://devforum.roblox.com/t/introducing-regional-pricing-for-passes/3621382 、https://about.roblox.com/de/newsroom/2025/04/roblox-launches-regional-pricing-for-in-experience-items
- 値段の自動調整（Price Optimization）は 30日で 6万回以上の取引がある所だけ（2025-04 時点の条件。今は未確認）

### Developer Product（何度でも買える）
- 70% が作った人に入る（Game Pass と同じ）。地域ごとの値段は、値段をスクリプトで出す形にすれば使える（GetUsersPriceLevelsAsync）
  - 出典：https://create.roblox.com/docs/production/monetization/managed-pricing

### Creator Rewards（Premium Payouts の代わり。2025-07-24 開始）
- 「Premium の人の遊んだ時間」で払う仕組み（Engagement-Based Payouts）は終わった
- ①毎日の遊び：Active Spender（Robux を使う人）が 1日10分以上遊ぶと 5 Robux。その人がその日に開いた最初の3つのゲームだけ
- ②新しい人を連れてくる：新しい人・60日以上来ていなかった人が、ゲームのページへのリンクか名前検索で来て10分遊ぶと、その人の最初の2か月の Robux 購入（最初の $100 分）の 35% がもらえる。どこで買っても入る
- 60日の保留のあと払われる。上限なし。全部のゲームが自動で入る。DevForum では「減った」という声が多い（個人の話）
  - 出典：https://devforum.roblox.com/t/creator-rewards-is-live/3838257 、https://devforum.roblox.com/t/introducing-creator-rewards-earn-more-by-growing-the-community/3777628 、10-K：https://www.sec.gov/Archives/edgar/data/1315098/000131509826000024/rblx-20251231.htm

### Roblox Plus（2026-04-30 開始、Premium の新規受付は終了）
- 月 $4.99。ゲーム内の物の割引（割引分は Roblox が払うので、作った人の取り分は同じ）、有料のプライベートサーバーが無料、交換・アバターの売り買い
- 作った人への払い：Plus の人が自分のゲームの有料プライベートサーバーで30日に合計60分以上遊ぶと、1人あたり最大 100 Robux／月（その人が一番遊んだ5つまで）。ゲームから Plus の加入をすすめる API（PromptRobloxSubscriptionPurchase）で入った人は、最初の3か月に 250 Robux／月（最大 750）
- 2026-09-24 から、Plus の無料プライベートサーバーは1ゲームに1つまで
- Q3 2026：Plus は数百万人。Plus の人は遊ぶ時間が2倍、Robux を使うのが7倍
  - 出典：https://about.roblox.com/newsroom/2026/04/introducing-roblox-plus-subscription 、https://devforum.roblox.com/t/introducing-roblox-plus/4567894 、https://devforum.roblox.com/t/changes-to-roblox-plus-private-server-limits/4739922 、Q3 2026 株主向けの手紙：https://www.sec.gov/Archives/edgar/data/0001315098/000162828026068235/ex991-q32026earningsshar.htm

### プライベートサーバー（VIP サーバー）
- 無料か、月いくらの Robux。公開ゲームだけ。値段を変えると今の契約が全部切れる。13歳未満は設定しだいで入れないことがある
  - 出典：https://create.roblox.com/docs/production/monetization/private-servers
- 取り分は 10%（作った人）という古い話あり（未確認）

### ゲーム内サブスク（Experience Subscriptions）
- 月ごとの契約。お金（現地通貨）なら決まった5つの値段から選ぶ（あとで変えられない）。RDC 2025 から Robux でも売れる（最低 49 Robux、値上げは60日ごと、30日前に知らせる）。1ゲーム50個まで。金・銀・銅のような段階分けはまだできない
  - 出典：https://create.roblox.com/docs/production/monetization/subscriptions 、https://devforum.roblox.com/t/let-your-players-pay-for-subscriptions-within-experiences-in-robux/4552995
- 取り分の細かい数字は未確認

### ごほうび動画広告（Rewarded Video）・Immersive Ads
- 作る人：13歳以上・2段階認証・本人確認・「成熟度と規則の質問票」の承認。ゲーム：公開、月の訪問者 2000人以上
- 見る人は 13歳以上だけ。プレイヤーが自分でボタンを押した時だけ。ごほうびを先に書く。見たらすぐわたす。進むための関門にしてはいけない。ごほうびは「普段 Robux で売っている Developer Product」で、ランダムは不可。目安 3〜10 Robux 分
  - 出典：https://create.roblox.com/docs/production/promotion/rewarded-video-ads 、https://devforum.roblox.com/t/more-creators-can-now-use-rewarded-video-ads/3838678 、https://create.roblox.com/docs/production/monetization/immersive-ads
- Q3 2026：売上上位100のうち 70% 以上がスポンサー広告を使用。ごほうび動画を使うゲームの 20% 以上は、ゲーム内の収入の 10% 以上が広告から。スキップできる動画広告も予定
  - 出典：Q3 2026 株主向けの手紙（上記）

### アバターの物（UGC）をゲーム内で売る
- 自分のゲームで自分の UGC を売ると 70%（作った人 30%＋売った場所 40%）。ほかの人の UGC を売っても売った場所の 40% が入る
  - 出典：https://create.roblox.com/docs/en-us/get-started/monetization.md
- 本物のグッズ（ぬいぐるみ等）：2025-05 から Shopify と組んでゲーム内で売れる。買えるのは米国13歳以上（テキサスは18歳以上）。売る人は18歳以上・本人確認・Shopify の店。Roblox は本物の物の売上から取らない。PolicyService に IsEligibleToPurchaseCommerceProduct がある
  - 出典：https://about.roblox.com/newsroom/2025/05/roblox-launches-shopify-integration-amp-licensing-program 、https://devforum.roblox.com/t/expanding-how-commerce-can-help-you-earn-and-grow-your-communities/3651181 、https://create.roblox.com/docs/reference/engine/classes/PolicyService

### DevEx（Robux を本物のお金にかえる）
- 2025-09-05 から $0.0038／Robux（前は $0.0035。それより前にかせいだ分は前の値段）
  - 出典：https://www.businesswire.com/news/home/20250905587466/en 、https://gam3s.gg/news/roblox-increases-creator-payouts
- 2026-06-08 から、本人確認した米国18歳以上の人が「条件に合うゲーム」で使った Robux は 42% 高い（約 $0.0054）。対象は Game Pass、Robux サブスク、一部の物、プライベートサーバー。条件は R15 アバターを使う、Roblox が「新しい（novel）・深い遊び・独自の見た目」と認めるゲーム。くわしい条件は公開されていない（未確認）
  - 出典：https://about.roblox.com/newsroom/2026/04/roblox-fuels-high-fidelity-games-over-18-players-increases-qualifying-devex-rate-42 、https://www.tubefilter.com/2026/05/01/roblox-hikes-developer-earnings-by-42-but-only-if-they-make-games-aimed-at-adults/amp/
- 2025年の作った人への支払い合計 $15.03億（2024年 $9.23億）
  - 出典：https://www.sec.gov/Archives/edgar/data/1315098/000110465926044380/rblx-20251231xars.pdf

### ランダムの有料アイテム（ガチャ）と地域の決まり
- Robux や Robux で買えるお金でランダムな物を売るなら、買う前に確率を出す。PolicyService の ArePaidRandomItemsRestricted が true の人には使わせない・その結果の交換もさせない。ブラジルは18歳未満は不可、イギリスも18歳未満は不可、オランダ・ベルギーは価値のちがうランダムの物が不可
  - 出典：https://create.roblox.com/docs/production/monetization/paid-random-items 、https://devforum.roblox.com/t/update-on-paid-random-items-restriction-for-uk-users-under-18/3072183 、https://en.help.roblox.com/hc/cs/articles/48706630819476-Brazil-Digital-ECA-Updates
- 韓国で有料の物の交換に制限という話（コミュニティの投稿のみ、未確認）
- Robux の送り受け（Plus）は、本人確認した18歳以上でないと毎回保護者の承認が要る

## 【事実】にた育成ゲームが売っている物（2026-11-01 に Roblox の公開 API で取得。値段は Robux）
| ゲーム | 主な売り物（ランダムでない物） | ランダム・運の物 |
|---|---|---|
| Creatures of Sonaria（同時約2.2万） | 生き物を直接買う（28種、49〜699。ランダムなし）、生き物の置き場 +1（199、他人にもおくれる）、取引の店の枠 +2（49）、イベント中の「稼ぎ・突然変異の確率」アップ（99〜499）、話（Lore）のセット（899〜1599）、はじめのセット（349） | 突然変異の確率アップ（運を買う） |
| Dragon Adventures（同時約0.9万） | VIP（300）、大きいかばん（500）、建築の拡張（400）、アクセサリー複数（175）、ドラゴンのかざりセット多数、時間つき強化（6〜179）、ふ化を早める台、季節パスの段飛ばし、広告で見られるセット（Ad Bundle） | Lucky Egg（レアが出やすい）、たまご（40〜750） |
| Adopt Me!（同時約24万） | ペット置き場 +1（295）、VIP（480）、家・乗り物、ペットを飛ばす／乗る薬（255/130）、交換の出品枠 +1（49）、決まったペットを直接（169〜680） | たまご（ランダム）、ログイン報酬2倍（10） |
| Grow a Garden（同時約3.1万、ピーク時はずっと多い） | ペットの置き場・装備数 +1（〜1699）、かざりの枠、たまごの数 | 「Exotic」の種・箱（ランダム）。2025-05 だけで $1200万の売上という報道 |
| Loomian Legacy | Roaming Charm（450、出会う確率2倍）、Gleaming Charm（400）、Ability Charm（350）、Rally Charm（400）など、ずっと効くお守り | 確率を上げるお守り（戦いの強さは直接は買えない） |
- 出典（API）：https://apis.roblox.com/developer-products/v2/universes/{universeId}/developerproducts 、https://apis.roblox.com/game-passes/v1/universes/{universeId}/game-passes （Sonaria=1831550657、DA=1235188606、Adopt Me=383310974、Grow a Garden=7436755782）
- Sonaria の Robux 生き物は「ランダムなし」で直接買う：https://sportskeeda.com/roblox-news/creatures-sonaria-all-robux-creatures-dev-creatures
- Loomian Legacy のお守り：https://loomian-legacy.fandom.com/wiki/LoomiBoost_and_Game_Pass
- Grow a Garden：$1200万（2025-05）https://www.calcalistech.com/ctechnews/article/dj4lxef8r 。元スクウェア・エニックスの人が「少し悪い（somewhat evil）」と批判（早く育つ・他人の畑からぬすむのにお金）https://www.gamesradar.com/games/simulation/former-square-enix-exec-says-viral-roblox-hit-grow-a-garden-is-somewhat-evil-do-you-wanna-pay-to-grow-this-faster-do-you-wanna-pay-to-steal-this-from-someones-garden 。「お金なしでもペット枠は増やせる」という反論も https://www.gamezebo.com/walkthroughs/is-grow-a-garden-f2p-friendly/
- コミュニティの「お金で勝てる」評判は、しっかりした出典が見つからなかった（Sonaria・DA とも未確認）。Loomian の色ちがいは eBay で $47〜150 で売られている（ゲーム外の取引）
- 本物のぬいぐるみ（plush）を公式に売っているかは今回わからなかった（未確認）

## 【事実】遊んでいる人の年れい
- Q3 2026（2026-09-30 まで7日、年れい確認ずみの人からの推定）：13歳未満 34%、13〜17歳 37%、18歳以上 29%（米国は 37%）。Q2 は 18歳以上 27%（米国 33%）
- 年れい確認をすませた人：全体の 64%、13〜17歳の 80% 以上。米国・英国 75%、オーストラリア 80%
- DAU 1.38億（前年比 -9%）、ブッキング（売上の予約）$16.97億（前年比 -12%）。米国18歳以上の DAU +18%、18〜34歳 +26%
  - 出典：Q3 2026 株主向けの手紙 https://www.sec.gov/Archives/edgar/data/0001315098/000162828026068235/ex991-q32026earningsshar.htm 、Q2：https://respawn.outlookindia.com/gaming/gaming-news/roblox-q2-2026-revenue-soars-36-to-15b-despite-bookings-miss
- 米国の18〜34歳は、18歳未満より約 50% 多くお金を使う
  - 出典：https://about.roblox.com/newsroom/2026/04/roblox-fuels-high-fidelity-games-over-18-players-increases-qualifying-devex-rate-42
- 参考（古い）：Q3 2025 は DAU の約3分の2が13歳以上（自己申告）、時間の 68% が13歳以上
  - 出典：https://www.sec.gov/Archives/edgar/data/1315098/000131509825000326/ex991-q32025shareholderl.htm
- 2026-01 から、チャットには顔などでの年れい確認が必要

## 【事実】成熟度ラベルと年れい別アカウント（17歳以上の区分は今はない）
- 2026-06 から年れい別アカウント：Roblox Kids（5〜8歳、資料により9歳）、Roblox Select（9〜15歳）、ふつう（16歳以上）
- ラベル：Minimal・Mild → Kids と Select。Moderate → Select と16歳以上。Content May Vary → 年れい確認した16歳以上。Restricted → 本人確認した18歳以上だけ（強い暴力・リアルな多い血・恋愛・お酒・強い言葉）
- Kids・Select に出すには、ラベルだけでなく質問票を全部うめる・追加の審査（作った人の確認、16歳以上による確認、自動の審査）が要る。通らないと Kids・Select のおすすめに出ない
- Mild：消えるやられ方などリアルでない暴力、リアルでない血、軽いこわさ（ジャンプスケア等）。Moderate：リアルな見た目の暴力・軽いリアルな血・中くらいのこわさ
- 2026 年中に国際年齢区分（IARC）の形に移る予定という報道（未確認）
  - 出典：https://create.roblox.com/docs/production/promotion/content-maturity 、https://techcrunch.com/2026/04/13/roblox-introduces-kids-and-select-accounts-for-age-appropriate-access-to-games-and-chat/ 、https://thenextweb.com/news/roblox-age-gated-account-tiers-kids-select-child-safety

## 【事実】年上の人が好む物（しっかりした調査は見つからなかった）
- 米国の18〜34歳のゲーマーの 19% が Roblox を遊ぶ（2024-03 調査）https://statista.com/statistics/1376643/usa-adults-roblox-reach-age
- 大人向けのおすすめ記事では、Deepwoken（きびしい成長・ソウル系）、Retail Tycoon 2（競争）、交換の経済、たまり場が名前に出る（編集者の意見で、調査ではない）https://dataconomy.com/2025/08/06/best-roblox-games-for-adults-not-just-for-kids
- 交換・集める・人との交流が、年上の子に Adopt Me! が遊ばれる理由という見方（質の低い出典、未確認）

## 【推測】ほかのゲームにも使えること
- 年上の人は「お金を多く使う＋18歳以上は DevEx が 42% 高い（条件あり）」。ただし子どもも多いので、Kids・Select の審査に通る Mild に収めると両方に届く。Restricted にすると子どもが全部いなくなる
- やさしい売り方の方針と合う物：見た目（色・かざり・牧場の家具）、置き場や枠の追加、VIP サーバー、Plus をすすめる（ボタンを1つ置くだけ、押し付けない）、自分で押す広告で少しのごほうび、Creator Rewards（遊んでもらうだけで入る）
- やさしい売り方の方針とぶつかる物：ランダムのたまご・箱（ガチャ）、運・確率を買う物（Lucky Egg、確率アップのお守り。ランダムな物の確率を上げる＝ガチャに近い）、季節パス・イベント中だけの強化（期間限定）、ログイン報酬2倍（毎日の義務を強める）、時間つき強化（時間切れであせらせる）
- 「新しい人を連れてくる」報酬（35%）は、ゲームのリンクを配ったり名前で検索されたりした時だけ入る。名前を検索しやすくし、SNS や配信でリンクを出すと得
- 年上の人には、むずかしいボス、数字を詰める育成（配合の計算）、記録・ランキング、見た目の作りこみ、見せ合える牧場。対人戦は人数がそろってから
