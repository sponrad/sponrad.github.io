---
layout: post
title:  "ScreenCrop: using the half of my MacBook screen that still works"
date:   2026-10-25
categories: macos
comments: true
---

I was rearranging my desk. My tower speaker, a [Vanatoo Transparent Zero](https://www.vanatoo.com/) sitting on a one-foot stand, tipped over and landed perfectly on the lid of my MacBook Pro. Not near it. On it.

The Mac survived. The screen mostly survived. The right edge did not: there is a dent in the lid, and behind it a dead strip about 200 points wide, top to bottom.

<img src="/assets/screencrop-damage.jpg" width="600" alt="MacBook Pro lock screen with a dark dead strip along the right edge">

The laptop is out of warranty, so a new display looks like $600 to $800. I will probably get it fixed. In the meantime the left 1300 points of the screen work fine, and I wanted to use just those.

### What I tried

macOS will not do this on its own. Every resolution setting scales or centers the whole picture, so the dead strip always eats the right side of something.

[SimpleDisplay](https://simpledisplay.app/) is free and can create virtual displays, but the trick I needed (mirror a smaller virtual display onto the built-in screen) is blocked on macOS 26 because it crashes the window server.

[BetterDisplay](https://betterdisplay.pro/) does exactly this. It even has a guide titled "Use the working part of a damaged screen." The feature needs the Pro license, and the trial proved the idea works. Credit to them for that guide.

### ScreenCrop

So I wrote [ScreenCrop](https://github.com/sponrad/screencrop), a tiny menu bar app that does just this one thing.

<img src="/assets/screencrop.png" width="128" alt="ScreenCrop icon">

It creates a virtual display the size of the working area and makes it the main display. It streams that display, pixel for pixel, into the top-left corner of the built-in screen and paints the rest black. Your menu bar, Dock and windows all live in the part of the screen that works.

- Press Control+Option+Command+C to turn it on or off.
- When an external monitor is plugged in, it pauses and the monitor works normally.
- If it quits or crashes, macOS removes the virtual display and the normal screen comes back.

Under the hood it uses `CGVirtualDisplay` (a private CoreGraphics API, the same one [DeskPad](https://github.com/Stengo/DeskPad) uses) and ScreenCaptureKit. About 400 lines of Swift.

The default working area is 1300 × 982 points, the left part of a 14-inch MacBook Pro. If your damage is a different size, change it:

{% highlight bash %}
defaults write com.sponrad.ScreenCrop width -int 1300
defaults write com.sponrad.ScreenCrop height -int 982
{% endhighlight %}

It only crops from the top-left corner for now. If your dead strip is on the left or the bottom, open an issue.

### Get it

Download the latest build from the [GitHub releases](https://github.com/sponrad/screencrop/releases/latest), drop it in Applications, and clear quarantine if macOS complains:

{% highlight bash %}
xattr -cr /Applications/ScreenCrop.app
open /Applications/ScreenCrop.app
{% endhighlight %}

Then allow ScreenCrop under **Privacy & Security → Screen & System Audio Recording**, and open it again.

[https://github.com/sponrad/screencrop](https://github.com/sponrad/screencrop)

And keep your speakers away from the edge of the desk.
