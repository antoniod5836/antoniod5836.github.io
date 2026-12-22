
---
layout: default
title: Sports Analytics Blog
---

# Sports Analytics

Exploring the intersection of statistics, data science, and sports.

This blog features articles on baseball analytics, basketball analytics, statistical modeling, and applications of machine learning and causal inference to sports.

## Recent Articles

{% for post in site.posts %}
### [{{ post.title }}]({{ post.url | relative_url }})

{{ post.date | date: "%B %d, %Y" }} · {{ post.category }}

{{ post.excerpt }}

[Read article]({{ post.url | relative_url }})

---

{% endfor %}
