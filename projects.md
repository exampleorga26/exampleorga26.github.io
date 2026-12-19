---
layout: single
title: "Projects"
permalink: /projects/
classes: wide
---

<div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 1.5rem; margin-top: 1.5rem;">
  {% for project in site.projects %}
    <a href="{{ project.url | relative_url }}" style="text-decoration: none; color: inherit; border: 1px solid #ddd; border-radius: 8px; overflow: hidden; display: flex; flex-direction: column; transition: box-shadow 0.2s;">
      <img src="{{ project.preview | relative_url }}" alt="{{ project.acronym }}" style="width: 100%; height: 180px; object-fit: cover;">
      <div style="padding: 1.2rem; flex-grow: 1; display: flex; flex-direction: column;">
        <div style="display: flex; justify-content: space-between; align-items: baseline;">
          <h3 style="margin: 0; color: #1a2b4c;">{{ project.acronym }}</h3>
          <span style="font-size: 0.8em; background: #eef2f6; padding: 2px 8px; border-radius: 12px; color: #333;">{{ project.duration }}</span>
        </div>
        <p style="font-size: 0.9em; color: #444; margin-top: 0.75rem;">{{ project.one_liner }}</p>
      </div>
    </a>
  {% endfor %}
</div>
