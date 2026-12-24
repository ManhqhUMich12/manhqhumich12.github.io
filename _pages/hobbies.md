---
layout: page
permalink: /hobbies/
title: hobbies
description: What I enjoy outside of research.
nav: true
nav_order: 4
---

<!-- Content is in _data/hobbies.yml -->
<div class="hobbies">
{% for hobby in site.data.hobbies %}
<section id="{{ hobby.name | slugify }}">
<h2><i class="{{ hobby.icon }}" aria-hidden="true"></i> {{ hobby.name }}</h2>
{{ hobby.text | markdownify }}
{% if hobby.photos %}
<div class="hobby-photos">
{% for file in site.static_files %}
{% assign ext = file.extname | downcase %}
{% assign folder = file.path | remove: file.name %}
{% if folder == hobby.photos and ext != '.webp' and ext != '' %}
{% assign base = folder | append: file.basename | relative_url %}
<img src="{{ base }}-800.webp" srcset="{{ base }}-480.webp 480w, {{ base }}-800.webp 800w, {{ base }}-1400.webp 1400w" sizes="(min-width: 768px) 290px, 95vw" alt="{{ file.basename | replace: '-', ' ' | replace: '_', ' ' }}" loading="lazy" data-zoomable>
{% endif %}
{% endfor %}
</div>
{% endif %}
{% for id in hobby.videos %}
<div class="hobby-video"><iframe src="https://www.youtube-nocookie.com/embed/{{ id }}" title="{{ hobby.name }} video" allow="encrypted-media; picture-in-picture; web-share" allowfullscreen loading="lazy"></iframe></div>
{% endfor %}
{% if hobby.link %}
<a class="btn btn-sm z-depth-0 hobby-link" role="button" href="{{ hobby.link.url | relative_url }}">{{ hobby.link.label }}</a>
{% endif %}
</section>
{% endfor %}
</div>
