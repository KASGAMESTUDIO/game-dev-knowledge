# 調べ物：Roblox で敵をたくさん動かす作り・通信・スマホの重さ（2026-11-19）

外部の調べ物のまとめ。決定事項ではない。Roblox の協力ゾンビ拠点防衛ゲームの作りの設計のために調べた。仕様・制限は調べた時点（2026-11）の物。使う前に公式で確かめて。

人気ゲーム（TDS・Doors・Rivals・Phantom Forces・Frontlines・Zombie Uprising など）の作り手本人の技術の説明は**見つからなかった**。

## 公式
- 【事実】Humanoid は計算がかなり重い。NPC が多い時は、アニメは端末の Animator で近い物だけ、体は使い回す。同じ形と同じ SurfaceAppearance はまとめて描ける。絵は多くても 512（1024 は4倍のメモリ）。影は品質レベル4より下で消える。https://create.roblox.com/docs/performance-optimization/improve
- 【事実】UnreliableRemoteEvent：順番は守られず捨てられる事もある。1回 1000 バイトまで（2025-03-12 に 900 から上がった）。https://devforum.roblox.com/t/introducing-unreliableremoteevents/2724155
- 【事実】Parallel Luau：並列の時間はデータモデルに基本書き込めない。Actor は多めに（4より64）。例：当たりの確かめを並列、ダメージは並列でない時間。https://create.roblox.com/docs/scripting/multithreading
- 【事実】Server Authority は 2026-07-09 に正式。StreamingEnabled・Deferred シグナル・固定の物理の歩みが要る。Animator 1つで同時8本まで。NPC や当たりを戻す仕組みの説明はない。https://devforum.roblox.com/t/full-release-ship-fair-and-competitive-games-with-server-authority/4727993
- 【事実】実機で試す：遊ぶ人の半分以上は Passmark 1万〜2万点の端末。約65%が Android、その約60%はメモリ 2〜4GB。10〜15分遊んで熱で遅くならないか見る。https://create.roblox.com/docs/performance-optimization/test-on-hardware
- 【事実】目安の例：描く回数 1000 未満・三角形 100万未満。Studio のメモリは実機より多く出る。https://create.roblox.com/docs/performance-optimization/design
- 【事実】テクスチャストリーミング（2025-12-12）。SurfaceAppearance・骨入りの形も対象。メモリ 3.5GB 未満の Android は 4K なし。https://devforum.roblox.com/t/introducing-texture-streaming/4144855
- 【事実】Pathfinding：AgentRadius 2・AgentHeight 5・WaypointSpacing 4 が既定。Costs を math.huge で通れない。PathfindingModifier の PassThrough。Path.Blocked。1回の計算は点2万・距離3000 stud まで。https://create.roblox.com/docs/characters/pathfinding ／ UseImprovedSearch（2024-11、一度止まり 2025-03 に戻った）https://devforum.roblox.com/t/improving-pathfinding-quality-with-new-algorithm/3258657
- 【事実】ネットワークの持ち主：固定していない部品は近くの端末が持ち主になる事がある。SetNetworkOwner(nil) でサーバー。がたつく事があるので少しだけ。https://create.roblox.com/docs/physics/network-ownership
- 【事実】Roblox 社員の「Swarm」：ます目に分けて近いますから相手を探す。https://devforum.roblox.com/t/optimizing-unit-targeting-in-roblox-with-a-swarm-module/2873098
- 【事実】RDC26：NPC Dynamic Behavior（文章で NPC を作る、2026年末）、新しい標準の移動（2027年初め）。https://devforum.roblox.com/t/rdc26-what-we-announced/4865880

## 作り手の記事
- 【事実】Astro Force（RTS、400体）：サーバーで部品を動かす → 位置の表・1秒10回・Y は送らず高さの地図・番号/X/Z/向きだけ・16bit・動いた物だけ。100体で通信量 約1/60（10KB/s）。Phantom Forces や Arsenal は 50〜80KB/s がふつう、とも。https://devforum.roblox.com/t/how-we-reduced-bandwidth-usage-by-60x-in-astro-force-roblox-rts/1202300
- 【未確認】Conquest: Napoleonic Wars：サーバーに部品を置かない・配列で送る・Parallel Luau・Swarm。https://devforum.roblox.com/t/how-we-are-developing-an-rts-game-with-good-performance-for-more-than-200-units/3281168
- 【未確認】タワーディフェンス：敵は「出た時刻と速さ」で決まった道を進むので、出た時に1回送るだけ。端末は GetServerTimeNow で進んだ割合から位置を出す。
- 【未確認】群れには flow field（FastFlow など）。PathfindingService を1体ずつは重い・止まる・メモリが増える（Noobs vs Zombies で重さ 3〜5% → 15〜40%、Deepwoken で 700MB 以上の報告）。
- 【未確認】iPhone 8 Plus で Humanoid なしの1万体を 55〜60fps（buffer・20Hz、受信 100〜120KB/s、メモリ約800MB）。https://devforum.roblox.com/t/10000-physical-npcs-running-with-60-fps-on-low-end-device/3660293
- 【未確認】2人で運ぶ時、持ち主がちがう物どうしが引っぱり合うとがたつく。
- 【事実】Zap・Blink は送る形を書くと buffer に詰めるプログラムを作る道具。【未確認】速さ比べでは Blink・Zap が速い。jecs は ECS。

## 他のゲームにも使える事
- 敵が多い Roblox のゲームは「サーバーは数字だけ・見た目は端末・1秒10回・小さく詰める」が定番。決まった道の敵は「進み具合」だけ送る
- 群れの道は flow field。PathfindingService は少ない NPC（市民など）だけ
- 当たりの記録は約1秒ぶん。自分で同期する敵なら表示の遅れが分かるので正確に戻せる
- スマホの試し：弱い Android・iPhone 11 級・PC で20分。真ん中のコマ数30以上、Heartbeat 59以上
