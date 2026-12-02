---
layout: page
title: 扩展阅读
permalink: /links/
---

# 扩展阅读

<ul>
  {% assign filtered_posts = site.posts | where: "layout", "link" %}
  {% assign chinese_posts = filtered_posts | where: "lang", "zh-CN" %}
  {% for post in filtered_posts %}
    {% unless post.translation_of %}
      <li>
        <span>{{ post.date | date: "%Y-%m-%d" }}</span> -
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        {% assign chinese_translation = chinese_posts | where: "translation_of", post.url | first %}
        {% if chinese_translation %}
          · <a href="{{ chinese_translation.url | relative_url }}" lang="zh-CN" hreflang="zh-CN">中文版</a>
        {% endif %}
      </li>
    {% endunless %}
  {% endfor %}
</ul>
