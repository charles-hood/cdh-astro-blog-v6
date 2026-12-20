---
author: "Charles Hood"
pubDatetime: 2026-12-20T22:22:55.000Z
title: "Buying Our Way Around the Problem"
description: "AMD ran a 763-billion-parameter DeepSeek model on one desktop by keeping part of it on an SSD. I think scarcity had a lot to do with how that happened."
draft: false
ogImage: "https://charleshood.net/blog-images/buying-our-way-around-the-problem/media/og-card.jpg"
tags:
  - "AI"
  - "Technology"
  - "Local AI"
  - "Storage"
---

<img src="/blog-images/buying-our-way-around-the-problem/media/small-desktop-server-hall-square.jpg" alt="A painted illustration of a small dark desktop computer on a worn wooden desk in warm light, with a loose processor chip, a pencil, a coffee mug and an open sketchbook beside it, and behind the desk an enormous hall of server racks stretching away into the distance" style="float: right; margin: 0 0 20px 20px; width: 250px; height: 250px; object-fit: cover; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" class="small-desktop-img">

<style>
@media (max-width: 768px) {
  .small-desktop-img {
    width: 150px !important;
    height: 150px !important;
    margin: 0 0 15px 15px !important;
  }
}
</style>

*How hardware constraints helped bring a 763-billion-parameter AI model to the desktop.*

On December 18, AMD announced that DeepSeek V4.1 Flash can run locally on a single desktop computer. The machine has a Ryzen AI Max+ PRO 495 processor and 192 GB of unified memory, and in AMD's own preliminary testing it generated up to 32 tokens per second from a model with roughly 763 billion parameters.

I recently bought a desktop of my own for experimenting with local AI, so of course that got my attention.

But I've spent much of my professional life in enterprise storage and networking, and the detail that really got me was a different one. A big chunk of the model lives on an SSD.

How it got there is a good story, and it has as much to do with scarcity as it does with AI.

## It's Usually About Moving the Data

If my career has taught me one thing, it's that making a computer system faster usually has less to do with how quickly it can process data than with how efficiently it can move data.

You can have the most powerful processor money can buy, and if it spends half its time waiting for data to show up, you've paid for a lot of horsepower you aren't using.

We've been fighting versions of this problem for decades. It's why processors have several levels of cache and why enterprise storage systems tier their data. It's also why so much engineering goes into the networks that tie systems together.

The idea underneath all of it is that data doesn't all need the same treatment. Some of it you need right now and some of it you only need once in a while, and the fastest place to keep data is usually the most expensive per gigabyte. If you know which is which, you can put the second kind somewhere cheaper.

Video games have done this for years. A game doesn't load its entire world into memory. It loads the part around the player and pulls in the rest as you move.

DeepSeek has found a way to do something similar with an AI model.

## A Little History

In 2022, the United States restricted exports of advanced computing hardware to China. Nvidia responded with versions of its accelerators built for the Chinese market, including the H800, which was an H100 with a slower interconnect (the links that move data between GPUs). In 2023 the rules were tightened to cover those chips too.

So DeepSeek was working in a world where the best American-designed accelerators were getting harder and harder to come by.

They weren't exactly poor. The DeepSeek-V3 technical report describes training on a cluster of 2,048 Nvidia H800 GPUs, which is a long way from a couple of engineers in a garage.

But the chips they had were hobbled in exactly the place a storage and networking person would notice, which is moving large amounts of data between GPUs.

So their engineers went to work on that. They found ways to overlap computation with communication, so the GPUs weren't sitting idle while data was in flight, and they cut down how much data had to travel between processors in the first place. Lower-precision math helped, and so did sparse architectures, where only part of the model is active for any given token.

They even set aside about 15 percent of each GPU's processing power (20 of the 132 processing units on an H800) just to manage communication.

That last one is my favorite. They gave up some of their compute on purpose so the rest of it could be used more efficiently.

That's systems engineering.

## Rethinking Memory

In January 2026, DeepSeek published a paper introducing something called Engram. The idea is that a model can look up certain learned patterns in a very large table, the way you'd look something up in a reference book, and skip working them out from scratch every time.

What matters about those lookups is that they're predictable. The system can tell from the input tokens exactly which entries it's going to need, so it can go fetch a few small pieces of the table ahead of time.

Now look at that the way a storage person would. Ordinary model weights need to sit in very fast memory, because the model can call on any of them at any moment. But if a big part of the model is data you can fetch selectively and predictably, that part doesn't have to occupy the most expensive memory in the machine.

The version AMD demonstrated has three pieces: a 552-billion-parameter mixture-of-experts backbone, a 196-billion-parameter Engram table, and a 14-billion-parameter drafting model that helps speed up token generation.

The backbone is squeezed down hard with quantization, which stores each weight using fewer bits, and that's what lets it fit in the desktop's unified memory. Its mixture-of-experts design helps on the speed side, because only a small part of the model has to do any work for a given token.

You might ask why the idle experts can't go out to the SSD too. The trouble is that the model picks its experts in the middle of the computation, so they all have to be sitting in memory, ready to go. The Engram entries are different, because you know which ones you need before any of the math starts. That means they can be prefetched.

So the Engram table, about 135 GB in its compressed form, sits on an NVMe SSD.

A few caveats. The backbone is quantized down to about 2 bits per weight, which is aggressive, and I'd like to see independent testing of how its answers compare to a higher-precision version. AMD's 32 tokens per second also leans on that small drafting model and comes from one short test prompt. With the drafter turned off, the inference software's own published numbers put the same chip at about 20. And a desktop with 192 GB of unified memory is not cheap. A 192 GB system built on the processor AMD tested sells for about $7,300.

I still think it's remarkable. The habit of mind that got more out of hobbled chips in the data center shows up again here. Figure out what really needs the expensive resource, and put everything else somewhere cheaper. This time the result fits on a desk.

## The Irony

Rules meant to limit China's access to advanced hardware may have helped create an environment that rewarded efficiency. Some of what came out of it is now benefiting people far from China, including people running AI on their own computers.

I want to be careful, though. We can't know how DeepSeek's designs would have turned out without the export rules, and their success doesn't tell us whether those rules are doing what they were meant to do. Companies with all the hardware they want have good reasons to chase efficiency too, because electricity and cooling cost real money.

But scarcity makes an engineering problem impossible to ignore.

When you can afford to buy more hardware, buying it is often the rational decision. When you can't, you're forced to question assumptions that nobody was questioning. And sometimes the answer you come up with turns out to be worth more than the hardware would have been.

## Beyond the Data Center

I think these ideas are going to show up in places that have nothing to do with export controls, like private AI agents that run on an ordinary computer and never touch the cloud.

Scarcity doesn't guarantee innovation. Squeeze hard enough and sometimes you just can't do what you set out to do.

But an entire industry is spending staggering sums on ever more powerful hardware right now, and some of the most interesting engineering is coming from people trying to make better use of the hardware they already have.

It makes me wonder how much innovation we've left on the table all these years, simply because we could afford to buy our way around the problem.

## Sources

- <a href="https://www.amd.com/en/blogs/2026/run-deepseek-v4-1-flash-ryzen-ai-max-pro-400-agentic-pcs.html" target="_blank" rel="noopener">AMD: Run DeepSeek V4.1 Flash on Ryzen AI Max PRO 400 Series Agentic PCs</a>
- <a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/amd-runs-deepseeks-massive-763-billion-parameter-flash-ai-model-on-a-single-192gb-ryzen-chip-by-keeping-a-135gb-lookup-table-on-the-ssd-hits-up-to-32-tokens-per-second-with-a-drafter" target="_blank" rel="noopener">Tom's Hardware: AMD runs DeepSeek's 763-billion-parameter model on a single 192GB Ryzen chip</a>
- <a href="https://arxiv.org/html/2601.07372v1" target="_blank" rel="noopener">DeepSeek: Conditional Memory via Scalable Lookup (the Engram paper)</a>
- <a href="https://www.tomshardware.com/uk/tech-industry/artificial-intelligence/deepseek-touts-memory-breakthrough-engram" target="_blank" rel="noopener">Tom's Hardware: DeepSeek touts memory breakthrough, Engram</a>
- <a href="https://arxiv.org/html/2412.19437" target="_blank" rel="noopener">DeepSeek-V3 Technical Report</a>
- <a href="https://www.csis.org/analysis/deepseek-deep-dive" target="_blank" rel="noopener">CSIS: DeepSeek: A Deep Dive</a>

<p style="font-size: 0.82em; opacity: 0.75;"><em>The illustration is AI concept art.</em></p>
