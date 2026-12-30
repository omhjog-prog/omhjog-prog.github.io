---
layout: page
title: Blog
permalink: /blog/
---

Notes on **data modeling, Databricks, SQL, API ingestion, and real-world pipeline lessons**.

<ul class="post-list">
  {% for post in site.posts %}
    <li>
      <span class="post-meta">{{ post.date | date: "%B %d, %Y" }}</span><br />
      <a class="post-link" href="{{ post.url | relative_url }}">{{ post.title }}</a>
      {% if post.excerpt %}
        <p>{{ post.excerpt | strip_html | truncatewords: 28 }}</p>
      {% endif %}
    </li>
  {% endfor %}
</ul>
