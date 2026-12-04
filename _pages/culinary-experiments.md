---
layout: page
title: Culinary experiments
permalink: /culinary-experiments
---

<ul class="recipe-list">
  {% assign recipes = site.culinary | sort: "date" | reverse %}
  {% for recipe in recipes %}
  <li>
    <a class="recipe-row plain" href="{{ site.baseurl }}{{ recipe.url }}">
      {% if recipe.image %}<img src="{{ recipe.image }}" alt="">{% endif %}
      <span class="recipe-row-text">
        <span class="recipe-row-title">{{ recipe.title }}</span>
        <span class="recipe-row-date">{{ recipe.date | date: "%B %Y" }}</span>
      </span>
    </a>
  </li>
  {% endfor %}
</ul>
