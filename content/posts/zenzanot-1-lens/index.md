---
title: "Project ZenzaNOT (1/3):  Making multi-element art-bokeh lenses for Bronica from surplus $5 glass elements"
description: I built three swirly / tie-dye lenses for the Bronica S2, with 3d printed native-mounting housings
date: 2026-11-01
image: housing/IMG_2742 Medium mounted 45.jpeg
captions: true
tags:
  - photography
  - film
  - Bronica
  - lenses
  - AI
---


This post covers the art-bokeh multi-element lenses I designed and built for the Bronica S2.  [Part 2](/posts/zenzanot-2-housing/) covers the 3d printed lens housing, the new SCAD language I built to engineer it ([SCADwright](https://github.com/brianssparetime/SCADwright)), and some bonus stuff I built along the way;  [Part 3](/posts/zenzanot-3-swirl/) covers what I've learned about producing swirl in optical designs.

```gallery The ZenzaNOT lenses
![Mounted, from 45 degrees (sorry I suck at painting!)](housing/IMG_2742 Medium mounted 45.jpeg)
![Mounted straight on](housing/IMG_2741 Medium mounted straight on.jpeg)
![v15a top left, v13f top right, v16d bottom  (with stop discs, aperture slot cover and mounting rings)](housing/IMG_2834 v15a top, v13f center, v16d bottom.jpeg)
![v16d left, v15a top right, v13f bottom right](housing/IMG_2838 v16d left, v13f center, v15a right.jpeg)
```


## Project goals

I wanted to build an art-bokeh lens for the Bronica S2 system, using only [SurplusShed](https://www.surplusshed.com/search_lenses.php) $5-7 elements, based only measurements I get from them and what I can measure with a calipers.

I wanted the lens to have about a 100mm focal length, and achieve a fast aperture around f2.8.

This is my second attempt; you can see [my original go here](/posts/my-first-attempt-at-designing-and-building-a-lens-from-scratch/), which was kinda crap.

This time, I wanted to significantly improve both the optics (correct focusing behavior, swirls, center sharp, not limited to 2 group optical plans), and the housing design (native mount, easily changeable aperture, more precise spacing, dimensions driven by optical design).

Color considerations, I decided early on, were beyond the scope of this project: designing for swirl and center sharpness was hard enough.  I went to no particular effort to control or correct for chromatic aberration.  I was aware that using an achromat element would help with this, but that choice was primarily motivated by other factors.


## Disclaimer

This is NOT a good way to make a lens.  I'm using 1930s optical formulas, and ignoring pretty much all modern ray-tracing abilities.  There are real, impassable limits to what can be modeled with this approach, leaving more to guesswork and trial/error than I would like.

Given those issues, why would anyone in their right mind do it?  Ray tracing requires reasonably precise measurements of the radius of curvature of each element face, and that in turn requires special equipment.

In retrospect, it would have been easier to build a radius measuring tool of my own and just write a ray tracer.  If I do a version 3 of this project, that will be my direction.

I have also taken little care to clean up the code on the optics side (though I've taken much more care on the housing, which I may reuse in the future).  I realized pretty early on that this optics code has no future for me beyond the culmination of this project, and so my interest in making it beautiful was minimal.  It's good enough for my purposes here.

For AI discussion and related disclaimers, see the process section below the evaluation of the lenses.

### Why Bronica S2?

For starters, I have one and I quite like it.

Relative to other medium format systems, Bronica lenses are quite simple.  The helicoid and shutter are both part of the camera, so mechanically the lens only needs to change aperture.

The one challenge of the Bronica S2 system is the longer flange distance - this requires either recessing the lens elements into the camera itself (the approach taken by many system lenses), and/or optically designing in favor of a longer back focal distance.

Compared to 35mm, everything is bigger on medium format, which is good for making things.  If my 3d printing and design comes with some fixed amount of error, that error is going to be a smaller percentage of the total as the format grows.  Cramped spaces also introduce their own challenges to design.

Finally, with these kinds of art lenses, the slower pace of the medium format process is a better fit for me.  I like to make sure I've fully explored the composition, and especially the way the background, angle, and lighting cause the bokeh to change.



## The results of 8 months, 16 generations, and a search space of more than half a million designs

### The first 12 generations of design

At the start, I was rapidly evolving the design requirements and the optical calculations in parallel with the physical housing in a sort of feedback loop.  Many of these earlier designs were not buildable for various reasons; with others, I came to new insights for better designs before I started thinking about building.

For more on the process, AI, and source code, see the process/AI section below.  I did use AI to write a lot of the code that generated potential designs and tested them against my calculations.  I used AI to build out a CAD framework I started pre-AI, and I used AI to build the housing leveraging that framework.

But the optical understanding behind that was mine, and the writing sure as fuck is.  Everything AI was involved with required a LOT of iteration over months to get it right.  From a blank prompt without a lot of tooling, Claude is as good at optical engineering as I was a year ago, which is to say incapable of producing a working design.




### The ZenzaNOT Briotar 101mm f/2.9 (design version 13f)

This lens from the 13th generation is a 101mm f/2.9 retrofocal design, with four elements in three groups.

This design is technically a failure (relative to my stated goals), but the best kind of failure: one that unlocked more knowledge and left me something usable as a byproduct.

I'll talk more about swirl vs tie-dye in Part 3, but in summary, swirl is created by bokeh being deformed tangentially to a radius from the center of the image, and tie-dye is the reverse - when the bokeh are predominantly smeared radially, creating the sense that the center is rushing inwards or outwards.

This lens is a tie-dye design, though that wasn't necessarily my intention.  The [Helios-44 with its front element reversed is also a tie-dye lens](https://www.flickr.com/photos/brianssparetime/albums/72177720310167965/) (at least when close-focusing against a distant set of point lights).

Retrofocal means that the optical design pushes the back focal distance out, accommodating the larger flange distance of the S2.  That said, one element does sit recessed, and the lens housing is capable of recessing elements more deeply, if I change up the design (more on this in the next part).

The elements consist of a negative meniscus singlet in front, a cemented achromat in the middle, and a positive plano-convex singlet at the rear.  The stop sits behind the middle element to promote swirl even when moderately stopped down.

This basic plan (N-A-P) was used in some projector optics in the 60s and 70s, I discovered after researching whether my design had any historical application.  It was economical: far from a flat field in the corners, but good enough around f/4 for small (mostly 8mm and 16mm, from what I can tell) and cheap projector lenses.

Although this was meant to be a swirly art lens, I wanted a sharp center.  This requires a balance between the front negative and the rear positive such that their softness cancels only in the middle of the frame.  The corners need to keep a curved focus plane to be out of focus and properly distorted.

This design represents the best set of trade-offs I could find between speed, edge distortion, and center sharpness.  Improving any one of those would degrade the other two past what I want.  For example, speed in this design is limited by the middle achromat.  Replacing that with the next biggest diameter one in my element inventory would either cost me center sharpness, or distortion, neither of which I really want to sacrifice.

The housing halves snaps together after the elements are inserted, and the ring containing the bayonet grooves for the mount lugs snaps on the back as an extra safety measure.   The aperture is a simple waterhouse stop, changeable via a slot in the housing, and the slot has a snap-fit cover to keep stray light out (replacing an electrical tape + gaff tape strip in the prototypes).  But more about this in its own post.

#### Evaluation

```gallery v13f photos
![](v13f_img/pos_DSC07693 Medium.jpeg)
![](v13f_img/pos_DSC07696 Medium.jpeg)
![](v13f_img/pos_DSC07721 Medium.jpeg)
![](v13f_img/pos_DSC07670 Medium.jpeg)
![](v13f_img/pos_DSC07678 Medium.jpeg)
![](v13f_img/pos_DSC07682 Medium.jpeg)
![](v13f_img/pos_DSC07685 Medium.jpeg)
![](v13f_img/pos_DSC07687 Medium.jpeg)
![](v13f_img/pos_DSC07676 Medium.jpeg)
```

The lens works:

- I roughly hit my speed and focal length goals
- focus is acceptably sharp in the center wide open, and good from f4 on
- stopped down to f11, center sharpness overall is good, although the edges still show blur from field curvature
- the lens housing prevents elements from being decentered or off-angle
- changing aperture doesn't require full disassembly

However, I did not understand the tradeoffs in design between swirl and tie-dye yet at this point.  Instead of swirling, this lens tie-dyes aggressively outside its sharp center.  This tie-dye is strong through f5.6, and diminishes towards f11.

I kind of like the tie-dye distortion as much as swirl.  Getting the combination of that with a really sharp center area opens up some interesting artistic directions.

Despite me not really caring at all about color issues in the design process, this lens does reasonably well - I didn't see any of the horrendous chromatic aberration I was worried about.

While my sample images aren't great works of art, they do demonstrate the basic performance of the lens reasonably well.

```gallery Aperture test on v13f
![Aperture test, wide open](v13f_img/Ap test 000166020001 wide open Medium.jpeg)
![Aperture test, f/4](v13f_img/Ap test 000166020002 f4 Medium.jpeg)
![Aperture test, f/5.6](v13f_img/Ap test 000166020003 f5.6 Medium.jpeg)
![Aperture test, f/8](v13f_img/Ap test 000166020004 f8 Medium.jpeg)
![Aperture test, f/11](v13f_img/Ap test 000166020005 f11 Medium.jpeg)
```


### The ZenzaNOT Briotar 90mm f/3.1 (design version 15a)

The unexpected tie-dye meant the model needed more sophistication, specifically around coma.  The single negative element in front of the 13f gave me the astigmatism I wanted, but a strong negative singlet is also where most of a simple lens's coma comes from, and coma can overpower astigmatism to smear the corners radially, I learned.

My fix was to get rid of the singlets, and use three cemented achromats instead: a negative one in front, two positive ones behind it, with the stop between the two positives.  A cemented achromat has almost no spherical aberration, so it should have almost no coma either.  Theoretically, the center should come out sharp by default rather than by the balancing act the 13f needed. v15a shares no elements with the 13f.

The plan is closer to a classic Petzval than to the 13f's retrofocal layout.  It still clears the mirror, with the rear element recessed about 17mm into the camera's throat.

Based on the model, it would flip the swirl type, but otherwise keep the similar specs in 13f in the field curvature, sharp center size, and swirl depth.  It came out at 90mm and f/3.1, with max aperture limited by the small middle achromat.

#### Evaluation

It swirls.  Mostly, kinda.

```gallery v15a photos
![](v15a_img/000359490011.jpeg)
![](v15a_img/000359490012.jpeg)
![Close focused](v15a_img/pos_DSC07734 close focused.JPG)
![Focused on the tree](v15a_img/pos_DSC07733 focused on the tree.JPG)
![](v15a_img/pos_DSC07724.JPG)
![](v15a_img/000359490010.jpeg)
```

The photos show three distinct zones instead of the two I was expecting.  The center is sharp, then there's a ring where the background smears into arcs around the center (swirl, finally!), and then further out the smear flips back to radial making the corners tie-dye. 

The first test lens of this design also focused about 14mm past where the math said it would, so I had to shift the whole optical core toward the film to reach infinity.  That dragged the stop slot into the mount ring and forced the stop a few mm deeper than planned.  The model is just not good enough to get infinity right without measuring a test print, adjusting the design formula, and reprinting.

Color should be better than the 13f with three achromats, but I didn't care enough to test it carefully.

```gallery v15a aperture test
![Wide open](v15a_img/pos_DSC07731 wide open.JPG)
![f/4](v15a_img/pos_DSC07730 f4.JPG)
![f/5.6](v15a_img/pos_DSC07729 f5.6.JPG)
![f/8](v15a_img/pos_DSC07728 f8.JPG)
![f/11](v15a_img/pos_DSC07727 f11.JPG)
```


### The ZenzaNOT Briotar 98mm f/3.2 (design version 16d)

In this one, I wanted something like the last one but with the swirl ring pushed outward.  Same plan (negative achromat, two positive achromats, stop between the positives).  The front element is common with the previous design, and the middle element is the achromat from the 13f.  Only the rear element is new.

To push the crossover between swirl ring and tie-dye further outward, I tried both a longer focal length, and stronger astigmatism (the stop sits much deeper behind the middle element, and the spacings are wider).  

The cost was a physically longer lens (95mm front to back, vs 72mm for the 15a) and heavier predicted corner darkening, which I accepted because the earlier lenses hadn't shown the vignette the model predicted, and I kinda like some vignette.

The test print lens again focused long, this time by about 17mm.  I had to shift the core up by 26mm, because anything in between would have put the stop slot inside the mount ring.  This meant the stop had to be pretty far from its ideal location in order to clear the mount ring.

#### Evaluation

The swirl ring moved outward, but not all the way.  Wide open and focused close, the swirl band reaches about three quarters of the way from the center to the edge of the frame, and the corners past it are still radial.

Interestingly, stopping down to f4 or 5.6 pulled the swirl ring inward instead of cleaning it up, leaving more of the frame as tie-dye.  And, the ring only really shows up when focused close; focused on a subject at normal distance, you just get radial smear from mid-frame outward.

On the other hand, the vignette the revised math predicted did show up this time.

Center sharpness looks a bit softer than the 15a, though I haven't measured it.  The longer focal length and the deeper astigmatism would both explain it.

```gallery v16d photos
![Wide open, focused past infinity](v16d_img/pos_DSC07859 wide open, focused past infinity.JPG)
![](v16d_img/000469670007.jpeg)
![](v16d_img/000469700008.jpeg)
![](v16d_img/pos_DSC07849.JPG)
![f/5.6](v16d_img/pos_DSC07842 f5.6.JPG)
![Close focused, wide open](v16d_img/pos_DSC07839 close focused, wide open.JPG)
![Focused on the tree, wide open](v16d_img/pos_DSC07838 focused on tree, wide open.JPG)
![Close focused at f/5.6](v16d_img/pos_DSC07841 close focused at f56.JPG)
![Focused on the tree at f/5.6](v16d_img/pos_DSC07840 focused on tree at f5.6.JPG)
![](v16d_img/000469670001.jpeg)
![](v16d_img/000469670002.jpeg)
![](v16d_img/000469670003.jpeg)
![](v16d_img/000469670006.jpeg)
![](v16d_img/pos_DSC07847.JPG)
![The same frame cropped to 35mm](v16d_img/v16d_ff_crop.png)
```

On a 35mm body (see last image above), this lens would actually be decently swrily, along the lines of a Helios, though it would be comically oversized.


If I were going to keep going, the next step would be to try reducing the edge astigmatism rather than outrunning it.  

But to make any real progress, I really just need to embrace the last 100 years of optical design, build a laser-based lens element curvature measuring apparatus, and do some ray tracing.


## Design Process {#design-process}

On [my first attempt](/posts/my-first-attempt-at-designing-and-building-a-lens-from-scratch/), I did all the design in Google Sheets using simple lens equations and some occasional consulting with AI.  I came up with a basic two element design, and tried to buy elements that approximately fit.

In contrast to my v1 attempt, I decided to treat the design as an **optimization problem over the lens elements I have, against an evolving specification describing my desired lens characteristics.**

First, I wrote clear design requirements, grouped by priority and reasonably quantitative.  Physical geometric limitations of the mount, recessed elements, and minimum element spacing were hard requirements.  After that, the rough goals of 100mm focal length and 2.8 aperture.  Finally the description of swirl.  All else equal, designs that are less sensitive to spacing errors in lens positioning are better.  All else equal, compact lenses are better.

Then, using Claude (mostly in spring 2026, when Opus 4.6-4.8 was the flagship), I built the rest of the foundations:

- a database of the lens elements I have, and a database of potential designs (referencing the elements, but adding positions and the stop).
- an evaluator tool that holds my optical equations and estimates the properties of a given design
- a sweep tool that would plug in different designs to the evaluate tool
- a tool to let claude search surplus shed's lens finder, useful for discovering new elements
- documents for key design insights, and for cataloging generations of designs

Over the course of a few months, I iterated on improving the optical design, learning more about what makes swirl, buying more elements to unlock new designs, refining my understanding of the S2 geometry to make my design requirements stricter and more realistic, building and adding features to SCADwright, and improving the optical tooling to keep track with the rest.

I don't want to trivialize the importance of iteration - easily 95% of the work has been in months of gradual iteration, on top of a simple but clear initial foundation that took only a day or two.  Every advancement in any area unlocks possibilities in the others, and it takes a while to explore the space.

Each generation included a half dozen or more variations, trading off between adherence to focal length, aperture, swirl, flatness in the center, and overall size.  Seeing concrete options really helped me figure out what I prioritize, and to make the design reqs reflect that better for the next generation.

Spacing sensitivity, or the extent to which errors in the spacing between elements affect the optical properties, turned out to be a key insight.  Calculating the spacing sensitivity as part of the evaluation tool allowed me to include it as a low priority design goal, so my design would be minimally disrupted by any manufacturing deviations in the physical housing.

Challenges with the housing meant I had a lot of time to work on the optics;  physical testing only began around generations 12-13.

I added a few additional tools during that process:

- a comparison tool for looking at two designs side by side
- a spacing diagram tool to help with the lens housing
- an export tool for turning lens designs into json for the lens housing
- an optical plan diagram generator
- a helper tool for Claude to more easily search SurplusShed's inventory by focal length and diameter

![The v16d optical plan, drawn by the diagram generator: negative achromat, positive achromat, stop, positive achromat](v16d.svg)

After 16 generations, with the last one covering a search space of more than half a million possible designs, I have found my finalists, and decided to stop this insanity.



## AI insights

AI is very good at building tools, and running optimizations when given good tools and clear metrics for success.  

AI is decent at best, and most often poor, at optical engineering past the simple level.  But it's much better at doing research and writing python that encapsulates equations.

My hope was to leverage the strengths of AI by building the tools I needed to let the design fall out of them, and in this I think I was largely successful.

I don't want to give the impression that this was either painless, or magical and straight forward.  
 
It was none of those.  
 
More times than I can count, Claude confidently told me things that were straight up false, or got lazy and didn't actually do math.  Most of the key insights came not from Claude, but from me poking holes in Claude's reasoning, pointing out contradictions, and constantly asking for confirmation against web research. 

Vigorous and rigorous cross-examination is the best, and really only, way to be productive.  If you can bully your AI into flip flopping more than 2-3 times, you need to think harder, back up, and find some way to better ground the discussion in reality.

For example,  I pursued the idea of an image simulator for previewing swirl effects for some time, before realizing it was just an elaborate Potemkin village that Claude built for me.  Realistic simulation is just not pragmatic without surface radius measurements and ray tracing.  But walking down this path was a good lesson in exactly how far I could push this design process.

I am sure that at least some of the tools have bits that are bullshit.  For example, through many early generations, my swirl metric was somewhat bullshit - it roughly mapped to what I want, but ignored some potential contributing factors, while including "tie-dye" effects (where the bokeh smudge radially outwards rather than tangentially around the center).
 
But I've been pushing and testing on this for months, and the proof is in the pudding: my lens works well enough, given the severe constraints imposed on its design.


##  Github

I don't think these are footsteps worth following, but in the interests of transparency, [here's my design project folder](https://github.com/brianssparetime/bronica_lens_design).

[I have a separate repo for the 3d printed lens housing](https://github.com/brianssparetime/bronica-lens-housing), which is much more useful.

##  Lens Design Resources:

- [LensRentalBlog](https://www.lensrentals.com/blog/2011/08/lens-geneology-part-1) great for learning about basic designs without a ton of math (singlet, doublet, triplet, tessar, tele/retro, double gauss)
- [PencilOfRays](https://www.pencilofrays.com/lens-design-forms/) - this was interesting, but too advanced for me.  I didn't know a lot of the attributes of my budget lenses which I needed to fill out the spreadsheet
- formulas for lens combination and bfd [here](https://jackwestin.com/resources/mcat-content/geometrical-optics/combination-of-lenses) and [here](https://physics.stackexchange.com/questions/800901/geometric-optics-multiple-lens-focal-length-calculation)
- [Optical aberrations explained](https://www.eckop.com/resources/optics/aberrations/)
- [lensmaker's equation on wikipedia](https://en.wikipedia.org/wiki/Lens#Lensmaker%27s_equation)
- [M57 adapters for Bronica from RAF camera](https://rafcamera.com/searchanise/result?q=bronica%20m57)
