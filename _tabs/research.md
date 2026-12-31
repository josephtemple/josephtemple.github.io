---
layout: page
title: Research
icon: fas fa-flask
order: 2
---

<div class="research-page" markdown="1">

## Inference of Dynamical Properties of Biomolecular Condensates from Protein Sequence

Advisor: Trevor GrandPre &#124; Washington University in St. Louis, 2026 -- present
{: .project-meta}

I'm currently studying how protein sequence affects the dynamical material properties of biomolecular condensates (membraneless organelles that form within cells by liquid-liquid phase separation), and attempting to parameterize a field theory to predict dynamical properties from the sequence. 

As of right now, coarse-grained molecular dynamics simulations of biomolecular condensates (with amino acids/nucleotides as the base simulation unit) are not only rather computationally expensive to run, but also fail to quantitatively predict dynamical properties such as viscosity and diffusion constants ([source](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1012737)). They're great for static properties and phase-separation behavior, but the most common simulation frameworks tend to mispredict viscosities as compared to experiments. The goal of my current project is to parameterize Model H (Navier-Stokes hydrodynamics coupled to a phase-separating free energy) in such a way to create a quantitatively accurate map between protein sequences and dynamical properties, in agreement with experiment. This project is still largely in its infancy, but I've written some basic simulations of stochastic Model H, which I've attached a video of below because it's fun to watch.

<video style="display: block; margin: 0 auto; width: 50%; min-width: 280px;" controls preload="metadata">
  <source src="/assets/img/research/modelH.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

_____

## Interacting Active Brownian Particles in Curved Geometries

Advisor: Matthew Hankins &#124; Arkansas Tech University, 2026
{: .project-meta}

My final semester of undergrad, I completed an independent project simulating flocking in Active Brownian Particles (ABPs) on curved surfaces. The question was whether the curvature of the surface affected their ability to flock, and how that interacted with the magnitude of their Brownian wiggling. It was a fun project, mostly implementing the differential geometry in C++ and running some parallelized parameter sweeps after doing my best to optimize the simulation to run on my little Lenovo laptop... I've attached a video of the ABPs on a sphere below, for demonstration. All the code is publicly available at [this repo](https://github.com/josephtemple/CurvedABP/tree/main), if you happen to be interested. 
 
<video style="display: block; margin: 0 auto; width: 50%; min-width: 280px;" controls preload="metadata">
  <source src="/assets/img/research/sfer.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

_____

## Inverse Problems in Stochastic Lotka-Volterra Ecosystems

Advisor: Derviş Can Vural &#124; University of Notre Dame, 2025
{: .project-meta}


In the summer of 2025, I had the opportunity to attend the Physics REU at the University of Notre Dame, working with [Derviş Can Vural](https://academicweb.nd.edu/~dvural/index.html). His group does a lot of incredibly cool stuff throughout statistical physics and mathematical biology, and my project was in attempting to infer the Lotka-Volterra interaction matrix of an ecosystem (a matrix $$\mathbf{A}$$ whose components $$A_{ij}$$ characterize the effects of species $$j$$ on the population of species $$i$$) from species population densities. This problem is clearly underdetermined (determining $$N^2$$ interaction coefficients from $$N$$ population density equations), but the first plan was to incorporate stochasticity into the interaction matrix elements and infer the means from the resulting distribution of population densities. This ends up still being underdetermined, so we constrained the inference with biologically-informed priors from allometric scaling laws (how traits like growth rate scale with body mass) in a stochastic Lotka-Volterra model. This involved a lot of matrix calculus in deriving the loss function, and the end result was an optimization pipeline combining global and local minimization that recovered the interaction matrix to within about 20% for small synthetic ecosystems. [Feel free to read the associated report](/assets/pdf/jt_nd_report.pdf){:target="_blank" rel="noopener"} for more details.

_____

## Automated Optical Alignment and Phase-Correction

Advisor: Jessica Young &#124; Arkansas Tech University, 2025 -- 2026
{: .project-meta}

My undergraduate institution didn't have any biophysics research. We had four physics professors, and the research available in their respective expertises was cosmology theory, optics instrumentation, observational astronomy, and... observational astronomy. I love space as much as the next physicist, but I had no desire to be working on things so far away, so I ended up doing three semesters of experimental optics work. Spring semester of my junior year was spent building an optical tweezer from recycled components in our lab, and my senior project was in computationally automated alignment and phase correction. The former was more of a design project than research, but the latter was a fun time. In short, we would shine a laser beam through a liquid crystal screen with a diffraction pattern on it (spatial light modulator or SLM) to reshape the beam, and the goal of the project was developing algorithms to automatically align the pattern, and correct for imperfections in the input beam. I spent most of my time developing a small bit of software to control the SLM and defining a Markov-chain type algorithm to minimize asymmetry in the resulting vortex beam. The second is still a work in progress (under new management), but the goal is to train a machine learning model to recognize what combination of Zernike polynomials would recreate an observed optical aberration, and apply the opposite of that to the SLM in order to cancel out the phase imperfections.

_____

## Machine Learning for Geometry Optimization of Large Biomolecules

Advisor: G. Andrés Cisneros &#124; University of Texas at Dallas, 2024
{: .project-meta}

My very first research experience came from the Physics REU at the University of Texas at Dallas in the summer of 2024.
I worked in [G. Andrés Cisneros](https://cisnerosres.utdallas.edu/)'s lab (situated between the physics department and the biochemistry department), largely performing a literature review for the lab. Their group primarily does computational biochemistry, through both quantum and classical molecular dynamics (QM/MM), and an important part of that process is geometry optimization, also called energy minimization. This is the process of "relaxing" a molecule to the state it would likely be found in nature, which is the lowest energy state (all the atoms are arranged such that the electrostatic interactions between them cause minimal potential energy). My project was looking into how different machine learning tools could be used to accelerate this process. 

_____

</div>