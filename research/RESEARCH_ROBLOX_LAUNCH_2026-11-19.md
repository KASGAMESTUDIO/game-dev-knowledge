# Roblox の公開と運営（2026-11-19 に調べた）
価格・規約は調べた時点の物。使う前に公式で確かめて。
外部の調べ物のまとめ。決定事項ではない。Roblox のゲームの「公開と運営」を決めるために調べた。規約はよく変わるので、使う前に公式をもう一度読む。

## 【事実】区分と年齢（2026-11 調べ）
- Roblox 公式 Content maturity：Minimal・Mild は Kids（5〜8歳）と Select（9〜15歳）に出せる。**Moderate は Select（9〜15歳）と16歳以上**。Restricted は年齢を確かめた18歳以上だけ。質問票に答えていないゲームは、誰も遊べないように止められる。作り手が「16歳以上だけ」と自分で決める設定はない（いくつかの中身の印は最低年齢を決める：仲間の集まり場・自由な絵など16歳以上）
  - https://create.roblox.com/docs/production/promotion/content-maturity
- 2026-04-13 の発表：Kids・Select のアカウントは 2026-06 はじめから。9〜15歳に出すには、作り手の本人確認（ID）・2段階の確かめ・Roblox Plus（月 4.99 ドル、2026-04-30 開始、Premium の代わり）が要り、選考がある。16歳以上は変化なし。2026 年のうちに IARC（ESRB・PEGI など）へ移る
  - https://about.roblox.com/newsroom/2026/04/introducing-roblox-kids-and-select-accounts
- 2026-01 から、チャットには全員が年齢の確かめが要る → チャットなしで遊ぶ人が多い。言葉なしの合図が大事
  - https://devforum.roblox.com/t/age-check-requirement-to-chat-now-live-globally/4226101

## 【事実】更新の間隔
- Roblox 公式 Content updates：多くのゲームは2週間〜1か月ごとに中身を足す。1回の準備は3週間ぶんの手間より少なく
  - https://create.roblox.com/docs/production/game-design/content-updates
- MM2・Adopt Me! は毎週金曜に更新、という記事あり（業者の記事。数字の根拠は弱い）

## 【事実】戻ってくる人の割合（GameAnalytics 2025 Roblox report、要約で確認。全文は未読）
- 次の日にまた来る人：真ん中のゲーム約10%、上位1%で約22%。7日目 約1.6% / 9%。30日目 約0.5% / 4.7%
- 1回の長さ：真ん中 約10分、上位5% 約17分、上位1% 約21分。6分未満のゲームは次の日がほぼ6%。19分以上は2けた
  - https://www.gameanalytics.com/reports/2025-roblox-report 、https://gamedevreports.substack.com/p/gameanalytics-key-roblox-and-roblox

## 【事実】Roblox の AI で作った物（2026-11 調べ）
- Cube の説明：Studio で作った物は自分の持ち物に入る。作った人が責任を持つ。Roblox の外で使ってよいかの公式の文は見つけられなかった
  - https://devforum.roblox.com/t/beta-cube-3d-generation-tools-and-apis-for-creators/3558947

## 【事実】名前の重なりの例
- ある Roblox のゲームの名前を Roblox の中だけで検索して決めたら、後で Steam に同じ名前の商用ゲームと、大学の教育用ゲームがあると分かった

## 【推測】ほかのゲームにも使えること
- 名前は Roblox の中だけでなく、**Steam・アプリの店・商標（J-PlatPat・USPTO）でも**検索してから決める。変えるなら公開の前が一番安い
- 公開は「非公開の試し → そっと公開 → 少額広告で次の日の数字を見る → 広げる」の順。次の日 15% 以上なら広げる、10% 未満なら作りを直す（目安）
- Moderate にして Select に申しこまなければ、16歳以上だけに出せる

## 追記：名前の調べ方（2026-11-19）
- 【事実】ネットの検索では出なかった名前が、Steam の店の検索（store.steampowered.com/api/storesearch/?term=名前&l=english&cc=US）では出た。Roblox は apis.roblox.com/search-api/omni-search?searchQuery=名前&sessionId=（適当なID）&pageType=all で、遊んでいる人の数まで見られる
- 【事実】候補の名前の中には、アメリカで商標が取られている物もあった（Justia の商標ページで確認できる）
- 【推測】名前の確かめは、①Steam の店の検索 ②Roblox の検索 ③ネットの商標の検索 ④J-PlatPat・USPTO の正式な検索、の順。①②は数分ででき、④は専門家に頼む
