# 調べ物：TPSのUI・HUD／タッチ操作／コントローラー操作（2026-10-25）

価格・規約は調べた時点（2026-10）の物。使う前に公式で確かめて。

調べた人：Claude Code。外部調査のまとめで、**決定事項ではない**。

書き方の約束：【事実】＝出典に書いてあったこと（多くは検索結果の抜粋・ページ要約で読んだ。全文を読めた物は「全文」と書く）。【推測】＝Claudeの考え。数値は出典どおりに写した。

---

## 先に結論（5行）

1. **ホラーのHUDは「必要な時だけ出す」が主流**。Dead Space は体力を背中の背骨に表示（＝ダイエジェティックUI：画面の上ではなくゲーム世界の中の物に表示するUI）、RE2 は HUD をまるごと消す設定、TLOU2 は場面ごとに出し入れ。写実寄りの協力ホラーなら「普段は何も出さず、撃つ・撃たれる・仲間が倒れる時だけ出す」が合う【推測】。
2. **タッチ操作の公式の型は Apple が示している**（全文を読めた）：よく押すボタンは**44×44pt以上**、メニューは**28×28pt以上**、左半分どこでも移動スティック（浮動スティック）、右半分は**仮想スティックでなく指で直接カメラを回す**、使えないボタンは隠す、拾うボタンは物が近い時だけ出す、押した手応えは光・音・振動で。
3. **iPhone版RE4・Village・Death Stranding の評価は「タッチは据え置き機のパッドを画面に貼っただけで戦闘では使えない」**。成功しているのは CoD Mobile・PUBG Mobile の「自動射撃」「ボタン位置・大きさ・透明度を自由に変える」「ジャイロ照準」。タッチ専用に作り直す必要がある。
4. **仲間の状態は L4D 型（壁越しの輪郭＋色で体力）が4人協力の定番**。色だけに頼らず形・点滅でも区別する（色覚の配慮）。
5. **コントローラーの基準値**：Unity Input System の既定デッドゾーン（スティックの中心付近を無視する範囲）は **0.125〜0.925**、記事の典型値は **0.1〜0.2**。ボタン表示は「今触った機器」に合わせて切り替える。決定ボタンは機種で位置が違う（GameSirのSwitch配置に注意）。

---

## 1. HUDの設計

### 1-1. Dead Space（ダイエジェティックUIの代表）
- 【事実】体力は主人公の背中、背骨に沿った棒で表示。画面のHUDではなくスーツの一部。出典：https://www.hudsandguis.com/2012/08/22/dead-space-2-diegetic-interface-design
- 【事実】GDC 2013 Dino Ignacio 講演「Crafting Destruction」。体力・持ち物・武器選択・道案内（ロケーター）をゲーム内の RIG（スーツ）で見せた。狙いは「プレイヤーとゲームの間の安全な壁を取り除く」。出典：https://gamedeveloper.com/design/video-designing-i-dead-space-i-s-immersive-user-interface （講演動画そのものは見ていない。紹介記事のみ）
- 【事実】Dead Space 以後のダイエジェティックUIの流れをまとめた記事あり。出典：https://giantbomb.com/users/3929/articles/markers-iii-diegetic-ui-since-dead-space （見出しのみ確認、本文は未読）
- 【推測】TPSは背中が常に見えるので、背中表示が成立する。写実寄りのゲームなら「キャラの体に血・服の破れ・息づかい・足を引きずる」で体力を見せ、数字や棒は弱った時だけ出す形が合う。

### 1-2. The Last of Us Part II（場面で出し入れ＋アクセシビリティ）
- 【事実】HUDは「空間的」で、状況に応じて出たり消えたりする型として紹介されている。出典：https://kotaku.com/how-we-made-the-last-of-uss-interface-work-so-well-1571841317 周辺の検索結果（TLOU2そのものの設計者インタビューは見つからなかった）
- 【事実】1作目のUIは発売8か月前でも定まっていなかった。流れは「線画→実装→作り直し→見た目の仕上げ」（UIデザイナー Alexandria Neonakis の寄稿）。出典：同上 Kotaku
- 【事実】Naughty Dog の求人には「機能的で最小限、物語に深く組み込まれたUI」と書かれている。出典：https://job-boards.greenhouse.io/naughtydog/jobs/5601035004
- 【事実】アクセシビリティ設定は60以上（下の1-7）。

### 1-3. RE2（HUDを消す選択肢）
- 【事実】オプション→表示でHUD表示を切り替え可能。消すと下の表示・弾数・拾う／調べるの案内も消える（別々には消せない）。出典：https://www.gamerevolution.com/?p=485635
- 【事実】Capcom公式の理由説明は見つからなかった。理由は「弾の残りが分からない怖さ・迷う怖さで現実味が増す」というプレイヤー側の説明のみ。
- 【推測】「HUDなし」設定を用意すると、配信・宣伝の撮影にも使える。

### 1-4. MGSV（マーカーを消せる）
- 【事実】マーキング（敵に印を付ける）は旧作のレーダーの代わりで、偵察・計画用。リフレックス（見つかった瞬間のスロー）とは別。どちらも設定で切れる。出典：https://www.metalgearinformer.com/new-mgsv-ground-zeroes-info-marking-system-can-be-switched-off-improved-ai-on-hard-difficulty-and-more/ ／ https://www.metalgearinformer.com/metal-gear-solid-vs-marking-system-is-not-comparable-to-splinter-cells-mark-execute-kojima-productions-says/
- 【事実（ユーザー報告）】マーカー表示を切っても地図には残る。オンラインでは味方のマーカーも消える。出典：https://steamcommunity.com/app/287700/discussions/0/364039531226332018
- 【事実】Ground Zeroes のプレビューでは HUD が少ないと書かれた。公式の「最小HUD」プリセットは確認できなかった。

### 1-5. Left 4 Dead（仲間の輪郭）
- 【事実】仲間の輪郭が壁越しに見え、まとまって動くのを助ける。2008年のプレビューでは体力に応じて緑→赤に色が変わると書かれている（製品版の色は未確認）。出典：https://www.engadget.com/2008-05-13-joystiq-hands-on-left-4-dead.html ／ https://en.wikipedia.org/wiki/Left_4_Dead
- 【事実】L4D2 の2010年11月の更新：輪郭の色の変わり目を移動速度の変わり目（＝弱ると遅くなる段階）に合わせた。一時体力も足して色を決める。一時体力の時は輪郭が少し脈打つ。12月の更新で「状態をもっと見分けやすく」調整。出典：https://store.steampowered.com/news/4729/ ／ https://store.steampowered.com/news/4672 ／ https://developer.valvesoftware.com/wiki/L4D_Glow_Effect
- 【推測】「色＝速度の段階」と揃える考え方は協力プレイのゲームにそのまま使える。倒れた仲間は輪郭を点滅させ、色覚に頼らず形（倒れたアイコン）でも示す。

### 1-6. ピン・マーカー（声なしで伝える）
- 【事実】Apex Legends のピンは、社内試験で**ボイスチャットを禁止**して作り込んだ。扉・武器・罠など触れる物はほぼ全部ピンできる（状況で意味が変わる）。出典：https://www.pcgamer.com/au/apex-legends-ping-system-is-a-tiny-miracle-for-fps-teamwork-and-communication/ ／ https://mein-mmo.de/en/the-ping-system-of-apex-legends-is-so-good-that-other-shooters-want-to-copy-it,331956/
- 【事実】声を出せない・出したくない人の助けにもなる（ESAの事例紹介）。出典：https://www.theesa.com/trust-and-safety/leading-technologies/electronic-arts/
- 【推測】iPhoneで4人だとボイスは使わない人も多い。「ここ見て」「物あり」「助けて」の3種程度のピンは価値が高い。ホラー感を壊さないよう、ピンは数秒で消える・小さい・世界に置く形がよい。

### 1-7. ダメージ表現・倒れた仲間
- 【事実】方向付きダメージ表示は「同時に出す数の上限を決めて読みやすさを保つ」（Unreal用の部品の説明。宣伝文）。出典：https://www.fab.com/listings/adb095b8-3236-4d57-a3b6-b78e29ca461c
- 【事実】体力が減った時の赤い縁取り（ビネット）の例：SULFUR の改造は **35%以下で弱い赤・15%以下で強い警告**、GTA V の改造は**半分から出始めて死に近いほど濃く**、Minecraft の例は残りHPで2段階＋心音。RE Revelations 2 には「血と縁取りが周りを隠す」ので薄くする改造がある。出典：https://thunderstore.io/c/sulfur/p/ryuka_labs/Better_Low_Health_Warning/v/1.1.2/ ／ https://www.gta5-mods.com/fi/scripts/damage-indicator-blood-overlay ／ https://www.nexusmods.com/residentevilrevelations2/mods/36
- 【事実】Back 4 Blood：倒れた仲間は長押しで起こす。時間切れで死ぬ。倒れている間もサブ武器で撃てる。出典：https://www.sportskeeda.com/esports/how-revive-teammates-back-4-blood
- 【注意】公式の設計記事（GDC等）は見つからなかった。上の数値は改造・個人作品のもので「よくある型」の参考にとどめる。

### 1-8. アクセシビリティ
- 【事実・全文に近い要約】TLOU2 の設定（60以上）。出典：https://blog.playstation.com/2020/06/09/the-last-of-us-part-ii-accessibility-features-detailed ／ https://naughtydog.com/blog/THE_LAST_OF_US_PART_II_ACCESSIBILITY_FEATURES_DETAILED
  - 見え方：読み上げ、ハイコントラスト（背景を暗くし味方・敵・物を色分け）、拡大鏡、音の合図、HUDの大きさ
  - 聞こえ方：字幕（物語／戦闘の台詞）、字幕の大きさ・背景・色・話者名・画面外の話者の矢印、見つかりそう表示、ダメージ表示、拾った表示、振動の合図
  - 操作：全ボタン割り当て変更（3つまで保存）、長押し⇔切り替え、連打→長押し、自動武器切り替え、自動で拾う
  - HUD：大きさ・背景の濃さ・色、点滅のオンオフ、画面全体の効果のオンオフ、**色覚モード（3種）**
  - 照準：ロックオン（オフ／オン／自動）と強さ、投げ物の放物線ロックオン
  - 酔い対策：揺れ・モーションブラー・カメラ距離・視野角・画面中央の点
  - **3つのプリセット**（見え方・聞こえ方・操作）で一括設定してから個別に直せる
- 【事実・全文】Game Accessibility Guidelines（基本）：ボタン割り当て変更、感度の調整、**タッチのボタンは大きく間をあける**、色だけで伝えない、音だけで伝えない、効果音・声・音楽の音量を別々に、字幕は読みやすく、設定は全部保存。苦情が多い4つは**割り当て変更・文字の大きさ・色覚・字幕の見せ方**。出典：https://gameaccessibilityguidelines.com/basic/
- 【事実】IGDA：字幕は1行**38文字**まで、文字の下に暗い箱、話者を必ず示す。出典：https://igda-gasig.org/how/game-accessibility-top-ten-se/ （検索の抜粋のみ）
- 【事実・全文】Xbox アクセシビリティ指針 XAG 101（文字の表示）：文字の最小の高さは **TV 1080p で26px、PC 1080pで18px、スマホは 400DPI で72px（DPIに比例）**。**200%まで拡大**できること。1行は**80文字（日本語など40文字）**まで。行間1.5倍以上。出典：https://devdocs.xbox.com/build/game-principles/accessibility/xag-deep-dives/xag-101-text-display.md
- 【事実】XAG 104（字幕）：話者名を新しい話者の最初に付ける。色で話者を分けてもよいが色だけにしない。画面外の音には方向の矢印。字幕は200%まで拡大。出典：https://devdocs.xbox.com/gaming/accessibility/xbox-accessibility-guidelines/104 ／ https://news.xbox.com/en-us/2021/10/01/xbox-announces-accessibility-updates/ （具体的な大きさの数値は読めなかった）

---

## 2. モバイルのタッチ操作

### 2-1. Apple 公式（いちばん信頼できる。全文を読めた）
出典：https://developer.apple.com/design/human-interface-guidelines/game-controls （2025-06-09更新）
- 【事実】仮想ボタンは**安全領域**（角の丸み・ホームバー・Dynamic Island＝画面上の黒い穴の部分を避けた範囲）の中に。よく押すボタンは親指の近く、移動とカメラの円の範囲を避ける。メニューなどは画面の上。
- 【事実】大きさ：**よく押すボタン 44×44pt以上、メニュー等 28×28pt以上**。
- 【事実】押した表示は**指で隠れても見える光**など＋音＋振動。
- 【事実】ボタンの絵は動作を表す絵（拳・武器・拾う手）。**「A」「R1」のような名前を絵にしない**。
- 【事実】状況で出し入れ：使えない時は隠す。移動スティックは触るまで隠す例。
- 【事実】同時押し・順番押しは1つにまとめる（ダブルタップ・長押しで強い版など）。歩き／走りは1つの操作に。
- 【事実】左＝移動、右＝カメラ。**移動は指を置いた所にスティックが出る（浮動）**、**カメラは仮想スティックでなく画面を直接なぞる**。入力の範囲はできるだけ広く。
- 【事実】コントローラーは自動で検出し、**つながっている機器のボタン表記で表示**。複数つながっていたら今使っている方の表記。文字より記号。
- 【事実】メニューでのボタンの役目：A＝決定、B＝戻る、L/Rショルダー＝左右の画面へ、Menu＝設定・一時停止。

### 2-2. Apple WWDC26「Make your game great with touch」（セッション358）
出典：https://developer.apple.com/videos/play/wwdc2026/358
- 【事実】配置の基準点は9か所。関係するボタンは1つの組にして同じ基準点に付ける（画面の形が変わっても間隔が保たれる）。安全領域の分だけずらす。
- 【事実】スティックの当たり判定は円でなく**左半分／右半分まるごと**。押していない時は隠す。
- 【事実】カメラは仮想スティックの代わりに**タッチパッド（指の移動量そのまま）**にすると遅れも回りすぎもない。
- 【事実】**走りはスティックの倒し具合で**：例は倒し0.8以上で走る、速さ1.3倍。2本目の指が要らない。
- 【事実】拾うボタンは**物が近い時だけ、物の横に出す**。使えないボタンは消す。
- 【事実】選択の輪（パワーホイール）は何も選ばなければ**3秒で自動で閉じる**。L1+R1連打は1つのボタンに。狙って離して撃つは1つのボタンの長押し→ドラッグ→離す。
- 【注意】ボタンの大きさの数値・振動・コントローラー切り替えは話されていない。

### 2-3. CoD Mobile
- 【事実】シンプルモード＝照準が敵に乗ると**自動で撃つ**（腰撃ちの自動射撃の距離を制限できる）。アドバンスド＝射撃ボタンと腰撃ちボタン、武器の種類ごとに「1タップでADS（覗き込み）」か「腰撃ち」かを選べる。カスタム配置で**位置・大きさ・透明度**、左右入れ替え（左利き対応）。**射撃ボタン固定・スティック固定**の選択。**ジャイロ**はADS中だけにもできる。感度は場面ごとの複数スライダー。出典：https://blog.activision.com/call-of-duty/2019-10/Getting-a-Grip-on-the-Call-of-Duty-Mobile-Controls
- 【事実】設定画面で各ボタンの移動・拡大縮小・透明度・非表示。出典：https://gamepress.gg/node/31326?fromnews
- 【事実】シンプルモードは弾を食うが「普通のプレイヤーなら十分」という評も、「狙う楽しみが減る」という評もある。出典：https://afkgaming.com/mobileesports/guide/2552-setting-yourself-up-for-a-win-best-settings-and-controls-for-call-of-duty-mobile ／ https://attackofthefanboy.com/guides/call-of-duty-mobile-best-settings/

### 2-4. PUBG Mobile
- 【事実】移動・照準の配置は3種（射撃ボタン固定／射撃ボタンが動く等）。ボタンは位置・大きさ・透明度を変えられ、配置を複数保存。出典：https://www.androidcentral.com/best-advanced-touchscreen-controls-pubg-mobile
- 【事実】**自動で拾う**設定あり（付属品は自動で付ける、近接武器は拾わない）。扉は自動で開く。出典：https://www.pocketgamer.co.uk/playerunknowns-battlegrounds/pubg-for-mobile-cheats-and-tips-essential-tips-to-master-touch-screen-controls/ ／ https://mumuglobal.com/blog/pubg-mobile-best-guide-treats.html
- 【事実】ジャイロ：常時／覗き込み時だけ。スコープ倍率ごとに感度。値の例は攻略サイトごとにバラバラ（腰撃ち 190〜400%、8倍 50〜100%）。出典：https://afkgaming.com/mobileesports/guide/bgmi-and-pubg-mobile-best-gyroscope-sensitivity-settings-in-march-2022 ／ https://www.sportskeeda.com/esports/best-sensitivity-settings-for-gyro-players-in-pubg-mobile

### 2-5. Fortnite Mobile
- 【事実】HUD配置ツールで**全ボタンと小地図の大きさ・位置**を変えられる。戦闘モードと建築モードで別々に。上から引き出す「追加ボタン」。出典：https://www.sportskeeda.com/esports/how-change-controls-fortnite-mobile ／ https://accessible.games/accessible-player-experiences/access-patterns/personal-interface/
- 【未確認】透明度の変更は、信頼できる出典では確認できなかった。

### 2-6. 荒野行動
- 【事実】ボタンの位置・大きさ・透明度を自由に変更。上手い人の配置を読み込む「配置コピー」。コントローラーは公式非対応。出典：https://games.appmatch.jp/?p=181829 ほか同サイト、https://www.bluestacks.com/ja/blog/game-guides/knives-out/kvo-beginners-guide-ja.html （どちらも非公式攻略）
- 【未確認】自動射撃・左右撃ちの設定手順は確認できなかった。

### 2-7. 原神
- 【事実】移動パッドは位置固定で、指について来る型ではない、と批判する評論あり（浮動の方がずっと良いという意見）。小さいスマホでは難しい。出典：https://vip-develop.destructoid.com/?p=260491 ／ https://www.androidcentral.com/genshin-impact
- 【注意】攻撃ボタン配置の公式の解説は見つからなかった。

### 2-8. RE4・RE Village・Death Stranding の iPhone 版（失敗例として大事）
- 【事実】RE4：タッチは「面倒で細かすぎ、忙しい場面で使えない」、コントローラー推奨。出典：https://www.imore.com/gaming/resident-evil-4-iphone-15-pro-max-hands-on-impressions-a-zombie-killing-dream-with-some-minor-drawbacks ／ https://www.taptap.io/jp/post/6683238
- 【事実】Village：タッチは完全にカスタム可能（Capcom発表）だが「歩くのは平気、戦闘では使えない」。出典：https://gamespress.com/Resident-Evil-Village-Treats-iPhone-15-Pro-and-iPad-Users-to-the-World ／ https://stevivor.com/previews/iphone-15-pro-gaming-resident-evil-village/ ／ https://m.gsmarena.com/resident_evil_village_for_iphone_review-news-60519.php
- 【事実】Death Stranding：画面のボタン配置は RE と同じような作りで、タッチ向けに作り直していない、ボタンの絵が見にくい。L2/R2で体の釣り合いを取る操作がタッチでは難しい。PS/Xboxコントローラーは正しいボタン表示で対応。出典：https://m.gsmarena.com/death_stranding_directors_cut_for_iphone_review-news-61645.php ／ https://mobilesyrup.com/2024/02/07/death-stranding-directors-cut-iphone-review/ ／ https://www.taptap.io/tw/post/6963929
- 【未確認】RE4 のジャイロ照準の有無は確認できなかった。
- 【推測】据え置き機のボタンを全部画面に並べると失敗する。スマホ版は「タッチでやる操作の数」を最初から減らす（自動で拾う・回復は長押し1つ・投げ物は1ボタンの長押し→ドラッグ→離す、など）。

### 2-9. ジャイロ照準
- 【事実】Fortnite（2022年2月、Jibb Smart と共同）：ジャイロは「Touch and Motion」タブ。初めての人には、ジャイロを入れたら感度以外は触らず、フリックスティック（右スティックの向きにカメラが一瞬で向く方式）は最初は切っておくのを推奨。いつジャイロが効くか（照準中だけ／常に）を選べる。出典：https://www.fortnite.com/news/gyro-aiming-and-flick-stick-come-to-fortnite-in-v19-30-more-controller-options
- 【事実】Player Space（体の向き基準の）ジャイロは Splatoon 2 に近い。出典：https://steamcommunity.com/app/353370/discussions/0/3124928124072399259 ／ https://en.wikipedia.org/wiki/Flick_Stick ／ https://www.jibbsmart.com/
- 【推測】iPhone本体のジャイロは、片手で持つ人・寝転ぶ人には合わない。**初期はオフ、覗き込み中だけオンを選べる**が無難。

### 2-10. 親指の範囲・安全領域
- 【事実】安全領域の値は機種で違うので**実行時に読む**（決め打ちしない）。Stardew Valley では横向きで Dynamic Island がツールバーに重なり、余白の設定で直した。出典：https://developer-rno.apple.com/design/human-interface-guidelines/foundations/layout ／ https://forums.stardewvalley.net/threads/ios-dynamic-island-covers-hotbar-slots-on-iphone-16-pro-max.55420/
- 【事実】Unity の Screen.safeArea は横向きでは正しく、縦向きの Dynamic Island 機で不具合報告あり。出典：https://issuetracker.unity.com/issues/3685/screensafearea-isnt-right-for-devices-with-dynamic-island-when-in-portrait-orientation
- 【事実（抜粋のみ）】スマホゲームUIの研究で、右親指の最も押しやすい範囲は画面端から**半径27.5〜41.3mm**の帯、という記述が検索結果にあった。出典：https://arxiv.org/pdf/2110.08753 （**PDFは文字を取り出せず本文は読めなかった**。数値は検索の抜粋のみ）

---

## 3. コントローラー

### 3-1. ボタン配置の違い（決定・戻る）
- 【事実】日本の PlayStation は長く「○＝決定・×＝戻る」。PS5 の本体メニューは世界共通の「×＝決定」に変更、ゲームごとには開発者次第。出典：https://www.byteside.com/2020/10/sony-playstation-5-japan-input-x-o-swap/ ／ https://nichegamer.com/2020/10/04/playstation-5-to-make-x-to-confirm-o-to-cancel-global-japan-to-switch-after-26-years/
- 【事実】Xbox は下＝A＝決定。Switch は**右＝A＝決定、下＝B＝戻る**で、今の機種で下のボタンが決定でないのは Switch だけ（桜井政博氏の話）。出典：https://eventhubs.com/news/2021/feb/24/masahiro-sakurai-playstation5-swap-famitsu
- 【事実】Apple のメニュー規則は A＝決定・B＝戻る（2-1）。
- 【推測】GameSir（Switch配置）・DualShock4・Xbox が混ざるので、メニューは物理位置でなく役目（Submit/Cancel）で取る、というProjectの既存メモ（gamesir-switch-layout-buttons）は正しい方向。

### 3-2. ボタン表示の切り替え
- 【事実】Apple：つながっている機器の表記で表示、今使っている方に合わせる。出典：2-1
- 【事実】Unity用の無料部品 InputSystemActionPrompts（PS4/PS5/Switch Pro/Xbox/キーボード対応、最後に押された機器を追って切り替え通知、起動時は既定の機器を指定）。出典：https://github.com/simonoliver/InputSystemActionPrompts
- 【事実】タッチの仮想ボタンがあると Unity が別の機器と見なし、今の機器の判定が狂う例あり。出典：https://www.patreon.com/YJProject/posts/input-system-fix-157466540 （本文未読、検索抜粋）

### 3-3. デッドゾーン・感度カーブ
- 【事実・全文要約】デッドゾーンの方式：軸ごと（上下左右に吸い付く、照準には不向き）／円形（縁で急に動き出す）／**円形＋残りを0〜1に引き伸ばす（推奨）**。精密な照準にはこれと軸ごとを混ぜる「蝶ネクタイ型」。**典型値 0.1〜0.2**、新品の Xbox 360 パッドは約0.1、OUYA は0.25必要だった。出典：https://www.gamedeveloper.com/business/doing-thumbstick-dead-zones-right
- 【事実（Unity 6 の Input System パッケージのコードで確認）】Unity Input System の既定：スティックのデッドゾーン **最小 0.125・最大 0.925**、ボタンの押し判定 0.5。出典：`Library/PackageCache/com.unity.inputsystem@7a4e1a2a8194/InputSystem/Runtime/InputSettings.cs` の784〜790行
- 【事実】0.05（5%）は機敏、大きいと鈍い。古いパッドは15〜20%要ることも。先にデッドゾーン、次にカーブ。Microsoft の流れは「デッドゾーン除去→0〜1に正規化→3乗などの曲線（小さく倒した時に細かく狙える）」。出典：https://support.battlebeavercustoms.com/hc/en-us/articles/20147355248020-Controller-Settings-Thumbstick-Drift-And-You ／ https://bugnet.io/blog/fix-windows-game-input-deadzone-default-too-large
- 【事実】照準補助の部品：照準が敵の近くで回転が遅くなる（フリクション／マグネティズム）、撃った弾の向きを少し曲げる（弾の吸い付き）。遠い敵・覗き込み中は範囲を小さく。「固定でなく少し寄せるだけ、プレイヤーの入力が勝つ」。出典：https://halopedia.org/Magnetism ／ https://bugnet.io/blog/how-to-fix-aim-assist-over-or-under-correcting ／ https://www.gdcvault.com/play/1017942/Techniques-for-Building-Aim-Assist （GDC講演は概要のみ、中身は未視聴）

---

## 4. メニュー・設定・タイトル・ロード・日本語フォント

- 【事実】ロード画面：すぐ何か出す、待ち時間をできるだけ短く、場面の区切りで読む、**まだ見ていない場所の絵を出さない（ネタバレ禁止）**、ゲームの雰囲気に合わせる。出典：https://www.gamedeveloper.com/design/game-design-rules-loading-screens ／ https://developer-mdn.apple.com/design/human-interface-guidelines/patterns/loading ／ https://dl.digra.org/index.php/dl/article/view/1928
- 【事実】ホラーの明るさ調整画面は「かろうじて見える」まで、が定番（The Suffering、Texas Chainsaw Massacre）。ただし字のとおり合わせると真っ暗になる苦情もあり、「模様が消えるまで下げず、薄く見える所で止める」の助言（RE Requiem の解説）。出典：https://seekingtech.com/how-to-fix-brightness-issues-in-the-texas-chainsaw-massacre-videogame/ ／ https://finalboss.io/resident-evil-requiem-how-to-set-brightness-without ／ https://forums.pcgamer.com/threads/every-time-i-use-the-brightness-slider-in-any-game.147165
- 【事実】設定は全部保存、何層もメニューをたどらずに始められる、ゲーム内でアクセシビリティを説明。出典：https://gameaccessibilityguidelines.com/basic/
- 【事実】UDフォント（誰でも読みやすい書体）は「小さく表示すると潰れて読めない」問題から家電用に作られた（イワタ＋松下、2006年）。可読性・視認性・識別性を重視し、漢字・かな・英字の高さをそろえてガタつきを減らす。出典：https://news.mynavi.jp/article/font-history-49/ ／ https://jpn.nec.com/design/case/udfont.html
- 【事実】CEDEC2022 サイバーコネクトツーの講演：世界観と機能性の両立、ローカライズの流れ。字幕のフォント選びの具体例は無し。出典：https://www.gamer.ne.jp/news/202208230050/
- 【事実】Game UI Database（5万5千枚以上・1,341作品、HUD要素で絞り込める）は参考資料として使える。出典：https://www.gameuidatabase.com/about.php ／ https://80.lv/articles/game-ui-database-2-0-has-been-released
- 【推測】日本語は XAG の「1行40文字まで」を目安に、字幕は短く2行まで。ホラーでも字幕は細い明朝より太めのゴシック＋暗い帯が読みやすい。iPhoneの小さい画面ではXAGのスマホ基準（400DPIで72px≒約18pt相当）を下限の目安にする【推測：単位換算はClaudeの見積もり】。

---

## 読めなかった物・確かめられなかった物（正直メモ）

- arXiv 2110.08753 のPDF：文字を取り出せず未読（親指の範囲の数値は検索抜粋のみ）。
- Dead Space の GDC 講演動画、Insomniac の照準補助の GDC 講演：動画は見ていない（紹介文・概要のみ）。
- TLOU2 の HUD 設計者のインタビュー：見つからなかった。
- Capcom の RE2 HUD 削除の公式理由、RE4 iPhone のジャイロ有無、Fortnite Mobile の透明度設定、荒野行動の自動射撃：未確認。
- XAG 104 の字幕の具体的な大きさの数値：読めなかった。
- Reddit・YouTube・X の開発者投稿は今回あたれていない（WebSearch の結果に出てこなかった）。
- 多くの項目は検索結果の抜粋・ページの要約で読んでいる。全文を読めたのは Apple HIG game controls、WWDC26 358 の要約、Game Developer のデッドゾーン記事、XAG 101、Game Accessibility Guidelines（基本）、TLOU2 の PlayStation Blog。

---

## TPS のスマホ版で作る時の案の順（調整の値の名前と単位付き）

狙い→型→調整の値→触って決める、の「型」と「値」の案。値は全部【推測】の初期案で、遊んで決める。

1. **タッチの移動は浮動スティック＋走りは倒し具合で**（Apple・WWDC26）
   - `TouchMoveZoneWidth`（画面幅の割合 %）案 50
   - `TouchRunTiltThreshold`（倒し 0〜1）案 0.8／`TouchRunSpeedMul`（倍）案 1.3 ※WWDC26の例
   - `TouchStickHideWhenIdle`（オン/オフ）案 オン
2. **カメラは右半分を直接なぞる**（仮想スティックにしない）
   - `TouchLookSensitivity`（度／画面幅100%の指移動）案 180
   - `TouchLookZoneWidth`（%）案 50
3. **ボタンは少なく・大きく・状況で出し入れ**
   - `TouchButtonSizeMain`（pt）案 64（Apple 最小44）／`TouchButtonSizeMenu`（pt）案 36（最小28）
   - 拾う／治療ボタンは近い時だけ出す：`ContextButtonShowRange`（m）案 2.0
   - 押した表示：光＋`TouchHapticOnPress`（オン/オフ）
4. **配置カスタム（位置・大きさ・透明度）と左右入れ替え**（CoD/PUBG/Fortnite/荒野すべてが持つ）
   - `TouchButtonOpacity`（%）案 60、`TouchLayoutScale`（%）案 100、保存は2〜3案
5. **射撃の補助**（タッチの最大の弱点を埋める）
   - `TouchAutoFire`（オフ／腰撃ちのみ／常に）案 腰撃ちのみ
   - `AutoFireMaxRange`（m）案 15
   - 照準補助のフリクション：`AimFrictionStrength`（% 回転を遅くする割合）案 40、`AimFrictionRadius`（度）案 4
   - ※照準補助の強さは設定画面の段にして、遊ぶ人が切り替えて比べられるようにすると決めやすい
6. **最小HUD：普段は何も出さない、必要な時だけ**（Dead Space・TLOU2・RE2）
   - `HudFadeOutDelay`（秒：最後に撃った・撃たれた後に消えるまで）案 4
   - `HudMode`（通常／最小／なし）—「なし」は撮影・配信にも使う
7. **体力は体で、弱った時だけ縁を赤く**
   - `LowHealthVignetteStart`（体力 %）案 35／`CriticalVignetteStart`（%）案 15（SULFUR改造の型）
   - `VignetteMaxAlpha`（0〜1）案 0.5（周りを隠しすぎない）
   - `DamageIndicatorMaxCount`（個）案 3
8. **仲間の輪郭（L4D型）**
   - `AllyOutlineMode`（常に／壁越しだけ／オフ）案 壁越しだけ
   - 色の段階を移動速度の段階に合わせる（L4D2の考え方）
   - 倒れた仲間：`DownedAllyPulseHz`（回／秒）案 1.5＋倒れたアイコン（色だけに頼らない）
9. **ピン（声なし連絡）**
   - 種類は3つ程度（ここ／物あり／助けて）、`PingLifetime`（秒）案 6
10. **コントローラー**
    - `StickDeadzoneMin`（0〜1）案 0.125（Unity既定）／`StickDeadzoneMax` 案 0.925
    - `LookResponseCurve`（指数）案 2.0（1＝直線、3＝小さい倒しで細かい）
    - ボタン表示は「最後に触った機器」で切り替え（タッチ／PS／Xbox／Switch配置）
11. **ジャイロ照準**（後回しでよい）
    - `GyroAimMode`（オフ／覗き込み中だけ／常に）案 オフ、`GyroSensitivity`（倍）案 1.0
12. **アクセシビリティの最小セット**（苦情の多い4つから）
    - 字幕：`SubtitleScale`（%）100〜200、背景の暗い帯、話者名、1行40字まで
    - `HudScale`（%）、色覚モード（3種）、長押し⇔切り替え、効果音・声・音楽の音量を別々に
13. **設定・ロード・明るさ**
    - 最初の起動で明るさ調整（「薄く見える所で止める」と書く）：`Brightness`（EV）案 0
    - ロード画面は未見の場所の絵を出さない
