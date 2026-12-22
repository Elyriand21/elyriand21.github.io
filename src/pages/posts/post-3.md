---
title: "What a wild day...."
postNumber: 3
pubDate: 2026-12-20
layout: '../../layouts/PostLayout.astro'
description: "Things have not gone the way we expected them"
author: 'Felix Banks'
tags: ["hummingbird", "web-audio", "github-actions", "wgu"]
---

Today has not gone at **all** the way I expected them to.

Last night, on my way home from work - I blew a tire. Not a huge deal, except the fact that it hindered my ability to go to work today due to my spare tire being *precarious* to drive with.

Thankfully, one of my friends is a mechanic and was able to order me 2 new tires *(might as well replace both front tires if I need 1)* and that'll be done in a few hours. I'm definitely concerned about my status at work because, alongside having a compromised immune system <small>*(making me sick every other f---ing week)*</small>, this makes the 3rd day in 2 weeks that I've missed. I'm really hoping my boss continues to be understanding as he has in the past - especially considering today... wasn't really my fault.

**HOWEVER!** I was able to get some good work done today on the project. It was so much fun getting to learn and work through some of these problems so, I guess let's get into that!

***

## What Happened Today

1. I received a very strange email about joining some *AI lounge* website. I did some research on the website and apparently, it was only recently created. They said *"Your personal website stood out to me enough that you earned an invite to our AI Builder community."*

    Well, how did they find my email? My email is not listed on this website at all <small>*(and frankly, nothing is so amazing that it should stand out to anyone)*</small> so I did some diggging.

    Turns out, I've been doing all of my commits to GitHub with my *personal* email address rather than my no-reply email... so that's great. I reconfigured my `git config` to reflect the change; however, the damage is already done. My email has been scraped for years now so what can ya do.

2. **Microphone Handling** Despite being super simple, this was a lot of fun to do. I loved getting to walk through each step and watch my browser do something new. I had to make the decision on whether I wanted to do the error handling display in JavaScript or in HTML - I ended up deciding on HTML and using JavaScript to hide/display the error messages accordingly.

     found out that there are differences between users who deny the permission on the website and users who deny the permission to **all** websites. Those things had to be handled differently - before implementing that, users with global denial received a silent failure rather than a prompt.

    I also learned that... some browsers just *don't* have things that seem common. Some browsers *(or some versions of browsers)* do not recognize the `'microphone'` permission name, throwing a `TypeError`. After looking through the code and trying a bunch of things, I ended up adding a `.catch` to that call so that unrecognized names would fall back to the `prompt` while other `TypeErrors` would still reach the main error handling.

    t last, the microphone can be accessed! Except that fact that you could spam click the button and cause the program to fail... This was an easy fix - I simply used `button.disabled = true` whenever the user did not need to access the button and re-enabled it on every failure path - even the elusive one that skipped the `catch` every time <small>*(pulled out some hair figuring that one out)*</small>

    The next problem I ran into was the site displaying error messages despite the problem being resolved. This was another easy fix - a `hideMessages` function and one `show...` function per message so that there were never multiple messages being shown.

3. <strong>**IT'S ALLIIIVEEEE**</strong>: It was time to make the waveform actually... into a waveform rather than a blue line. Working through this took a couple of hours; I had to research each piece of code to understand *why* I needed each piece and eventually, it fell into place and made sense. 
    Something that was a big hurdle was: waveform examples often are divided by 128; however, that's only for *byte* data. My float samples were already -1 to 1 so dividing them shrank them to almost nothing. Despite the code working, it never showed that it was doing anything **because** of this.

    Next came the formula for displaying the waveform. My first guess wasn't *completely* wrong; however, several values just... *didn't* work correctly. So, I brought up [Pinta](https://www.pinta-project.com/) and drew out the formula
    <div style="text-align: center;">
        <img src="/images/formula.png" alt="Pinta drawing showing a math equation">
    </div>

    <small>*(Yes, my writing with a mouse is bad. I'm aware)*</small>

    After working through several versions of the formula, I realized that I was doing my offset on the **wrong** side. So, swapping them allowed me to take the middle and subtract, causing the positive values to go upward.

4. **console.log("HERE)**: The amount of debugging spent just **today** surmounts any previous that i've had to do. Everytime I would try a new attempt, *something* inevitably broke and I would have to trace through the stack call to see what happened.

    One of the most embarrassing ones that happend was `Cannot read the properties of null` which I spent... **30** minutes on fixing alone. The problem? <small>*I forgot to save the `index.html`*</small>

    I had several issues with functions doing the `return` in the wrong section *(or not at all)* and a call missing it's `await` so that `status.state` was never `denied`. The app worked fine, just never showed that was the case.

5. **Housekeeping**: After getting everything to work, I moved through updating the README to include a CI status badge, the current status of the project, a section for Development detailing how one could clone/build this project themselves, and some tooling. We opened the PR from `dev` to `main` to finalize out Phase 1! Below is a picture of the waveform in action!!!

    <div style="text-align: center;">
        <img src="/images/waveform_example.png" alt="Drawing showing a waveform moving">
    </div>

## What's Next

The next thing that I want to work on is including a volume meter, a microphone picker, and a short test recording with playback.

But first... <small>new tires...</small>
