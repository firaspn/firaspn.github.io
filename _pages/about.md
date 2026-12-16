---
layout: about
title: home
permalink: /
nav_order: 0
subtitle: MSc researcher at the <a href='https://www.technion.ac.il/en/'>Technion</a> · advised by <a href='https://yanivmd.github.io/'>Prof. Yaniv David</a>

profile:
  align: right
  image: prof_pic.jpg # TODO: replace assets/img/prof_pic.jpg with your photo
  image_circular: true

selected_papers: false
social: true # social icons at the bottom of the page

announcements:
  enabled: false

latest_posts:
  enabled: true
  scrollable: false
  limit: 3
---

<p class="social-row" style="font-size: 1.5rem; margin-bottom: 1.5rem;">
  <a href="https://github.com/{{ site.data.socials.github_username }}" title="GitHub"><i class="fa-brands fa-github"></i></a>&nbsp;&nbsp;
  <a href="https://x.com/{{ site.data.socials.x_username }}" title="X"><i class="fa-brands fa-x-twitter"></i></a>&nbsp;&nbsp;
  {% if site.data.socials.linkedin_username %}<a href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}" title="LinkedIn"><i class="fa-brands fa-linkedin"></i></a>&nbsp;&nbsp;{% endif %}
  {% if site.data.socials.scholar_userid %}<a href="https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid }}" title="Google Scholar"><i class="ai ai-google-scholar"></i></a>&nbsp;&nbsp;{% endif %}
  <a href="mailto:{{ site.data.socials.email }}" title="Email"><i class="fa-solid fa-envelope"></i></a>
</p>

I am an MSc researcher at the Technion, working at the intersection of **mechanistic interpretability**, **AI security** and **efficient machine learning**.

I want to understand how language models work internally, how we can make them safer, and how we can make them more efficient.

| Research area                | Main question                                    |
| ---------------------------- | ------------------------------------------------ |
| Mechanistic interpretability | How do language models compute internally?       |
| AI security                  | How can we make AI agents safe and reliable?     |
| Theoretical foundations      | What can transformers compute and learn?         |
| Efficient inference          | How can we make large models cheaper and faster? |

<div class="featured-research" style="border: 1px solid var(--global-divider-color); border-radius: 12px; padding: 1.5rem; margin: 2rem 0;">
  <p style="text-transform: uppercase; letter-spacing: 0.12em; font-size: 0.8rem; color: var(--global-theme-color); margin-bottom: 0.25rem;"><b>Featured research</b></p>
  <h2 style="margin-top: 0; margin-bottom: 0.25rem;">GateWatch</h2>
  <p style="font-size: 1.1rem; margin-bottom: 0.75rem;"><i>Low-Overhead LLM Monitoring with Boolean Circuits</i></p>
  <p>Interpretable, lightweight monitors for language models: each one is a tiny Boolean circuit over a few sparse-autoencoder features, read straight from the model's internal activations while it serves requests.</p>

  <div style="display: flex; flex-wrap: wrap; gap: 1rem; text-align: center; margin: 1.25rem 0;">
    <div style="flex: 1 1 140px;"><div style="font-size: 2rem; font-weight: 700; color: var(--global-theme-color);">3.8</div><div style="font-size: 0.9rem;">SAE features per probe</div></div>
    <div style="flex: 1 1 140px;"><div style="font-size: 2rem; font-weight: 700; color: var(--global-theme-color);">80.49%</div><div style="font-size: 0.9rem;">mean accuracy over 24 tasks</div></div>
    <div style="flex: 1 1 140px;"><div style="font-size: 2rem; font-weight: 700; color: var(--global-theme-color);">4,380×</div><div style="font-size: 0.9rem;">less memory than SAE probes</div></div>
    <div style="flex: 1 1 140px;"><div style="font-size: 2rem; font-weight: 700; color: var(--global-theme-color);">97–98%</div><div style="font-size: 0.9rem;">throughput kept with 1,000 monitors</div></div>
  </div>

  <img src="{{ '/assets/img/gatewatch/teaser.png' | relative_url }}" alt="A GateWatch probe as a Boolean circuit over SAE features, and its accuracy versus memory compared with SAE and activation probes" style="width: 100%; max-width: 520px; display: block; margin: 0 auto 1rem auto; border-radius: 8px; background: white; padding: 0.5rem;">

  <p style="margin-bottom: 0;"><a href="https://arxiv.org/abs/2611.24619"><i class="fa-solid fa-file-lines"></i> Paper</a> &nbsp;·&nbsp; <a href="{{ '/blog/2026/monitor-llms-with-logic-gates/' | relative_url }}"><i class="fa-solid fa-pen-nib"></i> Technical blog</a></p>
</div>
