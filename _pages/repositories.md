---
layout: page
permalink: /repositories/
title: Projects
description: 
nav: true
nav_order: 3
---

This page contains a list of selected collaborative repositories in which I am/was involved in the development.  
More information is available on my [GitHub profile](https://github.com/NoB0).

{% if site.data.repositories.github_repos %}
<div class="repositories" style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem;">
  {% for repo in site.data.repositories.github_repos %}
    {% if repo == 'huggingface/transformers' or repo == 'iai-group/dagfinn' %}
      <div style="grid-column: {% if repo == 'huggingface/transformers' %}1{% else %}2{% endif %};">
        {% include repository/repo.html repository=repo %}
      </div>
    {% else %}
      {% include repository/repo.html repository=repo %}
    {% endif %}
  {% endfor %}
</div>
<style>
  @media (max-width: 1200px) {
    .repositories {
      grid-template-columns: repeat(2, 1fr);
    }
    .repositories > div[style*="grid-column"] {
      grid-column: auto;
    }
  }
  @media (max-width: 768px) {
    .repositories {
      grid-template-columns: 1fr;
    }
    .repositories > div[style*="grid-column"] {
      grid-column: auto;
    }
  }
</style>
{% endif %}
