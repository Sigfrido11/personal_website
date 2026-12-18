---
layout: page
title: Portfolio
permalink: /en/portfolio/
subtitle: "Projects I am working on"
feature-img: "assets/img/pexels/computer.jpeg"
position: 3
tags: [Page]
lang: en
lang_ref: portfolio
---
A collection of projects, experiments, and attempts to explore what happens when you mix a bit of code, plenty of curiosity, and a variable amount of caffeine.

I mainly work in particle physics, data analysis, and machine learning, with a healthy dose of Python, C++, and debugging. Here, I share some of the projects I’ve worked on, the things I’ve learned, and the challenges I’ve tackled.

It’s worth noting that this site is a work in progress, not a collection of absolute truths. After all, having worked at temperatures well above absolute zero, an increase in entropy, in the form of a few bugs or oversights, was thermodynamically inevitable.

<div class="about-content" markdown="1">
  <div class="post-lang-switch is-en">
    <div class="lang-indicator"></div>
    <a class="lang-option" href="{{ '/portfolio/' | relative_url }}" data-set-lang="it" aria-label="Italiano">IT</a>
    <a class="lang-option is-active" href="{{ '/en/portfolio/' | relative_url }}" data-set-lang="en" aria-label="English">EN</a>
  </div>

{% include portfolio.html %}
</div>
<style>
  /* Soft zoom for feature image */
  .feature-image img {
    transition: transform 0.6s cubic-bezier(0.25, 0.8, 0.25, 1);
  }
  .feature-image:hover img {
    transform: scale(1.04);
  }
</style>