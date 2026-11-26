# Pop!_OS vs openSUSE on System76 Darter Pro

> This article is a transcript of a video that you can watch by clicking the thumbnail below. Hence, certain statements may not make sense in this text form, and watching the video instead is recommended.

[![https://i.ytimg.com/vi/YVs8bxsLiKU/hq720.jpg](https://i.ytimg.com/vi/YVs8bxsLiKU/hq720.jpg)](https://youtu.be/YVs8bxsLiKU)

## Intro

In the last video, we took a detailed look at this [System76 Darter Pro](https://system76.com/laptops/darter-pro), and set it up with [Pop!\_OS](https://system76.com/pop). But, is that the only [Linux](https://www.linux.org) distribution that one should run on it? Let's try an experiment or two and find the answer by ourselves.

## Recap

Now of course, the Darter Pro works great with Pop!\_OS, but I've learned that one could also run [openSUSE](https://www.opensuse.org) on this machine just as good, and that happens to be my new favorite, so I say why not try it once to prove to ourselves that there isn't anything missing if we did run openSUSE on this thing.

## Choosing Between Leap and Tumbleweed

Now between [Leap](https://get.opensuse.org/leap) and [Tumbleweed](https://get.opensuse.org/tumbleweed), let's go with Tumbleweed again, partly because you'd rather have newer packages, and also because that's what I've used on a couple of machines recently and have never had any complaints with either of them. Also, I still think [GNOME shell](https://github.com/gnome/gnome-shell) is the closest to [Cosmic DE](https://system76.com/cosmic), so I think that should be perfect.

## Installing openSUSE Tumbleweed

Installing openSUSE is pretty straightforward as well as we know. Let's visit the website, choose Desktop OS, select Tumbleweed, and download an offline image for x64 architecture. A point to note here is that depending on the kind of image you download, you may have a slightly different experience, but almost the same result at the end.

Just like we did it for Pop!\_OS, I say let's choose all defaults for openSUSE as well, and we can worry about the rest after we have it installed.

After a few minutes, here we have the System76 Darter Pro running openSUSE without any issues. For some reason, and maybe due to my liking towards GNOME shell, everything including the trackpad gestures feel even smoother than with the Pop!\_OS right from the fresh installation. Literally everything worked right out of the box without any further tweak or setup needed.

Now I know System76 has made it such that so one can install Cosmic DE on distributions beyond Pop!\_OS, but we won't do that today.

## Filling in the Gaps for System76

Now, remember the system76 packages we saw in the last video? I learned that pretty much all of them exist here for openSUSE as well, as you can see from the website.

However, there's one more step to perform before you can access those, which is to install [Open Build Service](https://openbuildservice.org). Once done, they're right behind a single command.

Let us install a few of them that I think should help.

	opi system76

After installing system76-driver-common, system76-power, system76-firmware, and system76-scheduler, and a quick reboot, I do not see a difference as like I said, everything was working already anyway.

## My Thoughts

So then System76 hardware does infact work with other Linux distributions pretty well, or at least it does work with openSUSE, not that anyone said it wouldn't, but we just proved it for ourselves.. If I were to own one of these machines for long enough to be used, I'd definitely run openSUSE on it, obviously with no offense to Pop!\_OS or System76 there. However, as I mentioned in my last video, this machine is looking for a new home where it receives all the love it deserves, while I'm more than covered for my needs with my [ThinkPads](https://www.lenovo.com/us/en/c/laptops/thinkpad).
