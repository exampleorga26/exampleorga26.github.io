---
layout: single
title: "Team"
permalink: /team/
classes: wide
---

## Current Members

<div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 2rem; margin-bottom: 3rem;">
  {% for member in site.data.team.current %}
    <div style="text-align: center; border: 1px solid #e0e0e0; border-radius: 8px; padding: 1.5rem; background: #fafafa;">
      <img src="{{ member.image | relative_url }}" alt="{{ member.name }}" style="width: 130px; height: 130px; border-radius: 50%; object-fit: cover; margin-bottom: 1rem;">
      <h3 style="margin: 0.2rem 0;">{{ member.name }}</h3>
      <p style="font-size: 0.9em; color: #555; margin: 0 0 0.5rem 0;"><strong>{{ member.role }}</strong></p>
      <p style="font-size: 0.85em; margin: 0;">{{ member.bio }}</p>
    </div>
  {% endfor %}
</div>

## Alumni

<div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 2rem;">
  {% for alum in site.data.team.alumni %}
    <div style="text-align: center; border: 1px solid #e0e0e0; border-radius: 8px; padding: 1.5rem; background: #fdfdfd;">
      <img src="{{ alum.image | relative_url }}" alt="{{ alum.name }}" style="width: 110px; height: 110px; border-radius: 50%; object-fit: cover; margin-bottom: 1rem; filter: grayscale(20%);">
      <h3 style="margin: 0.2rem 0;">{{ alum.name }}</h3>
      <p style="font-size: 0.9em; color: #555; margin: 0 0 0.5rem 0;">{{ alum.role }}</p>
      <p style="font-size: 0.85em; margin: 0;"><em>Now: {{ alum.current_position }}</em></p>
    </div>
  {% endfor %}
</div>
