---
layout: page
title: Culinary experiments
permalink: /culinary-experiments
---

Things I cook and bake, written down so I can make them again.

<ul class="note-list">
  {% assign recipes = site.culinary | sort: "date" | reverse %}
  {% for recipe in recipes %}
  <li>
    <time datetime="{{ recipe.date | date_to_xmlschema }}">{{ recipe.date | date: "%Y-%m-%d" }}</time>
    <a class="internal-link" href="{{ site.baseurl }}{{ recipe.url }}">{{ recipe.title }}</a>
  </li>
  {% endfor %}
</ul>
