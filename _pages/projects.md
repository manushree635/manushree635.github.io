---
layout: page
title: experience
permalink: /experience/
nav: true
---

{% comment %}Entries live in _data/experience.yml{% endcomment %}

<ol class="timeline">
{% for job in site.data.experience %}
  <li class="timeline-item">
    <div class="timeline-logo">
      {% if job.logo %}<img src="{{ job.logo }}" alt="{{ job.org }} logo" loading="lazy">{% endif %}
    </div>
    <div class="timeline-body">
      <div class="timeline-head">
        <div>
          <h3 class="timeline-role">{{ job.role }}</h3>
          <div class="timeline-org">
            {% if job.org_url %}<a href="{{ job.org_url }}">{{ job.org }}</a>{% else %}{{ job.org }}{% endif %}
          </div>
        </div>
        <div class="timeline-dates">{{ job.dates }}</div>
      </div>

      {% if job.advisors or job.collaborators %}
      <div class="timeline-people">
        {% if job.advisors %}
          <span class="label">{% if job.advisors.size > 1 %}Advisors{% else %}Advisor{% endif %}</span>
          {% for a in job.advisors %}<a href="{{ a.url }}">{{ a.name }}</a>{% unless forloop.last %}, {% endunless %}{% endfor %}
        {% endif %}
        {% if job.collaborators %}
          <span class="sep">·</span>
          <span class="label">Collaborator</span>
          {% for a in job.collaborators %}<a href="{{ a.url }}">{{ a.name }}</a>{% unless forloop.last %}, {% endunless %}{% endfor %}
        {% endif %}
      </div>
      {% endif %}

      {% if job.summary %}<div class="timeline-summary">{{ job.summary | markdownify }}</div>{% endif %}
    </div>
  </li>
{% endfor %}
</ol>
