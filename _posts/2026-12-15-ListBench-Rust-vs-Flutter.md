---
layout: post
date: 2026-12-15 16:20:00 +0100
title: "DrawnUI for Rust Beats Flutter in a 10K-Row Scrolling Benchmark"
description: "DrawnUI for Rust vs Flutter on Android and in Chrome. I tested recycled cells against Flutter’s ListView.builder. Scroll both lists of 10,000 contacts live inside this article."
permalink: /listbench/
categories: [DrawnUI, Rust]
tags: [drawnui, rust, flutter, android, webassembly, performance]
image:
  path: /assets/img/listbench-cover.jpg
  width: 1280
  height: 720
  alt: "DrawnUI vs Flutter, a recycled list of 10K items on Android and in a browser"
comments: false
---

Can Rust beat Flutter at scrolling through 10,000 contacts? In DrawnUI I used recycled cells. When a contact scrolls out of view, I reuse its cell for another contact, updating the initials, name, email and bio. In Flutter I used `ListView.builder` which lazily builds and disposes of item widgets only as they scroll into and out of the viewport.

Working on DrawnUI, I’m probably the first person concerned about which list of recycled cells is more performant. Give both a flick before you look at my numbers.

## What is DrawnUI?

DrawnUI is a package you add to your project to build pixel-perfect, accessible UI across platforms. In Rust it’s a crate. It gives you layouts, controls, bindings and gestures, and draws your UI on a canvas.

You might already know [DrawnUI for .NET](https://drawnui.net/). You can use it with .NET MAUI, WPF, Blazor WebAssembly, Blazor Server and OpenTK, or run it in your browser with WebAssembly alone.

I had agentic development in mind here. Say you like how a contact card looks in some app. Give your coding agent a screenshot and ask it to build a scrollable list of cards just like it.

You can give your agent [DrawnUI Skills from GitHub](https://github.com/DrawnUi/DrawnUi.Skills) or connect it to DrawnUI’s MCP server at `https://mcp.drawnui.org/mcp`. For this list, it can look up how `SkiaScroll` works and find Rust examples of cell recycling.

## Why Rust?

Would I have chosen Rust for DrawnUI five years ago? With AI-assisted development, that decision got a lot easier. I wanted Rust’s performance and memory safety, and I wanted to keep building UI the way I was used to.

With [DrawnUI for Rust](https://github.com/DrawnUi/DrawnUi.Rust), your UI looks the same on Android, iOS, macOS, Windows, Linux and in a browser.

But with things moving so fast, I wanted to know where DrawnUI stands today. If I were starting a cross-platform app in Rust, could I get scrolling as smooth as **Flutter** on an ordinary Android phone?

## Try it yourself

Below are live web apps, not static images. Try scrolling in any direction with any effort.

Both apps generate the same 10,000 contacts, byte for byte. Each card has same distinct UI elements, uses same Roboto font and has same dimensions. Some contacts have bios, so rows have different heights. You’re looking at DrawnUI for Rust and Flutter’s standard JavaScript build.

<section class="lb-compare" aria-label="Compare the live lists">
<style>
.lb-compare{container-type:inline-size;max-width:720px;margin:2em auto;font:16px/1.5 system-ui,sans-serif}
.lb-compare *{box-sizing:border-box}
.lb-compare h3{font:700 1.45em/1.2 system-ui;margin:0}
.lb-compare p{margin:.65em 0 1em}
.lb-compare .lb-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px}
.lb-compare .lb-app{min-width:0}
.lb-compare .lb-head{display:flex;align-items:center;justify-content:space-between;gap:6px;margin-bottom:8px;font-size:14px}
.lb-compare a{color:inherit;text-decoration:underline;text-underline-offset:3px}
.lb-compare iframe{display:block;width:100%;height:auto;aspect-ratio:350/600;max-height:70svh;border:0;border-radius:14px;background:#15171b;margin:0}
.lb-compare .lb-note{font-size:.88em;margin-top:1em}
.lb-compare input,.lb-compare label{display:none}
@container (width < 630px){
.lb-compare .lb-grid{display:block;max-width:350px;margin:auto}
.lb-compare .lb-switch{display:grid;grid-template-columns:1fr 1fr;gap:4px;margin:0 auto 14px;max-width:350px}
.lb-compare input{display:block;position:absolute;opacity:0;width:1px;height:1px}
.lb-compare label{display:grid;place-items:center;text-align:center;font-size:14px;font-weight:600;cursor:pointer;border:1px solid #8792a6;border-radius:10px;padding:9px 3px}
.lb-compare input:checked+label{background:#204eae;color:white;border-color:#204eae}
.lb-compare input:focus-visible+label{outline:2px solid currentColor;outline-offset:2px}
.lb-compare:has(#lb-rust:checked) .lb-flutter,.lb-compare:has(#lb-flutter:checked) .lb-rust{display:none}
}
</style>


<div class="lb-switch">
<input id="lb-rust" type="radio" name="lb-choice" checked><label for="lb-rust">DrawnUI for Rust</label>
<input id="lb-flutter" type="radio" name="lb-choice"><label for="lb-flutter">Flutter standard</label>
</div>
<div class="lb-grid">
<div class="lb-app lb-rust">
<div class="lb-head"><strong>DrawnUI for Rust</strong><a href="https://listbench.drawnui.net/?bench=view&amp;rows=uneven" target="_blank" rel="noopener">Open full page ↗</a></div>
<iframe class="no-popup" loading="lazy" title="DrawnUI for Rust contact list" sandbox="allow-scripts allow-same-origin" referrerpolicy="strict-origin" src="https://listbench.drawnui.net/?bench=view&amp;rows=uneven"></iframe>
</div>
<div class="lb-app lb-flutter">
<div class="lb-head"><strong>Flutter standard</strong><a href="https://listbenchfljs.drawnui.net/?bench=view&amp;rows=uneven" target="_blank" rel="noopener">Open full page ↗</a></div>
<iframe class="no-popup" loading="lazy" title="Flutter standard contact list" sandbox="allow-scripts allow-same-origin" referrerpolicy="strict-origin" src="https://listbenchfljs.drawnui.net/?bench=view&amp;rows=uneven"></iframe>
</div>
</div>

</section>

In my browser, Flutter shows up slightly faster, having a smaller payload.

| Web build | Compressed download |
|:--|--:|
| DrawnUI for Rust 1.8.4 | 2.8 MB |
| Flutter standard (JavaScript) | 2.7 MB |
| Flutter WebAssembly | 2.3 MB |

You can also try [Flutter’s WebAssembly build](https://listbenchfl.drawnui.net/?bench=view&rows=uneven). For a closer comparison with my tests, open each app separately on your phone.

## So What Did Chrome Measure?

How do you give three lists exactly the same scroll? I moved each one from code, 20,000 points in five seconds. I ran DrawnUI for Rust and both Flutter builds in Chrome on a Blackview BV8800.

At 90 Hz the screen refreshes roughly every 11 ms. I counted a frame as late when the gap between pictures exceeded 16.7 ms. Here’s how often that happened in five seconds.

| Late frames in Chrome | Even height | Uneven heights |
|:--|--:|--:|
| **DrawnUI for Rust** | **2** | **6** |
| Flutter standard | 13 | 15 |
| Flutter WebAssembly | 55 | 53 |

DrawnUI had fewer late frames in Chrome than either Flutter build. With rows of different heights, like in the demos above, I got **6 late frames** with DrawnUI, **15** with standard Flutter and **53** with Flutter WebAssembly.

With even rows I had two clean runs for DrawnUI, three for standard Flutter and four for Flutter WebAssembly. With bios I had one, two and three respectively. So that **6** is from a single run. The other figures are medians rounded to whole frames.

That’s why I put standard Flutter next to DrawnUI above. It scrolled better here. Flutter WebAssembly had the smallest compressed download though, 2.3 MB against 2.7 MB for standard Flutter and 2.8 MB for DrawnUI.

One detail worth keeping in mind for later. In Chrome both apps use **Skia**. That includes [both Flutter web builds](https://docs.flutter.dev/perf/impeller).

## What About Android?

### Same list, same phone

So far, we’ve been scrolling web apps in a browser. But what happens when we run both apps natively on a real Android device?

![The contact cards in DrawnUI for Rust and Flutter](/assets/img/listbench-screens.webp)

Getting recycled cells to scroll smoothly is maybe hardest on real Android devices. Used same mid-range Blackview BV8800, running Android 11, with a Helio G96, a Mali-G57 GPU and a 90 Hz screen. That gives us about 11 ms to draw each frame. Built the list twice, using recycled cells in DrawnUI and `ListView.builder` in Flutter.

At a steady speed through 10,000 contacts with bios, I’d happily scroll either native list. Both had a median of **2 late frames** in five seconds. What happens if I start flinging and we have to load more contacts as we go?

I gave both native apps the same 16 flings in an endless feed with rows of different heights. Across five runs, DrawnUI had **zero late frames every time**. Flutter had **5 to 8**, with a median of **6**.

### Time to First Frame (TTFF)

How soon can I see the first frame on a cold start? I force-stopped each app before launching it, alternating between them for 20 cold starts each. Median time to first frame was **167 ms for DrawnUI and 248.5 ms for Flutter**. Even the slowest DrawnUI start beat the fastest Flutter start in that set.

Here’s what launching each app looks like, starting from the tap on the icon.

<video controls muted playsinline preload="metadata" style="display:block;width:100%;max-height:72vh" src="/assets/vids/listbench-start.mp4"></video>

## Results and Test Setup

I used DrawnUI for Rust 1.8.4, Flutter 3.50.1 and Chrome 150. I ran **5** rounds on Android and aimed for **3** in Chrome. For the endless feed in Chrome I had three clean runs per setup, except with bios, where DrawnUI and Flutter WebAssembly each had four. Tables show medians with ranges in parentheses where available. Launch times come from a separate **20**-start test. I measured the web sample with DrawnUI for Rust 1.8.4. Live demo here runs on [1.8.5](https://github.com/DrawnUi/DrawnUi.Rust/tree/v1.8.5), which slightly tweaks the fling end animation at display scales below 1.5.

<details markdown="1">
<summary>How I measured each run</summary>

- I read displayed frames from Android’s SurfaceFlinger for the native apps and Chrome’s frame trace for the web builds. The slowest 1% figure reports the 99th percentile of the gaps between frames.
- For the feed I counted frames only while the list moved. I recorded time spent at the end waiting for data separately.
- For the steady scroll I used Flutter’s `jumpTo` and DrawnUI’s `scroll_by` over 450 refresh intervals. The frame counts come from the measured trace window.
- Reload time starts when the list gets its new items and ends at the first displayed frame with rows. I used the median of 14 warm reloads after one cold load.
- For time to first frame I recorded `TotalTime` from `adb shell am start -W`. I didn’t measure when the list became interactive or compare web startup times.
- I changed the app order each round, enabled Do Not Disturb, checked battery, temperature and CPU limits, and excluded runs where the phone capped its CPU.

</details>

In Flutter I give `ListView.builder` a function that builds the widgets for a contact. In DrawnUI I give the list a template and a function that binds a contact to an existing cell. The DrawnUI app also caches each rendered row as a GPU image.

Over a scroll I counted 250 row builds in Flutter and 246 rebinds in DrawnUI. They’re doing roughly the same number of trips through my code. What happens inside each trip is different. A rebind changes the controls already in the cell. A Flutter build describes the row with a new set of widgets that Flutter uses to update the UI.

The measurements cover the whole app, including those choices. To put a number on the cost of caching alone, I’d have to change just the cache and run the test again.

## Run it on Your Phone

If you want to see what each app does when you reach the last loaded contact, try the endless feed. On this phone DrawnUI kept moving while Flutter sometimes waited for data.

If you try just one thing, open the two lists with bios on your phone. Give each a fast flick and reverse direction halfway through. I’d love to know which one feels smoother, especially if you get a different result. Please include your phone model, refresh rate and browser version.

The source is on GitHub for [DrawnUI for Rust](https://github.com/DrawnUi/DrawnUi.ListBench.Rust) and [Flutter](https://github.com/DrawnUi/DrawnUi.ListBench.Flutter), and the [measurement script](https://github.com/DrawnUi/DrawnUi.ListBench/blob/main/dev/measure.sh) is there too.

<details markdown="1">
<summary>Results in Chrome</summary>

| Metric | DrawnUI for Rust | Flutter, standard | Flutter, WebAssembly |
|---|---|---|---|
| Download, compressed | 2.8 MB | 2.7 MB | 2.3 MB |
| **Endless feed, rows of same height** | | | |
| Frames drawn while list moves | **1021** | 703 | 636 |
| Late frames | **2 (0–3)** | 27 (26–34) | 110 (89–110) |
| Slowest 1% / longest gap | **11 / 21.8 ms** | 21.9 / 43.6 ms | 32.7 / 54.5 ms |
| Waiting at end of feed | **0 s** | 2.33 s | 2.29 s |
| **Endless feed, rows of different heights** | | | |
| Frames drawn while list moves | **1028** | 843 | 728 |
| Late frames | **3 (1–5)** | 26 (25–27) | 117 (103–139) |
| Slowest 1% / longest gap | **11 / 21.8 ms** | 21.8 / 43.7 ms | 32.7 / 49.1 ms |
| Waiting at end of feed | **0 s** | 0.32 s | 0.25 s |
| **Steady scroll, rows of same height** | | | |
| Frames drawn | **455** | 427 | 383 |
| Late frames | **2 (2–2)** | 13 (8–13) | 55 (47–72) |
| Slowest 1% / longest gap | **11 / 38.2 ms** | 21.8 / 87.2 ms | 32.8 / 87.3 ms |
| **Steady scroll, rows of different heights** | | | |
| Frames drawn | **453** | 421 | 391 |
| Late frames | **6** | 15 (13–16) | 53 (44–58) |
| Slowest 1% / longest gap | 21.8 / 21.9 ms | 21.8 / 103.7 ms | 32.7 / 43.6 ms |
| **Rows on screen after reload**, same / different heights | **51 / 58 ms** | 82 / 75 ms | 66 / 65 ms |

</details>

<details markdown="1">
<summary>Results as Android apps</summary>

| Metric | DrawnUI for Rust | Flutter |
|---|---|---|
| **Time to first frame (TTFF)**, median of 20 | **0.17 s** | 0.25 s |
| **Endless feed, rows of same height** | | |
| Frames drawn while list moves | **1022** | 766 |
| Late frames | **0 (0–0)** | 3 (1–5) |
| Slowest 1% / longest gap | **11 / 11.1 ms** | 11 / 21.9 ms |
| Waiting at end of feed | **0 s** | 2.03 s |
| Time in motion, same 16 flings | **11.2 s** | 8.4 s |
| Memory | 113 MB | 142 MB |
| **Endless feed, rows of different heights** | | |
| Frames drawn while list moves | **1029** | 857 |
| Late frames | **0 (0–0)** | 6 (5–8) |
| Slowest 1% / longest gap | **11 / 11.1 ms** | 11 / 32.7 ms |
| Waiting at end of feed | **0 s** | 0.17 s |
| List kept moving | **11.2 s** | 9.5 s |
| Memory | 148 MB | 128 MB |
| **Steady scroll, rows of same height** | | |
| Frames drawn | 458 | 456 |
| Late frames | **1 (1–2)** | 3 (2–52) |
| Slowest 1% / longest gap | **11 / 21.8 ms** | 11 / 21.9 ms |
| Rows on screen after reload | **38 ms** | 50 ms |
| Memory | 105 MB | 123 MB |
| **Steady scroll, rows of different heights** | | |
| Frames drawn | 458 | 457 |
| Late frames | 2 (1–2) | 2 (2–3) |
| Slowest 1% / longest gap | 11 / 21.8 ms | 11.1 / 21.8 ms |
| Rows on screen after reload | **39 ms** | 49 ms |
| Memory | 139 MB | 122 MB |

</details>

## Did DrawnUI Beat Flutter?

Well, on this phone, in these tests, yes.

In Chrome on my Blackview BV8800, DrawnUI for Rust 1.8.4 recorded fewer late frames scrolling through 10,000 contacts than both web builds of Flutter 3.50.1.

On Android, scrolling at a steady speed with bios was a tie. What got my attention was the endless feed. Same 16 flings, five runs, **zero late frames** every time with DrawnUI. Flutter had 5 to 8. DrawnUI also started faster, 167 ms against 248.5 ms.

I also checked the logs. Every Flutter run logged the same message.

`Using the Impeller rendering backend (OpenGLES).`

I’m quite happy with what you can still get out of Skia vs Impeller!

Flutter used less memory with bios though. For that steady scroll it took 122 MB against my 139 MB. Something for me to work on.

## What’s Next?

In **Part II**, we’ll compare DrawnUI for Rust with [RealNative](https://github.com/ovvyx/realnative)! This time we’ll write both UIs in Rust, and both frameworks use Skia, making this a closer and more even comparison. We will take RealNative’s own shop demo and port it to DrawnUI, keeping same catalog, layout and photos. Which one would scroll more smoothly through 3,000 products with photos?

## Links and Resources

- [DrawnUI for Rust](https://github.com/DrawnUi/DrawnUi.Rust) and [Rust API docs](https://docs.rs/drawnui/)
- [DrawnUI sample](https://github.com/DrawnUi/DrawnUi.ListBench.Rust), [exact revision I measured](https://github.com/DrawnUi/DrawnUi.ListBench.Rust/tree/3874350f5f2b291993a26b6298b4ea852f055f77) and [Flutter sample](https://github.com/DrawnUi/DrawnUi.ListBench.Flutter)
- [Measurement script](https://github.com/DrawnUi/DrawnUi.ListBench/blob/main/dev/measure.sh) to run the tests on your phone
- [Flutter’s ListView.builder](https://api.flutter.dev/flutter/widgets/ListView/ListView.builder.html) for building rows on demand
- [DrawnUI for .NET](https://github.com/DrawnUi/DrawnUi.Net) and [DrawnUI Docs](https://drawnui.net/). If the `draw:` namespace is new to you, start with [Getting started](https://drawnui.net/articles/getting-started.html).
- [Skia](https://skia.org/) is the graphics engine DrawnUI uses through Rust bindings in this benchmark and through [SkiaSharp](https://github.com/mono/SkiaSharp) on .NET.

---

*The author is available for consulting and development. Feel free to [reach out](https://taublast.github.io/about/).*
