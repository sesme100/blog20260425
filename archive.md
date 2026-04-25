---
title: Posts
nav_order: 3
---

# Posts

최신 글부터 확인할 수 있습니다.

{% if site.posts.size > 0 %}
{% for post in site.posts %}
## [{{ post.title }}]({{ post.url | relative_url }})

{{ post.date | date: "%Y-%m-%d" }}

{{ post.excerpt | strip_html | truncate: 140 }}

{% endfor %}
{% else %}
아직 게시된 글이 없습니다.
{% endif %}

