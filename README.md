# Hey, I'm Angelo 👋

### Some people have hobbies. I build software for mine.

Freelance Android architect & trainer. Gamer. Maker. Professional overengineer.

<p>
  <img src="assets/bavaria.svg" width="30" height="18" align="middle" alt="Bavarian flag">&nbsp;Bavaria,&nbsp;Germany
  &nbsp;·&nbsp;
  <a href="https://droid-dojo.ninja"><img src="assets/droid-dojo.png" width="50" height="22" align="middle" alt="">&nbsp;Droid&nbsp;Dojo</a>
  &nbsp;·&nbsp;
  <a href="https://www.twitch.tv/captnblubber"><img src="assets/twitch.png" width="20" height="20" align="middle" alt="">&nbsp;Twitch</a>
  &nbsp;·&nbsp;
  <a href="https://www.instagram.com/captnblubber"><img src="assets/instagram.png" width="20" height="20" align="middle" alt="">&nbsp;Instagram</a>
</p>

## 🤔 Why I build things

I have a rather peculiar relationship with efficiency. Most of my projects exist for one of three reasons:

🔍 Apparently, I'm the only person on this planet annoyed by a very specific problem, because somehow nobody has bothered to build a solution for it yet.

💸 A solution already exists, but it's either terribly designed, poorly implemented, or someone expects me to pay a small fortune for what looks suspiciously like half a finished product.

🦥 I'm simply too lazy to make those three extra clicks.

Could I have made those clicks 10,000 times in the time it took me to automate them? **Absolutely.**<br>
Would I have enjoyed it? **Absolutely not.** And now I never have to do it again.

So here we are.

I build software I wish existed, improve on things I think deserve better, and occasionally spend an unreasonable amount of time making sure I can spend less time doing things.

## 🚀 Things I've built (instead of sleeping)

> I have a remarkable talent for turning *relatively simple hobbies* into **large-scale software engineering projects.**

### ⚓ Axion Pearl

*Because apparently, just streaming wasn't complicated enough.*

Axion Pearl is my **Kotlin Multiplatform streaming ecosystem**: a backend, a desktop dashboard and a WebAssembly overlay.

Chat can fight RPG bosses, an animated axolotl reacts to what's happening on stream, and my AI co-host **Archie** can hear me, talk back and remember our conversations.

I tried streaming the development of Axion Pearl. Turns out people would much rather watch me play Zelda or talk to Archie.

**I may have accidentally developed my own replacement.**

### 💜 [twitchkt](https://github.com/CaptnBlubber/twitchkt)

*All I needed for Axion Pearl was a few Twitch events.*

The only library I could find at the time was an ancient Java library. I figured it belonged in a museum. *Right next to Java itself.*

Sorry. Couldn't resist. I've been building Android apps since 2009, so I'm probably in the next display case. 😄

Jokes aside, I relied on that library for a long time. To everyone who built and maintained it: you did an incredible job and saved me countless hours. Thank you. ❤️

Naturally, I spent all those hours writing my own Kotlin Multiplatform library for the Twitch API. It covers Helix, EventSub and IRC.

### <img src="assets/ghostprint.svg" width="24" height="24" align="middle" alt="Gold diamond with a G"> Ghostprint

*Because screenshots weren't physical enough.*

I wanted a 3D-printed figure of **my** Destiny 2 Guardian on my shelf, wearing the exact gear I'd spent hours picking out. And when a pose is going to be permanent, you get a little picky.

So I built **my own 3D viewer and skeletal pose editor**. Look up your Guardian by Bungie name and Ghostprint automatically fits the equipped armour to a **72-node skeleton**. You can start posing straight away, without rigging a single bone yourself.

Raise an arm and the elbow, wrist and fingers follow. Turn the head and the neck shares the rotation. Select a hand and the viewer zooms in. You can bend just the last joint of the little finger, one degree at a time, and watch the gauntlet move with it.

> **Twenty controls per hand. Just for the fingers.**<br>
> Yes, I'm the guy who complained about three extra clicks.

The first figure I actually printed was a friend's Guardian. **His character, in his gear, on his shelf.** The perfect Christmas present.

He plays the one class I absolutely cannot stand. And out of all the colours in Destiny 2, he picked black and dark grey.

**I loved making it for him. I hated what I'd made.**

By the time I'd “finished” painting the first version, I was embarrassed to give it to him. It looked flat and boring. And for once, I couldn't blame his taste in shaders.

So I put down the brush and went back to the code.

It turns out a lot of the ridges and engravings on his armour only existed in the game's *normal maps*. Light caught them on screen, but my brush had nothing to catch on. Ghostprint now turns that detail into **real, printable surface relief**.

<details>
<summary><strong>So how much software did you write for one Christmas present?</strong></summary>

The fun part was discovering that the bone numbers in Destiny 2's armour match the player skeleton from **the first Destiny**. Ghostprint reads the weights stored in the armour to work out how much each bone should move each point on the mesh.

- **The viewer** runs inside a Kotlin and Compose Multiplatform desktop app. I built a native OpenGL renderer for Windows and a three.js version for macOS and Linux.
- **The pose editor** lets you drag anatomical handles, mirror edits and save poses or individual hand gestures. Twist the torso and Ghostprint distributes the turn across three spine bones. Even the hips, knees and ankles have manual controls, though those edits are preview-only for now.
- **The print pipeline** runs Blender in the background. Pick the height of your display figure or scale it down to miniature size. Prepare a single STL for resin or FDM, or split compatible poses into parts with keyed connectors.

</details>

## 🎨 Beyond the keyboard

So what do I do with all that time I save? **I 3D print and hand-paint figures.** Because apparently, three extra clicks are unacceptable, but spending an entire evening painting a tiny belt buckle is perfectly reasonable.

I've started sharing that side of my creative chaos on [Instagram](https://www.instagram.com/captnblubber), too.

I'm taking a little break from [streaming](https://www.twitch.tv/captnblubber), but I'm planning my comeback. Assuming Archie lets me.

## 🥷 What I do professionally

Through [Droid Dojo](https://droid-dojo.ninja), I work with teams on Android architecture, write production code alongside them and teach hands-on workshops.

Need a hand with a project or training for your team? [Let's talk.](https://droid-dojo.ninja/#contact)

## 📊 Some numbers, because we're nerds

<p>
  <img height="165" src="https://github-stats-extended.vercel.app/api?username=CaptnBlubber&show_icons=true&hide_border=true&theme=transparent" alt="Angelo's GitHub stats" />
  <img height="165" src="https://github-stats-extended.vercel.app/api/top-langs/?username=CaptnBlubber&layout=compact&hide_border=true&theme=transparent" alt="Most used programming languages" />
</p>

## ☕ Fuel my next obsession

If you spot three clicks I could save you, [let me know](https://twitter.com/CaptnBlubber). I clearly have the time.

[Twitch](https://www.twitch.tv/captnblubber) · [Instagram](https://www.instagram.com/captnblubber) · [GitHub projects](https://github.com/CaptnBlubber?tab=repositories) · [Droid Dojo](https://droid-dojo.ninja)

---

**Driven by curiosity. Fueled by frustration. Optimized for laziness.**
