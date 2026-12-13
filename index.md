---
layout: default
title: Enegeas Devlog
---

Welcome to the development log of **Enegeas RPG**—an isometric cosmic-horror industrial RPG built solo in Godot 4.

Here I document architectural decisions, systemic loop design, scope control, and the realities of building a coherent world from the ground up.

## Development Log

<ul class="post-list">
  {% for post in site.posts %}
    <li class="post-item">
      <a href="{{ site.baseurl }}{{ post.url }}">{{ post.title }}</a>
      <div class="post-meta">
        {{ post.date | date: "%B %d, %Y" }}
        {% if post.tags.size > 0 %}
          —
          {% for tag in post.tags %}
            <span class="tag">#{{ tag }}</span>
          {% endfor %}
        {% endif %}
      </div>
    </li>
  {% endfor %}
</ul>
