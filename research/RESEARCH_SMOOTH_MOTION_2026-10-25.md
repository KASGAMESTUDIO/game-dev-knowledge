# 調査：動きの「全体の滑らかさ」を大きく変える方法（2026-10-25）

価格・規約は調べた時点の物。使う前に公式で確かめて。
外部の調べ物のまとめ。決定事項ではない。問い：「動きが全体的にまあまあで、どこを直せばいいか分からない。小さな直しでは少ししか変わらない。大きく変える方法は？」
動きの素材（撮った動きの集まり）は別の調べ（RESEARCH_MELEE_MOCAP_2026-10-23.md）にあるので、ここでは**動きのつなぎ方・組み合わせ方の仕組み**を調べた。
【事実】＝公式ページ・資料・試作で確かめたこと　【推測】＝見立て

## よくある作り（ある Unity 6 の協力 TPS の試作で確かめた例）
- 【事実】市販の TPS 用アセットの多くは Unity 標準の Animator を使う（状態を決めて、切り替える時に 0.1〜0.3 秒かけて 2 つの動きを混ぜる）
- 【事実】その試作では、近接の振り（両手武器）が **Base Layer＝全身**に置かれていた。歩きながら振ると脚も振りの構えになり、体は前へ進み続ける（撮影では振っている間も 1 秒あたり約 1m 前へ動いた）＝**足がすべって見える**原因の候補
- 【事実】そのアセットの Animator には「右腕」「左腕」「両腕」「胴体」「脚」だけに動きを重ねる層がすでにあった

## 方法 1：モーションマッチング（いちばん画期的・いちばん大きい）
- 何か：たくさんの撮った動きを 1 本の長い記録として持ち、毎コマ「今の速さ・向き・これからの進み方に一番合う一瞬」を探して再生する。状態を決めて切り替える作り（標準の Animator）をやめる。大作ゲームや UE5 の GASP がこれ
- Unity で使える物：
  - 【事実】**MxM（Motion Matching for Unity）コミュニティ版**：MIT ライセンスで無料・商用可（2026-10 調べ）。元の作者が無料公開し、有志が続けている。Unity 2022.3＋と Unity 6 で確認済みと書いてある。「反応のよい戦闘のある三人称アクション」を用途に挙げ、合図（Tag）の仕組みがある
  - 【事実】JLPM22 の MotionMatching（GitHub）：修士論文から始まった作りかけ。Unity 2021.2 が基準
  - 【未確認】スマホでの重さ、ネットワーク同期との組み合わせ、攻撃の作り方の詳しさ
- 【推測】効果は最も大きい（歩き出し・止まり・振り返りがつながって見える）。ただし：
  - 歩き・走り・止まり・振り返りの撮った動きが大量に要る
  - キャラの動かし方を組み直す＝**プロジェクト全体の作りに関わる**
  - キャラの数・敵・スマホなど、確かめる範囲が広い

## 方法 2：イナーシャライゼーション（切り替えの継ぎ目を消す。中くらい）
- 何か：2 つの動きを混ぜる代わりに、切り替えた瞬間の「ずれ」と「勢い」を覚えておき、それを自然に減らしながら新しい動きへ寄せる。前の動きの勢いが残るので、止まる・振り返る・振り終わりのカクッが目立たなくなる
- 【事実】Gears of War 4 で使われ、GDC 2018 で発表（David Bollo「Inertialization: High-Performance Animation Transitions in 'Gears of War'」）。Unreal には標準の部品として入っている（Inertialization・Dead Blending）
- 【推測】Unity の標準 Animator には無い。Animator はそのまま、毎コマの最後に骨の向きを直す形（LateUpdate）で後から足せる。全キャラ・全部の切り替えに一度に効く。新しい動きの素材は要らない
- 【推測】弱点：動きの最後の 0.2 秒ほどを切って次へ移るので、動きによっては作り直しが要る（Unreal の利用者の注意）。自作になる（Unity 用の定番の物は見つからなかった）

## 方法 3：歩きながらの攻撃は上半身だけで振る（小さい）
- 何か：歩いている時の攻撃は、脚は歩きのまま、腰から上だけ振りの動きにする。止まっている時は全身の振り
- 【事実】Unity でよく使われる作り方（上半身だけの層＋Avatar Mask）。腰の骨の扱いでねじれやすいという注意が複数ある
- 【推測】「歩きながら振ると足がすべる」は直る。全体の印象を大きく変えるほどではない

## 方法 4：自分で演じた動画から動きを作る（素材を自分で作る）
- 【事実】Rokoko Vision（1 台のカメラ、無料）、DeepMotion（無料は月 60 秒・商用不可、有料 $15〜）、Move.ai（複数カメラ向け）（2026-10 調べ）。どれも速い動き・手足が画面から外れる所は崩れやすく、手直しが要ると各資料に書いてある
- 【推測】方法 1 の「大量の歩き・走り」をそろえる手段にもなるが、手直しの時間がかかる

## 方法 5：市販の撮った動きに替える
- RESEARCH_MELEE_MOCAP_2026-10-23.md を参照

## まとめ【推測】
- 「画期的」に変わるのは**方法 1（モーションマッチング）だけ**。ただしプロジェクト全体の作りを変える大きさ
- 方法 2（イナーシャライゼーション）は、今の作りのまま全部の切り替えに効く中くらいの改善。方法 3 は小さい
- 順番の案：方法 2 か 3 を小さく試して動画で比べる → それでも物足りなければ方法 1 を検討

## 出典
- MxM コミュニティ版：https://motion-matching-for-unity.readthedocs.io/en/latest/ ・ https://motion-matching-for-unity.readthedocs.io/en/latest/getting-started/
- JLPM22 MotionMatching：GitHub（検索結果の要約で確認）
- Inertialization（GDC 2018）：https://www.gdcvault.com/play/1025165/Inertialization
- Unreal Dead Blending：https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/AnimNode_DeadBlending
- 上半身だけの層：https://discussions.unity.com/t/animator-upper-body-layer-mask/1634941 ・ https://discussions.unity.com/t/blending-upper-and-lower-body-animations-with-animations-from-mixamo-properly/890528
- 動画から動き：https://www.rokoko.com/insights/rokoko-video-launch ・ https://wavespeed.ai/blog/3d-model-access/deepmotion-alternatives/ ・ https://uthana.com/resources/best-ai-motion-capture-tools
