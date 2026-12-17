# ロブロックスの流行り（2026-10-31 に調べた）

外部の調べ物のまとめ。決定事項ではない。Roblox の子ども向けゲームを考え直すために調べた。規約・数字は調べた時点（2026-10）の物。数字は集計サイトごとにちがい、時間でも変わる。使う前に Roblox 公式の Charts で確かめ直す。

## 【事実】いま上位のゲーム
- 2026-10 の同時接続の上位：Steal An Egg（たまごをぬすむ→ふ化→ペットがお金を生む→強化。7/25 公開）、Murder Mystery 2、Brookhaven RP、Blox Fruits、RIVALS、Tower Defense Simulator、Dress To Impress、Forsaken
  - 出典：https://livecounts.nl/roblox-charts/ 、https://clip.dor.gg/en/blog/roblox-popular-games-ranking 、https://bloxrant.com/roblox-top-earning-games 、https://adellion.com/roblox-simulator-games
- Steal An Egg は Grow a Garden と Steal a Brainrot の仕組みを組み合わせた物。名前だけで遊び方がわかる。8月に Roblox が生成AIの「brainrot」系やスクロール系をきびしくし、Steal An Egg は一時取り下げの報道もある
  - 出典：https://www.player.one/robloxs-steal-egg-beating-some-platforms-biggest-games-164086 、https://massivelyop.com/2026/08/29/roblox-clamps-down-on-gen-ai-brainrot-scrolling-games-after-steal-an-egg-goes-viral/ 、https://egamers.io/robloxs-no-1-game-steal-an-egg-was-pulled-hours-after-reaching-the-top/
- 99 Nights in the Forest（協力サバイバル・少しこわい）同時 1420 万人。Grow a Garden（のんびり育てる）同時 890 万人
  - 出典：https://www.pcgamer.com/games/survival-crafting/with-a-peak-player-count-of-14-2-million-99-nights-in-the-forest-has-an-audience-other-multiplayer-games-would-kill-for-to-find-these-behemoth-playerbases-you-need-to-be-on-a-platform-like-roblox/ 、https://gam3s.gg/news/grow-a-garden-hits-over-8m-users
- ジャンル：ロールプレイ・たまり場と、格闘（アニメ風）で上位15の半分以上。シミュレーター（集める・育てる）が一番かせぎやすい、という業界ブログの見方（公開データの裏付けはなし）。ホラーは小さいチームでも作りやすい
  - 出典：https://kitsblox.com/blog/popular-roblox-game-genres-2026 、https://www.exitlag.com/blog/roblox-game-genres-and-popularity/
- おすすめに出やすいのは、最大人数より「長く遊ぶ・友だちを呼ぶ」ゲーム、という分析（業界ブログ）
- 日本の小学生（ゲムトレ調べ・2026-06・367人）：遊んでいるゲーム 1位マインクラフト 31.8%、2位 Roblox 12.7%（前年 1.5%）。「友だちと集まる場所」として遊ばれている見方
  - 出典：https://gametrainer.jp/roblox-survey-2026/ 、https://gamebiz.jp/news/428620

## 【推測】ほかのゲームにも使えること
- 当たる型は「1行で説明できる名前」＋「集める→育つ→お金が勝手にふえる→強くなる」のくり返し＋友だちと同じ場所
- 他人の物をぬすむ・期間限定であおる、は子ども向けで「中毒の仕組みを使わない」方針なら合わない。仕組みの「集める・育てる・見せ合う」だけ借りる
- 生成AIの量産・brainrot は Roblox がきびしくしている。オリジナルのキャラと世界観は強み

## 追記（2026-11-02）：ロブロックス Studio の AI でモンスターを作ってみた（実際に試した）
- 【事実】Studio MCP の generate_mesh（文章からテクスチャ付きメッシュ）で、生き物を7回作り4回成功。maxTriangles 5000〜8000 で作れた。segmentation=explicit で「head, body, tail, front left leg…」と指定すると、その名前の MeshPart に分かれて出てくる（最大8パーツ）
- 【事実】「fangs」「wolf-like」「sharp horns and bone armor」「strong beast」を含む文は "Moderation failed" で止まった。「majestic … like a lion, curved horns, decorative armor」「cute … furry pet」は通った
- 【事実】成功すると publishedAssetId が返る（アカウントにアセットとして登録される）
- 【事実】同じ子の子ども→大人を別々に頼むと、色と目印（頭の芽）は引きつがれたが、体つきは大きく変わった（丸い子 → 細いキツネ型）
- 【推測】種類ごとのデザイン表（色・目印パーツ・シルエット）を先に決めて文に入れると、そろえやすい。動きは体の型ごとに作る必要がある
- 【事実】（2026-11-02 追試）generate_mesh で止められた言葉の例：heroic, guardian, sharp, muscular, armor（2回とも止められた文に入っていた）。通った言葉：majestic, legendary, decorative gold plates, emerald gem, crystal leaves。種類ごとに「色・目印パーツ」を同じ言葉で毎回入れると、子ども→大人3つが家族に見えた。体の形（4本足／2本足）は文だけでは守られないことがあった

## 追記（2026-11-02）：AI の生き物に骨を入れてロブロックスで動かす流れ（実際に通した）
- 【事実】Studio の AI（generate_mesh, segmentation=none）で1つの体を作る → AssetService:CreateEditableMeshAsync / CreateEditableImageAsync で形（頂点・面・UV）と色（1024×1024 RGBA）を読める → HttpService.PostAsync で手元の受け手（127.0.0.1）へ送れる（1回 1024KB まで。HttpEnabled を一時オンにして戻した）
- 【事実】Blender 5.2 を -b（画面なし）で動かし、OBJ を読み、4本足の骨（体・首・頭・しっぽ・足ごとに もも/すね/足先）を自動で置き、ARMATURE_AUTO で全頂点に重みが付いた。FBX を書き出し、Studio の Import（⌘M）で骨18本入りの1モデルとして入った
- 【事実】読みこみ時、大きさが100倍・向きが90度ねていた（FBX の単位と軸）。Studio で ScaleTo(0.01) と X 軸90度で直した。Bone.CFrame を変えると編集画面でも皮ふが曲がった
- 【事実】AI の体は前後どちらが前か決まっていないので、上30%（頭）の重心が全体の重心よりどちらにあるかで前を決めた
- 【推測】Blender の FBX 書き出しを global_scale 0.01・軸の設定を直せば、Studio 側の手直しはいらなくなる
- 【事実】（2026-11-02）EditableMesh には AddBone（{Name, CFrame, ParentId, Virtual=false} が要る。Virtual を書かないと "Missing bone Virtual value"）・SetVertexBones・SetVertexBoneWeights があり、Blender の重みを入れて AssetService:CreateMeshPartAsync(Content.fromObject(em)) で骨入り MeshPart が作れた。Bone インスタンスを同じ名前で MeshPart の下に作ると、皮ふが曲がった
- 【事実】Studio MCP の execute_luau から AssetService:CreateAssetAsync(EditableMesh, Mesh) は "CreateAssetAsync and CreateAssetVersionAsync are not available yet" で使えなかった（2026-11-02）。ローカルのプラグインなら使えると書かれているが未確認
