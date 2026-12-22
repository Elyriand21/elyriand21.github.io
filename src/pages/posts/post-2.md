---
title: "A slow start..."
postNumber: 2
pubDate: 2026-12-20
layout: '../../layouts/PostLayout.astro'
description: "Okay, we actually doing stuff now!"
author: 'Felix Banks'
tags: ["hummingbird", "web-audio", "github-actions", "wgu"]
---

## What I Accomplished

1. **Workflows**: After a decent bit of trial and error, looking up the *exact* error that I was receiving a hundred times - I successfully got the CI on GitHub to work! Alongside, I installed `ESLint` and `Prettier`, creating a `check` script that uses both lint and Prettier to check for errors. Within the workflow, it checks for pushes to the `dev` branch *and* the `main` branch - making sure that both branches are in agreement to the format standard. <br>

    I ran into a *huge* issue while working on this: the CI kept failing with `lockfile not found`. Turns out I had created the workflow in GitHub's web editor, which committed it straight to `main`... but my entire npm setup (including `package-lock.json`) only existed on `dev`. So every run on `main` went looking for a lockfile that just... *wasn't there*. To fix it, I had to merge `main` into `dev` and... ran into my **first** merge conflict! Both branches had their own `ci.yml`, so Git couldn't decide which one to keep. I resolved it by keeping the `dev` version *(the one I tested myself)*, pushed it up, and the CI checks went <span style="color: green">GREEN</span>. From there, I created the first real pull request and we were set!

2. **Phase 1 Progress**:<br>
    I was so happy to be able to get to this. I wanted to *actually* begin developing the software, not just configuring and prepping. I pulled up my docs and began reading - finding out that the first step was...to... *create a button?*<br>

    In hindsight, it makes a lot of sense - how else would you start the game? Well, I had to go figure that out and soon enough - we had our first button on the screen! <small>*(definitely needed some formatting so this is what the button looks like now)*</small>
    <div style="text-align: center;">
        <img src="/images/button_post_format.png" alt="Button that says 'Click Me' with rounded edges">
    </div>

    After getting the button *semi-ready*, I then had to navigate how to... make the button do things. `addEventListener` wasn't terribly difficult to figure out - just a slight difference from what I had been used to. I added in some `console.log` for debugging purposes and eventually, the button was **clickable**. I created `audio.js`, and `waveform.js` - respectively to handle retrieving audio and drawing the waveform.

    1. `audio.js`
        I needed a way to get the user's microphone input and... just *doing* that is a big no-no. Nobody likes being spied on. So, `await navigator.mediaDevices.getUserMedia` was the go-to, ensuring the `echoCancellation`, `noiseSuppression` and `autoGainControl` were turned off as held notes could have issues.<br>
        I then needed a way to handle the microphone input. So, I moved forward on creating the analyser that was **not** attached to the speakers *(because the most annoying thing as a musician is hearing unwanted feedback)*
    2. `waveform.js`
        This is the baby file as of right now - it does very little but feels great. This file's entire job is to display the waveform correctly and... currently it draws a blue line *(but that's a start!)*
        <div style="text-align: center;">
            <img src="/images/thin_blue_line.png" alt="A thin, blue line">
        </div>
    
    The code is structured so that each file handles its respective jobs rather than forcing one file to handle it all. It makes it easier to navigate and understand!

## Important Lessons

There are some *very* important things that I learned while accomplishing this:

1. If you have even a **single** import that does **not exist** *(I had imported `requestMicrophonePermission` before ever writing that function)*, it'll kill the entire thing. Not even a simple `console.log` would run. It seems silly because I **know** that but it completely skipped my mind and caused me to debug for 15 minutes before I noticed it.

2. `async` without `await` in `try/catch`: If you attempt to do a `try/catch` statement inside of an `async` function **WITHOUT** using `await`, it will never catch the error if it's thrown. The reason for that is because the code will run, the `Promise` will be made, and the code will continue regardless of the result of the `Promise`.

3. Make sure you name things correctly. I had written `analyser` as `analyzer` and it caused problems quickly. Destructuring a misspelled name returns `undefined` btw.

## What's Next

The next thing is to make the waveform show an **actual** waveform of the user's voice, a volume meter in decibles, and the ability to choose the device that's being monitored.