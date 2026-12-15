---
layout: default
title: Articles
permalink: /articles/
description: Practical technical articles from Architecture Beyond Intent.
---
# Articles

<p class="deck">Architecture perspectives, practical implementation guidance and lessons learned.</p>

{% for post in site.posts %}
<article class="feature archive-item">
  <p class="eyebrow">{{ post.date | date: "%-d %B %Y" }}{% if post.edition %} · Edition {{ post.edition | escape }}{% endif %}</p>
  <h2><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h2>
  <p>{{ post.description | default: post.excerpt | strip_html | escape }}</p>
  <a href="{{ post.url | relative_url }}">Read article →</a>
</article>
{% endfor %}

<article class="feature archive-item">
  <p class="eyebrow">Edition 00 · LinkedIn</p>
  <h2>One year at Microsoft!</h2>
  <p>The introductory publication of Architecture Beyond Intent.</p>
  <a href="https://www.linkedin.com/feed/update/urn:li:activity:7535636796072701952/">Read on LinkedIn →</a>
</article>
