+++
title = "Machine Learning-Assisted Electro-Thermal Co-Optimization Framework for PDN in 3-D Integrated Microsystem With Embedded Microchannel Heatsink"
date = "2026-05-29"
authors = ["Cheng-Yi Feng", "Min Tang", "Da-Wei Wang", "Peng Zhang", "Jun Liu", "Lingling Sun", "Wen-Sheng Zhao"]
tags = ["power delivery network", "3D integrated circuits", "through-silicon vias", "power integrity", "decoupling capacitor placement", "surrogate models", "multi-objective optimization", "design automation"]
publication_types = [1]
publication = "*IEEE Transactions on Circuits and Systems I Regular Papers*"
publication_short = ""
abstract = ""
summary = ""
featured = false
doi = "10.1109/tcsi.2026.3696509"
math = true
highlight = true
[image]
image = ""
caption = ""
+++

This paper presents a machine-learning-assisted software framework for circuit and system-level electro-thermal co-design of three-dimensional integrated circuits. The framework targets power delivery networks (PDNs) with embedded TSV microchannel structures and unifies equivalent circuit modeling, surrogate-based performance prediction, and intelligent optimization into a design automation workflow. To enable fast power integrity evaluation, a physics-based matrix equivalent circuit formulation is developed to extract the frequency dependent RLGC parameters of densely coupled TSV arrays under coolant perturbation. The proposed model achieves approximately 90% runtime reduction over full-wave electromagnetic simulation while keeping the impedance error within 6.6%. For large scale PDN synthesis, a Transformer-Pointer reinforcement learning solver trained with proximal policy optimization is introduced for decoupling capacitor placement in high-dimensional combinatorial spaces, reducing the PDN impedance by 20%. For thermal design space exploration, a tri-model hybrid semi-supervised surrogate is integrated with NSGA-II to accelerate the multi-objective thermal integrity optimization process by predicting thermal performance indices. The proposed framework provides a scalable software methodology for integrated modeling, analysis, and optimization of advanced 3D power delivery and thermal management systems.
