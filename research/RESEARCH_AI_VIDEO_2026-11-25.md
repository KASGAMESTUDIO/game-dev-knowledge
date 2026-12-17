# 動画 AI の調べ直し（2026-11-25）
外部の調べ物のまとめ。決定事項ではない。
価格・規約は調べた時点の物。使う前に公式で確かめて。
きっかけ：Seedance は商用で使えるか、ほかに良い動画 AI はあるか。Kling で作った動画の動きが変で映画らしさが無かった（横滑りして車に入る、しゃがまない）。
【事実】＝公式のページを読んだ／【未確認】。規約の読み取りで、法律の助言ではない。申し込み・ログイン・購入はしていない。

## 1. Seedance（BytePlus ModelArk＝企業向け。Dreamina とは別の規約）
- 【事実】（2026-11 調べ）General Terms for AI Services 2.1（Last updated 2026-08-28）https://docs.byteplus.com/en/docs/legal/AI-Services-terms ：作った物（Output）は客の物、BytePlus は所有を主張しない。3.3：別に同意しない限り学習に使わない。2.5：独自性や権利侵害が無い事は保証しない
- 【事実】Service Specific Terms（Last updated 2026-10-08）：「commercial」の語を検索して見つかった商用の制限は Data Platform という別サービスの物。動画生成の節（4 節）に、商用を禁じる文は見当たらなかった。違反は違約金（注文額の 10% など）。※全文の精読はしていない
- 【事実】AUP（Last updated 2026-08-31）：同意の無い肖像・声は禁止／AI の印（識別）を消さない／「Seedance」の名前を勝手に使わない／武器開発・軍事に使わない
- 【事実】実在の人の顔（Last updated 2026-11-19）https://docs.byteplus.com/en/docs/ModelArk/seedance-portrait-asset-guide ：顔の写った絵・動画は直接上げられない。本人確認と許可の後に、資産として登録して使う
- 【未確認】手続きの細かい所：検索結果では、本人が QR を読み、自分の BytePlus アカウントに入って顔の確認をする
- 【未確認】日本の個人・個人事業が申し込めるか。地域のページに国の一覧は無い（サーバーはジョホールとダブリン）
- 【事実】値段（2026-11 調べ、Last updated 2026-11-24）https://docs.byteplus.com/en/docs/ModelArk/model-pricing ：Seedance 2.5 は 1080p $0.569/秒、720p $0.231、480p $0.103。失敗した時はかからない。480p の下書き（Draft）→ 同じ物を 1080p で仕上げ、ができる
- 【事実】30 秒まで、日本語を含む 11 言語の音声

## 2. 人の投票の順位（画像から動画）
- 【事実】Artificial Analysis（AA-Video-I2V v2.1、11/25 に見た）：1 MAGI-2、2 Seedance 2.5、3 Utopai X、4 Boreal-H3、5 Seedance 2.0、6 MiniMax H3、7 Seedance 2.5 Flash、14 Wan 3.0、17 Gemini Omni Flash 1.2、26〜27 Kling 3.0、30〜33 Veo 3.1。**Kling 4.0 は載っていない**
- 【事実】arena.ai（11/8）：1 Gemini Omni 1.2 Flash、2 Seedance 2.5、3 MiniMax H3、4 Omni 1.1、5 Wan 3.0、6 Seedance 2.0。10 位までに Kling は無い
- 2 つの順位は食い違う。票は短い動画の好みで、日本語の口・同じ顔・映画らしさの順位ではない

## 3. Gemini Omni 1.2 Flash（Google Flow）
- 【事実】（2026-11 調べ）https://support.google.com/flow/answer/16352836 ：登録なしで 3〜10 秒、有料で 15 秒まで。【事実】https://support.google.com/flow/answer/16526234 ：720p は 1 秒 3 クレジット（9 秒＝27）、1080p への拡大は有料の人は 1〜10 秒なら無料。無料の人は 1 日 50 クレジット。Plus ¥725（200）、Pro ¥2,900（1,000）
- 【事実】Google は作った物の所有を主張しない（https://support.google.com/flow/answer/16353333 ）。SynthID（見えない印）が入る
- 【事実】本人に無断・だます目的の実在の人の利用は禁止。【未確認】同意のある人の写真を見本にした時に通るか（「上げた人の写真に予防の仕組みがある」）、日本語の口、複数ショット
- Veo 3.1 Fast・Quality は 12/5 に終了（同じヘルプ）→ 10 月の時点の「おすすめ：Veo 3.1」は古くなった

## 4. ほか
- MiniMax H3：順位は高い。許諾に条件がある（別の調べ 11/25）。確かめ直していない
- MAGI-2・Utopai X・Boreal-H3・Wan 3.0：規約は未調査

## 5. Kling で作った 1 本の反省：文の側の失敗
- 「he **slides in** behind the car」と書いたので、横に滑った
- しゃがむ動きに 1.2 秒しか無く、間に合わない。車の位置も 2 つのショットで合っていない
- 正面・真ん中・同じ向きの絵ばかりで、予告の調べ（距離と角度を変える・前景・手持ち）を文に入れていない
- プレビズ（Unity 等で立ち位置・カメラを先に決める。research/KLING_MOVIE_PLAYBOOK_2026-11-15.md の 1 節）を飛ばした

## 6. MAGI-2 と AI おばあちゃん（11/25 追記）
- 別の調べ（X の投稿から）：MAGI-2 は Higgsfield の投票で 6 つ中 2 位、Kling 4.0 に 83% 勝ち。ただし売る会社の調べ。日本語の台詞・同じ顔を保てるか・元の会社の商用の条件は未確認。開発元は速い動きが乱れる事があると書く
- 【事実】独立した所の順位：Artificial Analysis（AA-Video-I2V v2.1、11/25）で MAGI-2 が 1 位（1163 ±14、5,943 票）、Seedance 2.5 が 2 位（1158 ±14）。誤差の幅が重なり、1〜3 位は並んでいる。Kling 4.0 は載っていない
- AI おばあちゃん：作り手とみられる YouTube の投稿の題に「Seedance2.0/2.5の教科書」（検索の表示。本文は未読）。最初の 1 枚を GPT の絵で決め、Seedance に 30 秒で動かし、短いショットを編集でつなぐ、と第三者の記事
