---
layout: archive
title: "AI and Oncology Drug Development Insights"
permalink: /insights/
author_profile: true
---

Commentary on developments in AI, oncology, and drug discovery, with links to the original sources.

{% assign articles = site.posts | where: "insight_language", "en" | sort: "date" | reverse %}
{% for article in articles %}
<article class="publication-row">
  <span class="pub-year">{{ article.date | date: "%b %d, %Y" }}</span>
  <div><span class="pub-type">English · Perspective</span><h2><a href="{{ article.url | relative_url }}">{{ article.title }}</a></h2><p>{{ article.excerpt | strip_html }}</p></div>
</article>
{% endfor %}
