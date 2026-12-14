# Emacs as My Portable User Space Across Operating Platforms ft super-emacs (EmacsConf 2026)

> This article is a transcript of a video that you can watch by clicking the thumbnail below. Hence, certain statements may not make sense in this text form, and watching the video instead is recommended.

[![https://i.ytimg.com/vi/_NWPXyO9rEQ/hq720.jpg](https://i.ytimg.com/vi/_NWPXyO9rEQ/hq720.jpg)](https://youtu.be/_NWPXyO9rEQ)

## Background

I was recently given the opportunity to present at [**EmacsConf 2026**](https://emacsconf.org/2026), which I'm really grateful for. I took the liberty of re-posting [my talk](https://emacsconf.org/2026/talks/portable) here for better reach.

The recording is shared under the [**Creative Commons Attribution-ShareAlike 4.0**](https://creativecommons.org/licenses/by-sa/4.0/deed.en) license, and my video is licensed the same way. If you'd like to use or remix this content, that license makes it easy. You just give credit and share under the same terms.

## Me

Hello! I’m **Mohammed Ismail Ansari** (aka [myTerminal](https://myterminal.me)). I'm an Electronics Engineer by education, an Automobile Engineer by aspiration, and a Software Engineer by profession for the past 17 years. I love learning and talking about productivity, lists, and all kinds of tools. Today, I'll talk about how [Emacs](https://www.gnu.org/software/emacs) has been my portable user space across operating systems over the last decade and more.

## Summary

I will talk in brief about my journey and experience with each of the three major operating systems I've used Emacs on, eventually leading to my re-usable Emacs configuration that I call [super-emacs](https://github.com/myTerminal/super-emacs).

## Operating Platforms

I used to believe that all software was available for only one operating system and that is because long time ago at a desk far, far away from where I'm sitting now, *.exe* files was all I knew about.

### Windows

So back when [Windows](https://www.microsoft.com/en-us/windows) was the only means to use a computer at my school, college, work, and home, I didn't imagine one could use Emacs on Windows as well when I heard about it for the first time. But thanks to a friend for lighting the fire by splitting windows on his work machine during that enlightening afternoon just before I was leaving for the day, it did, for the most part reduce my dependency on [Visual Studio](https://visualstudio.microsoft.com), eventually replacing it altogether a few years later. I synced my configuration across my machines at home and work through a [GitHub](https://github.com/myTerminal/super-emacs) repo that I called "[EmacsConfiguration](https://github.com/myTerminal/dotfiles/commit/b3ba16ec258b0f18f8aa05167f5081dc5b2f5d6b)", totally unaware that it would one day become my [dotfiles](https://github.com/myTerminal/dotfiles) in some form.

I hoarded packages left and right, including the ones I didn't need, lost my work emails due to wrong configuration with mew.el in an attempt to replace Microsoft Outlook, teamed up with the same friend of mine to demo the power of Emacs macros across teams in hopes to get more people to discover and use it. I started publishing my own, arguably lesser useful packages, and then switched over to [Marmalade Repo](https://marmalade-repo.org) to get around the review process with [MELPA](https://melpa.org). I did even create my own color theme to make Emacs appear more like I wanted to, and used it with [*theme-looper*](https://github.com/myTerminal/theme-looper), which is almost my most useful Emacs package till date, but also one that I do not use myself anymore.

### Linux

My switch to [Linux](https://www.linux.org) made me realize that the git repo EmacsConfiguration was actually a dotfiles and would later hold much more including my workstation setup scripts for multiple operating systems at once and also several utility scripts. My [tiling window manager](https://en.wikipedia.org/wiki/Tiling_window_manager) setup had perfect parity with Emacs and everything felt like a single system inside out. Needless to say, there was no more confusion about the home directory as it was the case in Windows and there was no more a need for add-ons like [Cygwin](https://www.cygwin.com) to emulate a usable shell.

Hoarding of packages didn't stop, and after adopting heavier packages like helm, I even had to implement my own lazy-load system of packages that would improve startup times, as I never used Emacs server and every single Emacs launch was a standalone instance.

*theme-looper* now received more love from not only myself but also several other strangers on the web, in form of code fixes, suggestions, and new features. Needless to say, being able to give back to the community no matter in how small of a capacity, was pretty fulfilling.

### macOS

I've also had a chance to experience Emacs with [macOS](https://www.apple.com/os/macos) at work, and even on my personal setup for four years a while ago. GNU Emacs was still my tool of choice there, however, I learned that there were many more ways to get Emacs on macOS than I had seen on the other two platforms.

It was during that time when I made Emacs my daily-driver, and made significant improvements to my configuration. I wrote my custom add-on to [projectile-mode](https://github.com/bbatsov/projectile) in order to work with projects more in the way it suited my workflow. These additions weren't approved by the package maintainer, so I supplemented it in an independent repo of my own, which by the way I still use till this date. I discovered [telephone-line](https://github.com/dbordak/telephone-line) as a great alternative to the other modeline extensions, adopted [perspective.el](https://github.com/nex3/perspective-el) for being able to work with persistent workspaces, and helped bridge a few gaps by submitting merge requests to package maintainers for the ones I was using.

## How Emacs Influenced My Toolset

During all these years, Emacs didn't only help me as a user, but also influenced the other tools in my toolset. Firstly, I liked the idea of being able to find the same tool across operating systems, and then more importantly, being able to work on the data without locking myself with a tool.

Slowly, I turned most of my data into plain text, and that means if I'm looking for a tool for a new use-case, I'd expect to be able to read/edit the data from within Emacs. Add to it my carefully architected [Syncthing](https://syncthing.net) network consisting of about fifteen nodes, whether it is a [Logseq](https://logseq.com) graph or an [Obsidian](https://obsidian.md) vault, as far as the data is available to me, I can still work with it in arguably the most efficient way.

## Sharing My Configs

Just like my dotfiles, I've always been proud of my Emacs configuration, which is why sharing it has been a focus for me. I've been through numerous approaches for both: maintaining and sharing them over the past fourteen years.

After turning EmacsConfiguration git repo into dotfiles to hold much more than Emacs config files, I extracted it back into a git repo of its own to have a better separation of concerns. Fast forwarding a few approaches brings us to the next major topic I wanted to cover today, which is super-emacs.

## super-emacs

I have been maintaining super-emacs since almost twelve years, and I wanted it to be a better starting configuration for someone who didn't have the time or motivation on building one for themselves. It has evolved quite a lot from what it used to be earlier, but the idea behind it is still the same.

### Basics

I've made an attempt to keep super-emacs as minimal as possible with only about fifty external packages, while also providing a reasonable amount of customization over out-of-the-box configuration. I've also tried to keep it as generic as possible with the least amount of subjective elements from myself.

It has a minimal interface with almost all visual elements hidden except for the window, modeline and mini-buffer. My own [*overcast-theme*](https://emacsthemes.com/themes/overcast) makes certain elements like the active window stand out better.

It comes with dual configuration for text and graphical based sessions with special effort made to maintain them separately. It features easier buffer and window navigation and management, quick toggles and more, all nested within a set of four keybindings to avoid collisions with otherwise popular keybindings.

The telephone-line helps make the modeline more informative and visually pleasing without much performance overhead. There are numerous tweaks for a better programming experience with several included language modes, an lsp server, and more, and an overall enjoyable text-editing experience with support for multiple named workspaces that can be persisted between sessions.

### Setting Up

Using super-emacs isn't very different than using your own Emacs configuration, though I've tried my hand at a script that would attempt to take care of the setup for you while also attempting to install a few external dependencies using [*crater*](https://github.com/crater-space), which is my own meta package manager I created for use-cases like these.

### How I use it Differently

A few years ago, in order to make sure I didn't abandon super-emacs, instead of maintaining it separately from my personal Emacs configuration, I decided to switch to using super-emacs myself. However, as I've experimented with a few other minimal starter packages earlier, the way I consume super-emacs is a little different. I just have to place another configuration in this directory that is hosted in my dotfiles, and on startup, it would prompt me for the config to load instead. As super-emacs is the only one over there at the moment, it bypasses the prompt as if there isn't any.

### A Few Recent Major Changes

There have been several recent major improvements that I'd specifically like to mention:

1. To start with a not so recent one, I had to come up with a custom package installation strategy with [quelpa](https://github.com/quelpa/quelpa) conditionally selecting the appropriate source. This helps me choose between stable and bleeding edge package versions.
2. Integration with your favorite LLMs is achieved with [ellama](https://github.com/s-kostyaev/ellama), plus a custom wrapper that brings your model closer to your buffer (or mini-buffer).
3. There's also a splash screen that shows some info about the session and the host system, and also contains a few shortcuts to resume back from where you left in an earlier session.

### Extending super-emacs

I've been approached by a few individuals asking for recommended ways one can customize super-emacs for themselves, and the following are the two means I've implemented that one can use until I come up with something better:

1. Apart from the config files for basic and standard modes, I have dedicated a variables file that lets you tweaks a few surface-level elements of super-emacs.
2. Apart from that, the config files for the two modes are loaded in a numerical order, so you're free to get creative with adding more files in a way that doesn't change the order of the files that are already included.

How you would maintain your customization while also being in sync with the upstream is still a minor challenge.

### Contributions from Others

super-emacs couldn't have been what it is without feedback and suggestions from a few friends over the internet. I realize I could've done a better job at making more of those happen, but at least with the fixes and improvements that could make it through, I couldn't have been more appreciative to these individuals.

## Future of super-emacs

From the future standpoint, super-emacs will continue to remain my personal Emacs configuration that runs on all my machines, but beyond that, I'm open to your ideas. With the impressive starter packs that I came across back when I started my journey with Emacs, and with my limited knowledge of Emacs Lisp, I did not intend to compete with any of those. Having said that, even if I succeed in helping a few people with it, it would mean the world to me.

Honestly, I haven't been following Emacs much these days, as much as I used to earlier, but I do hope to get back to making super-emacs even better someday as soon as my hyperactive mind lets me be free from a hundred other things it keeps throwing at me.

## Acknowledgements

Before I close, I'd like to mention a couple of people who have been truly instrumental in my experience with Emacs, without whom I wouldn't have been sharing super-emacs with you today:

* [Sacha Chua](https://sachachua.com) has been one of the few friendly faces from whom I got to learn a lot, especially during my early days with Emacs
* [Ryan D'Souza](https://ryandsouza.in), my friend and mentor was the one to spark my interest in Emacs by merely splitting buffers
* and then there are many others whom I couldn't mention here, and if you are one of those, thank you!
