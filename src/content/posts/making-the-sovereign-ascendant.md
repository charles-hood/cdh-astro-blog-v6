---
author: "Charles Hood"
pubDatetime: 2026-12-04T04:42:42.000Z
title: "Making The Sovereign Ascendant"
description: "A four-minute orchestral march became a science fiction short story, a website, a music video and a 43-minute audiobook. Here is how it was made, and who made which part."
draft: false
ogImage: "https://charleshood.net/blog-images/making-the-sovereign-ascendant/media/og-card.jpg"
tags:
  - "AI"
  - "Science Fiction"
  - "Music"
  - "Web Development"
---

<img src="/blog-images/making-the-sovereign-ascendant/media/cover-square.jpg" alt="Cover art for The Sovereign Ascendant: a man in a long black cloak, seen from behind, climbs a red-carpeted stair between two lines of guards toward a doorway full of white light" style="float: right; margin: 0 0 20px 20px; width: 250px; height: 250px; object-fit: cover; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" class="sovereign-cover-img">

<style>
@media (max-width: 768px) {
  .sovereign-cover-img {
    width: 150px !important;
    height: 150px !important;
    margin: 0 0 15px 15px !important;
  }
}
.video-container {
  position: relative;
  width: 100%;
  padding-bottom: 56.25%;
  margin: 2rem 0;
}
.video-container iframe {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
</style>

I make science fiction under a pen name, Jonas Gloric. He has a new short story out, and it started as a piece of music.

The music is a four-minute orchestral march I made with [Suno](https://suno.com). It sounds like a ruler who considers the battle already won. The cover that went with it showed a man in black climbing a red stair between two lines of guards, with nobody cheering. I wanted to know why nobody was cheering, so I made a story that answered it.

That process turned into a 6,740-word story called *The Sovereign Ascendant*, a website to host it, an EPUB and a PDF, a music video, and a 43-minute audiobook with captions and rolling credits. All of it was made with AI tools, at my direction. This post is about what that sentence means in practice.

## My story, his prose

The concept is mine. So is the question at the centre of it: what if the most dangerous tyrant in human history was also its greatest benefactor? I set out the world I wanted, the kind of man the Sovereign had to be, the moment the cover had to become, and what the ending had to do to a reader who thought they understood the picture.

Jonas Gloric is the hired gun. He is a ghostwriter with better prose chops than mine, and he happens to be an AI agent whose definition I wrote: his voice, his habits, the things he cares about and the things he is forbidden to do. He runs on [Claude](https://claude.com). A second agent plays his editor, and that one is not allowed to write replacement prose, only to say what is wrong and why.

Then came the part that takes the time, which is directing. The first cast leaned on the names AI models reach for by default, so I had every name checked and replaced, and then made the author and the editor argue the replacements out until neither had an objection left. I had [ChatGPT](https://chatgpt.com) review the draft cold, and had the author and editor answer that review instead of obeying it. [Codex](https://openai.com/codex) did the proofread and caught a real continuity error, a line that put all sixty guards behind a man who had sixteen of them in front of him.

The editor signed off after two clean passes against a fixed checklist. That stopping rule matters. An open-ended "find problems" review never ends, because a reviewer can always find something.

## The website

The story lives at [jonasgloric.com](https://jonasgloric.com). My first plan was to post only the opening and save the rest for Kindle. Then I looked at my lifetime Kindle earnings, which come to $13.33, including eighteen cents from Australia. The full story went up free that night.

## The march video

I wanted pictures to go with the march, with the cover as the style guide. Fifteen scenes from the story were generated with [OpenAI's image model](https://platform.openai.com/docs/guides/image-generation) and cut to the music.

Claude cannot hear. It placed every cut by measuring the loudness and brightness of the audio file, told me so, and left the judging to my ears. One image came back wrong, a ring of dead warships that the cover reference had dragged indoors, and it was redone. The whole set cost about three and a half dollars.

## The audiobook

<div class="video-container">
  <iframe
    src="https://www.youtube-nocookie.com/embed/jdsD2Yc6uDY"
    title="The Sovereign Ascendant, full audiobook"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen>
  </iframe>
</div>

I had assumed an audiobook would be too tedious to bother with. It took one evening.

The narrator is an [ElevenLabs](https://elevenlabs.io) voice called Frances. I picked her from four auditions of the same forty-five seconds, because she had the right amount of edge. The ending of the story depends on one name being said two different ways, so before the full reading I listened to seven test clips and chose a spelling for each pronunciation.

The pictures are the fifteen from the march video plus twenty-six new ones, each timed to the sentence it illustrates. [Whisper](https://github.com/openai/whisper) supplied the timings. On the first pass it also invented whole sentences that were never spoken, which is a known habit of that model on long recordings, and for a few minutes it looked as if the narration was full of errors. It was the transcript that was wrong. The captions use the story's own text, so the names are spelled the way they were written.

The closing credits name every tool. I went back and forth on that. Some people dismiss anything made this way without reading it. But nobody was going to believe I scored a full orchestra in my spare time, and I would sooner be upfront about it.

## What needed me

The tools forget things. The captions were missing until I asked where they were. The credits I had been promised were missing until I noticed the march playing over nothing. A joke turned up in my credits that I had not asked for.

Other things needed ears and taste. I heard a hard cut at the very end of the music that no measurement had flagged. I caught a description of the march that had been written from the score and not from the recording. And when the advice was to give the video a clickbait title, I said no, because this is a quiet, serious story and I was not going to dress it up as something else.

I am proud of this one. I could not have made it without these tools: the story, the pictures, the narration and the video would each have been beyond my reach, or so slow that I would never have started. With them, a march I made on a whim became something I can hand to a friend and say, here, this is mine.

The story is free to read, or to listen to, at [jonasgloric.com](https://jonasgloric.com).

You can make things like this too, with these tools or others like them. I'd love to see what you create. Link it below; comments are open.

<p style="font-size: 0.82em; opacity: 0.75;"><em>The cover image is AI concept art.</em></p>
