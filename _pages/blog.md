---
layout: page
permalink: /blog/
title: blog
nav: true
nav_order: 1
---

<div class="post-list">
{% for post in site.posts %}
  <div class="mb-4">
    <h3 class="mb-1"><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
    <p class="mb-1" style="opacity: 0.65;">{{ post.date | date: "%B %-d, %Y" }}</p>
    {% if post.description %}<p class="mb-0">{{ post.description }}</p>{% endif %}
  </div>
{% endfor %}
</div>
