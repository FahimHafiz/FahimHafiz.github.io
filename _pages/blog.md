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
announcement_resources: [{"match": "PCM-PUF", "image": "/assets/img/publication_preview/pcm-circuit-preview.jpg", "summary": "", "links": [{"label": "Paper", "url": "https://www.sciencedirect.com/science/article/pii/S2773064626000125"}, {"label": "Code", "url": "https://github.com/FahimHafiz/ML_Attack"}]}, {"match": "FishNetBot", "image": "/assets/img/publication_preview/fishnetbot-preview.jpg", "summary": "", "links": [{"label": "Paper", "url": "https://www.sciencedirect.com/science/article/pii/S259000562600559X"}]}, {"match": "SpaMeanImpute", "image": "/assets/img/publication_preview/SpaMeanImpute.png", "summary": "Spatially aware imputation for high-resolution spatial transcriptomics data.", "links": [{"label": "Paper", "url": "https://doi.org/10.1093/bib/bbag027"}, {"label": "Code & datasets", "url": "https://github.com/FahimHafiz/SpaMean-Impute"}]}, {"match": "MS defense", "image": "/assets/img/publication_preview/SpaMeanImpute.png", "summary": "A research milestone: defending my master’s thesis on spatial transcriptomics and SpaMean-Impute.", "links": [{"label": "Presentation", "url": "https://drive.google.com/file/d/1bPS52Br1yaV9hDxIQxJx5qyiE8VTwx__/view?usp=sharing"}, {"label": "Code", "url": "https://github.com/FahimHafiz/SpaMean-Impute"}]}, {"match": "FVCMNet", "image": "", "summary": "Privacy-preserving, interpretable lung cancer detection using federated learning and explainable AI.", "links": [{"label": "Paper", "url": "https://www.sciencedirect.com/science/article/pii/S1746809425012303"}, {"label": "Code", "url": "https://github.com/Duranta19/BioInfo-LuC-Federated/"}]}, {"match": "MATEROV", "image": "/assets/img/MARINER_1.jpeg", "summary": "Mentoring UIU MARINER at the MATE ROV World Championship, where the team placed fifth in the Pioneer category.", "links": [{"label": "Interview", "url": "https://www.youtube.com/watch?v=c3ZiKPxNolo"}]}, {"match": "GBDTSVM", "image": "/assets/img/publication_preview/GBDTSVM_Graphical_Abstract.png", "summary": "Combining gradient boosting and support vector machines to predict snoRNA–disease associations.", "links": [{"label": "Paper", "url": "https://doi.org/10.1016/j.compbiomed.2025.110219"}, {"label": "Code", "url": "https://github.com/mariamuna04/gbdtsvm"}]}, {"match": "micropaper", "image": "/assets/img/publication_preview/micropaper_final.png", "summary": "An open-ended microprocessors and microcontrollers laboratory curriculum for complex engineering problems.", "links": [{"label": "Paper", "url": "https://doi.org/10.1002/cae.70006"}, {"label": "Preprint", "url": "https://arxiv.org/abs/2503.05741"}]}, {"match": "CSE_Fest_25_crest", "image": "/assets/img/Fest25-Crest.jpg", "summary": "Recognition for my organizing role at UIU CSE Fest 2025.", "links": []}, {"match": "CSE_project_show242_crest", "image": "/assets/img/cseps24_5.jpeg", "summary": "Recognition from the CSE department for organizing the UIU Project Show.", "links": []}, {"match": "csefest_uiu_25", "image": "/assets/img/Fest25-collage1.jpg", "summary": "Coordinating UIU CSE Fest 2025 as a member of the organizing team and treasurer.", "links": [{"label": "Event & committee", "url": "https://csefest.uiu.ac.bd/gratitude"}]}, {"match": "rapid_kit_arxiv", "image": "/assets/img/publication_preview/rapid_kit_arxiv.png", "summary": "Smartphone-based AI for reading rapid diagnostic tests and improving accessibility for visually impaired users.", "links": [{"label": "Preprint", "url": "https://arxiv.org/abs/2411.18007"}]}, {"match": "circuit_automation24", "image": "", "summary": "Automating circuit simulation and analysis with Python and MATLAB.", "links": [{"label": "Code", "url": "https://github.com/FahimHafiz/LTspice-integration-with-Matlab-and-Python"}]}, {"match": "CSE_project_show24", "image": "/assets/img/cseps24_2.jpg", "summary": "Bringing together student projects from computer science and electrical engineering at UIU.", "links": [{"label": "Event", "url": "https://www.facebook.com/uiucseps/"}]}, {"match": "AI_public_health24", "image": "/assets/img/chrf24_2.jpeg", "summary": "A five-day CHRF workshop exploring machine learning, public health data, and responsible AI.", "links": [{"label": "Workshop", "url": "https://chrfbd.org/blogs/474f2f3e-7c9e-402f-9ed6-c17cec81a7d9"}, {"label": "Code", "url": "https://github.com/FahimHafiz/Vaccination-Dataset-Preprocessing-Analysis-and-Prediction-Using-Machine-Learning"}]}]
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
.announcements-page .announcement-links { display: flex; flex-wrap: wrap; gap: .5rem; margin-top: .8rem; }
.announcements-page .announcement-links a { font-size: .8rem; padding: .25rem .65rem; border: 1px solid var(--global-divider-color); border-radius: 5px; }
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
    {% assign resources = nil %}
    {% for entry in page.announcement_resources %}
      {% if post.path contains entry.match %}{% assign resources = entry %}{% break %}{% endif %}
    {% endfor %}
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
    {% if post.permalink contains '://' %}{% assign post_link = post.permalink %}{% endif %}
    {% assign announcement_image = post.thumbnail %}
    {% if announcement_image == blank and resources.image != blank %}{% assign announcement_image = resources.image %}{% endif %}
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
          {% assign summary = resources.summary | default: post.description | default: post.excerpt | strip_html | strip %}
          {% if summary != blank and summary != post.title %}<p class="announcement-summary">{{ summary | truncatewords: 32 }}</p>{% endif %}
          {% if resources.links.size > 0 %}
            <div class="announcement-links" aria-label="Related resources">
              {% for resource in resources.links %}<a href="{{ resource.url | escape }}">{{ resource.label }}</a>{% endfor %}
            </div>
          {% endif %}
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
