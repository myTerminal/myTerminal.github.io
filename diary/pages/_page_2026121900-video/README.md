# I Tried a Toshiba Netbook in 2026

> This article is a transcript of a video that you can watch by clicking the thumbnail below. Hence, certain statements may not make sense in this text form, and watching the video instead is recommended.

[![https://i.ytimg.com/vi/JVcGmz1HQg8/hq720.jpg](https://i.ytimg.com/vi/JVcGmz1HQg8/hq720.jpg)](https://youtu.be/JVcGmz1HQg8)

## Intro

For a perfect travel notebook, my ThinkPad X1 Nano Gen 1 is the closest I could get, as we know that the X61s now rests as an unusable Windows laptop. OK, maybe not that unusable, at least inside the house. However, I've still been wishing to find something "just a little bit smaller" that would fit in a sling bag, if not my pockets, and I'm happy to report that I did finally find something. Let's take a look at the Toshiba NB505 closely and find out whether I can take it out with me to get some form of work done on the go.

## The Platform

When looking for a compact subnotebook, most of all you get in the search results are offerings from Dell, HP, ASUS, and maybe Acer, but I've decided to not spend my money on those brands for reasons beyond the scope of this video.

But, taking away those major brands, it only leaves you with obscure brands like Panasonic with their Toughbook series (which we've seen how hard it is to even boot Linux on), or Gateway (which is again owned by Acer), and maybe a few more here and there, so there is barely any other option left, until I'd go with something as crazy as a GPD Pocket, which I'm not sure if I'd spend my money on either.

However, during one of these tech hunts, I came across this Toshiba NB505 Netbook, that I found to be as small as it can get without getting unusable, old enough to be cheap, and borderline capable enough to run a modern Linux distribution too hopefully. Among the few models I saw, I picked this one up for a CPU that is one of the most capable from its generation (at least for its class) with support for up to 2GB RAM, and this attractive and grippy top cover. This one does have a huge limitation with its WSVGA screen that runs at only 1024x600 pixels, so it may not be able to run more than a single application window or terminal at a time side-by-side.

## Initial State and Early Impressions

I'm sure "NB" stands for Netbook. Now expecting a netbook from the last decade to be thin would be unreasonable and I've stopped comparing notebooks with the X1 Nano a long time ago anyway, but this thing is tiny, and pretty light. The power button has a unique design such that it can be pressed even when the lid is closed. There are plenty of ports on this netbook for its size, including even an SDCard slot here.

The keyboard is great, but the trackpad is awful, just as I expected. A Toshiba proprietary charger was also included in the sale, but the battery seems to be apparently long dead and it refused to charge even after being plugged in for a couple of hours.

On the software side, it came with Windows 7 Starter, and it does seem to struggle a bit but not really as much as I expected with the Intel Atom processor and a single Gigabyte of memory. And, it obviously had to include Norton antivirus that lies un-updated since forever. One of the things I like about this factory setup is the onscreen help popups that show up with the press of the Fn key.

Overall, I like what I'm seeing and that not only includes the size and weight, but also the bright colored lid with rubbery surface as I mentioned earlier. Thankfully, this unit is in an exceptionally great condition. It reminds me of my custom-built 2010 Dell Studio 1558 that I ordered with a Kyoto-Pearl design lid back in 2010. I'd say laptop designs like these are long lost. As much as I like the all-black designs of my ThinkPads and also the carbon-fiber weave on a couple of them, I love this color and it looks gorgeous in every environment and lighting conditions according to my experience. I removed a couple of stickers from underneath the machine to get a look as clean as possible.

## CPU Repaste

Accessing the internals on this machine is surprisingly easy as well, as most of your upgradeable items are right behind these two screws. I also love the grips on these two sliders for removing the battery. Once the battery is removed and the two screws are undone, which are captive, by the way, you can see the storage drive that is a spinning mechanical hard-drive, a single DDR2 SODIMM RAM slot that supports upto 2GB but this unit came with 1GB only, and a wireless card, if you're interested, and that's it. We'll take care of the stuff here soon, but first let's keep going deeper and attempt a CPU thermal repaste as I'm sure this machine needs one after all these years of sitting who knows where.

So the other screws are not captive, and I guess that's OK. And, after a lot of screws, it turns out that this plate comes off pretty easily. I realize I'm not covering this stripping down process in detail as there are dedicated videos on this if you'd like to watch one. And then the keyboard came off without much effort, unfortunately revealing a few screws underneath as well. At this point, I could almost understand the pattern, making this one very similar to one of the older ThinkPads where maybe the machine would open from the top and not from the underside. I guess let me take care of the rest with focus on getting things right instead of recording it, as like I mentioned, there already are [detailed teardown videos](https://www.youtube.com/watch?v=chXYRdQJPrA).

So, here we are after the CPU thermal repaste. Let's verify that the machine still works. And thankfully, it works.

## Pre-Upgrade Tests

Before we move on to the hardware upgrades, I'd like to try booting a few Linux distros to see how the machine behaves with the stock hardware, mostly to check how it behaves with a single Gigabyte RAM.
1. openSUSE doesn't boot at all and ends up on a screen that talks about a reboot
2. Bunsenlabs Carbon takes a long time to reach a blank screen with a blinking cursor and never recovers from there
3. Void Linux XFCE does take you to a login prompt, and even attempts to start a graphical session, eventually getting stuck at the same blank screen with a blinking cursor
4. How about Void Linux base? Well, this one seems to work, so it definitely has to do with the 1GB RAM, or at least I have some pointers for the final setup on this machine.

I guess let's proceed with the hardware upgrades.

## Hardware Upgrades

Now, in order to run anything on this machine today, we better remove as many bottlenecks as we can, and the most important one (as it is for literally any old machine) would be replacing the mechanical hard drive with a solid-state drive. Let's use this 240GB SATA-III SSD, which is slimmer than what the unit accepts, but that should be OK for now. For the RAM, I had already sold all the higher capacity DDR2 SODIMM modules so I had to order this 2GB module to max out the memory.

For the dead battery, there aren't many options if you see online, and an aftermarket battery (as we know) would die soon anyway, so I purchased this donor machine with several working parts.

The exterior is pretty beaten up and broken as you can see, very dirty and sticky too, but it does boot to BIOS. It came with a charger, and of course, a working battery, and even a CMOS cell that I can use to prevent the error at boot.

I learned that Toshiba did not lock you down with a whitelisted set of wireless cards, so this module could be updated, but then I also learned that the chipset is a more significant bottleneck that would not let the machine utilize a better wireless card either. I may revisit it in the future.

And, that's all that I'd say we can do for this machine, so let's talk about the software side now.

## My Expectations

If you ask me about my expectations from this machine, I'd say I do not have a lot, to be honest. Maybe at max an application or two running at a time, ones that would let me type in and edit some text, and maybe a web browser tab or two at max. We'll see how that goes when we reach there.

By the way, I remember a time when my dad's Compaq Presario with 2GB memory felt like an overkill, though thanks to Windows Vista, it was pretty well utilized. Today, the least I've used in a machine in the last few years is 8GB, with 16GB being my preference, sometimes going up to 32GB or as high as 64GB. With 2GB only, it would be pretty limiting, but I guess there's only one way to find out.

Speaking of which, let us try booting the Void Linux XFCE Live ISO once again to see if the RAM upgrade did change anything. OK, so that didn't change anything, but I still have hope with i3wm.

## Ideal Setup

As we need to keep as much memory available for applications, I say the ideal setup on this machine would need to be even leaner than what I've run on some of my weakest ThinkPads, with minimum number of background services, and definitely X11 without a compositor for a graphical session.

With the terrible trackpad and the lack of a TrackPoint, I'd rather have a purely keyboard-driven interface to prevent as much resistance with cursor movement as possible during use.

Speaking of a memory-efficient setup, I could have gone with Alpine Linux or even Void with MUSL, but I think I'd rather stay with Void with GLIBC as it is much leaner than most other options there are, and yet very familiar to me with no need for getting up-to-speed with another software tool while I try to work with this weak hardware.

## Setup with Void Linux

Using an Ethernet cable, and booting with the Void base image that starts at the TTY, we can proceed with the installation. With only two Gigabytes of memory, I can finally set the SWAP to be 1.5 times as much as the RAM, which is something that has been lost with modern machines that make the SWAP appear like a waste of storage space with their massive memory capacities.

And yes, I still do not use ZRAM yet, so it needs to be a physical volume on the storage drive. Let me skip the process for installing Void Linux and configuring packages.

## The Final Product

So, after my slowest notebook onboarding yet, this is the final product.

As a matter of fact, the setup was so slow, that I had to plugin the SSD into my ThinkPad X1 Extreme and run Syncthing on it to get all the initial data.

I did also obviously need to set a display scaling, and I needed to explicitly unmute audio devices on startup or else both: the speakers and the microphone were muted.

## Comparison with a ThinkPad

So the only obvious comparison would be with the ThinkPad X61s, which by the numbers, has a much better hardware with its Intel Core 2 Duo processor, 8GB RAM and don't even mention, the ThinkPad classic keyboard with a TrackPoint, and a ThinkLight.

By the way, I wouldn't have imagined a comparison with another machine would turn out to be in favor of the ThinkPad X61s. Alas its Intel GMA X3100 that makes it unusable with a graphical environment along with a compositor, which according to my reading, wouldn't be an issue with the much weaker Toshiba, more so as I decided to not run a modern compositor or Wayland stack here. Thankfully, that goes inline with my experience as well, but the number of bottlenecks on this machine are just too many to even imagine it as a companion for a commute or a trip where you'd need more than a couple of applications running at once and/or you need to have sufficient information on the screen at once without scrolling.

Let me use it for a few days, and get back with the results.

## My Experience

So, here I am with the results. In general, the NB505 is painstakingly slow. As light as my software setup is, even starting a graphical session takes several seconds, so I may start using the TTY more now. I may explore even lighter web browsers at some point because let's be honest, living without a graphical web browser is getting more difficult by the day. I learned it wasn't as much about the low memory, as much as it is about the slow CPU and there's nothing else you could upgrade to improve it.

Also, for some reason, running swaywm didn't slow it down much, even with the display scaling. As a matter of fact, I also ran Niri on it, and it works just fine, or may I say, at times faster than i3wm. By the way, I've adopted Niri as my default graphical computing environment, and I plan to cover the details in a video soon.

Taking it outside is fun, as not only is this netbook small and relatively light, but also easy on the hands to hold with this design that has curves and tapers at just the right spots. The stock battery from the donor machine works for longer than I'd have expected, though I wish the screen could have been a little less reflective. Also, as even the frame around the screen is just as reflective, it often feels like the screen is running in crop mode.

Working on it indoors though, the only thing that feels lacking is a backlit keyboard as there is literally no illumination, more so for a keyboard layout that I'm not as familiar with. Having said that, when I'm at home, would I not rather use something with a bigger screen, better processing power, and most importantly, a TrackPoint?

## Conclusion

The concept of a handmade cyberdeck has gained a lot of traction recently, but is something I could never get to. I mean, almost anyone can buy an off-the-shelf screen and keyboard from AliExpress, and place them along with a Pi and a power bank inside a repurposed storage box, but even with an Electronics Engineering degree, I haven't been able to gather enough courage and will-power to build something small enough to be worth the effort and yet usable to be called a CyberDeck when we already have cellphones that are much more capable and practical right out of the box. However, with the size of the Toshiba NB505, maybe this is the cyberdeck I've been looking to build myself?
