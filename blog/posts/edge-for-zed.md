---
title: Edge theme for Zed
date: 2026-10-02
description: A port of the Edge color scheme to the Zed editor
---

![Zed editor using the Edge Dark Material theme.](/images/edge-for-zed/edge-zed-screenshot.png)

I love [Zed](https://zed.dev), truly. But I still use [Neovim](https://neovim.io) when I'm traveling, because Zed's remote editing gets unusable once there's enough latency between me and my dev box back home.

One of my favorite things about Neovim is the [Edge](https://github.com/sainnhe/edge) color scheme. I couldn't find a port for Zed, so I [made one](https://github.com/arobsn/edge-zed).

It has the original Dark, Aura, Neon, and Light variants, each in three UI styles. Classic gives the title bar, tab bar, and status bar a different shade from the editor, Material uses one background color everywhere, and Blur makes the window translucent. The Material and Blur styles follow the [Everforest Zed extension](https://github.com/albertsko/zed-everforest).

Edge is available in Zed's extension registry. Open the extensions page (`zed: extensions`), search for **Edge Theme**, and install it. Then pick a variant with `theme selector: toggle`. **Dark Material**, the one in the screenshot, is my favorite.

As usual, it's open source and under the MIT license. If something looks out of place, PRs and issues are welcome. ;)
