# 調査：サウンドデザイン（ホラーTPSの音づくり・ミックス・空間音響）2026-10-25

調べ役 Claude の外部の調べ物のまとめ。決定事項ではない。導入・購入は決めていない（判断材料だけ）。
価格・規約は調べた時点の物。使う前に公式で確かめて。

---

## 先に結論（5行）

1. プロのホラー音響の共通点は「**音は飾りでなく情報**」。Mr.X の足音は本当にその位置にいる時だけ鳴る（RE2）、Hunt は「全部の音に本物の出所がある」、L4D は「全ての音がゲームの手がかり」。敵が音で気づくゲームなら、**プレイヤーが出した音＝敵が聞いた音、を一致させる**のが最優先【推測】。
2. 壁越しの「こもり」（低い音だけ残す）と「上の階／下の階で音色を変える」は、Hunt・RE2・TLOU・Dead Space のどれもがやっている。**Unity 標準の AudioLowPassFilter＋Raycast で作れる**範囲。
3. 「静けさ→急な音」の落差がホラーの要（RE7・TLOU・Alien）。そのために**環境音を控えめに、大事な音が通る隙間を空ける**（Hunt 2.4 で環境音を下げ直した）。
4. iPhone で使える立体音響（HRTF）は **Steam Audio（v4.5.0 から iOS 対応）と Apple PHASE**。Meta XR Audio は iOS 非対応、Resonance は Unity パッケージが廃止扱い。Unity には標準の HRTF が無い。
5. Wwise/FMOD は「強い音が来たら他を自動で下げる（HDR）」「適応音楽」「足音の切り替え」を楽にするが、**最初の段階は Unity 標準（AudioMixer のダッキング・Audio Random Container・Snapshot）で十分作れる**。導入判断は「音の種類と状態が増えて手で管理しきれなくなった時」が目安。

---

## 用語の一言説明

- **HRTF**：頭と耳の形で音が変わる様子を計算で再現し、イヤホンで前後上下が分かるようにする仕組み。
- **バイノーラル**：人の耳の位置にマイクを置いて録る／計算する立体音。イヤホン前提。
- **オクルージョン（遮蔽）／オブストラクション（障害）**：壁や物で音がさえぎられて、こもったり小さくなったりすること。
- **リバーブ（残響）**：部屋の響き。IR（インパルス応答）＝実際の部屋の響きを録ったデータ。
- **ダッキング**：大事な音が鳴る間、他の音（音楽など）を自動で下げること。
- **HDR オーディオ**：一番大きい音を基準に、他の音を自動で下げる仕組み（DICE が始めた）。
- **LUFS**：人の耳に近い「平均の大きさ」の単位。数字が 0 に近いほど大きい（-16 は -23 より大きい）。
- **縦の重ね（vertical layering）**：同じ長さの音楽の層を足したり引いたりして緊張度を変える方法。**横の並べ替え（horizontal resequencing）**：曲の区間を切り替える方法。
- **RTPC**：ゲームの数値（体力・緊張度など）で音を変える Wwise の仕組み。Unity では AudioMixer の Exposed Parameter で近いことができる。

---

## 1. プロの考え方（作品別）

### 1-1. The Last of Us / Part II（Naughty Dog）
- 【事実】GDC 講演「Breathing Life Into The Last of Us: Part I and II」で、2作にわたり維持した**呼吸システム**を解説。クリッカーから逃げる時の主人公の呼吸など、緊張を呼吸で表す。※GDC Vault が保守中で本文は読めず、説明文のみ（検索結果経由）。https://gdcvault.com/play/1028973/Breathing-Life-Into-The-Last
- 【事実】Part II の感染者の声担当 Beau Jimenez：クリッカーの声に、高サンプルレートで録った「湿った肉の音」を重ねて「気持ち悪いほどリアル」にした。ランナーは「意識が残っているのに襲う衝動に逆らえない」演技、ストーカーは小さく静かなので別の定位（聞こえ方）が必要だった。声優の演出に約2週間。https://www.dualshockers.com/the-last-of-us-part-ii-sound-designer-shares-insights-on-game/
- 【事実】1作目：ドアなど「ポータル（開口部）」を通って音が伝わる仕組みを作り、敵の方向・部屋の響き・距離がおおよそ分かるようにした。プレイヤーはそれで安全な出口を選べる。静けさを意図的に使い、暴力の瞬間を衝撃的にした。オーディオプログラマーは Uncharted 3作分より多い新規コードを書いた。https://www.killscreen.com/how-sound-designers-last-us-built-quiet-armageddon/
- 【事実】Part II のチームは「反応する環境」「感染者」「フォーリー（動きの音）」「アクセシビリティ」に力を入れた（ガラスと呼吸の専用システムあり）。https://www.asoundeffect.com/more-on-the-sound-of-the-last-of-us-part-ii/
- 【読めなかった】「聞き耳モード（Listen Mode）」の音響実装を説明した一次資料は見つからなかった。

### 1-2. Dead Space（Remake, Motive）— ALIVE
- 【事実】A.L.I.V.E. = Adrenaline（アドレナリン）・Limbic System Response（情動反応）・Intelligent Dialog・Vitals（体調）・Exertions（疲労）。アイザックの**心拍・呼吸・台詞の言い方**を状態で変える。https://www.asoundeffect.com/dead-space-game-audio-deep-dive/ ／ https://www.techradar.com/news/dead-space-remake-gets-an-early-2023-release-window
- 【事実（二次情報）】心拍を変える入力：戦闘の複雑さ、スクリプト演出・驚かし、疲労、酸素量、体力。台詞は「通常・疲労・負傷」の3種を用意。https://sportskeeda.com/esports/how-dead-space-remake-take-sci-fi-horror-genre-next-level
- 【事実】遮蔽・障害を作り直し、間の素材・表面で音量が変わり、**廊下の奥へ音が伝わる**ようにした。https://ea.com/ea-studios/motive/news/focus-on-deadspace-audio-design
- 【読めなかった】BPM などの具体的な数値は公開資料に無かった（動画内のみの可能性）。

### 1-3. バイオハザード RE2 / RE7（カプコン）
- 【事実】RE2 の Mr.X（タイラント）の足音は人の足音の録音でなく、多くの音を混ぜて巨体の重さを出した。**足音は飾りではなく、聞こえたら本当に近くにいる**（ディレクター門井氏、PC Gamer。本文は取得できず検索要約）。https://www.pcgamer.com/uk/resident-evil-2s-director-talks-mr-xs-ai-scary-footsteps-and-the-dmx-mod/
- 【事実】RE2：壁越しに近づく足音は「リアルタイムバイノーラル」で処理。**同じ部屋か、上の階・下の階・隣の部屋かをゲーム内で判定して処理を変え**、脅威までの距離を分かりやすくした。部屋をまたぐと複数のリバーブが同時にかかって重くなり、処理落ちは音飛びとして目立つので機種ごとに工夫。音量はまず広いレンジで作り、テレビやヘッドホン向けに幅を狭めた。ゾンビの台詞は「単体か複数か・視界の内外・距離・体力・進行度」で出し分け。https://www.gamespark.jp/article/2019/05/10/89556.html
- 【事実】RE2：約300の部屋の実際の響きを録り（IRリバーブ）、部屋ごとの響きを再現。リアルタイムバイノーラルは**キャラの向きに合わせて切り替える**ので、振り向いても後ろの音は後ろに聞こえる。ゾンビの噛みつき音はセロリ・グレープフルーツ・唐揚げの組み合わせ。https://realsound.jp/tech/2019/01/post-309985.html
- 【事実】RE2：静かな環境音の後に急な大きい音を入れて不安にさせる。https://www.digitaltrends.com/features/resident-evil-2-interview-how-sound-design-injects-horror-into-games/
- 【事実】RE7（GDC 2017）：基本的に全部の音を3Dで鳴らす。場所の形と音源の位置で**リバーブの組み合わせを自動で切り替え**、遮蔽の処理も自動化。部屋ごとのリバーブ範囲はメッシュから自動で作り、デザイナーは微調整だけ（手作業が約3分の1に）。チーム最大15人、収録した道具約700種（24bit/96kHz、約130GB）。https://www.famitsu.com/news/201703/13128851.html
- 【事実】RE7 は CEDEC AWARDS 2017 サウンド部門優秀賞。「静と動のメリハリ」が評価点。https://www.4gamer.net/games/346/G034629/20170707031/

### 1-4. Alien: Isolation（Creative Assembly）
- 【事実（検索要約。本文は 403 で読めず）】音楽は「ステルス」「脅威」「障害物を考慮したエイリアンまでの距離」という数値で動く。3本のステレオ音を1つの6ch ファイルにまとめ、実行中に混ぜる（脅威が近い・気づかれると層を上げる）。https://www.audiotechnology.com/?p=29542
- 【事実（検索要約）】エイリアンが近いと弦のトレモロが膨らみ、**船の環境音が引いて、自分の息や物音がはっきり聞こえる**。エイリアンの足音は最初「重いロボット」に聞こえたので、爪と重さが伝わるよう作り直した。https://www.pcgamer.com/uk/the-audio-of-alien-isolation
- 【事実（検索要約）】「その瞬間にプレイヤーにどう感じてほしいか」から逆算して音を作った（心理音響の研究を参考）。https://www.thesoundarchitect.co.uk/alienisolation/ ※証明書切れで直接は読めず。

### 1-5. Hellblade / Hellblade II（Ninja Theory）
- 【事実】1作目：幻聴を表すためバイノーラル録音を選んだ（声が周りを動き回るという当事者の話から）。ヘッドホン前提。https://www.vice.com/en/article/playing-hellblade-senuas-sacrifice-with-newly-restored-hearing/
- 【事実】Hellblade II：内なる声は全部バイノーラルマイクで録音。**ヘッドホンでミックス**（Neumann NDH20/30）。戦闘を最優先、主人公の声は常に聞こえるように、音楽は RMS（平均音量）に応じて自動で下げる。スピーカー時はバイノーラル素材を全体に下げた。遮蔽・残響は Microsoft Project Acoustics の事前計算。
- 【事実・数値】戦闘の呼吸：アドレナリン値 0〜1、時間で減る。通常は 0（負傷時は最大 0.4）、小攻撃で +0.2、敵を倒すと 1。移動中の呼吸は別系統で疲労に連動。足音は最大3種の地面を割合で混ぜる（例：草60%・土30%・砂利10%）。https://www.asoundeffect.com/senuas-saga-hellblade-ii-game-audio/

### 1-6. MGSV（コジマプロダクション）
- 【事実】作曲の Ludvig Forssell：リニアなゲームは決まったカメラに音楽を合わせられるが、オープンワールドではそれが難しく、環境音に頼り、緊張の瞬間にメロディやリズムを足すのが新しい課題だった。https://www.metalgearinformer.com/kojima-productions-discusses-music-and-sound-of-metal-gear-solid-v/
- 【読めなかった】MGSV の警戒度による音楽切替の技術的な一次資料は見つからなかった（「Harry Mack」という人物の資料も無し。Harry Gregson-Williams のことなら、MGSV では関与が限定的）。

### 1-7. Left 4 Dead（Valve）
- 【事実】Valve の方針：台詞・ゾンビの声・音楽を含め**全ての音はゲームの手がかりでなければならない**。テストで、音ありのプレイヤーの方が成績が良かった。場所に置いた環境音は近づくと大きくなり、進む道を示すことが多い。音楽の多くは 15〜20 秒未満の短いループを複数、ランダムな順番で鳴らす。オーケストラは試したが合わず、ホードの銃声・ゾンビ音とぶつかるので控えめにした。https://www.audiogang.org/valve-gang-summer-summit-2010-wrapup/
- 【事実（二次情報）】特殊感染者は出現時に専用の音の合図があり、見えなくても近くにいると分かる。Music Director はクライアント側で、各プレイヤーが体験していることに合わせる（ハンターに押さえ込まれた本人だけがその曲を聞く）。https://techraptor.net/content/10-years-of-left-4-dead ／ https://www.tuftsdaily.com/article/2017/05/e-everyone-left-4-dead
- 【読めなかった】Valve の GDC 講演の一次資料は見つからなかった。

### 1-8. Hunt: Showdown（Crytek）— 音で位置を読む
- 【事実】3本柱：フィードバック（何が・どこで・危険か）、没入、感情。**全部の音に本物の出所があり、距離で減衰**。カラスが飛び立つ＝誰かがいる。いつもと違う静けさが緊張を生む。https://blog.playstation.com/?p=221483
- 【事実】独自 HRTF（CrySpatial）で前後上下を表す。**距離減衰と遮蔽は HRTF とは別の仕組み**で処理。ヘッドホンはステレオ設定＋OS のバーチャルサラウンドは切る、スピーカーでは HRTF を切る。https://www.huntshowdown.com/news/dev-insight-a-deep-dive-into-3d-audio-in-hunt
- 【事実】Update 2.4：足音が鳴らない原因の多くは**地面の種類の割り当て漏れ**。遮蔽は素材で強さを変える（石は強く、木・布は弱く）。**上の階の足音は「近く低い」、下の階は「うつろでカチカチ」**。近距離の銃声を映画的にした変更は距離が分かりにくくなったので戻した。**環境音を下げ直して、大事な音を聞こえやすく**した。音源位置の更新頻度を上げた。https://www.huntshowdown.com/news/dev-insight-audio-design-recap-what-s-new-in-update-24
- 【事実（ファン資料）】カラス・アヒル・馬・枯れ枝・犬小屋・鶏小屋が「音の罠」。わざと鳴らして敵をおびき寄せる使い方もある。https://kosgames.com/hunt-showdown-beginners-guide-2021-8865/

---

## 2. 技術

### 2-1. 足音システム
- 【事実】足音は「かかと」と「つま先」の2打。速いほど間隔が縮む（例：歩き 400〜600ms → 走り 0〜50ms、地面で変える）。地面の種類で素材を切り替える。https://blog.criware.com/index.php/2020/08/19/creating-interactive-footsteps-in-ue4-with-adx2/
- 【事実】市販パックの例：地面16種、動き5種（歩き・走り・しゃがみ・ジャンプ開始・着地）、アニメーションの印で鳴らす。https://www.fab.com/listings/018d6a54-4b65-4e2a-abe0-196c8a27a8a5
- 【事実】Hellblade II は地面3種を割合で混ぜる（上記）。Hunt は地面の割り当て漏れで無音になった（上記）。
- 【推測】敵が音に反応するゲームでは「足音の音量＝敵に届く距離」を同じ数値から出すと、プレイヤーの耳と AI が一致して分かりやすい（RE2・Hunt の「音は本物の位置」の考え方）。病院のような屋内なら床材はリノリウム・タイル・金属（階段・格子）・ガラス片・水たまり程度に絞れる。

### 2-2. 遮蔽・壁越しのこもり
- 【事実】Unity でのよくある作り方：聞き手から音源へ Raycast（細い柱で誤判定しないよう**複数本**）→ 当たった数で音量と AudioLowPassFilter の上限周波数を変える → 時間でなめらかにする（ちらつき防止）。壁専用レイヤーを使う。https://booth.pm/ja/items/8566260 ／ https://discussions.unity.com/t/sound-through-wall-audio-zones/37505
- 【事実】Hunt：素材で遮蔽の強さを変える。TLOU：開口部（ポータル）経由で回り込む。RE2：同じ部屋／上下階／隣室で処理を変える（上記）。
- 【推測】最初は「同じ部屋か・隣か・上下階か」をルーム情報（Trigger）で判定し、こもり具合を3段階にするだけでも RE2 に近い効果が出る。Raycast より軽く、iPhone 向き。

### 2-3. 残響（部屋ごとのリバーブ）
- 【事実】Unity の AudioReverbZone：聞き手が範囲に入ると効く。minDistance（既定 10）で最大、maxDistance（既定 15）で無効。https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/audioreverbzone
- 【事実】RE7：部屋のメッシュから範囲を自動作成、RE2：約300部屋の IR。部屋をまたぐと複数リバーブで重くなる（上記）。
- 【推測】iPhone では「部屋の種類ごとに AudioMixer の Snapshot（病室・廊下・階段・ロビーの4種程度）を切り替える」方が、ReverbZone を沢山置くより軽く管理しやすい。

### 2-4. HRTF・空間音響（iPhone で動くか）
- 【事実】Unity は標準の spatializer（HRTF）を持たない。Unity 6 マニュアルの表：Meta XR Audio＝Windows/Android、Steam Audio＝Windows/macOS/Linux/Android、Resonance＝Android/iOS/Web、Apple PHASE＝iOS/macOS。https://docs.unity.com/en-us/engine/6000.0/manual/xr/audio/vraudio-spatializer
- 【事実】ただし Steam Audio 本家は **v4.5.0 で iOS（iPhone/iPad）対応を追加**し、Unity プラグインも対応。最新 v4.8.1。Unity マニュアルの表が古い。機能：HRTF、遮蔽、反射、事前計算の伝搬（Baked Propagation）。https://github.com/ValveSoftware/steam-audio/releases ／ https://valvesoftware.github.io/steam-audio/
- 【事実】Resonance の Unity パッケージは廃止扱い（2020.1 で削除予定と記載）。https://docs.unity3d.com/2019.4/Documentation/Manual/com.unity.google.resonance.audio.html
- 【事実】Apple PHASE の Unity プラグイン：「形と素材を考慮した空間音響」、Apple 公式プラグイン群の最低 iOS 15.6、自分で `build.py` でビルドする形。https://github.com/apple/unityplugins
- 【事実】Steam Audio の反射計算は音源が多く形が動く場面で CPU が重くなる（二次情報）。モバイルでの具体的な負荷の数値は見つからなかった。https://gpuopen.com/gdc-presentations/2019/gdc-2019-s3-powering-spatial-audio.pdf
- 【事実】HRTF は人によって合う合わないがある（Hunt）。バイノーラルの効果はヘッドホンが無いとほぼ消える。https://bps.org.uk/psychologist/pushing-beyond-stereotypes-voice-hearing
- 【推測】iPhone のスピーカーでは HRTF の効果がほぼ無いので、「イヤホン時だけ HRTF を使う」設定の切替が要る。Steam Audio を試すなら HRTF＋簡単な遮蔽だけにし、反射は使わないのが安全。

### 2-5. ダイナミックミックス（ダッキング・優先度・同時発音数）
- 【事実】Unity：同時に実際に鳴る数（Max Real Voices）は既定 32（最大 255）、仮想（止めて位置だけ追う）は既定 512（最大 4095）。超えると**優先度の低い順**（同じなら音量の小さい順）に仮想化。priority は 0 が最重要、既定 128。https://gamedevbeginner.com/unity-audio-optimisation-tips/ ／ https://docs.unity3d.com/ScriptReference/AudioSource-priority.html
- 【事実】Unity AudioMixer の **Duck Volume** 効果＋Send で、効果音や声が鳴る間に音楽を下げられる（公式チュートリアルあり）。https://learn.unity.com/tutorial/audio-mixing-1
- 【事実】DICE の HDR：「全ての音は大事、ただし同時にではない」。音の大きさ＝重要度とみなし、一番大きい音を基準に他を下げる。ダッカーや Snapshot だけでは破壊の多いマルチプレイを捌けなかった。音域は小さい音〜痛みの限界 約130dB を想定。Wwise の HDR も同じ考え（しきい値と比率）。**HDR に入るのは一握りの音だけにする**のがコツ。https://designingsound.org/2013/06/21/finding-your-way-with-high-dynamic-range-audio-in-wwise/ ／ https://www.slideshare.net/slideshow/adaptive-mixing-in-frostbite/3128152
- 【事実】HDR が効き過ぎると中距離の銃声が1〜2丁しか聞こえなくなるという不満もある（BF6 の利用者の投稿、未確認）。https://forums.ea.com/discussions/battlefield-6-general-discussion-en/mid-range-gunfire-collapse--occlusion-mismatch-50%E2%80%9380m/13631537

### 2-6. 適応音楽（緊張度で層を変える）
- 【事実】縦の重ね（層を足し引き）と横の並べ替え（区間を切替、小節の頭で）。多くの作品は両方を使う。**Unity でも同期した AudioSource 2本＋音量の変化だけで作れる**。https://sounddesign.irpr.agency/glossary/vertical-layering/ ／ https://bugnet.io/blog/adaptive-music-a-beginners-guide
- 【事実】Alien：3層を緊張度で（上記）。L4D：短いループをランダム（上記）。
- 【推測】ゾンビ物なら「静か／警戒（敵が気づきかけ）／追跡」の3層で十分なことが多い。協力プレイでは L4D のように**本人の状況に合わせる（クライアント側）**のが自然。

### 2-7. 銃声・打撃音の重ね方（レイヤリング）
- 【事実】銃声は「アタック（瞬間）・ボディ（芯）・テール（残響）＋機械音・重低音」。弱く聞こえる時は大抵どれかが欠けているか、ぶつかっている。テールが距離と場所の手がかり（屋内の短い反響／屋外の長い減衰）。https://violetrecording.com/how-to-design-weapon-sounds/ ／ https://www.liortega.com/post/first-person-shooter-gun-sound-design
- 【事実】Hunt：屋内の銃声テールを作り直し、距離が分かりやすいよう近距離の演出を戻した（上記）。
- 【推測】iPhone スピーカーは重低音が出ないので、重さは「アタックと中域」で出す必要がある（2-9）。

### 2-8. 静けさの使い方
- 【事実】RE7「静と動のメリハリ」、TLOU「静けさを意図的に」、Hunt「いつもと違う静けさが緊張」、Alien「環境音が引いて自分の息が聞こえる」（上記）。Wwise HDR では爆発の直前に一瞬の無音を作る手法も紹介。https://designingsound.org/2013/06/21/finding-your-way-with-high-dynamic-range-audio-in-wwise/
- 【事実】静けさに頼り過ぎ・驚かし頼みは単調になる、という指摘（ブログ、信頼度低め）。https://www.wayline.io/blog/silence-is-scary-sound-design-horror-games

### 2-9. ゾンビの声のバリエーション
- 【事実】Unity 6 の **Audio Random Container**：クリップの中からランダム再生、音量・ピッチの幅、「全部鳴るまで繰り返さない（Shuffle）」「直前の n 個を避ける」。https://docs.unity.com/en-us/engine/6000.0/manual/audio/random-container/ui
- 【事実】RE2：状況（単体/複数、視界、距離、体力、進行度）で声を出し分け（上記）。TLOU：感染段階ごとに人間らしさの残り具合を変える（上記）。Dying Light 2：人と感染の間の声を演じて録音（https://www.asoundeffect.com/?p=666214 ※ページ本文は取得できず検索要約）。

---

## 3. モバイル（iPhone）の注意

- 【事実】圧縮：短い効果音＝Decompress On Load（Vorbis）、長めの音＝Compressed In Memory（ADPCM は約 3.5 分の 1 で CPU が軽いが、音楽・環境音には雑音が目立つ）、音楽＝Streaming。MP3 は避ける（ループの問題）。同時ストリーミングは CPU に注意。3D 音は **Force To Mono で半分**に。https://gamedevbeginner.com/unity-audio-optimisation-tips/ ／ https://docs.unity3d.com/Manual/AudioFiles-compression.html
- 【事実】Max Real Voices は弱い端末で 40 以下が目安（gamedevbeginner の意見）。Project Settings の「Virtualize Effect」で聞こえない音のエフェクトを止めて CPU 節約。https://docs.unity3d.com/Manual/class-AudioManager.html
- 【事実】iPhone のスピーカーは低音がほとんど出ない。スピーカーとイヤホンの両方を想定、効果音は 22kHz に下げることも多い（2011年の記事）。モノラルで聞いても成り立つミックスに。https://designingsound.org/2011/02/03/tips-on-audio-creation-for-iphone/
- 【事実・数値（ラウドネス）】
  - Sony ASWG（2012）：PS3 -23 LUFS、PS Vita -18 LUFS（±2 LU）。https://designingsound.org/2012/07/30/video-games-and-loudness-standards-interview-with-sonys-garry-taylor/
  - R. Bridgett（2015）：家庭機基準 -24 LUFS／**本体スピーカー -16.2 LUFS**／イヤホン静か -24／イヤホン騒がしい所 -18〜-16。出力先（スピーカーかイヤホンか）で目標を切り替える提案。https://audiomediainternational.com/mobile-loudness-an-adaptive-approach/
  - Meta Quest：-16 LUFS。https://developers.meta.com/horizon/documentation/native/audio-loudness-meter-overview/
  - 【事実】「モバイルは -16」という公式規格は見つからなかった。
- 【推測】スマホ向けなら -18〜-16 LUFS 付近が出発点。設定画面に「スピーカー／イヤホン」切替（または自動判定）を用意すると、HRTF のオンオフと音量の目標を一緒に切り替えられる。

---

## 4. 小規模チームでの進め方の目安【推測】

- 上の 1〜3 章のうち、「音と AI の聞こえ方の一致」「ミキサーの整理とダッキング」「声のランダム化」「床材別の足音」「部屋判定のこもり」「Snapshot の響き」「3層の適応音楽」「ラウドネスの目安」までは Unity 標準で作れる。HRTF だけは Steam Audio（無料・iOS 対応、2026-10 調べ）か Apple PHASE の追加が要り、効果はイヤホン時のみなので、CPU 負荷を実機で測ってから。

### Wwise / FMOD 導入の判断材料
- 【事実】Wwise/FMOD は HDR（自動の優先度ミックス）、RTPC、足音のスイッチ、ラウドネス計測を標準で持つ。RE7 も Wwise を使用。Bridgett によると、出力先に応じたラウドネス調整は Unity では自作が要り、Wwise には計測機能がある。https://audiokinetic.com/en/blog/wwise-hdr-overview-and-best-practices-for-game-mixing ／ https://audiomediainternational.com/mobile-loudness-an-adaptive-approach/
- 【推測】導入を考える目安：①状態（緊張度・体力・場所）で変える音が多くなり、AudioMixer の手作業で追えなくなった ②4人分の声・銃声・ゾンビ群で優先度の自動整理（HDR）が欲しくなった ③サウンド担当を別に置く。逆に、4 章に挙げた物は Unity 標準で作れるので、**最初から必要ではない**。
- 【未確認】Wwise/FMOD のライセンス費用・iOS ビルドへの影響・使っているアセットやネットワークの仕組みとの相性は今回調べていない。導入を検討する時は公式で確認が要る。

---

## 読めなかった・確認できなかった物（正直メモ）
- GDC Vault（TLOU 呼吸、RE7 "The Sound of Horror"）：保守中で本文不可。説明文のみ。
- PC Gamer（RE2 門井氏、Alien Isolation）、audiotechnology.com（Alien）：本文取得できず、検索結果の要約のみ。
- thesoundarchitect.co.uk（Alien、TLOU 1 Kovats インタビュー）：証明書切れで取得不可。
- Naughty Dog の聞き耳モードの音響実装、Valve L4D の GDC 一次資料、MGSV の音楽切替の技術資料、Dead Space ALIVE の数値：見つからず。
- 現行 iPhone のスピーカーの周波数特性の数値：見つからず（「低音はほとんど出ない」という記述のみ）。
- Steam Audio の iPhone 上での CPU 負荷の数値：見つからず。

## 出典数
上記 URL 計 40 件以上（うち本文を直接読めたもの約 25 件、検索要約のみのものは本文中に明記）。

## 追記（2026-11-03）無料で使える効果音の素材
- 【事実】**Wrong Room**（Parallel Minds、フランス・リヨン）：ホラーの効果音 188 個・17 フォルダ、WAV 24bit/96kHz。好きな額で、0 円でもよい（2026-11 調べ）（メールにリンクが届く。リンク先は案内ページで、本体は `/api/packs/file?t=…`）。ゲームに使ってよく、クレジットは不要。音のまま配る・Content ID に登録する・AI の学習に使うのは禁止（LICENSE.txt v1.0、2026-10-31）。https://parallel-minds.studio/sample-packs/wrong-room-horror-sound-effects
- 【推測】ほかの素材と並べて使う時は、録り方の違い（音の質）が目立たないか先に比べる

## 追記（2026-11-28）回復・ごほうびの音の型
- 【事実】協和する音は良い知らせ、協和しない音は悪く聞こえやすい。上がる音は成功・期待・開く感じ https://www.audiokinetic.com/en/approaching-ui-audio-ui-design-perspective-2
- 【事実】長調の和音は明るく、上がる音階は「増える」 https://designcode.io/sound-design-intro
- 【事実（検索の要約）】高い小さなベル＝ごほうび、上がるグリッサンド＝力が増える https://mesaonline.org/?p=238154
- 【未確認】L4D・TLOU・Dying Light・Days Gone・バイオの回復の音を説明した公式資料は見つからなかった
- 【推測】型は「上がる・長調や 5 度の重なり・高いベル・0.2〜0.4 秒の余韻・全体 0.5〜1.2 秒」。本物の物音（ジッパー・布・スプレー）だけでは「良くなった」が伝わりにくく、楽器の音を足す方が伝わりやすい（推測）
