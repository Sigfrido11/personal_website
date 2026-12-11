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
A collection of projects, experiments, and occasional successful attempts at making computers do what I want.

Most of my work revolves around particle physics, data analysis, and machine learning, with a healthy amount of Python, C++, and debugging along the way.

From exploring particle collisions to training algorithms to find needles in enormous datasets, this is where I share some of the things I've built, learned, and occasionally struggled with.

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