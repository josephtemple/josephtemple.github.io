---
layout: page
title: Research
icon: fas fa-flask
order: 2
---


## Current
I'm studying how protein sequence affects the dynamical material properties of biomolecular condensates (membraneless organelles that form within cells by liquid-liquid phase separation), and attempting to parameterize a field theory to predict dynamical properties from the sequence. 

As of right now, coarse-grained molecular dynamics simulations of biomolecular condensates (with amino acids/nucleotides as the base simulation unit) are not only rather computationally expensive to run, but also fail to quantitatively predict dynamical properties such as viscosity and diffusion constants ([source](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1012737)). They're great for static properties and phase-separation behavior, but the most common simulation frameworks tend to mispredict viscosities as compared to experiments. The goal of my current project is to parameterize Model H (Navier-Stokes hydrodynamics coupled to a phase-separating free energy) in such a way to create a quantitatively accurate map between protein sequences and dynamical properties, in agreement with experiment. This project is still largely in its infancy, but I've written some basic simulations of stochastic Model H, which I've attached a video of below because it's fun to watch.

<video style="display: block; margin: 0 auto; width: 50%; min-width: 280px;" controls preload="metadata">
  <source src="/assets/img/research/modelH.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

## Past

All the research in this section was completed during my undergrad years, either at my alma mater--Arkansas Tech University--or during summer research programs.

### Biophysics

I completed two REUs doing things that generally get classified as biophysics. The first was in [G. Andrés Cisneros's lab](https://cisnerosres.utdallas.edu/) at the University of Texas at Dallas, where I surveyed machine learning approaches to potential energy surfaces and designed a pipeline for geometry optimization of large biomolecules on a learned surface. The second was in [Derviş Can Vural's group](https://academicweb.nd.edu/~dvural/index.html) at the University of Notre Dame, where I worked on inferring species interactions in an ecosystem from population data. The problem is underdetermined, so we constrained it with biologically-informed priors from allometric scaling laws (how traits like growth rate scale with body mass) in a stochastic Lotka-Volterra model. This involved a lot of matrix calculus in deriving the loss function, and the end result was an optimization pipeline combining global and local minimization that recovered the interaction matrix to within about 20% for small synthetic ecosystems. [Feel free to read the associated report](/assets/pdf/jt_nd_report.pdf){:target="_blank" rel="noopener"}. My undergrad didn't have any biophysics going on, so these REUs were incredibly opportunities to see what quantitative biological research was about, from two very different sides of the field.

My final semester of undergrad, I completed an independent project simulating flocking in Active Brownian Particles (ABPs) on curved surfaces. The question was whether the curvature of the surface affected their ability to flock, and how that interacted with the magnitude of their Brownian wiggling. It was a fun project, implementing the differential geometry in C++ and running some parallelized parameter sweeps after doing my best to optimize the simulation to run on my little Lenovo laptop... I've attached a little video of the ABPs on a sphere below, for demonstration. All the code is publicly available at [this repo](https://github.com/josephtemple/CurvedABP/tree/main), if you happen to be interested. 
 
<video style="display: block; margin: 0 auto; width: 50%; min-width: 280px;" controls preload="metadata">
  <source src="/assets/img/research/sfer.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

### Optics

As mentioned, my undergraduate institution didn't have any biophysics research. We had four physics professors, and the research available in their respective expertises was cosmology theory, optics instrumentation, observational astronomy, and observational astronomy. I love space as much as the next physicist, but in undergrad I had no desire to be working on things so far away, so I ended up doing three semesters of experimental optics work. Spring semester of my junior year was spent building an optical tweezer from recycled components in our lab, and my senior project was in computationally automated alignment and phase correction. The former was more of a design project than research, but the latter was a fun time. In short, we would shine a laser beam through a liquid crystal screen with a diffraction pattern on it to reshape the beam, and the goal of the project was developing algorithms to automatically align the pattern, and correct for imperfections in the input beam.