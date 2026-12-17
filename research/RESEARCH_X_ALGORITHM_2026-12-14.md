# X のおすすめの仕組み（公開コードで確かめた事）2026-12-14

価格・規約は調べた時点の物。使う前に公式で確かめて。
外部の調べ物のまとめ。決定事項ではない。

出典：github.com/xai-org/x-algorithm（Apache 2.0、2026-12-11 の版）。値は変わるので使う前に取り直して `home-mixer/params/param.rs` を見る。README には「本番の値はコードと違う事がある」とある。

## 【事実】新人優遇（2026-12 調べ、home-mixer/scorers/author_cold_start.rs）
- 対象：フォロワー 5万以下（ColdStartFollowerCap = 50000）
- 投稿から 2時間以内（ColdStartMaxPostAgeSecs = 7200）
- 表示 200 回未満（ColdStartImpressionThreshold = 200）
- おすすめの 15〜16 番目へ引き上げ（ColdStartSlotMin/Max）。既定は入（EnableViewerColdStart = true）、利用者を組に分けた試験の形

## 【事実】点の項目（README・xai-value-model/scoring.rs）
- プラス：いいね・返信・リポスト・引用・共有（DM・リンク）・写真を開く・動画を開く/見た時間・クリック・プロフィールを見る・滞在時間
- マイナス：興味なし・ミュート・ブロック・報告・すぐ飛ばされる（not dwelled）
- ブックマークは項目に無い
- 重みは「その人がその行動をする予測の確率」に掛かる。生の数には掛からない
- 同じ人の投稿が1人の画面に続くと下がる（author_diversity）
- 48 時間を過ぎた投稿は候補から外れる（AgeFilter）
- フォローしていない人の返信・リポストは外れる（OONRetweetReplyFilter）

## 【推測】使い方
- 見られる時間に1本出し、2時間は続けて出さない
- 写真を開く・動画を見続ける・プロフィールを見る、が点になるので、開きたくなる絵と、見続けられる動画が効く
- 「4段階の審査」「雑談で専門性が下がる」「保存が決め手」「1,700字」などの攻略ポストはコードに根拠なし（12/14 確認）
