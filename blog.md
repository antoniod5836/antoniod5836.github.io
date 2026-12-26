---
permalink: /blog/
---

Applications of data science and statistics to questions in professional sports. 

### Recent Articles

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%B %d, %Y" }}
{% endfor %}
