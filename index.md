---
layout: default
title: null
---

<div class="intro">
  <p>Notas de operación. Cada entrada documenta un error que terminó convertido en
  indicador — qué se hizo, dónde quedó el rastro, y cómo lo buscaría quien limpia.</p>
  <p class="muted">Escrito para quien ejecuta, no para quien lee de paso.</p>
</div>

<ul class="post-list">
  {% for post in site.posts %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    {% if post.subtitle %}<span class="post-sub">{{ post.subtitle }}</span>{% endif %}
    <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
  </li>
  {% endfor %}
</ul>
