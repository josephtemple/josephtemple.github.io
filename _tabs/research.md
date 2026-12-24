---
layout: page
title: Research
icon: fas fa-flask
order: 2
---

## Current

I'm currently studying how protein sequence affects the dynamical properties of biomolecular condensates (membraneless organelles that form within cells by liquid-liquid phase separation), and attempting to parameterize a coarse-grained field theory to predict dynamical properties from the sequence. I use Julia to simulate Model H (Navier-Stokes hydrodynamics coupled to a phase-separating Cahn-Hilliard free energy), which I've attached a video of here for illustrative purposes. This isn't an actual research result, but it's fun to watch!

<video style="display: block; margin: 0 auto; width: 50%; min-width: 280px;" controls preload="metadata">
  <source src="/assets/img/research/modelH.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

## Past

As of right now, all the research in this section was completed during my undergrad years, either at my alma mater or during summer research programs.

### Biophysics

I completed two REUs doing things that generally get classified as biophysics. The first was in [G. Andrés Cisneros's lab](https://cisnerosres.utdallas.edu/) at the University of Texas at Dallas, attempting to develop machine learning methods for energy minimization of large biomolecules. The second was in [Derviş Can Vural's group](https://academicweb.nd.edu/~dvural/index.html) at the University of Notre Dame, working on constraining the Lotka-Volterra ecological inverse problem with stochasticity and biologically-informed priors. As short summer projects, these never got too far off the ground, but they were my only exposure to biological physics, and they were instrumental to my development as a researcher. My undergrad didn't have any biophysics going on, so these REUs were a great opportunity to see what quantitative biological research was about, from two very different sides of the field.

The spring semester of my senior year, I had a required Senior Seminar for my mathematics degree. In this 1-credit course, we were all required to complete a research project under a mathematics faculty member. Since I didn't have all too much actual math training, and the small amount of research done in our department didn't interest me whatsoever, I decided to build onto my final project for my computational physics class. That project was simulating Active Brownian Particles (ABPs), not much beyond that just getting some particles, giving them a self-propulsion velocity, and letting 'em wiggle around. The extension made for my math senior seminar was to put them on a curved surface, and give them flocking/group alignment behavior. The question was whether the curvature of the surface affected their ability to flock, and how that interacted with the magnitude of their Brownian wiggling. It was a cool project, implementing the classical differential geometry in C++ and running some parameter sweeps in parallel after doing my best to optimize the simulation to run on my little Lenovo laptop... This is probably my favorite project I've done thus far, and while I don't believe it to be particularly novel, I really enjoy writing simulations and seeing what happens. I've attached a little video of the ABPs on a sphere below, for demonstration. All the code is publically available at [this repo](https://github.com/josephtemple/CurvedABP/tree/main), if you happen to be interested. 
 
<video style="display: block; margin: 0 auto; width: 50%; min-width: 280px;" controls preload="metadata">
  <source src="https://github.io/josephtemple/CurvedABP/main/presentation/figures/videos/sphere_d1.0_c1.0_s30.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

### Optics

As mentioned, my undergraduate institution didn't have any biophysics research. We had four physics professors, and the research available in their respective expertises was cosmology theory, optics instrumentation, observational astronomy, and observational astronomy. I knew at the beginning of my undergrad that I wanted to get into biological physics, so at some point I googled what things were closest to biological physics, and there's a lot of overlap with optical techniques and experimental biophysics, so since I didn't know any better, I spent most of my research time at Arkansas Tech doing optics instrumentation. My first semester I built an optical trap from recycled components that we had in the lab (never used it for anything other than testing it worked, just made the thing), then after that my work was focused on automated computational alignment and phase-correction. I wouldn't say *hate* is the right word, but the optics lab taught me that I very much dislike experimental work. I think it's cool, I have nothing but respect for my peers who do it, but it is very much not for me.