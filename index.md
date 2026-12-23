---
layout: default
title: Reports
---

{% assign reports = site.pages | where: "layout", "report" | where: "status", "published" | sort: "date" | reverse %}
{% if reports.size == 0 %}
*No reports published yet.*
{% else %}
<ul class="report-list">
{% for r in reports %}
  <li>
    <a href="{{ r.url | relative_url }}"><strong>{{ r.title }}</strong></a><br>
    <small>{{ r.date | date: "%B %-d, %Y" }}{% if r.project_name %} · {{ r.project_name }}{% endif %}</small>{% if r.subtitle %}<br>{{ r.subtitle }}{% endif %}
  </li>
{% endfor %}
</ul>
{% endif %}
