---
title: "Here's to the beginning!"
postNumber: 1
pubDate: 2026-12-20
layout: '../../layouts/PostLayout.astro'
description: 'The beginning of something... hopefully great.'
author: 'Felix Banks'
tags: ["hummingbird", "astro", "css", "github-actions", "wgu"]
---

## What I've accomplished

1. **Planning**: I spent a good amount of time trying to decide *what* project I actually wanted to do.
    > *"Should I do a security project? I am interested in cybersecurity..."*<br>
    > *"What if I designed a password manager?"*<br>
    > *"I could just wait as I go through WGU and decide from there..."*<br>

    While I was thinking about all of this, I looked over and saw my M-Audio Keystation and immediately thought of [Synthesia](https://synthesiagame.com/), a game designed to hook up a MIDI controller and *literally* learn to play piano. You can add in all your own `.midi` files for the game to analyze and you play along - seeing the notes right on the screen!

    I thought that was a really cool idea...the biggest problem is? I'm a **much** better vocalist than I am a piano player.
    > *"What if we did Synthesia but... for vocalists?"*

    It felt way too *on-the-nose* to not already be a thing. **Of course** somebody has already beaten me to that, right?<br>
    
    I found a bunch of apps and paid software that would allow you to do that... but I couldn't find any that ran *free* and *directly* in your browser.

    I tried a couple different names <small>*(I'm still upset that Tessitura was taken already)*</small> and now, here we are with *Hummingbird*!

2. **Even more planning**: Alright so... we have the idea, what next?<br><br>
    There's a lot of different libraries out there that would assist me in the creation of this project, yet I wanted to minimize the amount that I used - especially for features that would *really* stand out if I designed on my own - the primary one being my **own** pitch detection system. With the help of Claude, a roadmap was created so I knew where I was starting and where I was headed and I feel like this is a good point to say this: <br><br>

    <div align="center">

    **ALL of the code for this project is done by me.**

    </div><br>
    
    AI tools will be used strictly to assist with drafting documentation, summarizing existing materials, and providing conceptual guidance, with myself verifying all information. AI can be a fantastic tool; however, the musician in me just finds it... *icky* to allow it to do everything.

    Some of the features I decided on:
    - Microphone Input and Detection
    - Pitch Detection
    - Tuner
    - Range Finder <small>*(This one is going to be a hassle, I can already tell...)*</small>

3. **Installing Astro & Configuring GitHub Deployment**: I was able to get Astro fully set up and also configure the deployment to GitHub.<br>
    This was a fun task as I had never dealt with CI/CD prior to this <small>*(a very small version of CI/CD but ya know... it builds on itself)*</small><br>
    I actually ran into my first problem... GitHub checks failed on my first commit.<br>

    So, I found the logs for the checks and read through them... turns out I needed to use a different version of Node.js. Super simple - except I had *no* idea where to go for that. I knew it was somewhere in the `deploy.yml` but *wheeerrreee*. I read through the "Deploying to GitHub Pages" section on Astro's website and found the exact line: `uses: withastro/action@v3`. Right beneath that, there's a `with:` that held the fix that I needed. Astro needs Node 22 or newer and `deploy.yml` defaults to Node 20. I changed over the Node version from 20 to 26, committed and pushed.... and it was successful! It felt so good to work through a new problem that I had never faced before.

4. **Formatting**: 
    I absolutely hated the way this page looked. I decided I **needed** to fix it - this isn't the 90s anymore, we can use css correctly. I looked  up several different ways of using css and settled on using [Simple.css](https://simplecss.org/) because it looked the prettiest to me. I decided to install Simple via `npm` so that it would be a recorded dependency - optimized, privacy, version locked, and other reasons are why I chose this installation method.<br>

    That was great but... nothing looked any different? That's when I learned that Astro has the ability to do *layouts*... which took me about 30 minutes to figure out fully and the moment I did, I felt *real* stupid. We're using a `BaseLayout` with a `slot` so that each page has their own unique content, learned how to pass `Astro.props` so that I didn't have to write the title more than once *<small>(This took me a lot longer than I'd like to admit)</small>*, and then moved onto creating a `PostLayout` so that the posts matched the rest of the styling.<br>

    We had to do some debugging with `console.log`. I kept running into an issue with the `toLocaleDateString` failing for `not a function` when used with `pubDate`... turns out that it's a string rather than a Date object. So, by changing it to `const formattedDate = new Date(frontmatter.pubDate)`, I was able to get it to display a correctly formatted date!! Except that it was a day behind when I actually posted which leads us into...

5. **Why my blog said my post was published yesterday**:<br>
    I kept looking at it over and over. "December 19th, 2026", yet I had posted it on "December 20th".
    > "What...did I do?"
    
    There began my very *short* journey to find out that I was **not** the first person to deal with this issue. `const formattedDate = new Date(frontmatter.pubDate)` would read the string as midnight **UTC**. Well... midnight **UTC** is still 7 p.m. the *previous* day in Eastern time. Turns out I needed to use `timeZone: "UTC"` to fix it. The reason this fixes it? It displays the date in the *same* time zone that it was created in, so it never shifts!

## What's Next?

Everything! The first thing I'm going to begin working on is getting the program to recognize input devices, display volume level based on colour, and also play back a short recording of the input device for checks.