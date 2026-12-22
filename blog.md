
---
permalink: /blog/
---

# Applications of data science to professional sports

A collection of articles with .....  

## Recent Articles

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%B %d, %Y" }}
{% endfor %}
