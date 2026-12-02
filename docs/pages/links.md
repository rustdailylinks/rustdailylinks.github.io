---
layout: page
title: 扩展阅读
permalink: /links/
---

# 扩展阅读

<ul>
  {% assign filtered_posts = site.posts | where: "layout", "link" %}
  {% for post in filtered_posts %}
    <li>
      <span>{{ post.date | date: "%Y-%m-%d" }}</span> - 
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ul>
