---
title: Jack's Excavator
description: A sandbox-style digger in pine and dark walnut
date: 2026-12-22
image: final-photos/IMG_3201.jpeg
tags:
  - wood-working
  - 3d-printing

---


```gallery The Final Product
![The finished excavator](final-photos/IMG_3201.jpeg)
![rear view with red reflector in the back](final-photos/IMG_3202.jpeg)
![scoop close up](final-photos/IMG_3203.jpeg)
![levers close up](final-photos/IMG_3204.jpeg)
![levers vertical view](final-photos/IMG_3205.jpeg)
```


I never had one of these as a kid, but they were quite popular in the 80s and I recall using one at a friend's house.  I had the idea to build one for Jack.

```gallery Inspiration
![](inspo/red2.jpg)
![](inspo/Untitled 24.jpg)
![](inspo/Big+Dig+Metal-130703145-133680518.jpeg)
```

Projects almost always start as musings in my notebook, where I try to mostly work out the main problems of a design.  Here, on the first page, I'm working out how many degrees of movement we should have (does the scoop move, or just the two arms?).  I'm also thinking of ways I can re-use existing things, like using an office chair's bottom as the base, or a snow shovel for the scoop, or bowden cables instead of linkages.  The second image shows me figuring out how I'm going to fit all the arms, levers, and linkages within the width of a 2x4.

```gallery Design Notebook
![](design-notebook/IMG_3212.jpeg)
![](design-notebook/IMG_3213.jpeg)
```

The base is in two parts, all pine 2x4s.  The lower base is basically a Christmas tree stand, and the upper base sits on top to hold the seat and the main arms pivot.  I was worried about toppling as the primary danger, so the base is comically large relative to the top.

Because the mortal enemy of bearings is sand, I figured a simpler pivot mechanism was better.  So the pivot is actually just a 6" piece of capped pipe that sits on the upper most and lower most 2x4s, with the other two drilled out to form a hole that matches.  To spread the load more evenly, the pipe caps ride on washers.  Unfortunately, hammering the caps into the pipe caused teh caps to expand past the diameter of the pipe itself, which required filing it back down to fit.  Not fun.  Also, I learned that forstner bits are way superior to paddle bits for this kind of work - self clearing and far more compact.  My paddle bit didn't even make it through one 2x4 before jamming and getting bent.

The seat is adjustable along the upper base, and the seat (and upper base) can also be raised by simply using a longer piece of pipe for the vertical pivot.

```gallery Base
![building the upper and lower base, while wearing slippers](build-photos/IMG_3170.jpeg)
![clamping the upper base and preparing to cut the uprights that hold the arms, using my high-tech dust containment system](build-photos/IMG_3171.jpeg)
![clamping the upper base](build-photos/IMG_3172.jpeg)
```

The arms are dark walnut 1x2 (the only wood I had to buy), stained with my gourmet coffee/Martini Rossi/10 year old worcestershire reduction stain.  

I made extensive use of my surform (one of the tools I inherited from my grandfather; my resorting to it as the default for any situation that falls between sand paper and a circ is something I think he would have approved of).

![surform](build-photos/IMG_3211.jpeg){: .half }

```gallery Arms
![staining the arms](build-photos/IMG_3183.jpeg)
![adding stripes to the arms](build-photos/IMG_3185.jpeg)
![lots of surform shavings and sanding sawdust](build-photos/IMG_3180.jpeg)
```


I settled on only two movable arms, with the scoop at a fixed angle to the far arm.  The far arm extends past the elbow joint, where it's driven by a linkage from its handle lever.  I sketched the initial arm dimensions and movements based on intuition.  I started playing with cardboard models and pins, but then I remembered it's 2026, so I had claude make me a quick simulator of the arm and scoop geometry:

![](arm-range-of-motion-1000.png)

[Try the simulator yourself.](digger-arm-simulator.html)

One of the most interesting questions of kinematics behind this project is whether that far arm handle should be on the main pivot, or situated relative to the near arm.  The former is a more intuitive design, but the latter more cleanly separates the control signals and provides better leverage.  I wound up going with the main pivot, but I drilled holes and left space for later moving it to the near arm if I change my mind.

 After a fruitless walk through Lowe's looking for things that could look like a excavator bucket, I settled on a farm feed scoop from Amazon, made from laser cut stainless steel.  The dimensions, as well as the price, were right. 

I designed (using [SCADwright](https://github.com/brianssparetime/SCADwright)) and 3d printed a backing plate that the scoop bolts to, with a sleeve for the walnut 1x2.  I was concerned about strength initially and went way overkill with a 4-wall 85% infill print weighing ~350g, before dialing it back to 3 walls and 15% infill for ~150g - about less than half the mass.  It's probably better to have this easily-replaceable part be a deliberate point of weakness.

The backing covers the sharpest corners of the scoop's rear, and makes it easy to connect the arm.

[Download the STL for the backing plate.](scoop-mount-print.stl)

![](3d-print-timelapse.mp4)

Aside from 3d printing parts for direct use, I found it was really handy to be able to make jigs and templates on the fly.  For example, I made one model for centering holes on 2x4s (and for drawing 30 degree angles).  Another lets me place the end holes on the arms, while also sketching a template line for end-rounding.  A third lets me mark / punch the bolt hole centers on the scoop.


```gallery 3d printed helpers
![30 degree angle and 2x4 centering](helpers-imgs/30-degree-angle-and-2x4-centering.png)
![arm end template](helpers-imgs/arm-end-template.png)
![scoop corner hole aligner](helpers-imgs/scoop-corner-hole-aligner.png)
![scoop to arm holes](helpers-imgs/scoop-to-arm-holes.png)
![scoop four hole drill guide](helpers-imgs/scoop-four-hole-drill-guide.png)
```

Speaking of that last one, accurately making the mounting holes in the stainless steel scoop was non-trivial.  I've struggled with acurate holes in metal for a while, becuase there are so many steps to go wrong.  Marking the hole accurately, center-punching it, drilling a pilot accurately, and drilling the actual hole.   My drill press helps a lot with the last two, and I wound up relying on another set of 3d printed templates to help with the first two.   I still managed to botch one badly enough I had to spend an hour filing out one of my bodged holes.


```gallery Scoop
![3d printing the scoop adapter plate](build-photos/IMG_3173.jpeg)
![3d printing the scoop adapter plate](build-photos/IMG_3174.jpeg)
![scoop mounted to adapter plate, with jig and template](build-photos/IMG_3188.jpeg)
![scoop mounted to adapter plate, with jig and template](build-photos/IMG_3190.jpeg)
![scoop mounted to adapter plate, with jig and template](build-photos/IMG_3192.jpeg)
![scoop mounted to adapter plate, with jig and template](build-photos/IMG_3193.jpeg)
![scoop assembled and attached to linkage](build-photos/IMG_3195.jpeg)
```

M5 hardware for the scoop, 1/4 inch for the arms, and 5/16 for the main arm pivot. 

For a paint job, the base is black with construction-yellow accents on the lower base, seat, and main pivot blocks.

```gallery Paint and assembly
![painting the uprights](build-photos/IMG_3178.jpeg)
![painting the upper base](build-photos/IMG_3179.jpeg)
![main pivot for arms completed](build-photos/IMG_3194.jpeg)
![upper base and arms partly assembled](build-photos/IMG_3198.jpeg)
![arms mostly assembled](build-photos/IMG_3199.jpeg)
```
