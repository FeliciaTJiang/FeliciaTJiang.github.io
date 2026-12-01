---
layout: archive
title: "AI and Oncology Drug Development Insights (Chinese)"
permalink: /insights/chinese/
author_profile: true
---

Chinese-language commentary on developments in AI, oncology, and drug discovery. Article titles and full texts are in Chinese.

{% assign articles = site.posts | where: "insight_language", "zh" | sort: "date" | reverse %}
{% for article in articles %}
<article class="publication-row">
  <span class="pub-year">{{ article.date | date: "%b %d, %Y" }}</span>
  <div><span class="pub-type">Chinese · Perspective</span><h2><a href="{{ article.url | relative_url }}">{{ article.title }}</a></h2><p>{{ article.excerpt | strip_html }}</p></div>
</article>
{% endfor %}
