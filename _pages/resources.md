---
layout: archive
title: "Resources"
permalink: /resources/
author_profile: true
redirect_from:
  - /resources
---

{% include base_path %}

<p class="res-subtitle">Resources developed with the ONDA Lab</p>

The tools, pipelines and materials I develop with the
[ONDA Lab](https://sancamilloirccs-ondalab.github.io/) at IRCCS San Camillo are
grouped in four areas.

<div class="res-cards">
{% for cat in site.data.resources %}
  <a class="res-card" href="{{ cat.url | relative_url }}">
    <span class="res-icon"><i class="{{ cat.icon }}" aria-hidden="true"></i></span>
    <strong>{{ cat.title }}</strong>
    <span class="res-desc">{{ cat.desc }}</span>
  </a>
{% endfor %}
</div>

## Other resources

In the [code](/code) page, you can find some code I developed over the years.
\\
In the [misc](/misc) page, you can find miscellaneous resources (including slides, presentations, and others).
