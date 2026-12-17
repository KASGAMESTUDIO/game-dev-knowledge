# 敵AI（ゾンビ・感染者）とステルスの知覚、AIディレクターの調査（2026-10-25）

外部の調べ物のまとめ（Claude が調べた）。決定事項ではない。
価格・規約は調べた時点の物。使う前に公式で確かめて。
殴られ方・倒れ方は `RESEARCH_ZOMBIE_REACTIONS_2026-10-23.md` にあるので、ここでは「気づく・追う・探す・諦める」と「波の作り方」「数と通信」に絞る。

---

## 先に結論（5行）

1. **一番効くのは「気づく前の途中段階」を見せること**。The Last of Us の感染者は、音を聞き始めると「ざわつく」状態に入り、すぐには襲わない。その間にプレイヤーが止まる・隠れる・瓶を投げる余地がある。「聞こえた＝追う」の一段しかない敵なら、短い **「ざわつき」** を足すのが一番安くて大きい。
2. **足音は「速さに比例する大きさ」にする**（TLOU）。「歩き／ダッシュ」の2段ではなく、速さ×係数の連続値にすると、「ゆっくりなら近づける・急ぐとバレる」が自然に伝わる。気づいていないゾンビは耳を鈍くする（TLOU）。
3. **見えない所のゾンビに気づかれると「理不尽」に感じる**（Splinter Cell Blacklist）。画面に映っていないゾンビは、ある距離より遠ければ耳を半分にする、で「急に面白くなった」と開発者が書いている。音の距離は「直線」ではなく「扉を通る道のり」で測ると壁越しが自然になる。
4. **AIディレクター（流れの監督役）は、L4Dの公開資料に具体的な数がある**：緊張（Intensity）を「被弾・掴まれ・倒れ・近くでゾンビが死ぬ」で上げ、敵と交戦中は下げない。山を越えたら **3〜5秒**保って、その後 **30〜45秒**は新しい敵を出さない。群れ（Mob）は **90〜180秒**おき（Normal）、**75%は後ろから**、プレイヤーから見えない所に出す。敵を手で置くゲームでも「置いた敵＋少しの追加」と「耳の鋭さ」を動かす形で小さく入れられる【推測】。
5. **iPhoneでの数は「近くだけ本気で動かす」が基本**（L4DのActive Area Set＝プレイヤー周りだけ敵を実体化）。遠いゾンビはAI・アニメを止め、経路の引き直しは間引く。通信はホストがAIを動かし、送るのは「XZ位置＋向き＋状態番号」程度にする（Unity公式Boss Roomの方法）。

---

## 用語（最初に一言）

- **知覚（Perception）**：敵が「見る・聞く・触る」で情報を受け取る仕組み。
- **気づき（Awareness）メーター**：見た・聞いた量をためて、一定でバレる数値。ゲージ。
- **視界コーン（Vision cone）**：敵の目の前の円すい形の「見える範囲」。
- **AIディレクター（AI director）**：個々の敵ではなく、ゲーム全体の緊張の波を見て敵の出し方を変える監督役のAI。
- **フローフィールド（Flow field）**：マス目ごとに「目的地へ向かう矢印」を1回だけ計算し、全員がそれに従う方法。大群向け。
- **LOD AI**：遠い敵ほど考える回数・アニメを減らして軽くすること（LOD＝詳細度）。
- **ホスト権威（Server authoritative）**：AIの判断はホスト1台だけが行い、他の端末は結果を受け取って表示するだけ。

---

## 1. 感染者AIの作り

### 1-1. The Last of Us（Part I）感染者 ― 一番参考になる

出典：Mark Botta「Infected AI in The Last of Us」Game AI Pro 2 第33章（無料PDF）
http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter33_Infected_AI_in_The_Last_of_Us.pdf
補足：Game Developer「Endure and Survive: The AI of The Last of Us」（AI and Games の書き起こし）
https://www.gamedeveloper.com/design/endure-and-survive-the-ai-of-the-last-of-us

【事実】
- 4種類：ランナー（速い・視力あり・弱い）、ストーカー（速い・暗がりで待ち伏せ）、クリッカー（中速・**盲目**・素手の近接が効かない）、ブローター（遅い・盲目・装甲）。**全種類とも主に「耳」で動く**。
- 実際の効果音ではなく、AI専用の「論理的な音」を出す。デザイナーが「どの音がどの種類にどこまで届くか」を決められ、効果音の変更がAIに影響しない。
- 感染者の耳は人間の敵の **約6倍** 鋭い。ただし **気づいていない時は耳を鈍くする**（ステルスで観察・計画する時間を作るため）。式は「音の半径 × 種類と状態ごとの倍率」。
- 壁で音が部分的にさえぎられる：音を出すたびに、範囲内の各キャラから音源へレイ（見えない線）を飛ばし、遮られ具合を調べる。完全に遮られたキャラには届かない。
- **しゃがめば背後に回れる、を感染者ではやめた**。代わりに「移動音の半径をプレイヤーの速さに比例」させた。遠くは速く、近くはゆっくり、が必要になる。
- それを伝えるため、**音を聞き始めると「ざわつき（agitated）」状態**に入り、発見の前にプレイヤーが反応できる。
- 動かないプレイヤーを近くで見つけるため、**音のしない「呼吸音」をごく短い範囲で出している**。
- クリッカーの「反響定位（エコーロケーション）」は、最初は鳴くたびに一瞬だけ視覚を入れる作りだったが、**盲目の敵に“見られた”のがプレイヤーに伝わらず混乱したので削除**。「伝えられない仕組みは入れない」が教訓。
- 投げた物の音には、「投げた人」を推理せず **音そのもの**に寄っていく。瓶・レンガが武器並みに価値を持つ。火炎瓶で全員が火に入るのは簡単すぎたので **一度に燃える数を制限**。煙玉は本来耳の敵に効かないが、面白さのため **煙の中では耳も効かない**ことにした。
- 行動は優先順位つきの「スキル」の列：ランナー＝燃える＞追う＞探す＞ついて行く＞眠る＞うろつく。最後の「うろつく」は必ず実行できる（固まらないため）。
- **探す**：最後に見た位置から「隠れ場所が見える点」を組み立て、予測位置に近い点から回る。網羅はせず、**いずれ興味を失ってうろつきに戻る**。目的は「プレイヤーを動かし続けること」。
- **追う**：見つけたら「振り向いて叫ぶ」→ 一直線に追う。追う途中で **時々止まって辺りを見回す**（プレイヤーが隠れる・反撃する隙）。
- **ついて行く（Follow）**：感染者同士は情報を共有しない。でもそれだと鈍すぎたので、「追っている仲間に何となくついて行く」スキルを足した。**ついて行く側は獲物の位置を知らない**。最初に気づいた個体が一番先に着く。
- **眠る**：感覚がかなり鈍い待機。速すぎ・近すぎると **一瞬身じろぎしてまた眠る**（注意しろという合図）。大きな音で起きて周りを少し探してまた眠る。何度も起こすと怒って追う。追い終わった後は眠りに戻らずうろつく。
- 難易度は数を増やさず（メモリの都合）、**反応のしきい値**で変えた。低難易度のクリッカーは近くの刺激に「振り向いて鳴く」だけ、高難易度ではすぐ追う。
- コードに「ランナーなら」と種類名を書かず、全部データ（つまみ）で種類を作る。

【推測】「目が見えず音で気づく」ゾンビを作るなら、作りはクリッカーとほぼ同じ方向。TLOUの「ざわつき」「速さ比例の足音」「気づく前は耳が鈍い」「身じろぎの合図」はそのまま使える。

### 1-2. The Last of Us（人間の敵）とPart II

出典：Travis McIntosh「Human Enemy AI in The Last of Us」Game AI Pro 2 第34章
http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter34_Human_Enemy_AI_in_The_Last_of_Us.pdf
GDC Vault 講演ページ（動画は有料で見ていない）：https://gdcvault.com/play/1020338/contactUs

【事実】
- ただの円すいでは「すぐ横にいるのに見えない／遠すぎるのに見える」が起きたので、**鍵穴形**（近くは広く、遠くは細い）の視界にした。
- 視界に入っても、**約1〜2秒**（普通の敵）タイマーがたまるまでは「見つかった」にならない。戦闘中は短い。
- 見つけていない時は胸の中心へ、戦闘中は頭のてっぺんへレイを飛ばす（最初は全関節に飛ばしていて重かった）。
- 最後に見た位置からプレイヤーが **5m以上** 離れたら、その位置へ集まって探す。
- 撃つのは1人だけでよく、他は回り込み・隠れる。回り込み役は毎フレーム1人だけ選ぶ。

Part II（発売前の開発者インタビュー。最終版と違う可能性あり）
https://gamingbolt.com/the-last-of-us-part-2-ai-is-smarter-in-reacting-to-stealth-than-first-game
https://gamingbolt.com/the-last-of-us-part-2-really-shines-in-stealth-sections-co-director
【事実（記事の発言）】犬が匂いの跡をたどる新しい感覚を足した。「仲間が矢で倒されたのは分かるが、どこから撃たれたかは分からない」中間の状態を作った。ストーカーは突っ込まず、逃げて隠れ、群れで不意打ちする。
【読めなかった】Part II専用のGDC講演は見つからなかった。草むらでの見え方の具体的な数は記事が途中で切れていて不明。

### 1-3. Left 4 Dead（AIディレクターと群れ）― 一次資料に数がある

出典A：Michael Booth「Replayable Cooperative Game Design: Left 4 Dead」GDC 2009 スライド
https://cdn.fastly.steamstatic.com/apps/valve/2009/GDC2009_ReplayableCooperativeGameDesign_Left4Dead.pdf
出典B：Michael Booth「The AI Systems of Left 4 Dead」2009 スライド（Valve公開資料。取得時のURL：https://www.valvesoftware.com/publications/2009/ai_systems_of_l4d_mike_booth.pdf 。取得ツールは404と表示したが同じ題のPDFが保存され、本文を読めた）
出典C：Valve Developer Wiki「info_director」 https://developer.valvesoftware.com/wiki/Info_director

【事実（出典A）緊張の測り方】
- 生存者1人ずつの「感情の強さ（Intensity）」を1つの小数で持つ。
- 上がる時：ゾンビに傷つけられた（**ダメージ量に比例**）、倒れた（行動不能）、崖から落とされた、**近くでゾンビが死んだ（距離に反比例）**。
- 時間とともに0へ下がる。ただし **ゾンビと交戦中は下げない**。
- 4人の **最大値** を見る。高すぎたら大きな脅威をしばらく取り除き、そうでなければ脅威を出す。

【事実（出典A）波の4段階】
| 段階 | 中身 |
|---|---|
| 盛り上げ（Build Up） | 緊張が山のしきい値を越えるまで、全部の脅威を出す |
| 山を保つ（Sustain Peak） | 山を越えてから **3〜5秒** は全部出し続ける |
| 山を下ろす（Peak Fade） | 最小の脅威に切り替え、緊張が山の範囲から下がるまで待つ。今の戦闘を最後までやらせ、**自然な切れ目が来るまで休みを始めない** |
| 休み（Relax） | 最小の脅威を **30〜45秒**、または次の安全部屋へ十分進むまで |
- 「全部の脅威」＝うろつくゾンビ＋群れ＋特殊感染者。「最小」＝落ち着くまでうろつき無し・群れ無し・特殊無し（既にいる特殊は攻撃してよい）。**ボス戦はこの波の対象外**。

【事実（出典A）敵の置き方】
- プレイヤー周りのナビメッシュ範囲だけを「Active Area Set（活動範囲）」とし、そこだけゾンビを作る・消す（数百体を限られた実体の使い回しで表現）。
- うろつくゾンビは各エリアに「数C」だけ持ち、範囲に入った時にC体作る。**エリアがプレイヤーに見えた時点・休み中は数を0にする**（見ている前で湧かない）。
- 群れ（Mob）：**20〜30体**。**Normalで90〜180秒の不規則な間隔**。休み中は出さない。ブーマーのゲロで強制発生し間隔をリセット。群れの大きさは出た直後は小さく、時間とともに最大へ（連続発生がきつすぎないように）。
- 出す場所：**75%は後ろから**（前はうろつき・特殊・ボスと戦っているので）。「進んだ距離（flow）」がチームより後ろのエリアだけ選ぶ。
- 特殊感染者：個別の不規則な間隔、休み中は出さない、**見えていないエリアに出す**。スモーカーは上を選ぶ。
- ボス：道のりN単位ごとに±ランダム。「タンク・ウィッチ・無し」を配り、同じものを連続させない。
- 「いつ・どこ」を台本で固定するとリプレイ性と協力が死ぬ（全員が暗記して競争になる）。「何が」は固定でもよい。
- **予告（Dramatic Anticipation）**：扉を破ってくる音、群れが走ってくるのが見える、車の警報（鳴らさない緊張と鳴った後の群れの2重）、閉じ込められた仲間の声、倒れて出血。「来ると分かっている方が怖い」。
- 「掴む」感染者は1体でも危険で、自然に協力を強いる。特殊感染者は孤立を罰し、助ける側に「ヒーローになる機会」を与える。

【事実（出典B）動かし方】
- 全キャラが「先の点へ向かう＋近くの障害物よけ」の追従（Reactive Path Following）。経路の引き直しが安く、群れの寄り集まりとも相性がよい。
- ゾンビは素早くよじ登れる（前方を数本のトレースで調べ、高さに合う登りアニメを選ぶ）。
- 行動は「移動・体（アニメ）・視覚・意図」に分け、意図は状態の積み重ね（中断と再開）。遷移には必ず「理由の文字列」を付けてデバッグ表示する。
- 仲間ボットは人間を優先、誤射しない、遠く離れたら **誰も見ていない時に** チームの近くへ瞬間移動。

### 1-4. Alien: Isolation（エイリアン）― 「二重の脳」と脅威ゲージ

出典：Game Developer「The Perfect Organism: The AI of Alien: Isolation」（AI and Games の書き起こし）
https://www.gamedeveloper.com/design/the-perfect-organism-the-ai-of-alien-isolation
Game Developer「Revisiting the AI of Alien: Isolation」
https://www.gamedeveloper.com/design/revisiting-the-ai-of-alien-isolation

【事実】
- **監督AI（マクロ）**は常にプレイヤーの位置を知る。**エイリアンAI（ミクロ）**は知らない。監督は時々「だいたいこの辺」とエイリアンを向かわせるが、**正確な位置は渡さない**。エイリアンは自分の感覚で探す（＝ずるをしない）。
- **脅威ゲージ（Menace gauge）**：攻撃ではなく「近くにいる緊張」でたまる。エイリアンが近い、プレイヤーから見える、モーショントラッカーで近く・すぐ来られる距離、で上がる。別の部屋だと上がりにくい。しきい値で **通気口へ引っ込ませる（休み）**。
- ゲージのつまみ：クールダウン時間、山に達してから引っ込むまでの時間、1回の出番で脅威を与える回数の上限。前に出る／引っ込む比率の組み合わせは約12種類。
- 視覚：4種類のコーン（通常・注視・周辺・近距離）。**それぞれ時間でたまり**、しきい値で行動が開く。煙・暗さで見えにくい。懐中電灯は通常より感度が高い。
- 聴覚：音ごとにしきい値。銃声は重い。しゃがみ・歩き・走りで移動音が違う。トラッカーの音は **約1.5m** 以内だけ。
- 背中のすぐ後ろへの短いレイ（「後頭部の目」）で真後ろからの接近を防ぐ。
- 感覚の値は **時間で薄れ**、いずれ忘れる。
- 探す（社内では「stalking」）：探す半径が回を追うごとに縮み、プレイヤーへ絞り込む。中心に立たないドーナツ形もある。わざと最短でない順に回り、迷っているように見せる。デザイナーは「ここは絶対に見ない」場所を指定できる（理不尽な待ち伏せを防ぐ）。
- 行動の木（ビヘイビアツリー）の一部は最初は鍵がかかり、**プレイヤーが同じ逃げ方を繰り返すと開く**（ロッカーを調べる等）。**プレイヤーの死を条件にはしない**（理不尽に感じるため）。
- 難易度：易しいと視覚と移動音への反応が **3分の1以上** 下がる。難しいと引っ込む時間が短く、ゲージの持続が長く、巡回範囲が狭い。
- 瞬間移動はキャンペーン全体で2回だけ（ムービー用）。

### 1-5. バイオハザード RE:2（2019）のタイラント（Mr.X）

出典：PC Gamer のディレクター門井和規氏インタビュー（本文は取得できず、検索結果の要約のみ）
https://www.pcgamer.com/uk/resident-evil-2s-director-talks-mr-xs-ai-scary-footsteps-and-the-dmx-mod/
https://wegotthiscovered.com/?p=778291 ／ コミュニティの観察：https://steamcommunity.com/app/883710/discussions/0/1743358239841743820

【事実（インタビュー要約）】原作と違い、部屋が離れていても追ってくる。見失うと、エリアの区画を1つずつ順に調べて回る。近くで音を聞く・遠くで姿を見ると、その方向へ一気に向かう。**一定時間見つからないと感覚が鋭くなる**（具体の仕組みは非公開）。
【未確認（プレイヤーの観察）】見えている間は視覚追跡、見失うと音で追う。銃声・ガラス割れ・ゾンビの攻撃音に反応。
【読めなかった】記事本文。足音の作り方の発言の詳細は取れていない。

### 1-6. 大群：Days Gone／World War Z

Days Gone
https://embed.gamereactor.eu/days-gone-dug-deep-into-ps4-power-for-huge-zombie-hordes/
https://twinfinite.net/2019/04/days-gone-video-bend-studio/
https://www.gameinformer.com/b/features/archive/2018/05/16/days-gones-horde-vs-game-informer.aspx
【事実（記事）】大群は画面に最大 **500体**。エンジニア1人が主導。Unreal 4 を大きく改造。開発者は「ほぼ集合意識（hive mind）」と表現。Game Informerの試遊は約300体。時間帯で密度が変わる（昼は洞窟で休み、夜は動く）。
【読めなかった】GDC「Squad Coordination in Days Gone」（ログイン必要）。遠い個体をどう軽くしたかの技術資料は見つからなかった。

World War Z（Saber Interactive）
https://en.wikipedia.org/wiki/World_War_Z_(2019_video_game)
https://mp1st.com/news/world-war-z-dev-diary-takes-us-behind-the-scenes-of-the-zombie-shooter
https://gpuopen.com/?p=14620（Vulkan講演。スライド中身は未読）
【事実（開発者の説明）】自社エンジン「Swarm Engine」で同時に最大約1000体（資料により500〜1000）。**遠い群れはAIを単純化し、近づくと個体が群れから離れて独立して動く**。魚の群れのように一体で動く。積み重なって「ピラミッド」になり高所に届く（倒さないと届いてしまう）。トレーラーに「smart intensity director（緊張の監督）」の記載。
【推測】「遠くは群れとして1つ、近くは個体」は、iPhoneでの数の工夫にそのまま使える考え方。

### 1-7. Dying Light の夜、Dead Island 2、Back 4 Blood、GTFO

- Dying Light（ファンWiki・掲示板。開発元資料ではない）https://dyinglight.wiki.gg/wiki/Night
  【未確認】夜のボラタイルは主に視界コーンと動きで気づく。懐中電灯で少し遠くから見つかる。追跡は「見つかる・攻撃する」で始まる。
- Dead Island 2 https://www.trueachievements.com/n50987/dead-island-2-interview-dambuster-studios
  【事実】戦闘は「流れるように・失敗を罰しない・物理で動く」が狙い。**ゾンビの聴覚・発見の仕組みの資料は見つからなかった**。
- Back 4 Blood https://www.gamedeveloper.com/design/behind-back-4-bloods-ingenious-card-system
  【事実】ディレクターは「腐敗カード」を山札に入れる（濃霧・大群の増加・装甲の敵・時間制限など）。走行中にも差し込める。**どう選ぶかは非公開**。
- GTFO（10 Chambers）https://www.greenmangaming.com/intel-feature/10-chambers/gtfo-enemies-and-monsters/ ／ https://gtfo.wiki.gg/wiki/How_to_play
  【事実（記事）】眠っている敵は4段階：眠り（安全）→ 走査（赤く光り見回す。動くと次へ）→ 脈打ち（心音が聞こえ光が強くなる。**動くとバレる**）→ 警戒。
  【未確認（攻略情報）】近くの眠りを倒すと **約5m** 以内の仲間が起きることがある。見えない所での処理は光っていても気づかれない。立つ／しゃがむの切り替えも音になる。
  【推測】「心音と光で、今動いてはいけない時が分かる」は、目の見えない敵の状態を **音と体の動きで読ませる** ヒントになる。

---

## 2. ステルスの知覚モデル

### 2-1. Splinter Cell: Blacklist ― 「プレイヤーがどう思うか」が正解

出典：Martin Walsh「Modeling Perception and Awareness in Tom Clancy's Splinter Cell Blacklist」Game AI Pro 2 第28章
http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter28_Modeling_Perception_and_Awareness_in_Tom_Clancy's_Splinter_Cell_Blacklist.pdf
Game Developer 記事：https://www.gamedeveloper.com/design/bringing-balance-to-stealth-ai-in-splinter-cell-blacklist
GDC Vault（有料・未視聴）：https://gdcvault.com/play/1020195/Modeling-AI-Perception-and-Awareness

【事実】
- プレイヤーの体の **8か所の骨** へレイを飛ばし、姿勢ごとに決めた数以上見えたら発見タイマー開始。
- タイマーの長さは「どの視界の形に入っているか」で範囲が決まり、その中で **距離に比例** して決まる。明るさ・敵の状態でも変わる。タイマーは画面のゲージとして見せ、「切れる前に視線を切る・倒す」余地を示す。
- 遠くを円すいで表すと横に広がりすぎるので、遠くは **棺おけ形の箱**（途中まで広がり、その先はすぼまる）。近くは普通の円すい＋周辺視野。
- 「形の1cm外なら永遠に見えない、1cm内なら数秒で見つかる」は避けられない。大事なのは **一貫したモデルと良い合図**。
- 音：各音は「半径＋優先度」。距離は直線ではなく、部屋と「通り道（扉・窓）」のつながり図をたどった道のりで計算（例：直線10mでも道のり50m扱い）。音のエンジンで測ると重く、テストもしにくかったので、この近似に替えて「戻らなかった」。
- **不公平問題**：見えていない敵に足音で気づかれると理不尽に感じる（クリエイティブディレクターが何度も怒った）。音の距離を全部下げると「目の前の敵が全力疾走に気づかない」不自然さが出る。解決は2つ：**画面外で、ある程度遠い敵は特定の音への耳を1/2にする**（「すぐに面白くなった」）＋ **台詞の合図を3段**（最初は「足音が聞こえた気がする」と具体的、慣れたら「誰かいるのか？」と一般的に。同じ印象的な台詞を繰り返さない）。
- 扉・窓・明かりの状態変化を「寿命つきの出来事」にし、最初に見た敵が軽く調べる。5秒前に消えた明かりは怪しいが、5分前なら怪しくない。
- 「プレイヤーが敵にとって届かない所（屋根の上）」では、手榴弾で追い出す→だめなら退く、を **台詞の会話** で見せる（ただの合図より自然）。

### 2-2. 捜索→諦め（Crysis系の作り）

出典：Rich Welsh「Looking for Trouble: Making NPCs Search Realistically」Game AI Pro 2 第27章
http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter27_Looking_for_Trouble_Making_NPCs_Search_Realistically.pdf

【事実】
- 捜索は2種類：**慎重な捜索**（瓶の音など、敵か分からない）＝歩き・見回し・最初の場所を見たら終わり。**攻撃的な捜索**（一度見た相手）＝走り・構え・全部の候補を見るか時間切れで終わり。
- 見失った直後は、**2〜3秒だけ相手の位置を「知っている」ことにする**（Halo・Crysis・Crackdownでも使われた安い“勘”）。速度から未来位置を推測するより壊れにくい。
- 第1段階は最後に見た位置を見る。慎重な捜索で **調べに行くのを1体だけ** にすると、群れから1体ずつ引きはがす遊びが生まれる。
- 捜索への切り替わりは台詞と動きで必ず見せる（何で反応したかをプレイヤーが学べるように）。

### 2-3. MGSV・Hitman・Thief など（二次資料が中心）

- MGSV（攻略情報・レビュー）https://gamerguides.com/metal-gear-solid-v-the-phantom-pain/the-basics-6/gameplay-9/dynamic-difficulty ／ https://gamerguides.com/metal-gear-solid-v-ground-zeroes/guide/the-basics/being-sneaky/enemy-statuses
  【事実（攻略情報）】ヘッドショットが多いとヘルメット、夜が多いとライト・暗視、近接ばかりだと盾・防弾、が配備される。警戒中の敵は遠くから早く見つける。視線を切って1〜2分隠れると落ち着く。
  【読めなかった】開発者による知覚の数値資料。AI and GamesのMGSV回は見つけられなかった。
- Hitman https://en.wikipedia.org/wiki/Hitman:_Contracts ／ https://www.pcgamesn.com/hitman-2/ai-detect-mirrors
  【事実】走る・武器を持つ・立入禁止区域で疑いメーターが上がる。満ちると変装が無効。Hitman 2 は顔で見分け、鏡越しにも気づく。【読めなかった】IOI公式の内部構造。
- Thief https://www.gamedeveloper.com/design/postmortem-i-thief-the-dark-project-i- ／ https://modl.ai/?p=1997
  【事実】光の宝石（画面下）で自分の見えやすさを常に表示。音の伝わりをデザイナーが制御できた。【読めなかった】Tom Leonardの知覚の記事本文。

### 2-4. 「プレイヤーに分かる」見せ方のまとめ

【事実の共通点】
- 0か1ではなく **途中段階**（TLOUのざわつき、Blacklistのゲージ、GTFOの走査・脈打ち、Hitmanの疑いメーター）。
- 段階を **体の動き・声** で見せる（TLOUの「振り向いて叫ぶ」「身じろぎ」、Blacklistの3段台詞、L4Dの予告）。
- **伝わらない仕組みは削る**（TLOUのエコーロケーション）。
- **見えない敵の理不尽を減らす**（Blacklistの画面外の耳1/2、Alienの「絶対見ない場所」、Alienは死を学習条件にしない）。

---

## 3. 群れの動き・混雑回避・数の上限

出典：
- Graham Pentheny「Efficient Crowd Simulation for Mobile Games」Game AI Pro 第24章（Fieldrunners 2、モバイルで数千体） http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter24_Efficient_Crowd_Simulation_for_Mobile_Games.pdf
- Elijah Emerson「Crowd Pathfinding and Steering Using Flow Field Tiles」Game AI Pro 第23章（Supreme Commander 2） http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter23_Crowd_Pathfinding_and_Steering_Using_Flow_Field_Tiles.pdf
- L4D（出典B）の「先の点＋障害物よけ」
- Unity公式ドキュメント：https://docs.unity3d.com/ScriptReference/AnimatorCullingMode.html ／ https://docs.unity3d.com/ScriptReference/AI.NavMeshAgent-obstacleAvoidanceType.html
- Unity掲示板（利用者の報告）：https://discussions.unity.com/t/nav-mesh-components-limitations-and-performance-issues/857674 ／ https://forum.unity.com/threads/navmeshagent-performance-issue.511376/ ／ https://forum.unity.com/threads/i-try-to-use-200-navmeshagent-to-navigation-but-stucked.318385/ ／ 韓国語の試験記事 https://lilys.ai/ko/notes/ai-agent-20251128/unity-ai-agent-limit

【事実】
- フローフィールド：目的地が同じなら「マス目ごとの矢印」を1回計算すれば全員が使える。地形が変わった時だけ計算し直す。Fieldrunners 2 はマスを一番大きいユニットより少し広くし、1マップの経路は最大3種類。Supreme Commander 2 は 1m マス×10×10 の区画ごとに作る。
- Unity の NavMeshAgent には公式の上限数はない。**利用者の報告はばらばら**：500体で問題なし、52体で毎フレーム SetDestination して止まる、200体超で約27FPS、人型のリグ付き30体以上で重い（原因はTransform階層という返答）など。**障害物よけを切ると約40%軽くなった**という試験報告あり。
- 対策として報告が多いもの：SetDestination を毎フレーム呼ばない（相手が一定距離動いた時だけ）・数フレームに分けて順番に呼ぶ・遠い個体は障害物よけの品質を下げる。
- Animator の「CullCompletely」は画面に映っていない時アニメを全部止める。「CullUpdateTransforms」はIK・Transformの書き込みだけ止める。

【読めなかった／未確認】iPhoneでのNavMeshAgent数の実測ベンチマークは見つからなかった。**実機で測る必要がある**。

---

## 4. ネットワーク協力でのAI

出典：
- Sumeet Jakatdar「A Reactive AI Architecture for Networked First-Person Shooter Games」Game AI Pro 3 第10章 http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter10_A_Reactive_AI_Architecture_for_Networked_First-Person_Shooter_Games.pdf
- Unity公式「Optimizing Boss Room performance」（NGO） https://mp-docs.dl.it.unity3d.com/netcode/2.1.1/learn/bossroom/optimizing-bossroom
- Unity掲示板（NetworkObjectが数百あると重い、利用者報告） https://forum.unity.com/threads/how-many-network-objects-in-a-scene-is-too-many.1235509/

【事実】
- AIの判断は **サーバー（ホスト）だけ**。クライアントは判断しない。送るのは位置・向きと、アニメを同じに選ぶための **状態の番号と表の行番号** だけ（黒板の値そのものは送らない）。1回の送信は約1200〜1500バイト以内が目安。
- Boss Room：**RPCは一瞬の出来事、NetworkVariableは続く状態**（RPCの方が帯域が少ない）。NetworkTransform は **位置XZ＋Y軸回転だけ** 同期、半精度（Half Float）で1回5バイト節約、プレイヤー1人あたり 47→23バイト。**ティックは30/秒** が「滑らかさを保つ最小」と判断。物はプールして使い回す。大事でない演出は信頼性なしRPCでよい。
- NetworkObject が数百あるとNGOの更新が重いという利用者報告。

---

## 5. 読めなかった・確かめられなかったもの（正直に）

- GDC Vault の動画（TLOU Human Enemy AI、Splinter Cell の知覚、Days Gone の Squad Coordination、World War Z の描画）：有料・ログインで本文は見ていない。代わりに Game AI Pro の無料章と記事で補った。
- The Last of Us Part II 専用のAI講演：見つからなかった。
- PC Gamer の Mr.X インタビュー本文：取得できず、検索結果の要約のみ。
- AI and Games（Tommy Thompson）の動画そのもの：見ていない。Game Developer に載った書き起こし（Alien・TLOU）で代用。School of Stealth の字幕は取得が拒否された。
- Thief の Tom Leonard「Building an AI Sensory System」本文、IOI（Hitman）・Techland（Dying Light）・Dambuster（Dead Island 2）・コナミ（MGSV）の一次資料：見つからなかった。数値は攻略情報・ファンWiki止まりで【未確認】扱い。
- CEDEC（日本の講演）：検索回数の上限に達したため調べられなかった。続けるなら次の会話で「CEDEC メタAI・三宅陽一郎・ステルスの知覚」を調べる。
- iPhoneでのNavMeshAgent数・NGOのNetworkObject数の実測：資料なし。実機で測る。
- L4D の「AI Systems」スライドは、取得ツールが404と表示しつつPDFを保存した。中身は題名どおりの資料で、本文を読めた（上の出典Bの記述は保存された本文から）。

## 6. 出典一覧（本文で使ったもの）

1. Booth, Replayable Cooperative Game Design: Left 4 Dead（GDC 2009） https://cdn.fastly.steamstatic.com/apps/valve/2009/GDC2009_ReplayableCooperativeGameDesign_Left4Dead.pdf
2. Booth, The AI Systems of Left 4 Dead（2009） https://www.valvesoftware.com/publications/2009/ai_systems_of_l4d_mike_booth.pdf
3. Valve Developer Wiki, info_director https://developer.valvesoftware.com/wiki/Info_director
4. Botta, Infected AI in The Last of Us（Game AI Pro 2 Ch.33） http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter33_Infected_AI_in_The_Last_of_Us.pdf
5. McIntosh, Human Enemy AI in The Last of Us（Game AI Pro 2 Ch.34） http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter34_Human_Enemy_AI_in_The_Last_of_Us.pdf
6. Game Developer, Endure and Survive: The AI of The Last of Us https://www.gamedeveloper.com/design/endure-and-survive-the-ai-of-the-last-of-us
7. GDC Vault, The Last of Us: Human Enemy AI https://gdcvault.com/play/1020338/contactUs
8. GamingBolt（TLOU2 インタビュー2本） https://gamingbolt.com/the-last-of-us-part-2-ai-is-smarter-in-reacting-to-stealth-than-first-game ／ https://gamingbolt.com/the-last-of-us-part-2-really-shines-in-stealth-sections-co-director
9. Game Developer, The Perfect Organism: The AI of Alien: Isolation https://www.gamedeveloper.com/design/the-perfect-organism-the-ai-of-alien-isolation
10. Game Developer, Revisiting the AI of Alien: Isolation https://www.gamedeveloper.com/design/revisiting-the-ai-of-alien-isolation
11. Walsh, Modeling Perception and Awareness in Splinter Cell Blacklist（Game AI Pro 2 Ch.28） http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter28_Modeling_Perception_and_Awareness_in_Tom_Clancy's_Splinter_Cell_Blacklist.pdf
12. Game Developer, Bringing Balance to Stealth AI in Splinter Cell: Blacklist https://www.gamedeveloper.com/design/bringing-balance-to-stealth-ai-in-splinter-cell-blacklist
13. GDC Vault, Modeling AI Perception and Awareness https://gdcvault.com/play/1020195/Modeling-AI-Perception-and-Awareness
14. Welsh, Looking for Trouble: Making NPCs Search Realistically（Game AI Pro 2 Ch.27） http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter27_Looking_for_Trouble_Making_NPCs_Search_Realistically.pdf
15. Brewer, Managing Pacing in Procedural Levels in Warframe（Game AI Pro Online 2021 Ch.7） http://www.gameaipro.com/GameAIProOnlineEdition2021/GameAIProOnlineEdition2021_Chapter07_Managing_Pacing_in_Procedural_Levels_in_Warframe.pdf
    【事実】被弾で上がり、倒した敵との距離に比例して上がり、狙われている間は保ち、それ以外は下がる。100で山→少し保って出現停止→0まで下がったら再開（L4Dとほぼ同じ型）。
16. Pentheny, Efficient Crowd Simulation for Mobile Games（Game AI Pro Ch.24） http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter24_Efficient_Crowd_Simulation_for_Mobile_Games.pdf
17. Emerson, Crowd Pathfinding and Steering Using Flow Field Tiles（Game AI Pro Ch.23） http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter23_Crowd_Pathfinding_and_Steering_Using_Flow_Field_Tiles.pdf
18. Jakatdar, A Reactive AI Architecture for Networked FPS Games（Game AI Pro 3 Ch.10） http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter10_A_Reactive_AI_Architecture_for_Networked_First-Person_Shooter_Games.pdf
19. Game AI Pro 目次 http://www.gameaipro.com/
20. Unity, Optimizing Boss Room performance https://mp-docs.dl.it.unity3d.com/netcode/2.1.1/learn/bossroom/optimizing-bossroom
21. Unity Scripting API, AnimatorCullingMode https://docs.unity3d.com/ScriptReference/AnimatorCullingMode.html
22. Unity Scripting API, NavMeshAgent.obstacleAvoidanceType https://docs.unity3d.com/ScriptReference/AI.NavMeshAgent-obstacleAvoidanceType.html
23. Unity Discussions / Forum（NavMeshAgent 数・NetworkObject 数の利用者報告） https://discussions.unity.com/t/nav-mesh-components-limitations-and-performance-issues/857674 ／ https://forum.unity.com/threads/navmeshagent-performance-issue.511376/ ／ https://forum.unity.com/threads/i-try-to-use-200-navmeshagent-to-navigation-but-stucked.318385/ ／ https://forum.unity.com/threads/how-many-network-objects-in-a-scene-is-too-many.1235509/
24. NavMesh 試験記事（韓国語） https://lilys.ai/ko/notes/ai-agent-20251128/unity-ai-agent-limit
25. PC Gamer, RE2 director talks Mr. X's AI https://www.pcgamer.com/uk/resident-evil-2s-director-talks-mr-xs-ai-scary-footsteps-and-the-dmx-mod/ ／ We Got This Covered https://wegotthiscovered.com/?p=778291 ／ Steam 掲示板 https://steamcommunity.com/app/883710/discussions/0/1743358239841743820
26. Days Gone：Gamereactor https://embed.gamereactor.eu/days-gone-dug-deep-into-ps4-power-for-huge-zombie-hordes/ ／ Twinfinite https://twinfinite.net/2019/04/days-gone-video-bend-studio/ ／ Game Informer https://www.gameinformer.com/b/features/archive/2018/05/16/days-gones-horde-vs-game-informer.aspx ／ GDC Vault https://www.gdcvault.com/play/1027237/AI-Summit-Squad-Coordination-in
27. World War Z：Wikipedia https://en.wikipedia.org/wiki/World_War_Z_(2019_video_game) ／ MP1st https://mp1st.com/news/world-war-z-dev-diary-takes-us-behind-the-scenes-of-the-zombie-shooter ／ GPUOpen https://gpuopen.com/?p=14620
28. Back 4 Blood：Game Developer https://www.gamedeveloper.com/design/behind-back-4-bloods-ingenious-card-system
29. GTFO：Green Man Gaming https://www.greenmangaming.com/intel-feature/10-chambers/gtfo-enemies-and-monsters/ ／ GTFO Wiki https://gtfo.wiki.gg/wiki/How_to_play
30. Dying Light Wiki, Night https://dyinglight.wiki.gg/wiki/Night
31. Dead Island 2：TrueAchievements インタビュー https://www.trueachievements.com/n50987/dead-island-2-interview-dambuster-studios
32. MGSV：GamerGuides https://gamerguides.com/metal-gear-solid-v-the-phantom-pain/the-basics-6/gameplay-9/dynamic-difficulty ／ https://gamerguides.com/metal-gear-solid-v-ground-zeroes/guide/the-basics/being-sneaky/enemy-statuses
33. Hitman：Wikipedia https://en.wikipedia.org/wiki/Hitman:_Contracts ／ PCGamesN https://www.pcgamesn.com/hitman-2/ai-detect-mirrors
34. Thief：Game Developer ポストモーテム https://www.gamedeveloper.com/design/postmortem-i-thief-the-dark-project-i- ／ modl.ai https://modl.ai/?p=1997
