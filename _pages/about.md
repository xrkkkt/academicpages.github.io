---
layout: academic-home
permalink: /
title: Ruikang Xu
description: Ruikang Xu at Zhejiang University. Research on language model reasoning, post-training, and AI-assisted auditing.
author_profile: false
redirect_from:
  - /about/
  - /about.html
---
<section class="intro" id="about" aria-labelledby="name">
  <div class="intro-copy">
    <h1 id="name">{{ site.author.name | escape }} <span class="name-zh" lang="zh-Hans">徐睿康</span></h1>
    <p class="affiliation">Computer Science · Zhejiang University</p>
    <p class="bio">I study how language models learn to reason and how they can help audit real-world systems. My recent work uses annotated evidence to teach rule-based reasoning and language models to detect deceptive interfaces in mobile ads.</p>
    <ul class="profile-links" aria-label="Academic profiles and contact">
      <li><a class="primary-link" href="{{ site.author.googlescholar | escape }}">Google Scholar <span aria-hidden="true">↗</span></a></li>
      <li><a href="https://github.com/{{ site.author.github | escape }}">GitHub <span aria-hidden="true">↗</span></a></li>
      <li><a href="mailto:{{ site.author.email | escape }}">Email</a></li>
    </ul>
  </div>
  <figure class="portrait">
    <img src="{{ '/images/profile.png' | relative_url }}" alt="Ruikang Xu" width="720" height="720" fetchpriority="high">
  </figure>
</section>

<section class="publications" id="publications" aria-labelledby="publications-heading">
  <div class="section-header">
    <h2 id="publications-heading">Selected Publications</h2>
    <a href="{{ '/publications/' | relative_url }}">Publication list <span aria-hidden="true">→</span></a>
  </div>

  {% include academic-publications.html %}
</section>
