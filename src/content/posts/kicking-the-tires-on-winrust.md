---
author: "Charles Hood"
pubDatetime: 2026-12-22T22:02:28.000Z
title: "Kicking the Tires on WinRust"
ogImage: "https://charleshood.net/blog-images/kicking-the-tires-on-winrust/media/og-card.jpg"
description: "I tested the ARM version of WinRust, a Windows desktop rewritten in Rust, in a sealed-off virtual machine. I also got a fix merged and filed two bug reports."
draft: false
tags:
  - "AI"
  - "Technology"
  - "Virtualization"
  - "Windows"
  - "Claude Code"
---

<img src="/blog-images/kicking-the-tires-on-winrust/media/old-truck-new-motor.jpg" alt="Painting of a rusty old teal pickup in a garage with its hood up: a small, shiny new electric motor sits in the engine bay while the greasy old engine hangs from a hoist beside it" width="1536" height="1024" style="width: 100%; height: auto; margin: 0 0 8px 0; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1);">
<p style="text-align: center; font-size: 0.85em; opacity: 0.75; margin: 0 0 24px 0; text-wrap: balance;"><em>New motor, same old truck. (AI concept art.)</em></p>

This afternoon a friend sent me a DM on X with a link to <a href="https://x.com/itsharmanjot/status/2135397706088783943" target="_blank" rel="noopener">a post</a> that opened with "Microsoft is NEVER going to live this down." Somebody had rebuilt the Windows desktop in Rust, it said, with file search that's 185 times faster and "8x less RAM." I was intrigued, especially by those numbers, so I thought I'd check it out.

The project is called <a href="https://github.com/HuhDept/WinRust" target="_blank" rel="noopener">WinRust</a>. It's free and open source, and it replaces big pieces of Windows, including the taskbar, File Explorer, file search and Task Manager, with small programs written in Rust. The GitHub repo is about five weeks old and already has more than 8,600 stars.

It had also just added support for Windows on ARM, the kind of processor in the Snapdragon laptops and in every recent Mac, and I noticed that nothing was automatically testing it. So I spent the rest of the day with Claude Code, first closing that gap and then running the ARM version to see how the claims held up.

## A Small Fix, Merged in 41 Minutes

Like a lot of projects on GitHub, WinRust has an automatic check that builds the code and runs its tests whenever somebody changes something. That check only ran on regular Intel and AMD style PCs. A change could break the ARM version and still get a green check mark.

GitHub has ARM Windows machines you can use for this, so the fix only touched one file. But I didn't want to bother a busy project with something that was already in the works or didn't hold up. Claude Code read through all the open pull requests (changes other people have proposed) and searched the old discussions to make sure nobody had beaten me to it. Then it ran the new check in my own copy of the project, where the same 1,363 tests passed on both kinds of machine.

It also put an old ARM bug back in on purpose, to see if the check would catch it. The regular build passed and the ARM build failed, so the check works.

I had it post the <a href="https://github.com/HuhDept/WinRust/pull/1531" target="_blank" rel="noopener">pull request</a> at 3:24, about an hour and a half after that DM showed up, and 41 minutes later it was merged. Every change to WinRust's main branch now gets built and tested on ARM too.

## Somewhere Safe to Run It

Passing tests don't tell you much about what happens when you install the thing. And I wasn't about to install it on a computer I care about. The installer isn't code-signed, it wants administrator rights, and its whole job is to take over your desktop. The project's own README says to try it on a spare machine or a virtual machine first, which is good advice.

My home server happens to have an ARM chip and already runs a Windows 11 virtual machine for testing. Claude Code made a separate copy from a clean image and cut it off from the network. Then it tried to get out from the inside, 24 different ways, including the internet, my router and the server it was running on.

On the first try something answered, which was a little alarming. It turned out to be a ping to a pretend router that exists only inside the virtual machine software, so it wasn't a way out. None of the 24 attempts got through, and none did when the tests ran again with WinRust running.

## Taking Over the Desktop

The install took just under a minute. After a restart WinRust's desktop came up, and about a minute and a half after sign-in it had shut down Windows' own Explorer completely. Every program it installed was a real ARM program, with nothing running through emulation.

<img src="/blog-images/kicking-the-tires-on-winrust/media/before-after-desktop.png" alt="Two Windows 11 desktops side by side with the same wallpaper: on the left the stock light taskbar with centered icons, on the right WinRust's dark taskbar" style="width: 100%; height: auto; margin: 0 0 8px 0; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1);">
<p style="text-align: center; font-size: 0.85em; opacity: 0.75; margin: 0 0 24px 0; text-wrap: balance;"><em>Stock Windows on the left, WinRust on the right.</em></p>

<img src="/blog-images/kicking-the-tires-on-winrust/media/start-menu-square.png" alt="The WinRust Start menu open over a Windows 11 desktop: a dark panel with a search box, a mod store entry and an alphabetical list of apps" style="float: right; margin: 0 0 20px 20px; width: 250px; height: 250px; object-fit: cover; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" class="winrust-start-img">

<style>
@media (max-width: 768px) {
  .winrust-start-img {
    width: 150px !important;
    height: 150px !important;
    margin: 0 0 15px 15px !important;
  }
}
</style>

At a glance it still looks like Windows 11 with a dark taskbar. The file manager has tabs, Alt+Space brings up a search box, and Ctrl+Shift+Esc opens WinRust's own Task Manager. Nothing crashed after the restart. (Windows Terminal did crash once during the install, and I can't say whose fault that was.)

<img src="/blog-images/kicking-the-tires-on-winrust/media/file-manager.png" alt="WinRust's file manager showing the C:\Windows folder, with a tab bar, a clickable path and columns for name, date, type and size" style="width: 100%; height: auto; margin: 0 0 8px 0; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1);">
<p style="text-align: center; font-size: 0.85em; opacity: 0.75; margin: 0 0 24px 0; text-wrap: balance;"><em>WinRust's file manager. The desktop icons behind it are WinRust's too.</em></p>

## So, Is It 185 Times Faster?

Sort of. These are averages from three fresh restarts of each setup, in a virtual machine with 6 GB of memory and no graphics card:

| | Windows | WinRust | In my VM | Their claim |
|---|---|---|---|---|
| Memory in use, whole system | 2,184 MB | 1,743 MB | 20% less | |
| Memory, main desktop programs | 173 MB | 86 MB | 2× smaller | 8× |
| Opening a folder window, after the first | 468 ms | 127 ms | 3.7× faster | 7× |
| Searching for a file name | 1,679 ms | 14 ms | 120× faster | 185× |
| Processor use when idle | 0.07% of a core | 2.1% of a core | higher | about even |

It really is lighter and faster. I just didn't get the headline numbers, and to be fair, the README says to treat them as "orders of magnitude, not lab numbers." They also measured memory with Explorer windows open, and mine had none.

A few of these need some explaining:

- **Memory:** saving 441 MB is a big deal in a small virtual machine. But about 40% of that comes from one Windows setting that packs background services into fewer processes, and you can change that setting without installing anything. If you count the Windows helper programs I left out of that second row, it was 490 MB against 288.
- **Folder windows:** the very first one after a restart was only about twice as fast.
- **Search:** the 14 ms search uses an index WinRust builds ahead of time. The slow one is the old `dir` command walking the entire disk.
- **Idle processor use:** this is the one place WinRust did worse. Their claim covers just the taskbar, and here the taskbar alone used about 1.5% of a core. With no graphics card in the virtual machine, drawing it may cost more than it would on a real PC.
- **Zip files:** WinRust also claims to zip files 64 times faster, compared with a PowerShell command called `Compress-Archive`. I didn't time WinRust's version, but on my 5,000 test files that command took 31 seconds, and the `tar` command that comes with Windows took about one.

## Two Bugs

WinRust has a button to remove everything, and it mostly works. Stock Windows came back after a restart and its services were put back the way they were. But the background updater <a href="https://github.com/HuhDept/WinRust/issues/1569" target="_blank" rel="noopener">keeps running after you remove it</a>, with full system rights. It was still going three minutes later, and from the look of the code it would keep going until a restart. And because it's running, Windows won't delete its file, so 34 MB gets left behind.

The second one is in the disk map, which draws everything on your drive as boxes sized by how much space they take. It said the drive held 35.4 GB when Windows said 20.6. It turns out <a href="https://github.com/HuhDept/WinRust/issues/1570" target="_blank" rel="noopener">compressed files get counted at more than they use</a>. When Claude Code took a 2 GB test file and compressed it down to about 1 GB, its box on the map grew to 3.1 GB.

<img src="/blog-images/kicking-the-tires-on-winrust/media/disk-map-boxes.png" alt="Close-ups of the WinRust disk map side by side: before compression the wof-test box reads 2.0 GB, and after compression it reads 3.1 GB" style="width: 100%; height: auto; margin: 0 0 8px 0; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1);">
<p style="text-align: center; font-size: 0.85em; opacity: 0.75; margin: 0 0 24px 0; text-wrap: balance;"><em>The same file (wof-test) before and after compressing it. The file got smaller and its box got bigger.</em></p>

I reported both, with steps to reproduce them.

## Would I Run It?

I wouldn't put it on a PC I depend on yet. It's five weeks old, and it replaces the part of Windows you need when something goes wrong. The ARM version isn't even an official release at this point. What I ran came out of that automatic build.

But for a small virtual machine or an old PC that's short on memory, I can see the appeal, and it's fun to watch somebody take on a piece of Windows this big.

Would you let somebody replace your Windows desktop? Comments are open.
