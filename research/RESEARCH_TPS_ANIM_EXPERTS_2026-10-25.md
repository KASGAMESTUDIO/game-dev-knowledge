# 調査：プロのスタジオ・専門家は TPS の動きをどう「なめらか・重い・自然」に見せているか（2026-10-25）

価格・規約は調べた時点（2026-10）の物。使う前に公式で確かめて。

外部の調べ物のまとめ。決定事項ではない。
きっかけ：ある Unity の TPS の試作の動きが「まあまあ。一流のゲームのようになめらかではない」と言われ、試した 2 つ（自作のイナーシャライゼーション＝差が分からない／歩きながら上半身だけで振る＝不自然）が見た目で効かなかった。TLOU2 と比べると、差が大きいのは**敵とのからみ・近い距離・寄るカメラ**で、振りの形ではなかった。
調べた範囲：**近接だけでなく、移動（歩き・走り・ダッシュ・歩き出し・止まり・振り返り・その場旋回・横歩き・しゃがみ・階段・乗り越え・カバー・待機）、被弾・よろけ・転倒・起き上がり、カメラ**も同じ重さで調べる。

- 【事実】＝読んだページに書いてあったこと（URL を付けた）
- 【二次】＝本人の資料ではなく、まとめサイト・AI 要約・ファンの説明で読んだこと（裏取りが弱い）
- 【推測】＝Claude の見立て
- 調べ済みなので短くした物：撮った動きの素材集、モーションマッチング（MxM）、イナーシャライゼーション（Gears of War）、TLOU2「Melee AI」（組み合う動き・合図・長い予兆）→ 同じ知識庫の research/RESEARCH_SMOOTH_MOTION_2026-10-25.md・research/RESEARCH_MELEE_MOCAP_2026-10-23.md・research/RESEARCH_NOTE_ATTACK_TELEGRAPH_2026-10-08.md（あれば）

注意：GDC Vault の講演の多くは会員だけが見られる。**講演の中身まで読めた物は少ない**。読めたのは主に、講演者本人が書いた文（Jonathan Cooper の AC3 の記録）、公式の説明書（Unreal・Unity）、日本の講演記事（GameBusiness・Game Watch・CGWORLD）。中身が読めなかった物は「題名と概要だけ」と書いた。

---

## 0. 先に結論（3 行）

1. プロは「重さ」を**動きの前（ため）と後（着地・止まり）**で出し、**真ん中（打つ・跳ぶ瞬間）は速く**している。操作の反応は早く返し、余韻は体に残す（AC3・Cooper・Ghost of Tsushima）。試作の「上半身だけで振る」が悪く見えたのは、この**ためと着地（脚と腰の体重移動）を消した**からだと考えられる【推測】。
2. 移動のなめらかさは「つなぎ方」より**専用の動き（歩き出し・止まり・振り返り・旋回）を用意し、足が地面ですべらないよう再生速度や歩幅を少しだけ合わせる**ことで出している（Unreal Lyra・RE2・For Honor）。
3. カメラは**近接で寄る・敵を画面に入れ続ける・決めの一撃で寄る**。被弾した敵は**後ろへ飛ばしすぎず、カメラの方へ向けて画面の中に残す**（AC3・Uncharted 4・God of War）。

---

## 1. 全体の考え方（専門家の原則）

### 1-1. Jonathan Cooper「ゲームアニメの 5 つの基本」（AC3・Mass Effect の元アニメーション監督、本『Game Anim』）
- 【事実】5 つの基本と中身の項目：
  - **Feel（手ざわり）**：反応、慣性と勢い、目に見える手応え
  - **Fluidity（なめらかさ）**：混ぜ方とつなぎ、継ぎ目のない繰り返し、**落ち着き（Settling）**
  - **Readability（読みやすさ）**：ゲームのカメラから見たポーズ、シルエット、ぶつかりと重心・バランス
  - **Context（場面）**：違いと均一さ、繰り返し、画面上の位置
  - **Elegance（無駄のなさ）**：単純な作り、手間に対する効果、共有と統一
  - 出典：https://www.gameanim.com/?p=52801
- 【推測】「Settling（動いた後に体が落ち着くまで）」は小さなチームの TPS で一番抜けやすい所。止まる・振り終わる時にすぐ待機へ戻ると軽く見える。

### 1-2. 12 原則のゲーム版（Cooper の本の抜粋、Game Developer 2019-05-13）
- 【事実】**予備動作（ため）**：少なすぎると攻撃が軽く、多すぎると操作が遅れて感じる。敵の攻撃は逆で、長いためは避ける時間になる。
- 【事実】**フォロースルー（振った後）**：プレイヤーには**振り終わる前に操作を返してよい**。余韻の動きは続けてかまわない。物理で引きずる動きを足すと少ない手間で出せる。
- 【事実】**ゆっくり始まりゆっくり止まる**：全部に要るわけではない。剣が最初から最高速だと軽く見えることがある。反応を良くするために**出だしは速く、重さは振った後に足す**のがよくあるやり方。
- 【事実】**誇張**：ゲームのカメラは遠いので、実際より大きく・長くポーズを見せる。
- 【事実】**タイミング**：振り終わりのポーズを少し止めると、プレイヤーに見える。
- 出典：https://www.gamedeveloper.com/production/the-12-principles-of-animation-in-video-games

### 1-3. プラチナゲームズ（CEDEC 2017、山口氏、『ベヨネッタ2』の中ボス）
- 【事実】動きを**「待機＝土台」「攻撃＝緊張」「ダメージ＝解放」**の 3 つに分けて、どれに当たるかを考えて作る。
- 【事実】**待機は中立に**：どの動きも待機から始まり待機へ戻るので、次の動きのじゃまをしない姿勢にする（攻撃的な構えを待機にしない）。
- 【事実】**攻撃は「わかりやすさ」**：リアルさに加え、見やすさ・避けやすさ、強弱（コントラスト）とリズム。空中でためてから落ちる攻撃は避けにくすぎて直した。
- 【事実】**ダメージ（やられ）はプレイヤーへのごほうび**：ダメージ量に応じて複数の動きを用意し、大きなダメージの動きは「勝てそう」という見通しを与える＝爽快感。
- 【事実】作り方：アニメーターとプログラマーが組んで、仮の動きをすぐ実機に入れて遊んで直す。
- 出典：https://cgworld.jp/feature/201709-cedec2017-platinum-3.html ・ https://cgworld.jp/feature/201709-cedec2017-platinum-4.html ・ https://cgworld.jp/feature/201709-cedec2017-platinum-5.html

---

## 2. 移動：歩き・走り・ダッシュ

### 2-1. Assassin's Creed III（GDC 2013 Animation Bootcamp「Animating the 3rd Assassin」、講演者 Jonathan Cooper 本人の記録）
- 【事実】目標は「**反応を良くしつつ、重さを失わない**」。新しい動きを大量に足す容量はなかった。
- 【事実】走り出し（スプリントの踏み出し）は、**足を地面に固定する処理（フットロック）、8 歩分の長い走りの繰り返し 2 本、体を傾けた走り 2 本**を混ぜ、**曲がる前・体重が移る前に足の置き場所を計算で先回りさせた**。
- 【事実】物理は「外から押されてだらんとする」使い方はやめ、**起伏のある地面への備えと、向きを変える時のひねり**だけに使った。
- 【事実】仕上げで**何歩分もある長い繰り返し（マルチステップ）**にして同じ動きの繰り返しを目立たなくし、**つなぎの動きをできるだけ多く作った**。遊びを録って後から切り替えの「引っかかり」を探す道具を使った。
- 【事実】AC3 の動きの 3 分割：**「かがむ姿勢で力をためる」→「2〜4 コマ目で実際の動作」→「着地で重さを見せる」**。重さは 1 と 3 に集中させ、ためが長すぎて反応が遅れる問題は技術で対処した。
- 出典：https://www.gameanim.com/2014/02/11/animating-3rd-assassin/ （1〜10 ページ。走りは 4 ページ、3 分割は 3 ページ、仕上げは 10 ページ）
- 【推測】短い走りの素材を使うと「同じ 1 歩の繰り返し」に見えやすい。長い繰り返しの動きに替える／傾きを足すのは、新しい仕組みなしでできる。

### 2-2. 足すべりを消す：再生速度と歩幅を「少しだけ」合わせる（Unreal の公式・Lyra）
- 【事実】**Distance Matching（距離合わせ）**：時間ではなく**進んだ距離**で動きを進める。歩き出し・止まり・着地に使う。
- 【事実】**Stride Warping（歩幅合わせ）**：実際の移動速度に合わせて足の間隔（歩幅）を変える。式は「歩幅の倍率＝移動速度÷動きの元の速度」。
- 【事実】Epic の技術ブログ（検索結果の抜粋で確認）：再生速度と歩幅の調整は**±15〜20％までが業界の目安**。それ以上は見た目が大きく落ちるので、**少し足がすべる方がまし**。
- 出典：https://dev.epicgames.com/documentation/en-us/unreal-engine/pose-warping-in-unreal-engine ・ https://dev.epicgames.com/documentation/en-us/unreal-engine/animation-in-lyra-sample-game-in-unreal-engine ・ https://www.unrealengine.com/tech-blog/adapting-lyra-animation-to-your-ue5-game（本文は 403 で読めず、検索の抜粋で確認）
- 【推測】Unity では Animator の再生速度（speed）を移動速度に合わせて ±15％程度で動かせば「距離合わせ」の簡易版になる。JU が移動速度とアニメ速度をどう決めているかは未確認。

### 2-3. モーションマッチング（調べ済み、要点だけ）
- 【事実】For Honor（GDC 2016 Simon Clavet「Motion Matching and The Road to Next-Gen Animation」）：歩き出し・止まり・曲がりのつなぎを手で整理せず、**数分間走り回った記録をそのまま入れて**、毎コマ「今の姿勢と、これからの進み方に一番合う瞬間」を探す。https://gdcvault.com/play/1022985/Motion-Matching-and-The-Road
- 【事実】バイオハザード RE:2（カプコン オープンカンファレンス RE:2019、CEDEC ではない）：歩き・走りの記録を**1 秒ずつの断片**に分け、足の位置と進む道が近い物を探してつなぐ。課題は目標の道の決め方、上半身の姿勢違いでの撮り直し、探す重さ。https://www.gamebusiness.jp/article/2019/11/01/16391.html
- 【事実】TLOU2（GDC 2021「Motion Matching in The Last of Us Part II」Michal Mach・Maksym Zhuravlov）：題名と概要のみ確認（「最初は熱狂、その後いらだち、最後は恐れ」）。中身は未読。https://www.naughtydog.com/blog/naughty_dog_at_gdc_2021
- 【二次】Mach 本人の作品集の説明（検索の抜粋）では、モーションマッチングは**移動が中心、乗り越え・近接・カバーにも**使った。

### 2-4. 少ない動き＋計算で作る（Overgrowth、GDC 2014 David Rosen「An Indie Approach to Procedural Animation」）
- 【事実】概要：とても少ないキー（Unity フォーラムの紹介では全部で 13 個）と簡単な計算で、操作によく反応しなめらかな動きを作る。中身の詳細は未読（動画は無料公開と Game Developer に記載）。https://gamedeveloper.com/design/video-an-indie-approach-to-procedural-animation ・ https://discussions.unity.com/t/an-indie-approach-to-procedural-animation-gdc-video-talk/538228

---

## 3. 歩き出し・止まり・振り返り（ピボット）・その場旋回

- 【事実】Unreal Lyra の**その場旋回**：回る角度と待った時間で旋回の動きを選ぶ。体（キャラ全体）が回っても、**足は回らないよう根元の骨を逆に回して打ち消し**、旋回の動きの中でだけ足を回す（足すべりを減らす）。歩き出しの時はその打ち消し量を「保持」、走りに入ったら「なめらかに 0 へ戻す」。https://dev.epicgames.com/documentation/en-us/unreal-engine/animation-in-lyra-sample-game-in-unreal-engine
- 【事実】Lyra の**歩き出し**：向き別の歩き出しを選び、距離合わせ（2-2）＋向き合わせ（4）を組み合わせる。
- 【事実】GDC「Animation Driven Locomotion for Smoother Navigation」の概要：**その場でくるっと向きを変える・足がすべる**と没入感が壊れる。https://www.gdcvault.com/play/1015614/Animation-Driven-Locomotion-for-Smoother
- 【二次】動き素材の販売サイトの説明：三人称アクションの移動の一式は、歩き出し・止まり、走り出し、**踏ん張って止まる走りの止まり**、90° と 180° のその場旋回などで、**全部で 40〜80 本**くらい。https://mocaponline.com/blogs/mocap-news/locomotion-system-design-guide
- 【推測】「まあまあ」に見える大きな理由の候補：**止まる時・180° 振り返る時の専用の動きが無く、走りから待機へ混ぜて戻している**。専用の「踏ん張り止まり」「180° 振り返り」を数本足すのは、仕組みを変えずにできる。

## 4. 横歩き（ストレイフ）

- 【事実】Lyra は**前後左右 4 方向**の横歩きだけを持ち、その間の角度は**向き合わせ（Orientation Warping）**で埋める：脚は進む方向へ向け、背骨をひねって上半身は元の向きのまま。https://dev.epicgames.com/documentation/en-us/unreal-engine/pose-warping-in-unreal-engine
- 【推測】JU の構え中の移動は 8 方向の混ぜ（ブレンドツリー）と思われる（未確認）。斜めで脚が交差して見える時は、この「脚だけ進行方向へ・上はひねる」の考え方が効く。

## 5. しゃがみ・忍び足

- 【事実】Ubisoft「IK Rig: Procedural Pose Animation」（GDC 2016、Alexander Bereznyak）：歩きの動きを計算でしゃがみ歩きやはしご登りに変える例（80.lv の紹介）。Game Anim の紹介では**例は事前に作った映像で、実際のゲーム内ではなかった**。https://gdcvault.com/play/1022984/IK-Rig-Procedural-Pose ・ https://80.lv/articles/how-ubisoft-revolutionises-animation-in-games
- しゃがみ・忍び足の手ざわりに絞った講演は**見つからなかった**。

## 6. 階段・坂・段差

- 【事実】RE2（橋本直樹氏「技術が生み出すゲームアニメーション」）：**2 本の骨の IK（足）**で、普通の歩きを坂・階段の歩きに見せる。**移動用の当たり判定と、見た目用（足を置く）の当たり判定を分けた**。全身 IK は PS4 で約 3 ミリ秒かかったので、**上半身だけに絞って 0.5 ミリ秒以下**にした。https://www.gamebusiness.jp/article/2019/11/01/16391.html
- 【事実】Unreal の Slope Warping：床の傾きに合わせて足の置き場所を直す（まだ開発中の機能）。
- 【事実】JU TPS 3 で確認：JU には足を地面に合わせる部品 `JUFootPlacement` と、それを一時的に止める `ForceNOFootPlacement` がある。
- 【推測】階段は JU の足合わせの設定と、iPhone での重さを確かめるのが先。新しく作る必要は低い。

## 7. 乗り越え・よじ登り・ドア・カバー

- 【事実】AC3：乗り越え（ボールト）は、スタントマンの足元で空気を噴いて滞空時間を伸ばす装置で撮った。**バランスを取ろうと腕を振る自然さ**が出た。よじ登りは速くすると重さが消えるので、**振った後の余韻を物理で足し、止まらずに勢いを残した**。https://www.gameanim.com/2014/02/11/animating-3rd-assassin/5/
- 【事実】Unreal **Motion Warping**：動きの一部の区間（窓）で、体の移動を目標の位置・向きにぴったり合うよう伸び縮みさせる。例は**段差に手をかける瞬間**と**パンチで相手の位置へ寄る**。https://dev.epicgames.com/documentation/en-us/unreal-engine/motion-warping-in-unreal-engine
- 【事実】Unity にも近い物がある：`Animator.MatchTarget`（指定した体の部位を、動きの何％〜何％の間に目標位置へ合わせる）。**Root Motion が有効で、一番下の層だけ、同時に 1 つだけ**。https://docs.unity3d.com/ScriptReference/Animator.MatchTarget.html
- 【事実】RE2：ドアの周りに 2 つの円を置き、その内外で**歩きからドアを握る動きへ、位置と向きを直しながら移る**。
- 【事実】FINAL FANTASY XV（CEDEC 2017、川地克明氏「障害物とのインタラクション制御手法」）：題名と概要のみ確認（障害物を自然に乗り越える処理）。https://www.4gamer.net/words/009/W00974/
- 【事実】JU にはカバーの仕組み（`JUCoverController`）がある（JU TPS 3 で確認）。
- カバーの手ざわりに絞った講演は**見つからなかった**。

## 8. 待機・呼吸・小さなゆらぎ

- 【事実】プラチナ：待機は**中立**（1-3）。
- 【事実】AC3：群衆の目は手で付ける時間がなかったので、**計算で「進む先を見る」目の動き**を入れ、少ない手間で見た目の 9 割を得た。https://www.gameanim.com/2014/02/11/animating-3rd-assassin/8/
- 【事実】Cooper の本：重ねる動き（表情・疲れなど）は**足し算の層（additive）**で入れることが多い。https://www.gamedeveloper.com/production/the-12-principles-of-animation-in-video-games
- 【推測】「疲れた呼吸」「ゾンビの方を見る目と頭」は全身の動きを替えずに重ねられる。ただし 10/25 の失敗（上半身だけ替える）とは違い、**体重移動を消さない小さな重ね**に限る。

---

## 9. 近接攻撃（バット）

### 9-1. 重さと反応の両立
- 【事実】AC3：撮った動きは**全部 15％速めるところから始め**、ポーズを大きく・タイミングを詰めて「プレイヤーの手で速く、強く当たる」ようにした。撮影はタイミングより**姿勢・体重移動・勢い**を重視し、後で切り貼りした。https://www.gameanim.com/2014/02/11/animating-3rd-assassin/7/
- 【事実】Ghost of Tsushima（PlayStation Blog、Sucker Punch）：**反応の良さが物理的な正しさより優先**。重い攻撃もいつでも取り消せる。速い攻撃は速く出る。https://blog.playstation.com/?p=332432
- 【事実】Cooper：振り終わる前に操作を返してよい（1-2）。
- 【推測】決まった振りの形は変えず、**「ため」と「振り終わりの踏ん張り」は残し、次の入力を受ける時刻を早める**（取り消せる窓）方向が合う。上半身だけで振る案は「ため＝腰と脚」を消したので逆効果だった。

### 9-2. 敵との距離と、つながり
- 【事実】Uncharted 4（Game Informer 2015、Jeremy Yates ら）：次の技を**ランダムではなく、2 人の位置関係に合う物を選ぶ（ポーズ合わせ）**。**敵を Drake の位置へすべらせて合わせることはやめ**、ぴったり同期させるのは**つかみ技だけ**。持っている武器で攻撃の動きが変わる。https://gameinformer.com/b/features/archive/2015/01/23/how-uncharted-4-is-taking-game-technology-to-the-next-level.aspx
- 【事実】RE2（橋本氏）：ゾンビのスコップ攻撃・ミアのチェーンソー攻撃で、**基準の面を回して、攻撃の軌道がねらった位置を通るように**曲げた。https://www.gamebusiness.jp/article/2019/11/01/16391.html
- 【事実】Motion Warping の「パンチで目標へ寄る」（7 章）。
- 【事実】Spider-Man（GDC 2019、Robert Coddington、Game Watch 記事）：敵の反応は**壁際など周りの環境で変わる**。とどめの動きは位置関係（地上・空中）ごとに用意し、**カメラの位置も複数**用意。https://game.watch.impress.co.jp/docs/news/1175860.html
- 【推測】TLOU2 との差「近い距離」は、**振り始めの数コマで敵の方へ少し寄り・向きを合わせる（吸い付き）**で縮められる。JU の攻撃が Root Motion かどうかで作り方が変わる（未確認）。

### 9-3. 敵（ゾンビ）の攻撃の見せ方
- 【事実】Ghost of Tsushima：反応できる速さには限界があるが、**読む（予想する）ことには限界がない**。連続攻撃の**1 発目は反応できる遅さ、2 発目以降は速くてよい**。複数の敵の攻撃を重ね、1 体が攻撃中にもう 1 体がためる。https://blog.playstation.com/?p=332432
- （予兆・合図は 10/08 の調査に詳しい）

### 9-4. ヒットストップ（当たった瞬間に止める）
- 【事実】桜井政博「ゲーム作るには」にヒットストップの回がある（TheTVDB の一覧で第 47 回「ヒットストップ 8 つの仕様」、2022-12-09）。**中身は未読**。https://www.thetvdb.com/series/masahiro-sakurai-on-creating-games/episodes/9498093
- （当たりの手ざわりは同じ知識庫の research/RESEARCH_HIT_FEEL_2026-10-10.md に詳しい）

### 9-5. つかみ・組み合う動き（調べ済み、要点だけ）
- 【事実】RE2「組技リターゲット」：ゾンビがレオンの首に噛みつく動きを、骨格の違うクレアにも使うため、**両腕など 4 か所＋噛みつき 1 か所**を合わせる点にして、ゾンビの手の位置を IK で自動で直し、**腰の専用の骨を動かして噛みつき位置を合わせ、足が床にめり込まないように**した。手作業なら 675 日の見込みを約 3 分の 1 に。https://www.gamebusiness.jp/article/2019/11/01/16391.html
- 【推測】体格の違う複数の主人公がいるゲームで、敵につかまれる動きを作るならこの「合わせる点＋IK」が要る。

---

## 10. 被弾・よろけ・転倒・起き上がり

- 【事実】Uncharted 4：やられの動きは**攻撃側の動きと切り離し**、**殴った角度と当たった場所**で選ぶ。少数の方向でなく、どの方向からでも対応する大きな動きの集まり。https://gameinformer.com/b/features/archive/2015/01/23/how-uncharted-4-is-taking-game-technology-to-the-next-level.aspx
- 【事実】Uncharted 4「Physics Animation」（GDC 2017、Michal Mach）概要：普段の動きの上に**物理の層を重ねて、なめらかさと勢いを足し、素材の数を減らした**。最初は物理が予測できず失敗、**動きで物理を予測どおり動かす方法**を見つけて解決。やられへの使い方は未確認。https://www.gdconf.com/news/see-naughty-dog-deconstruct-uncharted-4s-physics-animation-gdc-2017
- 【二次】God of War（GDC 2019 Mihir Sheth「Evolving Combat in God of War for a New Perspective」の AI 要約ページ）：近いカメラで敵が画面外へ消える問題に対し、**やられの後ろへの移動量を減らした**、**当てた敵をカメラの向きへ向けて飛ばす**、**空中に浮かせる高さに上限**、倒れる動きは物理まかせでなく**手で作った**。https://videohighlight.com/v/hE5tWF-Ou2k（講演の題名は https://gdcvault.com/play/1026085/Evolving-Combat-in-God-of で確認）
- 【事実】プラチナ：ダメージの大きさで動きを分け、大ダメージは爽快に（1-3）。
- 【事実】Ubisoft「Ragdoll Motion Matching」（GDC 2020、Simon Clavet）概要：物理の人形を学習させ、モーションマッチングの動きに付いていかせ、**押されても倒れずに立て直す**。https://gdcvault.com/play/1026712/Machine-Learning-Summit-Ragdoll-Motion
- 【二次】個人開発者の記録：やられのポーズを**上半身だけ**移動の上に重ね、当たった方向を 8 方向＋正面で選ぶ。https://swearsoft.itch.io/jackmclantern/devlog/76709/direction-based-hit-reaction
- 【事実】Dead Island 2 の FLESH（体のどこでも切れる・溶かせる、60fps 狙い）は紹介記事のみ。**やられの動きの講演は見つからなかった**。https://videogameschronicle.com/features/2023-dead-island-2
- 起き上がりに絞った講演は**見つからなかった**。

---

## 11. カメラ

- 【事実】AC3（Cooper）：カメラ担当のデザイナーを 2 人置いて全部作り直した。**「Precision Camera」＝キャラをできるだけ大きく映す肩越しカメラ**を足した（シューター以外では場面ごとの決まりが多く大変だった）。戦闘カメラは**戦っている者たちを枠に収め、主人公をほぼ中央に置き、敵が減るほど寄って緊張を上げる**。最後の一撃は**キルカメラが一気に寄る**。**スロー**も使った。https://www.gameanim.com/2014/02/11/animating-3rd-assassin/6/
- 【事実】Uncharted 4：戦闘カメラが**計算で Drake と敵を一番よく収める角度を探す**。プレイヤーは普段どおりカメラを動かせる。https://gameinformer.com/b/features/archive/2015/01/23/how-uncharted-4-is-taking-game-technology-to-the-next-level.aspx
- 【二次】God of War（上の AI 要約）：攻撃中の敵は**主人公の前の三日月の範囲**、待っている敵は周りの円に配置。**画面外の敵は矢印（赤＝攻撃が来る、白＝待機）**。横移動でカメラが目標を保つ補助、**攻撃の方へカメラが向き直る**。
- 【事実】God of War のカメラ（ノーカット）は別の講演（Dori Arazi「Creating a Deeper Emotional Connection」、Erica Pinto「Keyframes and Cardboard Props」）があるが中身は会員のみ。https://gdcvault.com/play/1025986/Creating-a-Deeper-Emotional-Connection
- 【事実】John Nesky「50 Game Camera Mistakes」（GDC 2014、Journey）：「カメラは失敗した時に一番目立つ」。間違いの例に**ゆれ過ぎ**、**歩きの動きに合わせてカメラが上下にはずむ**、**視野角（FOV）が狭すぎる**がある。動画は GDC の YouTube で無料（https://www.youtube.com/watch?v=C7307qRmlMI）。https://gdcvault.com/play/1021262/50-Camera ・ 例の出典は検索の抜粋【二次】
- 【二次】Squirrel Eiserloh「Juicing Your Cameras With Math」（GDC 2016）に基づく揺れの作り方（Bevy の公式サンプルの説明）：**「トラウマ」0〜1 の値**を当たるたびに足し、時間で減らす。揺れの強さは**トラウマの 2 乗**（小さい当たりはほぼ揺れず、大きい当たりだけ強い）。揺れは**なめらかな雑音（Perlin）**で、最大の角度・移動に上限。https://bevy.org/examples/camera/2d-screen-shake/
- 【事実】Unity Cinemachine：**Impulse**（当たった場所から波のように揺れを出し、カメラ側で受ける。強さを調整）、**Third Person Follow**（肩越しの位置、軸ごとの追従の遅れ＝damping）。https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/CinemachineImpulse.html ・ https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/CinemachineThirdPersonFollow.html
- **ダッシュ時に視野を広げる（FOV）**専門家の資料は**見つからなかった**【推測：よく使われるが、上の Nesky の「狭すぎる FOV」以外の根拠なし】。
- 【推測】JU などテンプレートのカメラを使っているなら、Cinemachine に替えるのは大きいので、まずそのカメラに「近接中は寄る・とどめで一瞬寄る・揺れをトラウマ式に」を足す方が早い。

---

## 12. 探したが見つからなかった・中身が読めなかった物（正直に）

- Uncharted 4「Animation Bootcamp: Animating Uncharted 4」（GDC 2017、Jeremy Yates・Almudena Soria）：概要のみ（下見・モーキャプ・**継ぎ目のないつなぎ**・試作）。https://gdcvault.com/play/1024309/Animation-Bootcamp-Uncharted-4-Naughty
- God of War「Animation Bootcamp: God of War」（GDC 2019、Bruno Velazquez）：概要のみ。https://gdcvault.com/play/1025836/Animation-Bootcamp-God-of-War
- Ghost of Tsushima「Master of the Katana: Melee Combat」（GDC）：題名のみ。中身は PlayStation Blog で代用。
- Spider-Man「Animation Bootcamp: Script to Screen」（GDC 2019）：ムービー中心。
- メタルギアソリッドV（FOX ENGINE）：GDC 2013 の記事はライティング・素材・服が中心で、**動きの講演は見つからなかった**。
- FromSoftware・RE4（リメイク）の近接・Days Gone の群れの動き・Alan Wake 2 の動き・Dead Island 2 のやられの講演：**見つからなかった**。
- FF7 リメイク（CEDEC 2020、原氏・岩澤氏）：IK で狭い所を通る・視線・ポーズ合わせ＋IK Rig の名前だけ確認。https://www.gameanim.com/2020/11/14/final-fantasy-vii-remake-animation-tech/
- CEDEC で TPS の移動・カメラの手ざわりに絞った講演：**見つからなかった**。

---

## 13. 近接のある TPS で手を付ける順の例

並べ方：（近接で戦う TPS で、見て分かる効果）÷（Unity＋テンプレート、スマホでの手間）。どれも【推測】。新しい数には名前と単位を付け、3 案を遊んで比べる前提。

| 順 | やること | 効果 | 手間 | 一言の理由 |
|---|---|---|---|---|
| 1 | **近接中はカメラが寄る＋とどめで一瞬寄る（キルカメラ）＋当たりの揺れをトラウマ式に** | 大 | 小〜中 | TLOU2 との差の「寄るカメラ」に直接効き、動きを作り直さずに済む（AC3・Uncharted 4・Eiserloh） |
| 2 | **振り始めの数コマで敵へ少し寄り、向きを合わせる（吸い付き）** | 大 | 中 | 差の「近い距離」に効く。Unity の MatchTarget か自前の寄せで、振りの形は変えない（Motion Warping・RE2） |
| 3 | **ゾンビのやられを「当たった向き」で選び、後ろへ飛ばしすぎず画面内に残す** | 大 | 中 | 当てた手応え＝ごほうびが見える。今あるやられの動きの選び方と移動量の調整が中心（Uncharted 4・God of War・プラチナ） |
| 4 | **止まる・180° 振り返る・その場旋回の専用の動きを数本足す** | 中〜大 | 中 | 「まあまあ」に見える移動の継ぎ目に直接効く。動きの素材（Mixamo 等）を探す手間が主（Lyra・For Honor の考え方） |
| 5 | **歩き・走りの再生速度を移動速度に ±15％だけ合わせる（足すべり減らし）** | 中 | 小 | 足が地面で止まって見えると重さが出る。15〜20％を超えない（Lyra の目安） |
| 6 | **振りは「ため・着地の重さ」を残したまま、次の入力を受ける時刻を早める（取り消せる窓）** | 中 | 小 | 「上半身だけ＝体重移動が消えた」失敗の逆の直し方。重さは残し反応だけ良くする（AC3・Cooper・Ghost） |
| 7 | **走りに傾き（JU の BodyInclination を調整）と長い繰り返しの走りを入れる** | 小〜中 | 小 | JU に傾きの機能がすでにある。AC3 の走りの作り方に近づく |
| 8 | 参考：モーションマッチングへの移行 | 最大 | 最大 | 全部の移動が良くなるがゲーム全体の作りに関わる大きい判断 |

次の一歩の案【推測】：1 と 2 は「カメラ」と「寄せ」だけで動きの素材が要らないので、ゲームのカメラで撮って前後を比べやすい。正しさ（敵との距離・つかみの位置）はログと撮影で確かめ、人には見た目と手ざわりを見てもらう。
