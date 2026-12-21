---
layout: page
title: Projet
permalink: /projects/
---

# Projet

Choisissez un projet pour parcourir ses articles.

<div class="project-grid">
  {% for project in site.data.projects %}
    <a class="project-card" href="{{ '/projects/' | append: project.slug | append: '/' | relative_url }}">
      <h2>{{ project.title }}</h2>
      <p>{{ project.description }}</p>
    </a>
  {% endfor %}
</div>
