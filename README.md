# ゲーム開発の知識庫（Claude Code 用）

小さなインディーゲームスタジオが、ゲームを作りながら AI（Claude Code）に調べさせてまとめた「調べ物集」です。
GDC（ゲーム開発者の国際会議）の講演約 90 本のノートと、動き・戦闘・敵 AI・レベル・カメラ・照明・音・UI・最適化・協力プレイ・宣伝・権利など 20 を超える分野の調べ物が入っています。

Claude Code に「ゲームを作る作業の前に、ここを読んで」と伝えておくと、Claude が関係するファイルを探して、出典付きの知識を使って作業してくれます。

> 作者：KAS GAME STUDIO（X：@KASGAMESTUDIO）

---

## 使い方（3 ステップ）

1. このフォルダを、自分のパソコンの好きな場所に置きます（例：`~/.claude/knowledge/game-dev/`）。
2. Claude Code の設定ファイル `CLAUDE.md`（全部の作業に効かせるなら `~/.claude/CLAUDE.md`、1 つのゲームだけなら そのゲームのフォルダの `CLAUDE.md`）に、次の 1 行を書き足します。

   ```
   ゲームを作る作業（動き・戦闘・敵AI・レベル・カメラ・照明・音・UI・最適化・協力プレイ・宣伝・権利）では、先に ~/.claude/knowledge/game-dev/README.md を読み、関係する調べ物を読んでから作業する。【事実】（出典付き）を優先して使い、価格・規約は公式で確かめ直す。
   ```

3. いつも通り Claude Code に頼みます（例：「近接攻撃の当たった感じを良くしたい」）。Claude が下の表から関係するファイルを読みます。

---

## 読み方の注意

- **【事実】**＝出典にそう書いてあったこと（URL 付き）。**【推測】**＝調べた AI の見立て。**【未確認】**＝読めなかった・確かめられなかったこと。**【第三者】**＝記事・投稿の中だけの話。
- **価格・規約・ストアのルールは、調べた時点（2026-10〜2026-12）の物です。** 使う前に必ず公式のページで確かめてください。
- **GDC 講演のノートは、AI が YouTube の自動字幕を読んでまとめた物です。** 聞き間違い・まとめ違いがあり得ます。大事な所は元の講演で確かめてください。講演の内容の権利は各講演者と GDC にあります。
- 全部 AI が調べてまとめた物で、専門家の確認は受けていません。数値はそのまま正解として使わず、自分のゲームで試して決めてください。
- 中に出てくる「ある試作で測った例」は、作者のゲームの試作（Unity 6 / URP）での結果です。条件が違えば数字も変わります。

---

## 分野ごとの入口

| 分野 | ファイル |
|---|---|
| 動き（移動・近接・被弾・なめらかさ） | research/RESEARCH_TPS_ANIM_EXPERTS, STUDY_TPS_GAMES, STUDY_MELEE_FEEL, RESEARCH_SMOOTH_MOTION, RESEARCH_MELEE_MOCAP（10-23・10-29）, HUMAN_MOTION_STUDY, RESEARCH_YT_ANIMATION_CRAFTSMAN（手付けの基礎）, gdc_notes/GDC_NOTES_A |
| 骨入れ・ウェイト・肩 | research/rigging-animation-knowledge.md（大きい・全体の手順書）, RESEARCH_SHOULDER_BONES, RESEARCH_MOTION_RIG_VISUAL |
| 頭の付け替え・首の穴 | research/RECIPE_HEAD_SWAP_NECK_HOLES |
| 当たった感じ・ゾンビのやられ方 | research/RESEARCH_HIT_FEEL, RESEARCH_ZOMBIE_REACTIONS, RESEARCH_ZOMBIFY |
| 銃撃の手ざわり・照準補助 | research/RESEARCH_GUNPLAY |
| 近接戦闘・物理アニメ・味方 AI | gdc_notes/GDC_NOTES_G |
| 敵 AI・ステルス・AI ディレクター | research/RESEARCH_ENEMY_AI_STEALTH, RESEARCH_ZOMBIE_PERCEPTION, gdc_notes/GDC_NOTES_B, GDC_NOTES_H |
| 敵の種類・ボス・損傷表現・エフェクト | research/RESEARCH_ENEMY_BOSS_GORE, RESEARCH_BOSS_COMBAT, RESEARCH_MH_BOSS_BEHAVIOR, RECIPE_EXPLOSION（爆発の層の作り方） |
| レベル設計・緊張の配分 | research/RESEARCH_LEVEL_DESIGN, RESEARCH_DUNGEON_ROOMS, STAGE_FINISH_CHECKLIST（ステージの仕上げの順番）, gdc_notes/GDC_NOTES_B, GDC_NOTES_I |
| ホラー・緊張・サバイバル | gdc_notes/GDC_NOTES_E |
| 逃げ惑う人・背景の群衆 | research/RESEARCH_PANIC_CROWD |
| カメラ | research/RESEARCH_CAMERA, gdc_notes/GDC_NOTES_C |
| 照明・画づくり・素材 | research/RESEARCH_LIGHTING_VISUAL, gdc_notes/GDC_NOTES_D, GDC_NOTES_I |
| 背景アート・小物 | research/RESEARCH_ENVIRONMENT_ART |
| 街作りの手順書（灰色の箱の地図 → 本物に見える街） | research/CITY_MAKING_PLAYBOOK |
| 音・音楽 | research/RESEARCH_SOUND_DESIGN, RESEARCH_MUSIC, gdc_notes/GDC_NOTES_D, GDC_NOTES_J |
| UI・タッチ操作・コントローラー | research/RESEARCH_UI_TOUCH, gdc_notes/GDC_NOTES_C |
| 道案内（矢印・目的の文など） | research/RESEARCH_GUIDANCE |
| 初めての人に伝える・チュートリアル | research/RESEARCH_ONBOARDING_FEEDBACK, RESEARCH_TUTORIAL_VISUAL |
| 経験値・レベル曲線 | research/RESEARCH_XP_LEVEL_CURVE |
| モンスター育成ゲームの技 | research/RESEARCH_MONSTER_SKILLS |
| iPhone の最適化（Unity URP） | research/RESEARCH_IPHONE_OPTIMIZE |
| 協力プレイ・ネットワーク | research/RESEARCH_COOP_NETCODE, gdc_notes/GDC_NOTES_D, GDC_NOTES_F |
| 実在の人物の 3D キャラ・顔・髪・口の動き | research/RESEARCH_REAL_PERSON_CHARACTER, RESEARCH_REAL_PERSON_LIKENESS, RESEARCH_LIKENESS_PIPELINE, RESEARCH_FACE_LIPSYNC, gdc_notes/GDC_NOTES_J |
| 物語・ムービー演出 | research/RESEARCH_STORY_CINEMATIC, RESEARCH_MOVIE_ARTICLES, RESEARCH_MOVIE_MOTION, gdc_notes/GDC_NOTES_C |
| AI ムービー（Kling など） | research/KLING_MOVIE_PLAYBOOK, RESEARCH_KLING4_HOWTO, RESEARCH_AI_VIDEO, RESEARCH_GEMINI |
| ゲームデザイン全般（難易度・報酬・心理） | research/RESEARCH_GAME_DESIGN |
| 制作の進め方・プレイテスト | research/RESEARCH_STUDIO_PRODUCTION, gdc_notes/GDC_NOTES_F |
| 宣伝・市場・Steam / App Store | research/RESEARCH_MARKETING, RESEARCH_SNS, RESEARCH_X_2026-11-28（売れたインディー 300 本の SNS）, RESEARCH_X_ALGORITHM（X のおすすめの仕組み） |
| 短い縦動画・予告編 | research/RESEARCH_HOOK_PSYCHOLOGY, RESEARCH_QUIZ_FORMAT, RESEARCH_TEASER, RESEARCH_TEASER_SHOTS, RESEARCH_AAA_TRAILERS, RESEARCH_MUSIC_VIDEO |
| 権利・年齢区分・多言語化・AI 素材の規約 | research/RESEARCH_RIGHTS_LOCALIZE |
| Roblox（流行り・ゾンビホラー・技術・かせぎ方・宣伝・公開・セーブ） | research/RESEARCH_ROBLOX_TRENDS, RESEARCH_ROBLOX_ZOMBIE_HORROR, RESEARCH_ROBLOX_TECH, RESEARCH_ROBLOX_MONETIZATION, RESEARCH_ROBLOX_MARKETING, RESEARCH_ROBLOX_LAUNCH, RESEARCH_ROBLOX_SAVE |
| X（旧 Twitter）で見つけた開発の話（道具・AI・規約） | research/RESEARCH_X_2026-10-25, 10-26, 11-06, 11-15, 11-25, 11-27 |
| ゾンビが出たらどうするか（防災の専門家の話） | research/RESEARCH_ZOMBIE_SURVIVAL |

GDC 講演ノートの一覧：

| ファイル | 中身 |
|---|---|
| gdc_notes/GDC_NOTES_A | アニメ・近接・戦闘 |
| gdc_notes/GDC_NOTES_B | 敵 AI・レベル |
| gdc_notes/GDC_NOTES_C | カメラ・映画的な演出・UX |
| gdc_notes/GDC_NOTES_D | 音・画づくり・顔・ネットワーク |
| gdc_notes/GDC_NOTES_E | ホラー・緊張・サバイバル |
| gdc_notes/GDC_NOTES_F | 協力プレイ・設計・プレイテスト・自動テスト |
| gdc_notes/GDC_NOTES_G | 近接・戦闘・物理アニメ・味方 AI |
| gdc_notes/GDC_NOTES_H | 敵 AI・NPC の AI |
| gdc_notes/GDC_NOTES_I | レベル・背景・描画と最適化 |
| gdc_notes/GDC_NOTES_J | 音・顔・演技 |
| gdc_notes/gdc_youtube_talk_list.tsv | GDC 公式 YouTube の講演の候補一覧（約 660 本：動画 ID・題名・長さ・検索語・URL）。ノートに無い講演を探す時に |

GDC の講演の多くは、GDC の公式 YouTube チャンネルで無料で見られます。

---

## 自分で足していく時

- 新しく調べた物は `research/` に 1 ファイル 1 テーマで足し、この表に 1 行足します。
- 【事実】には出典の URL を付け、【推測】と分けて書きます。価格・規約には調べた月を書きます。
- 記事や講演の文章を長く写さず、自分の言葉で短くまとめます。

---

## ライセンス

このフォルダの文章は [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) です。「KAS GAME STUDIO の知識庫から」と出典を書けば、自由に写したり、直したり、配ったりできます（商用も可）。
GDC 講演・記事・動画などの元の内容の権利は、それぞれの作者にあります。このフォルダに入っているのは、それを読んだ AI の要約と、元へのリンクだけです。
