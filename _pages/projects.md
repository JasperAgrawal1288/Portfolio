---
layout: default
title: Jasper Agrawal - Portfolio
permalink: /projects/
---

<div class="gallery-container">
<div class="project-gallery">
    {% assign projects = site.projects | sort: "order" %}
    {% for project in projects %}
      <div class="gallery-item">
        <a href="{{ project.url | relative_url }}">
          <img src="{{ project.image | relative_url }}" alt="{{ project.title }}" />
          <p class="gallery-title">{{ project.title }}</p>
          <p class="gallery-summary">{{ project.description }}</p>
        </a>
      </div>
    {% endfor %}
</div>
</div>