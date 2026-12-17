# 逃げ惑う人の演出の勉強（2026-11-07）

外部の調べ物のまとめ。決定事項ではない。
ゲームで「逃げ惑う人」を作る前に、調べ役 4 人（映画・アニメ・ゲーム・本当の避難）で Web を読んだまとめ。
【事実】は出典付き、【推測】は調べ役の見立て。どの分野でも「何人・何 m」を数で語った資料は少なかった。

## 1. 分かった事（出典付きの要点）

### 距離で 3 段に分ける
- 【事実】AC Unity：40m より遠くは決まった経路を動くだけ、12〜40m は機能を減らした「操り人形」、12m より内は全部動く（同時に最大 40 体）。https://game.watch.impress.co.jp/docs/news/20150307_691715.html
- 【事実】『竜とそばかすの姫』：奥はエフェクト班、中は群衆シミュレーション、カメラの近くだけアニメーターが手で付けた。https://www.dfx.co.jp/en/cgmaking/ryu-to-sobakasu-no-hime/page02.html（今は 404、検索の抜粋）
- 【事実】TLOU 冒頭：車の外に「1 つずつの小さな場面」を次々に置いた。助けを求める家族の前を止まらずに通り過ぎる。https://www.naughtydog.com/blog/building_the_last_of_us_opening_scene

### 広げ方の順番
- 【事実】Dawn of the Dead（2004）・World War Z：身近な 1 人が襲われる → 外へ出ると街ぜんぶが壊れている、の順。https://slashfilm.com/1677749/stephen-king-zack-snyder-horror-movie-dawn-of-the-dead-scene-genius
- 【事実】群衆の研究：パニックは危険の元から波のように広がる。逃げる人を見て逃げる人が出る。https://ideas.repec.org/a/sae/simgam/v39y2008i1p10-38.html

### 見せる仕掛け
- 【事実】Half-Life 2 Ep1 の開発者解説：操作を奪えないので、気づかせるのが難しい。音・明かりで目を引く。壊れていく様子は遊ぶ場所の端にちらっと見せる。仲間がしゃべると人はそちらを見て、周りを見ない。https://combineoverwiki.net/wiki/Developer_commentary/Half-Life_2:_Episode_One
- 【事実】Valve の「見ていると始まる」部品：範囲の中で決めた向きを決めた時間見ると始まり、見なければ時間切れで始める。https://developer.valvesoftware.com/wiki/Trigger_look

### 本当の避難の人の動き
- 【事実】大パニックはまれで、助け合いの方が多い（2005 ロンドン爆破、Drury ら）。https://sussex.figshare.com/articles/journal_contribution/The_Nature_of_Collective_Resilience_Survivor_Reactions_to_the_2005_London_Bombings/23325218
- 【事実】9.11 で逃げる前にした事：人と話した 70%・人を助けた 30%・人を探した 23〜32%（NIST NCSTAR 1-7）。https://nvlpubs.nist.gov/nistpubs/Legacy/NCSTAR/ncstar1-7.pdf
- 【事実】暗くなる・崩れる音など急な出来事の直後だけ、叫んで一斉に走り出した（同上）。
- 【事実】本物の避難動画 126 本：撮影に夢中で逃げない人が 56% の動画に出る。https://eprints.whiterose.ac.uk/id/eprint/170747/6/1-s2.0-S092575352030518X-main.pdf
- 【事実】商店街の組の大きさ（人数の割合）：1 人 29〜46%・2 人 37〜51%・3 人 10%。2 人組は横に並び、3 人組は V 字。https://arxiv.org/pdf/2107.13293
- 【事実】3.11 の津波避難：用事を済ませてから逃げた人の理由は「家族を探しに・迎えに行った」が多い。逃げるきっかけは「近所の人が逃げようと言った」。https://www.bousai.go.jp/kaigirep/chousakai/tohokukyokun/7/pdf/1.pdf
- 【事実】ラスベガスの銃撃事件：身をかがめて走る、手をつないだ 5 人組、柵を越えるのを手伝う人。https://lasvegassun.com/news/2017/oct/12/the-exit-you-most-likely-would-use-in-an-emergency/

### 音
- 【事実】Prototype のニューヨーク：少人数は 1 人ずつ鳴らし、10 人前後から群衆の音を重ねる。人数は音量でなく層で表す。遠くは高い音を削って残響。https://www.gamedeveloper.com/audio/dynamic-game-audio-ambience-bringing-i-prototype-i-s-new-york-city-to-life
- 【事実】Dying Light 2：悲鳴は重ねると聞き取れないので 1 本で作る。追いかけは近さで 4 段。https://www.asoundeffect.com/dying-light-2-gameaudio/
- 【事実】群衆の声（walla）は遠くでは言葉が聞き取れないように録る。https://filmsound.org/terminology/walla.htm
- 【事実】谷口悟朗監督：画面の外の人の声が土台にないと場面が本当らしくならない。https://press.moviewalker.jp/news/article/1094290/
- 【事実】9.11 の証言の声は「出ろ！」・同僚の名前・「No, no」の後に静かになる、など指示と呼びかけが中心（NIST）。

### 撃てるのか問題・作り物に見える失敗
- 【事実】無敵にするなら完全に。弾がすり抜けて何も起きないのは奇妙。https://tvtropes.org/pmwiki/pmwiki.php/Main/LordBritishPostulate
- 【事実】Cyberpunk 2077 は無害な事で市民が騒ぎ出して没入感が壊れ、止める Mod が出た。https://www.gfinityesports.com/article/cyberpunk-2077-mod-no-crowd-panic-immersion
- 【推測】失敗の型：足並みがそろう・全員同じ速さと向き・同じ顔が並ぶ・同じ悲鳴のくり返し・行き止まりで詰まる・画面の中で消える・プレイヤーを無視して真横を通る。

## 2. まとめ（一般論）【推測】
- 近く・中・遠くの 3 段に分け、2 人組を主に、走り出しと速さをずらして波のように広げる。消すのは物陰で、画面の中では消さない。捕まる場面は 1 つに絞り、見たら（見なくても数秒で）始まる仕掛けにする。
- 音は近くの組に 1 つずつの声、遠くは言葉にならないざわめき＋サイレン。撃てない人にするなら弾は後ろに当たるようにし、決めた場面以外では騒がせない。
