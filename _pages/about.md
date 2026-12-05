---
layout: profile
permalink: /
author_profile: false
stylesheet_version: portrait-layout
excerpt: "Yichi Zhang, M.S. student at Georgia Tech. Interested in deep generative models and representation learning."
redirect_from:
  - /about/
  - /about.html
---

<header class="home-intro">
  <div class="home-identity">
    <h1>{{ site.name }}</h1>
    <p>M.S. student in Computational Science and Engineering<br>Georgia Tech</p>
  </div>
  <img class="home-portrait" src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" alt="Portrait of Yichi Zhang" width="800" height="1280" fetchpriority="high">
  <p class="home-research">My research interests are <strong>deep generative models</strong> and <strong>representation learning</strong>, with a particular interest in diffusion language models.</p>
  <p class="home-links">
    <a href="{{ '/cv/' | relative_url }}">CV</a>
    <a href="https://github.com/{{ site.author.github }}">GitHub</a>
    <a href="https://www.linkedin.com/in/{{ site.author.linkedin }}/">LinkedIn</a>
    <a href="mailto:{{ site.author.email }}">Email</a>
  </p>
</header>

## Notes

### Deep Reinforcement Learning

Study notes with derivations and worked examples, covering policy gradients, model-based RL, and offline and inverse RL. [Read the PDF]({{ '/files/deep-reinforcement-learning-notes.pdf' | relative_url }})

## Publications

{% include publication-list.html %}
