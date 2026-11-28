---
layout: default
permalink: /blog/
title: Announcements
published: true
nav: true
nav_order: 1
pagination:
  enabled: true
  collection: posts
  permalink: /page/:num/
  per_page: 5
  sort_field: date
  sort_reverse: true
  trail:
    before: 1 # The number of links before the current page
    after: 3 # The number of links after the current page
---

<style>
.announcements-page { min-width: 0; }
.announcements-page .announcement-intro { margin-bottom: 2.5rem; }
.announcements-page .announcement-eyebrow { color: var(--global-theme-color); font-size: .8rem; font-weight: 600; letter-spacing: .12em; text-transform: uppercase; margin-bottom: .65rem; }
.announcements-page h1 { font-size: clamp(2rem, 7vw, 3.25rem); line-height: 1.15; max-width: 100%; white-space: normal; overflow-wrap: anywhere; margin-bottom: 1rem; }
.announcements-page .announcement-subtitle { color: var(--global-text-color-light); max-width: 42rem; line-height: 1.6; }
.announcements-page .announcement-year { font-size: 1.15rem; color: var(--global-theme-color); margin: 2rem 0 .25rem; font-weight: 600; }
.announcements-page .announcement-list { list-style: none; padding: 0; margin: 0; }
.announcements-page .announcement-item { display: grid; grid-template-columns: 7rem minmax(0, 1fr); gap: 1.5rem; padding: 1.5rem 0; border-bottom: 1px solid var(--global-divider-color); }
.announcements-page .announcement-date { font-size: .85rem; color: var(--global-text-color-light); padding-top: .2rem; }
.announcements-page .announcement-content { min-width: 0; }
.announcements-page .announcement-content.has-image { display: grid; grid-template-columns: minmax(0, 1fr) 9rem; gap: 1.5rem; }
.announcements-page .announcement-title { font-size: 1.2rem; line-height: 1.45; margin: 0 0 .6rem; overflow-wrap: anywhere; }
.announcements-page .announcement-title a { color: var(--global-text-color); }
.announcements-page .announcement-title a:hover { color: var(--global-theme-color); }
.announcements-page a:focus-visible { outline: 2px solid var(--global-theme-color); outline-offset: 4px; }
.announcements-page .announcement-summary { margin: 0 0 .6rem; font-size: .95rem; line-height: 1.65; color: var(--global-text-color-light); }
.announcements-page .announcement-tags { display: flex; flex-wrap: wrap; gap: .4rem .8rem; font-size: .8rem; margin: .6rem 0 0; }
.announcements-page .announcement-image { width: 100%; height: 7rem; object-fit: contain; background: #fff; border: 1px solid var(--global-divider-color); border-radius: 6px; padding: .3rem; }
.announcements-page .pagination { margin-top: 2rem; }
@media (max-width: 600px) {
  .announcements-page .announcement-item { grid-template-columns: minmax(0, 1fr); gap: .5rem; padding: 1.25rem 0; }
  .announcements-page .announcement-content.has-image { grid-template-columns: minmax(0, 1fr); gap: 1rem; }
  .announcements-page .announcement-image { width: 10rem; max-width: 100%; height: 7rem; }
  .announcements-page .announcement-intro { margin-bottom: 1.75rem; }
}
</style>

<div class="post announcements-page">
  <header class="announcement-intro">
    <p class="announcement-eyebrow">Research &amp; academic life</p>
    <h1>{{ page.title }}</h1>
    <p class="announcement-subtitle">Publications, projects, and milestones from my research journey.</p>
  </header>
  {% if page.pagination.enabled %}
    {% assign postlist = paginator.posts %}
  {% else %}
    {% assign postlist = site.posts %}
  {% endif %}
  {% assign previous_year = '' %}
  {% for post in postlist %}
    {% assign year = post.date | date: '%Y' %}
    {% if year != previous_year %}
      {% unless forloop.first %}</ul></section>{% endunless %}
      <section aria-labelledby="announcements-{{ year }}">
      <h2 class="announcement-year" id="announcements-{{ year }}">{{ year }}</h2>
      <ul class="announcement-list">
      {% assign previous_year = year %}
    {% endif %}
    {% assign post_link = post.url | relative_url %}
    {% if post.redirect != blank %}
      {% if post.redirect contains '://' %}
        {% assign post_link = post.redirect %}
      {% else %}
        {% assign post_link = post.redirect | relative_url %}
      {% endif %}
    {% endif %}
    {% assign announcement_image = post.thumbnail %}
    {% if announcement_image == blank %}
      {% if post.url contains '/PCM-PUF/' %}
        {% assign announcement_image = '/assets/img/publication_preview/pcm-circuit-preview.jpg' %}
      {% elsif post.url contains '/FishNetBot/' %}
        {% assign announcement_image = '/assets/img/publication_preview/fishnetbot-preview.jpg' %}
      {% elsif post.url contains '/SpaMeanImpute/' %}
        {% assign announcement_image = '/assets/img/publication_preview/SpaMeanImpute.png' %}
      {% endif %}
    {% endif %}
    <li class="announcement-item">
      <time class="announcement-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%b %d, %Y' }}</time>
      <article class="announcement-content{% if announcement_image != blank %} has-image{% endif %}">
        <div>
          <h3 class="announcement-title"><a href="{{ post_link }}">{{ post.title }}</a></h3>
          {% assign summary = post.description | default: post.excerpt | strip_html | strip %}
          {% if summary != blank %}<p class="announcement-summary">{{ summary | truncatewords: 32 }}</p>{% endif %}
          {% if post.external_source %}<p class="announcement-summary">{{ post.external_source }}</p>{% endif %}
          {% if post.tags.size > 0 or post.categories.size > 0 %}
            <div class="announcement-tags">
              {% for tag in post.tags %}<a href="{{ tag | slugify | prepend: '/blog/tag/' | relative_url }}">#{{ tag }}</a>{% endfor %}
              {% for category in post.categories %}<a href="{{ category | slugify | prepend: '/blog/category/' | relative_url }}">{{ category }}</a>{% endfor %}
            </div>
          {% endif %}
        </div>
        {% if announcement_image != blank %}
          <img class="announcement-image" src="{{ announcement_image | relative_url }}" alt="Illustration for {{ post.title | escape }}" loading="lazy" width="144" height="112">
        {% endif %}
      </article>
    </li>
    {% if forloop.last %}</ul></section>{% endif %}
  {% endfor %}
  {% if page.pagination.enabled %}{% include pagination.liquid %}{% endif %}
</div>
