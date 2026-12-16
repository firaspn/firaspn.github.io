---
layout: page
title: contact
permalink: /contact/
description: The best ways to reach me.
nav: true
nav_order: 5
---

I am happy to hear about research collaborations, questions about my work, or just a good discussion about interpretability and AI security.

{% assign s = site.data.socials %}

- <i class="fa-solid fa-envelope"></i> **Email:** <a href="mailto:{{ s.email }}">{{ s.email }}</a>
- <i class="fa-brands fa-github"></i> **GitHub:** [github.com/{{ s.github_username }}](https://github.com/{{ s.github_username }})
{% if s.linkedin_username %}
- <i class="fa-brands fa-linkedin"></i> **LinkedIn:** [linkedin.com/in/{{ s.linkedin_username }}](https://www.linkedin.com/in/{{ s.linkedin_username }})
{% endif %}
- <i class="fa-brands fa-x-twitter"></i> **X:** [@{{ s.x_username }}](https://x.com/{{ s.x_username }})
