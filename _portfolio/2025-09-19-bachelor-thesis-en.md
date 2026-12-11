---
layout: post
title: Bachelor's Thesis
feature-img: "assets/img/feature-img/c-deuteron.png"
thumbnail: "assets/img/thumbnails/feature-img/c-deuteron.png"
tags: [Thesis, Nuclear physics, Charm]
last_modified: "2025-05-30"
excerpt_separator: <!--more-->
lang: en
locale: en
description: "Theoretical and simulation-based study of the possible existence of the c-deuteron, an exotic bound state of a Λc baryon and a neutron."
lang_ref: bachelor-thesis
---
## Bachelor's Thesis

My bachelor's thesis investigates the possible existence and detection of a hypothetical exotic supernucleus, the *c-deuteron*. This state is theorised as a bound system between a charmed baryon, $\Lambda_{c}^{+}$, and a neutron. Theoretical studies suggest it could offer unique insights into interactions between charmed baryons and nucleons, opening a new window on strong-interaction dynamics in the presence of the charm quark. Although no experimental confirmation exists yet, searches in high-energy collision facilities aim to identify this exotic supernucleus.

You can read the full thesis using the button below:
<div class="thesis-download">
  <a class="btn" href="{{ '/assets/pdf/tesi_triennale.pdf' | relative_url }}" download>
    Download the thesis (PDF)
  </a>
  <a class="btn secondary" href="https://amslaurea.unibo.it/id/eprint/37352/" target="_blank" rel="noopener">
    Website
  </a>
</div>

>

## What was done?

Using the [Thermal Fist](https://arxiv.org/abs/1901.05249) simulation framework, multiple event samples were generated to study how varying key parameters affects the production of the c-deuteron: freeze-out temperature, freeze-out radius, and charm fugacity. The plots below summarise the observed trends and best-fit parameters.

<div class="bachelor-media">
  <img src="{{ 'assets/img/feature-img/2dgraph.png' | relative_url }}">
  <img src="{{ 'assets/img/feature-img/var_radius.png' | relative_url }}">
  <img src="{{ 'assets/img/feature-img/var_temperaure.png' | relative_url }}">
  <img src="{{ 'assets/img/feature-img/var_fugacity.png' | relative_url }}">

 </div>


For full details, see the thesis.

The next step focused on detecting secondary deuterons from c-deuteron decay. The transverse-momentum distribution of the c-deuteron was derived from the previous analysis, then events were generated with **Pythia 8** so that the $p_T$ spectrum matched the expected one.

Using a Hit-or-Miss approach with ALICE detector specifications, we estimated the fraction of secondary deuterons whose tracks could be correctly reconstructed.

The increase in reconstructed deuterons, under reasonable assumptions, is:
$$ N_{\text{deut}} = (1938 \pm 12)\ \text{deuterons} $$

Again, all methodological details are in the thesis text.

## Explore the code

The analysis code is available on GitHub:
<div class="thermal-fist">
  <a class="btn secondary" href="https://github.com/Sigfrido11/tesi_triennale" target="_blank" rel="noopener">
    Open the repository
  </a>
</div>

In `tesi.C` you will find the data analysis and plotting routines; the `rilevazioni/` folder (plus the accompanying Pythia files) contains the Monte Carlo implementation used for the reconstruction study.
