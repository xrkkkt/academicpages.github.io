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
    <p class="affiliation">PhD student in Artificial Intelligence · Zhejiang University</p>
    <p class="bio">I study how language models learn to reason and how they can help audit real-world systems. My recent work uses annotated evidence to teach rule-based reasoning and language models to detect deceptive interfaces in mobile ads.</p>
    <ul class="profile-links" aria-label="Academic profiles and contact">
      <li><a class="primary-link" href="{{ site.author.googlescholar | escape }}">Google Scholar <span aria-hidden="true">↗</span></a></li>
      <li><a href="https://github.com/{{ site.author.github | escape }}">GitHub <span aria-hidden="true">↗</span></a></li>
      <li><a href="mailto:{{ site.author.email | escape }}">Email</a></li>
    </ul>
  </div>
  <figure class="portrait">
    <img src="{{ '/images/academic/ruikang-xu.jpg' | relative_url }}" alt="Ruikang Xu in graduation attire" width="256" height="192" fetchpriority="high">
  </figure>
</section>

<section class="publications" id="publications" aria-labelledby="publications-heading">
  <div class="section-header">
    <h2 id="publications-heading">Selected Publications</h2>
  </div>

  {% include academic-publications.html %}
</section>

<section class="education" id="education" aria-labelledby="education-heading">
  <div class="section-header">
    <h2 id="education-heading">Education</h2>
  </div>

  <div class="education-card">
    <img class="university-logo" src="{{ '/images/academic/zhejiang-university.png' | relative_url }}" alt="Zhejiang University seal" width="96" height="96" loading="lazy">
    <div class="education-content">
      <h3>Zhejiang University <span lang="zh-Hans">浙江大学</span></h3>
      <ul class="timeline-list">
        <li>
          <div>
            <p><strong>PhD</strong> · Electronic Information, Artificial Intelligence</p>
            <p class="education-zh" lang="zh-Hans">博士 · 电子信息（人工智能）</p>
          </div>
          <span class="timeline-dates"><time datetime="2026">2026</time>–<time datetime="2031">2031</time></span>
        </li>
        <li>
          <div>
            <p><strong>Advisor</strong> · <a href="https://hbzju.github.io/">Prof. Haobo Wang</a></p>
            <p class="education-zh" lang="zh-Hans">导师 · 王皓波</p>
          </div>
          <span class="timeline-dates"><time datetime="2025-09">Sep 2025</time>–Present</span>
        </li>
        <li>
          <div>
            <p><strong>Bachelor’s</strong> · Computer Science and Technology</p>
            <p class="education-zh" lang="zh-Hans">本科 · 计算机科学与技术</p>
          </div>
          <span class="timeline-dates"><time datetime="2022">2022</time>–<time datetime="2026">2026</time></span>
        </li>
      </ul>
    </div>
  </div>
</section>

<section class="experience" id="experience" aria-labelledby="experience-heading">
  <div class="section-header">
    <h2 id="experience-heading">Experience</h2>
  </div>
  <ul class="timeline-list experience-list">
    <li>
      <div>
        <p><strong>LLM Algorithm Intern</strong></p>
        <p class="experience-detail">Kuaishou · E-commerce Technology Department</p>
        <p class="education-zh" lang="zh-Hans">快手电商技术部 · 大模型算法实习</p>
      </div>
      <span class="timeline-dates"><time datetime="2026-03">Mar 2026</time>–Present</span>
    </li>
    <li>
      <div>
        <p><strong>Research Intern</strong></p>
        <p class="experience-detail">Zhejiang University · Prof. Haitao Xu’s Research Group</p>
        <p class="education-zh" lang="zh-Hans">浙江大学 · 许海涛老师课题组</p>
      </div>
      <span class="timeline-dates"><time datetime="2025-05">May 2025</time>–<time datetime="2026-06">Jun 2026</time></span>
    </li>
  </ul>
</section>
