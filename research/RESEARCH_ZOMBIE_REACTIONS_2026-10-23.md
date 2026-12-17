# ゾンビの「殴られ方・倒れ方」を毎回ちがう物理っぽい動きにする調査（2026-10-23）

外部の調べ物のまとめ。決定事項ではない。価格は調べた時点（2026-10）の物。使う前に公式で確かめて。
前提：Unity 6 / URP・JU TPS 3・Netcode for GameObjects（Host 方式）の協力ゾンビ TPS の試作。
書き方：**［事実］**＝公式ページか試作のコードで確かめた／**［未確認］**＝確かめられなかった／**［推測］**＝Claude の考え

---

## 結論（先に）

### 推奨の順番
1. **(b) 「倒れる動き」を物理で作って録画し、何本かの動きにして使う**（ダウン＝倒れて起き上がる方に使う）
   - Host が「何番の倒れ方か」を決めて全員に送るだけなので、**どの画面でも同じ倒れ方・同じ場所**になる。iPhone では普通の動きの再生と同じ重さ。寝ている位置で判定する「とどめ」があっても壊れない
2. **(c) 軽い当たり（倒れない一撃）に変化を足す**：今ののけぞり（ばね）に「当たった側へ腰ごとねじれる」動きと、Host が決める毎回ちがう乱数を足す。Mixamo の左右・後ろからの被弾の動き（無料）を増やす
3. **(d) 死んだ時のラグドール（もう使っている）に上限を付ける**：同時に物理で動く死体を数体までにし、古いものから止める。見た目を増やすのではなく、重さの保険
4. **(a) PuppetMaster（$90）・Ragdoll Animator 2（$36.99）は保留**（2026-10 調べ）。1〜3 で足りない時だけ（費用・Framework 追加・通信の作り直しに当たるため）

### 最初の小さな一歩（1 回で確かめられる大きさ）
**Editor の中だけで、ゾンビ 1 体を武器の向きに 3 通り（正面・右から・斜め後ろ、強さも少し変える）ラグドールで倒し、三人称カメラで撮って、今の倒れ方と並べて見比べる。**
- 良ければ次に、良かった倒れ方を録画して動きにし、今の「倒れる動き」の代わりに 1 本だけ入れてみる

---

## 試作の作り（比べる元）［事実：試作のコード］

| 場面 | 動き |
|---|---|
| 殴られた瞬間（倒れない） | 背骨〜頭を当たった向きへ「ばね」で倒して戻す。強い当たりは一瞬止まり、頭・体・足の「痛い形」へ一気に。Mixamo の殴られた動き数本を上に重ね、どれを使うかは当たった位置の座標から決める（全員同じになる） |
| ダウン（倒れて起きる） | ゲージが溜まると倒れる。倒れる動きは 2 種類だけ（前から殴られた＝仰向け、後ろから＝うつ伏せ）の決まった動き。いつ倒れる・起きるかは Host が決めて全員へ送る。寝ている間は体の当たり判定を低くする |
| 死んだ時 | JU の `AdvancedRagdollController` で**各画面それぞれが**ラグドールになり、振り抜いた向き＋少し上向きの勢いを足す。体の位置は通信していない |
| 通信 | Host が当たり・ダメージ・ダウンを決め、向き・強さ・当たった所などを RPC で全員に配る。見た目は各画面で出す |

補足［事実］
- ゾンビにはラグドール用の物理の骨が最初から付いている（腰・太もも・すね・上腕・前腕・胸・頭など約 11 個、Unity の Ragdoll Wizard 相当。生きている間は物理を止めている）
- JU のラグドールには「止まったら起き上がりの動きへなめらかに戻す」仕組みが元からある（`BlendToAnim`、Get Up From Back / Belly）
- 倒れる向き（前から＝仰向け／後ろから＝うつ伏せ）などすでに決めた決まりは、どの案でも守る前提

［未確認］死体のラグドールを一定時間後に止める・消す処理は見当たらなかった（物理の「眠り」で自然に止まるのに任せていると思われる）。死体が多い時の重さは測っていない。

---

## 案の比較

用語：**ラグドール**＝体を物理の人形にして倒す。**録画方式**＝物理で倒れる様子を Editor で録って、普通の動きのデータにする。**加算**＝今の動きの上に「揺れ」だけ足す。

| | (a) PuppetMaster | (b) 物理で倒して録画 → 動きにする | (c) 当たった向き・部位で選ぶ動き＋揺れを足す | (d) 倒れた後だけ短くラグドール | (e) Ragdoll Animator 2 |
|---|---|---|---|---|---|
| どんな物 | 生きている間も体を物理で動かし、動きに「追いかけさせる」。当たると一部だけ力が抜けて崩れ、起き上がる | Editor で 8〜12 通り倒して録画。ゲーム中は Host が番号を選んで再生 | 今の作り（ばね＋Mixamo 4 本）の拡張。左右・後ろの被弾の動き、腰のねじれ、毎回の乱数 | ダウンの瞬間に数秒だけラグドール → 止まったら起き上がりの動きへ（JU の仕組みあり） | (a) と同じ種類の安い Asset |
| 見た目の変化 | 一番大きい。参考動画に一番近い［推測］ | 大（録った本数だけ。1 本ごとは物理そのもの）。本数を超える変化は出ない | 小〜中（倒れない一撃の手ごたえが増える） | 大（毎回ちがう） | 大［推測］ |
| iPhone の重さ | ゾンビ 1 体ごとに物理を毎フレーム計算。公式の「重さの手引き」は設定の下げ方だけで**何体まで動くかの数字は無い**［事実］。十数体を常時は重い［推測］ | 普通の動きの再生と同じ［推測：Animator の再生と同じ処理］。試作で測った「ゾンビ 30 体で 60FPS」とほぼ変わらない見込み | 小（今と同じ種類の処理） | 倒れている数体分だけ物理。何体まで大丈夫かは未計測。同時 3〜5 体が目安という外部の話は［推測］ | 公式の数字なし。距離で切る機能あり［事実：作者の告知］ |
| 通信との相性 | 悪い。物理の結果は画面ごとにずれる。NGO での公式の使い方は見つからない［事実：見つからなかった］ | **良い**。Host は番号を 1 つ送るだけ。全員同じ倒れ方・同じ寝る位置 → とどめも合う | 良い。Host が乱数の種を一緒に送れば全員同じ | 悪い〜中。寝る位置が画面ごとにずれる → とどめの位置・当たり判定がずれる。止まった位置を Host から送って合わせる工夫が要る［推測］ | (a) と同じ |
| 作る手間 | 大（骨・筋の設定が難しいと利用者のレビュー）［事実：レビューの記述］。JU の操作とぶつかる心配 | 中。録画の道具を Editor 用に作る（Unity の `GameObjectRecorder`［事実：公式 API、Editor 側の名前空間］）。ゾンビは Humanoid なので、録った骨の動きを Humanoid の動きへ直す一手間がある［推測］ | 小 | 中（起き上がりへのつなぎ、壁際、とどめとの関係） | 中〜大 |
| 費用 | $90（Asset Store、v1.5、2026-04-10、Unity 6000.0/6000.4・URP 対応と表示）［事実］ | 0 円（自作）。PuppetMaster を買えば付属の録画道具 Baker（Humanoid 対応・ラグドール録画可）［事実：公式マニュアル］も使える | 0 円（Mixamo 無料） | 0 円（JU の仕組み） | $36.99（v1.0.4.3、2026-10-20）［事実］ |

### 各案のメモ

**(a) PuppetMaster**［事実：公式マニュアル］
- 状態は 3 つ：普段（動きに追従）／力が抜けた（ラグドール）／起き上がり。当たった所の筋の「ピン」が外れ、近く・親子の部位へ広げる量を調整できる。倒れにくさ（Collision Resistance）、起き上がりまでの時間、仰向け・うつ伏せ別の起き上がりも設定できる
- 重さ対策として公式が挙げるのは：物理の計算回数を下げる、物理の更新間隔を伸ばす、筋の数を減らす（背骨 3 本・手足は本当に要るか）、使わない時は「Disabled／Kinematic」にする、など。**何体まで、iPhone で何 FPS といった数字は書いていない**
- 付属の Baker で「物理で倒れた動き」を録画して動きにできる → 案 (b) の道具としても使える
- ［推測］使うとしても「近くの 2〜4 体だけ PuppetMaster を有効、他は Disabled」という形になる。通信は「被弾は全員で同じ RPC、物理の結果は画面ごと」で、生きている間に画面ごとに体の位置がずれるのが一番の問題

**(b) 録画方式**
- 既存の調べ物に「モバイルでは Editor でラグドールの倒れ方を録画して 4〜5 パターン再生、物理を切ると旧型端末で 50〜60fps に回復」という報告（GameDev.net）あり。今回その記事は 403 で読めず、中身は再確認できていない［未確認］
- 作り方の案［推測］：Editor でゾンビを立たせる → 当たった向き（正面・左右・斜め後ろ・後ろ）×強さ（弱・強）でラグドールに勢いを入れる → 0.3〜0.5 秒の「よろけ」は今の動きで、そこから物理 → 床で止まるまで録画 → 寝た姿に合う起き上がりの動き（今ある 2 本のどちらか）を選んでおく
- 「前から＝仰向け／後ろから＝うつ伏せ」のような決まりがあれば録画の時に守る（前から殴った物だけ仰向けの組に入れる）
- 壁際・階段で録画と違う床になると、手足が壁にめり込む。「壁から離す」処理があればそのまま使える［推測］

**(c) 揺れを足す**
- Unity の Animation Rigging にある Damped Transform（遅れて追いかける）で頭・腕を少し遅らせる手もある［事実：公式マニュアル］。ただし Humanoid では一部の機能が効かない注意あり。今のばね（自作）で足りているので、まずはばねの拡張が早い［推測］
- Final IK の HitReaction（当たった所を IK で押す、$90）もこの種類。作者の説明では位置のずらしを重ねる仕組み［事実：作者のフォーラム投稿］。今のばねで代わりになる［推測］

**(d) 倒れた後だけラグドール**
- JU に「ラグドール → 止まる → 起き上がりの動きへなめらかに戻す」が元からある［事実：`AdvancedRagdollController.cs`］
- 通信の問題：寝る位置が画面ごとに変わる。Client のゾンビは位置を Host から受けているのに、JU のラグドールは自分で位置を書き換える［事実：コード］ → 両方がぶつかる。とどめは「寝ている位置」で判定するのでずれが出る［推測］
- 死んだ時だけなら今もう使っていて、通信上の問題は出ていない（死体はどこに倒れても遊びに関係しない）。ここに**上限（同時に物理で動く死体は数体、古い物から止める）**を足すのが安全策［推測］

**(e) その他**
- Ragdoll Animator 2（FImpossible Creations）：物理の被弾（ボールを当てて試した利用者の報告あり）、機能のオン・オフ、距離での間引き、Inspector で 1 体ごとの重さが見える［事実：作者の告知・フォーラム］。モバイル・通信の記述なし
- 参考動画の SuperSimmer は UE5 の剣アクション（開発者 Zefram、斬ってゾンビの群れをばらばらにする）［事実：80.lv］。倒れ方の作り方は公開されていない［未確認］。UE5 には「Physics Control」で骨ごとに物理を混ぜる仕組みがあり、似た表現はこの種類（＝Unity なら PuppetMaster 系）と思われる［推測］
- 既存の調べ物：アクティブラグドールの公開実装（ashleve/ActiveRagdoll 等）は「モバイルで 4 人＋ゾンビ多数には重く不採用推奨」。今回これを覆す情報は無かった

---

## 確認できなかったこと
- iPhone で「ラグドール何体まで 60FPS」という公式・実測の数字（どの資料にも無い。実機で測るしかない）
- PuppetMaster を Netcode for GameObjects で使った公式の例
- GameDev.net の録画方式の記事本文（403）
- Unity の `GameObjectRecorder` で録った動きを Humanoid のゾンビにそのまま使えるか（公式ページに記述なし）
- 死体のラグドールが止まった後も重さが残るか（未計測）
- SuperSimmer の実際の作り方

---

## 出典
- PuppetMaster（Asset Store）https://assetstore.unity.com/packages/tools/physics/puppetmaster-48977
- PuppetMaster マニュアル 一覧 http://root-motion.com/puppetmasterdox/html/pages.html
  - 重さ（Performance）http://root-motion.com/puppetmasterdox/html/page8.html
  - BehaviourPuppet http://root-motion.com/puppetmasterdox/html/page10.html
  - Baker（録画）http://root-motion.com/puppetmasterdox/html/page12.html
- PuppetMaster レビュー https://assetstore.unity.com/packages/tools/physics/puppetmaster-48977/reviews
- Ragdoll Animator 2（Asset Store）https://assetstore.unity.com/packages/tools/physics/ragdoll-animator-2-285638
- Ragdoll Animator 2 告知スレッド https://discussions.unity.com/t/released-ragdoll-animator-2-easy-body-physics/949880
- Unity GameObjectRecorder https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Animations.GameObjectRecorder.html
- Animation Rigging Damped Transform https://docs.unity3d.com/Packages/com.unity.animation.rigging@1.3/manual/constraints/DampedTransform.html
- Unity 物理の重さの手引き（iOS）https://docs.unity3d.com/2018.1/Documentation/Manual/iphone-Optimizing-Physics.html
- Final IK フォーラム（HitReaction の仕組み）https://discussions.unity.com/t/final-ik-full-body-ik-aim-look-at-fabrik-ccd-ik-1-0-released/525769?page=171
- ラグドールの通信（Unity フォーラム）https://discussions.unity.com/t/ragdoll-synchronization/1534230
- SuperSimmer（80.lv）https://80.lv/articles/this-brutal-ue5-powered-hack-and-slash-indie-game-gets-updated
- ラグドールのモバイル最適化（GameDev.net、今回は 403 で読めず）https://gamedev.net/tutorials/programming/general-and-gameplay-programming/how-we-optimized-ragdoll-death-animation-in-unity-r4717
