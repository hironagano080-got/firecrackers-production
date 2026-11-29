# 3Dプレビズ

three.js（0.128.0）で作った簡易3Dのカメラ参照。Seedanceに @動画1 として渡し、カメラの軌道と速さを再現させる。

| ファイル | 内容 |
|---|---|
| cut05_fpv_v1.html | ⑤ FPVフライイン（5秒、720x1280） |
| cut05_fpv_v2.html | ⑤ v2：蛇行±2.0m・3往復、ロール最大約25度、終点を約0.5m寄せる、照明は灯体固定で10灯ずつ拍ごとに入れ替え |
| cut05_fpv_v3.html | ⑤ v3：Hiro指定の2カーブ軌道（左の壁際で右下がり30度→水平→右の壁際で左下がり30度→水平でJamieへ）。v2の蛇行は酔うので廃止 |
| cut05_fpv_v4.html | ⑤ v4：v3の軌道で、傾きを水平で止まらない一本の曲線に（右下がり30度→左下がり30度→終点で水平）。速さも単調3次補間でなめらかに |
| cut05_fpv_v5.html | ⑤ v5：5秒に延長。弧長基準で速さの波をなくす。4.5秒で水平・腿上、4.5〜5.0秒でゆっくりJamieのバストアップへ |
| cut05_fpv_v5c.html | ⑤ v5c：v5b（頭0.47秒を切る前提のタイミング）の観客を、服・肌・髪の色が一人ずつ違う人の後ろ姿に作り込む（頭・髪型・首・肩・腕・手、手を上げるのは約25%）。客席に色の光を足す。SM-T04/T05で観客がマネキンのまま出たため |
| cut05_fpv_v5d.html | ⑤ v5d：観客を約1/4に減らし、頭と胴だけの単純な灰色の形に（腕・髪・色なし）。作り込みでも人数が多すぎて縛れないとHiro判断。Seedanceに描き直させる方向 |
| cut07_drumdrop_v1.html | ⑦ v1（4秒、超広角）：鉄骨の上からドラムを真下に→0.5秒のフィルの頭で鉄骨の間を降り、シンバルの間からJamieの後ろ姿→大勢の観客。頭0.5秒は助走で切る |
| render.js | 書き出し用。`npm pack three@0.128.0` を展開した `package/` と同じ場所で `PAGE=cut07_drumdrop_v1.html node render.js <出力dir> 0,4 0.0333333`（PAGEを省くと cut05.html） → ffmpegで30fpsの動画に |

書き出した動画はDrive（Saturday's mine → Hooks 1サビ）に置く。

## ⑦ v2（2026-11-30, cut07_drumdrop_v2.html）
- Hiroの修正：ドラムをステージ中央へ。鉄骨の上から真下→鉄骨の間を降りる→左右のシンバルの間を抜ける→Jamieの真後ろを水平に捉えて寄る。広角で、Jamieは画面のど真ん中、左右に暗い観客
- 軌道は弧長基準＋単調3次補間で速さを連続に。向きは真下から水平へなめらかに起き上がる（回転なし、x=0のまま）
- 観客は⑤ v5d式（数を減らし、頭と胴だけの暗い単純な形）
- ref: https://drive.google.com/file/d/1dCHTe72oWPokj4mIIuPRX0IdE7tfoPVo/view ／ withsong: https://drive.google.com/file/d/1_WfP6Rl3xB0v39sBiFxHaaHHRUUihR8j/view

## ⑦⑧まとめ v3（2026-11-30, cut07-08_flyout_v3.html）
- Hiro決定：⑦と⑧を1カットにまとめる（本編16.94〜20.00、3.06秒）。生成4秒（本編16.44〜20.44）の0.5〜3.56秒を使う
- 軌道：鉄骨の上から真下→降りながら起き上がり、シンバルの間でJamieの真後ろを水平に（約1.25秒）→右肩の上を越えて客席へ飛び出す→18.33のブレイク（バンドが一瞬止まる、照明も落ちる）の間に180度反転→18.76の「Phone!」の再突入で客席正面からバンド全体、白ストロボ＋ステージ前端の火花4本（約1.3秒）→ゆっくり下がって保持
- 音源の測定：18.33〜18.72で低音がほぼ消える（ブレイク）、18.76でキック、18.92で全体が戻る
- ref: https://drive.google.com/file/d/1iqWKkdHUxBTRiz1CAtRo_y8ZLL1ALqUX/view ／ withsong: https://drive.google.com/file/d/1jEhwq3ygqZk19rgNoyct8KT6b5di6gxJ/view

## ⑦⑧まとめ v4（2026-11-30, cut07-08_flyout_v4.html）
- Hiro指摘：「Phone!」の頭はほぼ曲の最後（19.64のクラッシュ）。花火が上がった瞬間に曲が終わるくらい。反転は肩の上を通り抜けたところから。降りる所はv3のままでよい
- 変更：反転を本編18.06〜19.09（生成1.62〜2.65秒）に。19.64（生成3.20秒）で白ストロボ＋全灯＋火花4本。18.33〜18.72のブレイクは照明を落としたまま
- ref: https://drive.google.com/file/d/1kkE1XosPr-cB7sAY6x06JlmKAhwFM6hl/view ／ withsong: https://drive.google.com/file/d/1RoPRIid70JdT4iBlqUdlZWwMyHeSvRQr/view

## ⑦⑧まとめ v5（2026-11-30, cut07-08_flyout_v5.html）
- Hiro指摘：鉄骨から見下ろすのはやめ、左右のクラッシュシンバルの間から飛び出して始める。飛び抜けてから全員を映すまでを早く（「up」では反転が終わって4人が映っている）。最後に4人全員（Ronnieも）が見えるように。立ち位置は①と同じくらいコンパクトに
- キメ（19.64「Phone!」）：Ash＝難しい顔のままベースのヘッドを下に振る／Simon＝爽やかな笑顔でピックを振り切り膝を曲げて沈む／Ronnie＝満面の笑みで両手で左右のクラッシュを同時に／Jamie＝体は動かさず叫ぶように歌い切る
- 軌道：シンバルの間（Jamieの真後ろ、水平）→本編17.5ごろJamieの左肩の上を越えて客席へ→17.5〜18.29で反転→18.29以降は客席の中ほど・やや左の高め（約3.2m）から4人全員、ゆっくり下がる。19.64に白ストロボ＋全灯＋火花4本
- 左肩越しにしたのは、終点で①と同じくRonnieがJamieの左（向かって左）に見えるようにするため
- 立ち位置：Ash x=-1.7、Simon x=+1.7（①に合わせて詰めた）、Jamie中央、Ronnieは中央奥
- ref: https://drive.google.com/file/d/1PdrzVHmb7MkRV_b6qMyx1LHdRvO0b6wi/view ／ withsong: https://drive.google.com/file/d/1tZZJVLxDR7LMcINWby5kHj80U4ct3q3l/view

## ⑦⑧まとめ v6（2026-11-30, cut07-08_flyout_v6.html）
- Hiro：「わずかに遅い。18.5かな」→「up」は18.5ごろ。反転を本編17.39〜18.14に前倒しし、18.2ごろから4人全員が安定して映る。他はv5と同じ
- ref: https://drive.google.com/file/d/1EAO_Mj3f5c8-4beVZ-11UJVkE_8RZ-K-/view ／ withsong: https://drive.google.com/file/d/13IMSgHf9UMu_IZG7uk-AOcGru11BlnqP/view

## ⑦⑧まとめ v7（2026-11-30, cut07-08_flyout_v7.html）
- Hiro確認：「Phone!」の頭＝キメはブレイク明けの再突入（本編約18.76。音源では18.76にキック、18.92で全体が戻る）。v4で19.64に移したのは誤解だった
- 変更：キメの動き・白ストロボ・全灯・火花を18.76（生成2.32秒）に。反転はv6のまま18.14で終わり、「up」（18.5ごろ）には4人全員が映っている。キメの後は20.00まで火花と全員を保つ
- ref: https://drive.google.com/file/d/1wI9fQOAHBRz3Fr6iI-WCp0d7dsPU6UKi/view ／ withsong: https://drive.google.com/file/d/1RCtmZSaL4QvptvvPg5PK65sK5f9jmmCM/view

## ⑦⑧まとめ v8（2026-11-30, cut07-08_flyout_v8.html）
- Hiro：v7（18.76）は少し早い→キメを18.92（生成2.48秒、音源で全体が戻る瞬間）へ。Hiroは「全員のキメが合っていれば編集で調整できる」とのこと
- ref: https://drive.google.com/file/d/1iZ7l3z3BO8nzFR6WxCts905lR7uWGNeg/view ／ withsong: https://drive.google.com/file/d/1WziTKLJtlcsaeHXxAfiGB-G196ZdnLHe/view
- 訂正（2026-11-30）：v5〜v8でカメラが越えるのはJamieの**右肩**（x=-0.75。Jamieは+zを向いているので右手側が-x、後ろから見て画面の右）。v5の説明の「左肩」は誤り。振り返りは右回り
