---
layout: splash
title: "Welcome to [Your Lab Name]"
excerpt: "We investigate cutting-edge solutions at the intersection of [Topic A] and [Topic B]."
header:
  overlay_color: "#1a2b4c"
---

## About Our Research
Our lab focuses on fundamental and applied research in **[Field]**. We combine theoretical modeling with real-world experimentation to solve complex challenges in [Area 1], [Area 2], and [Area 3].

---

## Latest News
<ul style="list-style-type: none; padding-left: 0;">
{% for item in site.data.news limit:5 %}
  <li style="margin-bottom: 0.75em;">
    <strong>{{ item.date }}:</strong> {{ item.text }}
  </li>
{% endfor %}
</ul>

---

## Funded By
Our research is generously supported by:

<div style="display: flex; flex-wrap: wrap; gap: 30px; align-items: center; margin-top: 20px;">
  <img src="{{ '/assets/images/funders/funder1.png' | relative_url }}" alt="Funder 1" style="height: 60px; object-fit: contain;">
  <img src="{{ '/assets/images/funders/funder2.png' | relative_url }}" alt="Funder 2" style="height: 60px; object-fit: contain;">
  <img src="{{ '/assets/images/funders/funder3.png' | relative_url }}" alt="Funder 3" style="height: 60px; object-fit: contain;">
</div>
