---
author: "Charles Hood"
pubDatetime: 2026-12-08T19:08:17.000Z
title: "A $19 Receipt and a Tuesday Afternoon"
description: "A $19 Juicer receipt annoyed me into replacing it in one afternoon with Claude Code, then having three AI reviewers check it. Which SaaS should be nervous?"
draft: false
ogImage: "https://charleshood.net/blog-images/a-19-dollar-receipt/media/og-card.jpg"
tags:
  - "AI"
  - "Technology"
  - "Web Development"
  - "Problem Solving"
---

<img src="/blog-images/a-19-dollar-receipt/media/feed-square.png" alt="The From Our Feed section of the Ebenezer Church homepage: a grid of post cards with photos of a youth worship flyer, Santa Claus, a Sunday sermon and the church choir" style="float: right; margin: 0 0 20px 20px; width: 250px; height: 250px; object-fit: cover; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" class="feed-square-img">

<style>
@media (max-width: 768px) {
  .feed-square-img {
    width: 150px !important;
    height: 150px !important;
    margin: 0 0 15px 15px !important;
  }
}
</style>

This morning a $19 receipt from Juicer showed up in my inbox. Juicer is the service that puts our church's Facebook posts on the church website, so the homepage always has something fresh on it without anybody updating it by hand. It works fine. It had also been charging $19 a month, every month, for one small job, and that morning it annoyed me enough to do something about it.

By mid-afternoon I had a replacement running on a server I already pay for, built by talking through what I wanted with Claude and letting Claude Code do the heavy lifting. I spent the rest of the day having three different AI reviewers try to break it, which turned out to be the most interesting part.

## What Juicer was doing for $19 a month

Strip away the dashboard and Juicer's job is simple. Every so often it asks Facebook for the church page's latest posts and keeps a copy. Then it gives the website a widget that lays those posts out as cards with photos.

That's a useful service, and for most of the internet's existence a small church couldn't have built it for itself. A big part of what Juicer was selling was that most people didn't know how to build it themselves, and that's going away fast.

## An afternoon with Claude Code

I'm not a software developer by trade; I'm a storage networking guy who can read code. I started in a browser tab with Claude, describing what I wanted: pull the posts from Facebook, keep copies of the photos on the church's own server, and let the church site draw the cards itself. That conversation turned into a written brief. I handed the brief to Claude Code, which wrote the program, the tests and the install scripts while I made the decisions and checked its work.

The result is a small program I named postcache. Every 30 minutes it asks Facebook for the church page's recent posts, saves them as a plain data file, and shrinks the photos into small images that live next to the website. The homepage reads that file and lays out the cards in a "From Our Feed" section. Nothing in the feed loads from Juicer or from Facebook anymore. The posts and photos come from the church's own server, and the only thing pointing back to Facebook is the "Read more" link on each card.

Most of the effort went into what happens when something goes wrong, which is where weekend projects usually fall down:

- If the server is slow or down, a visitor waits at most ten seconds and then sees a "Follow us on Facebook" button instead of a box of gray placeholders.
- If a run fails, I get an email. The serious failures, like Facebook cutting off access or the disk filling up, email me the first time they happen. Routine hiccups wait until six runs in a row have failed (three hours), so a Facebook outage doesn't flood my inbox.
- To make sure that worked, I killed a run on the live server on purpose. The email showed up, the website never blinked, and the next run carried on as if nothing had happened.

Facebook doesn't hand out permanent access, so the permission postcache uses has to be renewed about every 90 days. That takes about two minutes. postcache emails me two weeks before it runs out, and for the first deadline, March 8, I also put two reminders on my calendar. Belt and suspenders. That's the routine upkeep, though I'm sure something else will need attention eventually.

## Three reviewers and a stopping rule

I can read code, but I'm not the right person to find the subtle bugs in it, so I had other AI models check the work. The catch with AI reviewers is that they never run out of opinions. Ask one to find problems and it will find them forever, real bugs mixed in with matters of taste. So each review ran against a fixed checklist of what the program had to survive, with findings sorted by severity and a rule for when to stop.

Codex, OpenAI's coding agent, went first: one open-ended pass to hunt for problems, then six more against the checklist. Codex is nitpicky, sometimes annoyingly so, and it found real bugs anyway.

Then I zipped up the project with every password and key removed, wrote out a list of claims for a reviewer to verify, and gave the bundle to Claude in a browser and to ChatGPT, three rounds in all. They found the two failures that worry me most in hindsight: a full disk, and a photo big enough to choke the program. Either one would have stopped the feed from updating and also kept the warning email from going out. The website would have quietly shown old posts, and nobody would have known.

Each round also found a bug in the previous round's fixes. The last one was small. If a post came back malformed, the loading animation could pulse forever instead of falling back to the Facebook button. ChatGPT reproduced it in a real browser, I fixed it and tested it, and both reviewers signed off. I ended up with 104 passing tests and a list of known limitations I chose to live with, written down where I'll find them later.

Somewhere in the middle of all that, ChatGPT ran the numbers: $239.88 a year. Its advice, once the thing works, was to leave it alone and bank the savings. I intend to.

## Half off, and a $0.99 answer

When I went to cancel, Juicer offered me half off, and I wasn't even tempted. Then the exit survey asked what price I would be comfortable paying.

<img src="/blog-images/a-19-dollar-receipt/media/juicer-price-question.png" alt="Juicer's downgrade survey: What can we improve for you? It was too expensive is selected, and the answer to What price would you be comfortable paying for your plan instead? is $0.99" style="width: 100%; height: auto; margin: 0 0 8px 0; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1);">
<p style="text-align: center; font-size: 0.85em; opacity: 0.75; margin: 0 0 24px 0;"><em>Juicer's exit survey. I answered honestly.</em></p>

To be fair to Juicer, it does more than I need. It pulls from Instagram and a pile of other networks, it has a support team, and when Facebook changes how its data works, Juicer's engineers deal with it. Now I'll be the one dealing with it. For one church page on one network, I'll take that trade. What I built is mine and does exactly what we need.

## Which SaaS should be nervous

SaaS, software as a service, is the industry's name for software you rent by the month instead of buying. The corner of that market I think is in trouble is small, single-purpose tools that collect a monthly fee for something that isn't all that sophisticated.

I don't think Salesforce or Workday have much to worry about from guys like me vibe coding on a Tuesday afternoon. But a whole slice of the SaaS industry is protected less by how sophisticated its software is than by how much of a hassle it used to be to write your own. That hassle is shrinking by the day.

Is there a subscription you pay for that you suspect could be replaced in an afternoon? Comments are open.
