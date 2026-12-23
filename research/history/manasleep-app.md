---
id: manasleep-app
kind: artifact
artifact: feature
title: manasleep(単語を聞いて眠るアプリ)
activity: implementation
status: active
date: 2022-10-06
catalog: app
does: 関係のない単語を一定の間隔で読み上げ、思い浮かべながら眠りにつくのを助ける
use: Windows か Mac で https://booth.pm/ja/items/4216733 を開く。無料版をダウンロードし、実行する。再生ボタンを押すと、読み上げが始まる
sample: https://booth.pm/ja/items/4216733
checked: 2026-12-23
note: 動作を確かめたのは Windows でビルドした同じ版(0.4.2)で、BOOTH のファイルと Mac 版は確かめていない。今の main は、そのままではビルドできない
sources: [asset/README.txt, "https://booth.pm/ja/items/4216733"]
---

Windows 版と Mac 版を配布している。再生する長さと読み上げの間隔は変えられ、最初の設定では 45 分の間、10 秒ごとに読み上げる。画面は React、読み上げの間隔の管理と音の再生は Rust(Tauri 1)で書かれている。

2026-12-23 に、版 0.4.2 のソース(コミット 7838b71)を Windows Server 2025 でビルドし、起動した。再生ボタンを押すと、再生の位置が 0:02 から 10 秒後に 0:12 へ進んだ。音が鳴ることは確かめていない。

main は、音声ファイルの置き場所を `data/mana1/` に移したあと、ソースの参照先が元の場所のままで、ビルドが失敗する。
