---
layout: post
title: "古いG-SHOCKの時刻合わせをする"
date: 2026-12-07 14:52 +0900
thumbnail: /assets/images/posts/2026-12-06-g-shock-time-sync/IMG_20261207_141721356.jpg
---

10年以上前に買った腕時計をずっと使っている。

![]({{ '/assets/images/posts/2026-12-06-g-shock-time-sync/IMG_20261207_141721356.jpg' | relative_url }})

G-SHOCK GB-6900AA-1JF
{: .caption}

Bluetoothに対応していて、当時スマートウォッチの走りだった。\
これは2012年発売でApple watchは2015年発売。

ただ公式アプリのサポートは既に終了していて、アプリ経由の時刻合わせ機能が使えなくなって長い。\
平均月差 ±15[sec] で脳内で下駄を履かせて計算していた。

最近、claudeで通信プロトコル解析をする系のポストをXで見て、\
もしかしてこれもできるかもと思いclaudeに投げてみた。


できた。

[hxbdy/g-shock-time-sync](https://github.com/hxbdy/g-shock-time-sync)

何回かのリテイクを通して、時刻合わせができるところまでいけた。
