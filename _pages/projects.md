---
layout: page
title: Projects
permalink: /projects/
nav: true
nav_order: 3
---

<!-- pages/projects.md: one full-width section per project, image on the right -->
<style>
  .project-section { margin-bottom: 2.5rem; }
  .project-section > .row > .project-image { padding: 1.5rem !important; }
  .project-section .card-img { width: 100%; height: auto; border-radius: 0.375rem; box-shadow: 0 1px 6px rgba(0, 0, 0, 0.15); }
  .project-section .project-tagline { font-style: italic; }
  .project-section .project-links a { margin-right: 1.25rem; white-space: nowrap; }
  .projects .card img.project-wordmark { height: 1.9rem; width: auto; max-width: 100%; vertical-align: baseline; }
  .project-section .project-title-link { display: inline-flex; align-items: center; gap: 0.6rem; }
  .projects .card img.project-title-icon { height: 2.4rem; width: auto; }
  .project-section .project-title-text { font-weight: 700; color: #000; }
  html[data-theme=dark] .project-section .project-title-text { color: var(--global-text-color); }
  .project-section .only-dark { display: none; }
  html[data-theme=dark] .project-section .only-light { display: none; }
  html[data-theme=dark] .project-section .only-dark { display: block; }
  @media (min-width: 768px) {
    .project-section > .row { flex-direction: row-reverse; }
  }
</style>
<div class="projects">
{% assign sorted_projects = site.projects | sort: "importance" %}
{% for project in sorted_projects %}
  {% assign project_url = project.url | relative_url %}
  {% if project.redirect %}{% assign project_url = project.redirect %}{% endif %}
  <div class="card project-section">
    <div class="row no-gutters align-items-center">
      {% if project.img %}
      <div class="col-md-6 project-image">
        <a href="{{ project_url }}">
          {% include figure.liquid loading="eager" path=project.img sizes="(min-width: 768px) 50vw, 100vw" alt=project.title class="card-img" %}
        </a>
      </div>
      {% endif %}
      <div class="{% if project.img %}col-md-6{% else %}col-md-12{% endif %}">
        <div class="card-body p-4">
          <h3 class="card-title">
            <a href="{{ project_url }}" class="project-title-link">
              {% if project.title_img %}
                <img src="{{ project.title_img | relative_url }}" alt="{{ project.title }}" class="project-wordmark only-light">
                {% if project.title_img_dark %}<img src="{{ project.title_img_dark | relative_url }}" alt="{{ project.title }}" class="project-wordmark only-dark">{% endif %}
              {% else %}
                {% if project.title_icon %}<img src="{{ project.title_icon | relative_url }}" alt="" class="project-title-icon only-light">{% endif %}
                {% if project.title_icon_dark %}<img src="{{ project.title_icon_dark | relative_url }}" alt="" class="project-title-icon only-dark">{% endif %}
                <span class="project-title-text">{{ project.title }}</span>
              {% endif %}
            </a>
          </h3>
          <p class="project-tagline">{{ project.description }}</p>
          {% if project.summary %}<p class="card-text">{{ project.summary }}</p>{% endif %}
          <p class="card-text project-links">
            {% if project.github %}<a href="{{ project.github }}"><i class="fa-brands fa-github"></i> Code</a>{% endif %}
            {% if project.demo %}<a href="{{ project.demo }}"><i class="fa-solid fa-play"></i> Live demo</a>{% endif %}
            {% if project.docs %}<a href="{{ project.docs }}"><i class="fa-solid fa-book"></i> Docs</a>{% endif %}
            {% if project.paper %}<a href="{{ project.paper }}"><i class="fa-solid fa-file-lines"></i> Paper</a>{% endif %}
          </p>
          <a href="{{ project_url }}">Read more &rarr;</a>
        </div>
      </div>
    </div>
  </div>
{% endfor %}
</div>
