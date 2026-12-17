# 調べ物：TPS（三人称視点）のゲームカメラの設計（2026-10-25、Claude）

価格・規約は調べた時点（2026-10）の物。使う前に公式で確かめて。

外部の調べ物のまとめ。**決定事項ではない**。
重複を避けるため、`STUDY_TPS_GAMES_2026-10-25.md` 4 節（GMTK「カメラの課題」：近いほど怖い・可変カメラ・God of War の画面外の敵）と
`RESEARCH_TPS_ANIM_EXPERTS_2026-10-25.md` 11 節（AC3・Uncharted 4 の戦闘カメラ、Nesky の間違い 3 つ、トラウマ式の揺れの概要、Cinemachine の名前）に書いた事は繰り返さず、**その先の中身と数字**を書く。

印：【事実】＝出典に書いてある／【二次】＝要約サイト・AI 要約・攻略サイト経由（元の動画や本人の言葉では確かめていない）／【推測】＝Claude の考え／【計算】＝Claude が計算した値

---

## 0. 先に結論（5 行）

1. **各作品の正確なカメラ距離・画角は公開されておらず見つからなかった**。代わりに TLOU2 は「距離 −5〜+5・画角 −5〜+5・揺れ 1〜10」を、RE4 リメイクは「画角 0〜10（初期 7）」を**プレイヤーの設定**にしている → **「揺れの強さ」と「カメラの距離」を設定に出すのが一番安くて効く**。
2. **揺れはトラウマ式（当たるごとに 0〜1 を足し、2 乗で揺らし、時間で減らす）＋なめらかな雑音**が定番。数字の目安は「最大 3°・14Hz・1 秒弱で消える」。当たりの揺れは **0.15〜0.25 秒**で終える。長い揺れ・歩きに合わせた上下のゆれは酔いの原因（Nesky）。
3. **壁・ドアは「入る時は一瞬で寄る、戻る時は 0.5 秒かけて」**が共通のやり方（Cinemachine・他エンジンの道具も同じ）。さらに Nesky は**横の壁を先に“ひげ”の線で見つけて、ぶつかる前から少しずつ寄る**こと、**細い柱では寄らない**ことを勧めている。
4. **ホラーは「見せない」が基本**：TLOU は Uncharted より狭く近いカメラで「どこから来るか分からない」を作った。RE:2 は「ライトを当てて自分で探す」「音だけ聞こえる方が怖い」。カメラを演出側が奪うのは最後の手段で、**向いた時だけ起きる仕掛け・音・光で視線を誘う**方が良いという意見が多い。
5. **感度は「真ん中を鈍く、端を速く」（S 字カーブ）**。スティックの遊び（デッドゾーン）は 0.1〜0.2 で、端がカクッとしない「縮めた円形」。タッチは**加速なし（指の距離＝回る角度）**が予想しやすいという声が多く、照準時は別の感度。スマホはジャイロ（傾けて狙う）も選択肢。

---

## 1. 画角の数字の読み方

【計算】Unity の画角（Field of View）は**縦の角度**。縦 50° は、横長 16:9 の画面で横 約 80°、iPhone（約 19.5:9）では横 約 90° に当たる。数字が小さく見えても、横の見え方は狭くない。

---

## 2. 肩越しカメラの基本（距離・高さ・左右・画角・構え・肩の入れ替え・走り）

- 【事実】**RE4（2005）の肩越しは「新しい事をしようとしたのではなく、その方が良かったから」**（三上真司）。Gears of War のチームも RE4 のカメラを元にしたと三上に伝えた。https://videogameschronicle.com/news/shinji-mikami-says-resident-evil-4s-camera-wasnt-meant-to-be-groundbreaking
- 【事実】**Gears of War は「バイオ 4 のカメラアングル」＋「Kill.Switch の物陰の動き」**から生まれた。狙っていない時は照準を出さない（GDC 2007、Cliff Bleszinski の講演の日本語記事）。https://www.gamespark.jp/article/2007/03/10/11502.html
- 【二次】Gears の**ダッシュ（ロウディ・ラン）はカメラが低く下がり、揺れてぼける**。名前はコンサートの裏方を追いかけて撮る映像から。視界はかなり狭くなる。https://giantbomb.com/roadie-running/3015-1872/
  - 【二次】Gears of War: Reloaded（2025）は**画角の設定が無く、揺れのオン・オフだけ**。「揺れを切ったら遊べるようになった」という記事もある（記事本文は読めなかった、検索の抜粋）。https://gamerblurb.com/articles/gears-of-war-reloaded-fov-slider-camera-shake-guide
- 【事実】**RE:2（2019）が肩越しを選んだ理由**：「ゾンビに噛まれる時に顔が迫ってくる恐怖感・臨場感を一番伝えられる」（神田P）、FPS も試したがレオン・クレアを見せたかった（門井D）。https://game.watch.impress.co.jp/docs/interview/1156464.html ／ 平林P「カメラが間近なので親密な雰囲気になる」https://www.gameinformer.com/interview/2018/07/05/resident-evil-2s-producers-on-new-areas-and-scarier-zombies
- 【二次】**RE4 リメイクの画角は 0〜10 の設定で初期値 7**。右へ動かすとカメラが後ろへ下がる。説明文に「酔いを減らせる場合がある」。https://seekingtech.com/how-to-change-the-field-of-view-in-resident-evil-4-remake/
- 【事実】**TLOU2 の設定**：カメラの距離（−5〜+5）・画角（−5〜+5）・揺れ（1〜10）・モーションブラー（1〜10）・ドリーズーム（後ろへ下がりながら寄る演出）のオン・オフ・画面中央の点を常に出す（酔い対策）・構えた時の揺れのオン・オフ・移動方向へカメラを自動で向ける補助。https://naughtydog.com/blog/THE_LAST_OF_US_PART_II_ACCESSIBILITY_FEATURES_DETAILED
- 【二次】**God of War（2018）は画角の設定を付けなかった**（PC 版も）。理由は「カメラ 1 本（ノーカット）の作り」。横長画面について開発元は「画角を広げずに横だけ広げると脳には正しく見えない」と述べた。https://dsogaming.com/?p=160994 （検索の抜粋）
- 【事実】**Cinemachine の肩越しカメラ（Third Person Follow）の例の値**：肩の位置 右 0.7m・上 0.3m・後ろ 0.5m、腕の長さ 0.5m、カメラ距離 2m。肩の左右は 0〜1 で途中も可。https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/CinemachineThirdPersonFollow.html
- 【二次・製品の初期値】Godot 用の市販カメラ道具（Strayspark）の初期値：腕の長さ 4m、肩 右 0.5m・上 0.2m、**肩の入れ替え 0.35 秒**、見下ろし −70°〜見上げ 45°、壁で寄る最短 0.3m。照準時は「腕を短く・画角を小さく」とだけあり数字なし。https://www.strayspark.studio/docs/godot-camera-system/third-person-and-deocclusion
- 【事実】**走ると画角を広げる**：画角を上げると遠近の歪みが速くなり、速く感じる。多くのゲームが走り・乗り物で少し広げる（GDQuest の用語集）。https://www.gdquest.com/library/glossary/field_of_view ／ Mass Effect の走る場面は**速さを変えず画角だけ**変えた、という例（80.lv）。https://80.lv/articles/see-how-you-can-fake-extreme-speeds-in-unreal-engine-5
  - 【事実】ただし Nesky は「**画角を急に変える**」も間違いに挙げている（前後に動いたように感じて酔う）→ 変えるならゆっくり。下の 6 節。
- **見つからなかった**：TLOU2・RE2・RE4・GoW・MGSV・Gears の**メートル単位の距離・度単位の画角の公式値**。PCGamingWiki は 403 で読めなかった。

---

## 3. 狭い屋内での工夫（壁・天井・ドア・囲まれた時）

### 3-1. John Nesky「50 Game Camera Mistakes」（GDC 2014、Journey）の中身
動画：https://www.youtube.com/watch?v=C7307qRmlMI （GDC Vault は工事中で読めず）。50 項目の一覧は【二次】https://t.me/s/disdoc/811 、内容の要約は【二次・AI 要約】https://videohighlight.com/v/C7307qRmlMI
- **ひげ（whiskers）**：カメラから左右へ短い線を何本も出し、**壁に視線を切られる前に**見つける。前のフレームの結果を使い回して軽くする。
- **横に壁がある時は少しずつ寄る**：ぶつかってから急に寄るのでなく、**壁が来る前からなめらかに寄って、着いた時にはもうすり抜けている**ように。→ ドアを抜ける時にそのまま使える。
- **障害物に印を付ける**：細い柱は一瞬キャラを隠してもよいが、**柱にカメラは寄せない**（ぶつかり判定は球で）。
- **カメラを壁の中へ入れない**。プレイヤーが壁の方へ回そうとしている時に押し返さない。
- **後ろが角**の時は横へ回さず、カメラの後ろへ線を出して見つける。
- **近くの描かない範囲（ニアクリップ）がキャラを切らないよう**、キャラの当たり判定を見た目より太くして壁から離す。
- **独立した仕組みがカメラを取り合わない**：揺れ・壁・寄りなどが逆向きに押し合うと、どれも満たせない。**軸ごと（左右の向き・距離・画角など）に優先順位を決めて合成する**。
- **距離と画角は見上げ・見下ろしの角度（ピッチ）と連動させる**。別々だと物が画面で伸び縮みして見える。基本の距離・画角をピッチから決め、その上に他の効果を足す。
- 【推測】「壁ぎわで写し方を切り替える」より「いつも同じ肩・壁があればすぐ寄る・離れたらなめらかに戻る・近い時はキャラを半透明」の方が、Nesky の「急に回さない・寄って抜ける」と同じ方向で作りやすい。

### 3-2. 「入る時は一瞬、戻る時はゆっくり」
- 【事実】Cinemachine の **Deoccluder（視線を遮る物をよける部品）**：よけ方は「前へ寄る」「高さを保って別の角度」「距離を保って別の角度」の 3 つ。**遮られてからこの秒数たつまで何もしない（Minimum Occlusion Time）**、**一度寄ったらこの秒数はその場に留まる（Smoothing Time）**、**この層の物は遮る物と見なさない（Transparent Layers）**、よける速さと戻る速さを別々に持つ。https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/CinemachineDeoccluder.html
- 【事実】Third Person Follow にも「よける時の遅れ（Damping Into Collision）」「戻る時の遅れ（Damping From Collision）」「カメラの半径」が別々にある。（同上 Third Person Follow のページ）
- 【二次・製品の初期値】Strayspark：**ぶつかって寄る時間 0 秒、戻る時間 0.5 秒**、球の半径 0.2m、キャラが透け始めるのは 1m・一番透けるのは 0.4m、**壁ぎわで勝手に向きを回さない**（腕を縮めるだけ）。（同上）
- 【二次】Unity フォーラム：線でなく**球で調べる**（半径はニアクリップ程度）。https://discussions.unity.com/t/camera-object-occlusion-in-3rd-person-games/432872 ／ 太い線で調べると、壁が画面を覆う前に寄れる（Bepu フォーラム）。https://forum.bepuentertainment.com/viewtopic.php?p=6599

### 3-3. 囲まれた時・画面外の敵（God of War の続き）
既存ファイルの「矢印・三日月の配置」の先の中身。出典は Mihir Sheth「Evolving Combat in God of War for a New Perspective」（GDC 2019）の【二次・AI 要約】https://videohighlight.com/v/hE5tWF-Ou2k （講演者は戦闘デザインリードの Mihir Sheth。GDC Vault は会員のみ）
- 近いカメラにしたら**遊んだ人が慌ててボタン連打した**。距離感も分かりにくくなった。
- **横に動く時・攻撃する時、カメラが狙っている相手を画面に残すように補助**。攻撃の方へ向き直る。
- 遠近を測りやすいのは**水平か少し見下ろし**だった（テストの結果）。
- **吹き飛ばしで敵が画面外へ出る**ので、飛ばす距離を調整。当てた敵をカメラの向きへ寄せる補助（Strike assist）。浮かせる高さにも上限。
- **画面外の敵は「最後にいた方角（4 分割）」に留まる**。画面外の攻撃的な敵は、**プレイヤーが気づくまで出てこない**。
- **同時に攻撃してよい敵は 2 体**（難易度で敵側の数を変える）。
- 画面外の敵へ素早く振り向いて攻撃する案は、見た目と自動の狙いが悪く**やめた**。
- **ロックオンは最初は無し**、テストで求められて**終盤に追加**。右スティックを弾いて相手を変える。
- 【事実】Uncharted は広いカメラ（探検・景色）、**TLOU はより狭く近いカメラ（どこから危険が来るか分からない、肩越しに常に確かめる）**（Naughty Dog の話をまとめた記事）。https://wccftech.com/naughty-dog-dont-person-uncharted-camera/amp/
- 【推測】囲まれた時にカメラを少し引くのは AC3・Batman・GoW と同じ考え。GoW の「同時に攻撃するのは 2 体まで」「画面外からは気づくまで来ない」は**カメラでなく敵の決まり**なので、入れるならゲームの遊び方として判断する。

---

## 4. カメラの気持ちよさ（追従の遅れ・先読み・揺れ・自動の構図）

### 4-1. Squirrel Eiserloh「Juicing Your Cameras With Math」（GDC 2016）の中身
動画は GDC の YouTube で無料（紹介：https://www.gamedeveloper.com/programming/video-sprucing-up-cameras-with-math ）。中身は【二次・AI 要約】https://videohighlight.com/v/tu-Qe66AvtY
- **トラウマ**という 0〜1 の値を当たるたびに足し、時間で減らす。揺れの強さは**トラウマの 2 乗か 3 乗**。
- **3D では回転の揺れの方が良い**。位置の揺れは物が不規則に動いて見え、**カメラが壁に入る**。
- **元のカメラは動かさず、揺れは上乗せだけ**。
- **乱数でなくなめらかな雑音（Perlin）**：コマごとに飛ばない・フレームの速さに左右されない・スローでも効く・速さ（周波数）を変えて手持ち撮影風にできる。軸ごとに種を変える。
- **追従の遅れ**：毎フレーム目標へ一定の割合（例 10%）だけ近づく。**左右は常に追い、上下は着地した時だけ**追う（ジャンプや階段でカメラが上下しない）。フレームの速さで割合を補正。
- **見せたい物の優先**：主役（プレイヤー）は絶対に画面内、次（敵・目標）はなるべく、気になる物（拾える物・扉）はさりげなく。近いほど・大事なほど引き寄せる。
- 協力プレイの画面分割（ボロノイ分割）の話もある（各自が自分の画面で遊ぶ形なら不要）。

### 4-2. 揺れの数字
- 【事実】Bevy（ゲームエンジン）の公式サンプル（Eiserloh の講演に基づくと明記）：**トラウマは毎秒 0.5 減る（1 から 2 秒で 0）**、**2 乗**、最大の傾き 10°、雑音の速さ 20。https://bevy.org/examples/camera/2d-screen-shake/ （2D なので角度はそのまま使えない）
- 【二次・製品の初期値】Strayspark の 3D の初期値：**最大の角度 縦 3°・横 3°・傾き 2°**、**位置の揺れ 0**、**14Hz**、**毎秒 0.9 減る**、**2 乗**（「2 か 3 が良い」）。「3D では位置の揺れは 0 か極小、回転の方が壁に入らず安全」。**「揺れを減らす」設定を入れたら、それでも当たりが分かるか試す**。https://www.strayspark.studio/docs/godot-camera-system/noise-and-shake
- 【二次】同じ会社の記事（酔い対策）：**当たり・着地は 0.15〜0.25 秒、爆発は 0.3 秒**。最初に強く、ばねのように収まる形。**1.5 秒続く揺れは酔いの元**。こちらは「回転、とくに傾き（ロール）と縦の揺れが一番酔いやすい、位置の揺れが安全」と、上の Eiserloh と逆のことを言っている。**設定に全体の強さ 0〜100%（初期 100%）を 1 つ置く**。https://www.strayspark.studio/blog/camera-shake-game-feel-without-motion-sickness
  - 【推測】両方を合わせると：「**回転を主にするが、傾き（ロール）は小さく・短く**、続く揺れは作らない」が落とし所。屋内で壁が近いゲームでは位置の揺れは特に避けたい。
- 【二次】Vlambeer（Nuclear Throne）の拳銃 1 発：**カメラを狙いと逆へ 6 ピクセル押し、揺れを 4 足して素早く消す**。銃の絵の反動は別（2 動いてすぐ戻る）。https://infovore.org/?p=5275 （元の講演「The Art of Screen Shake」は読めず）
- 【事実】Nesky：**揺れ過ぎ、歩きに合わせた上下のはずみ、ジャンプでの上下、急な位置の移動**は酔いの元。**揺れ・はずみは設定で減らせる・切れるように**。（3-1 の出典）

### 4-3. 先読み・自動の向き直し・構図
- 【二次】Nesky：**走っている時に、カメラを進む方へ自動で少し向ける**（何もしないと行き先が見えない）。坂ではカメラを水平に保つ。崖へ向かう時は下を向く。**その場で回さず、横へずらして**キャラを画面の 1/3 に置く。**手でカメラを動かした直後は自動の向き直しを待つ**（時間か、次に動き出すまで）。上下の回転は**限界の手前で減速**して止める（急に止めない）。
- 【二次】Unity フォーラム：**カメラへ向かって走る時は向き直しを止める**（そうしないと急に回る）。手を離して少し待ってから戻す。https://discussions.unity.com/t/potential-feature-request-for-recenter-to-target-heading/765405
- 【二次・製品の初期値】Strayspark：自動で後ろへ戻すのは**初期はオフ**（オンなら手を離して 2 秒後、1 秒かけて）。（3-2 の出典）
- 【二次】**追従の遅れが大きいと、速く動いた時に肩の位置がキャラから離れすぎる** → 速い時・空中では遅れを小さくする（Unity フォーラムの利用者の工夫）。https://discussions.unity.com/t/can-you-clamp-the-offset-when-using-damping-on-a-cinemachine-camera/1552911

### 4-4. 照準の線（カメラと銃口のずれ）
- 【二次】肩越しでは**カメラと銃口の位置が違う**ので、銃口の向きに撃つと照準と 1 つの距離でしか合わない。定番は**カメラの中心から線を出して当たる点を求め、銃口からその点へ撃つ**。自分の頭に当たらないよう自分を除く、何にも当たらない時は遠くの点へ。https://bugnet.io/blog/how-to-fix-crosshair-not-aligned-with-shots ／ https://boardgamers2409.itch.io/plague-wardens/devlog/802384/accurate-shooting-keith-babcock

---

## 5. ホラーの演出（見せない・気づかせる・一瞬奪う）

- 【事実】RE:2：**敵の位置が先に分かると怖さが薄れる**ので、ライトを当てて自分で探す仕組みにした（安保D）。**姿が見えるより音だけ聞こえる方が怖い**、立体音響で敵の方向が音で分かる（門井D）。狭い建物で距離が近いことが魅力なので**移動速度もややゆっくり**。タイラントは足音を聞いて隣の部屋からでも来る。https://game.watch.impress.co.jp/docs/interview/1156464.html
- 【事実】TLOU：狭く近いカメラで「どこからでも危険が来る」（3-3 の wccftech）。TLOU2 には**ドリーズーム（後ろへ下がりながら寄る＝めまいの演出）**があり、オフにもできる（2 節の Naughty Dog）。
- 【事実】God of War の撮影監督 Dori Arazi（GDC 2019「Creating a Deeper Emotional Connection」、記事による要約）：**一人称と三人称の間＝「1.5 人称」**、**ドキュメンタリー風の手持ちカメラ**、カメラの動きは**必ず人物の動きか視線が理由**。カットが使えないので、**人物の動きに隠してズームする**（24mm の広角→120mm の望遠へ、Kratos の動きで気づかせない）。わざと**フィルムの粒・手ぶれ・レンズの汚れ・ピンぼけ**も入れた。https://www.gamerevolution.com/features/525735-god-of-war-cinematography-explained
- 【事実】Callisto Protocol（Dead Space の Glen Schofield）：カメラを**寄せたり引いたり角度を変えたりを長く繰り返し**、場面ごとに**約 87 種類のカメラ**（這う時・手を上げ下げする時・前から顔を見せる時など）（Gamereactor のインタビュー、検索の抜粋。ページは開けなかった）。映画と違ってプレイヤーがどこを見ているか分からないので、ゲームで怖がらせるのは難しい、という趣旨の発言（GamesBeat）。https://gamesbeat.com/glen-schofield-interview-how-horror-engineering-comes-to-life-in-the-callisto-protocol/
- 【事実】**視線の誘い方**（Game Developer「How Designers Turn Heads」）：一番簡単なのは**カメラを取り上げて台本で動かす**が、遊びが止まるのでなるべく避ける。Gears は**ボタンを押すと出来事の方を見る**が、点滅するボタンの表示がまず目に入ってしまう。Half-Life 2 は**鳥を飛ばす・建物の配置・放送の音**で見上げさせる（使いすぎると鳥が合図に見える）。Sam Barlow（Silent Hill: Shattered Memories）は「見る方を向いた時だけ出来事が起きる・人物が見ているかどうかに反応する」を推した。https://www.gamedeveloper.com/design/how-designers-turn-heads
- 【二次】Gears の「Y で注目点を見る」は画面下に表示が出た時だけ（攻略サイト）。https://www.supercheats.com/xbox360/guides/gearsofwar/controls.php
- 【事実】Nesky：**カメラを渡しておいて取り上げる**のは間違い。**閉じた狭い所ほど台本の「ヒント（ここを見せたい）」が大事**、広い所は自動で十分。**近い物は回すより横へずらす・引く**、遠い物は回す。ヒントは**プレイヤーが上書きでき、手で動かした直後は待つ**。（3-1 の出典）
- 【二次】Silent Hill は部屋に入った直後に部屋全体を読ませない。見えない所は想像で埋まり、より怖い（個人開発者のブログ。ページは 403 で検索の抜粋のみ）。https://gamedev.net/blogs/entry/2274390-understanding-atmosphere-in-adventure-horror-games

---

## 6. タッチ・コントローラーの感度

- 【二次】Nesky：**感度をまっすぐ（線形）にしない**。スティックは動く幅が小さいのに皆端まで倒すので、**真ん中は大きく鈍く、端だけ速い S 字（ロジスティック曲線）**にして、小さく合わせられるように。上下反転の設定を付ける。うっかり触った入力に反応しない。**画角が狭すぎると小さな動きが大きく見えて操作しにくい**、広げると酔いにくい（ただし反応しにくくなる釣り合い）。（3-1 の出典）
- 【事実】**スティックの遊び（デッドゾーン）は 0.1〜0.2 が多い**（新しい OUYA は 0.25 必要、Xbox 360 は 0.1 で足りた）。各軸別々だと上下左右に吸い付く、円形だと端で急に動き出す → **円形にして外側を 0 から伸ばし直す（縮めた円形）**が正しいやり方（Warhawk の開発者 Josh Sutphin）。https://www.gamedeveloper.com/disciplines/doing-thumbstick-dead-zones-right
- 【二次】CoD の照準カーブ：標準（ゆっくり始まり端で急に速い）・線形（一定、慣れれば一番安定）・動的（逆 S 字）。https://www.ggrecon.com/guides/mw2-aim-response-curve-types-explained/
- 【二次】タッチ：指の速さ・距離・加速で**毎回違う回り方をするのが一番の不満**。「**加速なしで、同じ距離なら同じだけ回る**」設定・**縦と横の感度を別々**に、を求める声（Minecraft の要望）。https://feedback.minecraft.net/hc/en-us/community/posts/45759686198669-Fixed-sensitivity ／ スマホの撃ち合いゲームは**普段・腰撃ち・照準・撃っている間**で感度を分けるのが普通（Indus の設定説明）。https://help.indusgame.com/game-settings ／ 「画面の端から端まで指を動かすと 180° 回る」に合わせるというプレイヤーの目安もある【二次・攻略サイト】。
- 【事実】**ジャイロ（傾けて狙う）**（Jibb Smart、Fortnite のジャイロを作り直した人）：感度は「**1 ＝端末を回した分だけカメラが回る**」の単位にし、**0〜10 を 0.1 刻み**（上手い人は 4〜5、6 の人も）。加速・遊び・なめらかさは**全部別々に選べて、初期はオフ**。**右スティック（タッチなら視点の操作）を使っている間はジャイロを止める**。https://gamedeveloper.com/design/the-absolute-basics-of-good-gyro-controls
- 【事実】TLOU2 は**移動方向へカメラを自動で向ける補助**（オン・オフ・横だけ・縦だけ）を「両方のスティックを同時に使うのが苦手な人向け」に用意。（2 節の Naughty Dog）
- 【推測】スマホ向けの設定は「視点の速さ」「照準時の速さ」の次に、「**スティックのカーブ**」「**タッチの加速の有無**」を足すと良い。ジャイロは操作の追加として大きめ。

---

## 7. 探したが読めなかった・見つからなかった（正直に）

- **GDC Vault は工事中**（gdconf.com/gdc-vault-maintenance へ転送）で、講演のページ・スライドは読めなかった。
- **YouTube の動画そのものは見ていない**。Nesky・Eiserloh・Sheth の中身は videohighlight.com の **AI 要約**（本人も「不正確な所があるかも」と書いている）。
- 「Animation Bootcamp: Animating Cameras for Games」（Simon Unger）：紹介文しか取れなかった（本物のカメラの機能・制約と構図をゲームと映像に当てはめる入門、という内容）。年も 2014 か 2017 か資料で食い違う。https://gamedeveloper.com/art/video-a-primer-on-designing-better-cameras-for-games
- 「Creating a Deeper Emotional Connection」（Dori Arazi）：講演そのものは見られず、GameRevolution の記事で代用。80.lv のインタビュー記事は中身が無かった。
- Mark Haigh-Hutchinson「Real-Time Cameras」（2009、Metroid Prime のカメラ担当）：目次に「三人称・離れた視点」の章があることだけ確認。中身は読めなかった。https://www.routledge.com/Real-Time-Cameras-A-Guide-for-Game-Designers-and-Developers/Haigh-Hutchinson/p/book/9780429258190
- 「The Cameras of Uncharted 3」（Travis McIntosh、GDC 2012）・TLOU2 の射撃の講演（「カメラとキャラの見え方の違い」を扱う）：ページが 403・工事中で読めず。
- PCGamingWiki（各作品の画角の初期値）・Windows Central・Apple のゲーム操作の指針・Gamereactor：読めなかった（403・空・名前が引けない）。
- **各作品の距離（m）・画角（度）の公式値**、**走る時に画角を何度広げるか**の専門家の数字は見つからなかった。
- Game Maker's Toolkit は既存ファイルの「The Challenge of Cameras」以上の新しいカメラの回は今回見つけられなかった。開発者の X の投稿は今回探していない。
