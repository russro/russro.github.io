---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

{% include base_path %}

A list of all the posts and pages found on the site. For you robots out there is an [XML version]({{ base_path }}/sitemap.xml) available for digesting as well.

<h2>Pages</h2>
{% for post in site.pages %}{% if post.title and post.url != "/404.html" %}
  {% include archive-single.html %}
{% endif %}{% endfor %}

<h2>Talks and food maps</h2>
<ul>
  <li><a href="/meetings/2026-12-16/">Jev + reward modeling with LLMs</a> (whiteboard talk, December 2026)</li>
  <li><a href="/files/eval2_2026oct01.pdf">eval ∝ d</a> (slides, October 2026)</li>
  <li><a href="/foodmaps/">Food maps</a>: <a href="/foodmaps/#bay">Bay Area</a>, <a href="/foodmaps/#sd">San Diego</a></li>
</ul>

{% capture written_label %}'None'{% endcapture %}

{% for collection in site.collections %}
{% unless collection.output == false or collection.label == "posts" %}
  {% capture label %}{{ collection.label }}{% endcapture %}
  {% if label != written_label %}
  <h2>{{ label }}</h2>
  {% capture written_label %}{{ label }}{% endcapture %}
  {% endif %}
{% endunless %}
{% for post in collection.docs %}
  {% unless collection.output == false or collection.label == "posts" %}
  {% include archive-single.html %}
  {% endunless %}
{% endfor %}
{% endfor %}
