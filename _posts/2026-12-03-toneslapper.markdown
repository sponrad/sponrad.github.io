---
layout: post
title:  "ToneSlapper: JUNO-DS setups without Tone Manager"
date:   2026-12-03
categories: music
comments: true
---

I play keys in a cover band on a Roland JUNO-DS. Every song needs its own setup: a split here, a piano with strings there, brass for one chorus. Building that on the keyboard’s tiny screen between songs is slow. Roland’s Tone Manager was supposed to fix it. On my Mac it was hard to find, out of date, and needed Rosetta. So I built my own tool in the browser.

[ToneSlapper](https://toneslapper.com/) talks to the JUNO-DS over USB MIDI. You pick sounds by name, drag splits and layers on a keyboard map, put songs in a setlist, and send the whole Temporary Performance in one click. There is a free demo with a virtual JUNO-DS, so you can try it with no hardware.

<img src="/assets/toneslapper-advanced.png" width="700" alt="ToneSlapper editing The Final Countdown with the Advanced part panel open">

That screenshot is *The Final Countdown* from the starter pack: eight zones, More strip for pan / chorus / reverb / output, and the Advanced side panel for the rest of the Performance Part controls — coarse and fine tune, mono/poly, filter offsets, MIDI receives, scale tune, and so on. Song Effects covers the Performance Common MFX, chorus, and reverb engines with named types instead of Roland’s page codes.

Live view shows the current song and the next one in big type. Auto-send pushes edits while you tweak. With a free account the library syncs across machines.

Not made by or connected with Roland. Just a JUNO-DS player who wanted setups that are easier than the menus.

### Try it

[Demo (virtual JUNO-DS)](https://toneslapper.com/app/?demo) · [toneslapper.com](https://toneslapper.com/) · [Why I made it](https://toneslapper.com/blog/why-i-made-toneslapper/)
