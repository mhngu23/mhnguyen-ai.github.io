---
layout: default
title: Hoang (Henry) Nguyen
---

<div style="display:flex; align-items:flex-start; gap:2em; margin-bottom:2em;">
  <div style="flex-shrink:0;">
    <img src="{{ '/assets/images/avatar.jpeg' | relative_url }}" alt="Hoang (Henry) Nguyen"
      style="width:110px; height:110px; object-fit:cover; border-radius:50%; border:3px solid #2563eb;" />
  </div>
  <div>
    <h2 style="margin-top:0;">👋 Hi, I'm <strong>Hoang (Henry) Nguyen</strong></h2>
    <p style="color:#1e3a6b; font-weight:600; margin:0.25em 0 0.75em;">AI Researcher</p>
    <p>
      <span class="badge">Reinforcement Learning</span>
      <span style="color:#6b7280; margin: 0 2px;">·</span>
      <span class="badge">Time Series</span>
      <span style="color:#6b7280; margin: 0 2px;">·</span>
      <span class="badge">Causal AI</span>
      <span style="color:#6b7280; margin: 0 2px;">·</span>
      <span class="badge">LLMs Agent</span>
    </p>
  </div>
</div>

My research focuses on advancing the frontiers of artificial intelligence, specifically on **decision-making agents and sequential data**, to solve real-world problems and improve quality of life. I am driven by a commitment to impactful innovation, aiming to build intelligent systems that contribute to smarter, more sustainable communities.

## 🎓 Academic Background
- **PhD in Computer Science**, A²I² Institute, Deakin University, Australia (2023–2025)
- **Master of Artificial Intelligence**, RMIT University (GPA: 3.95/4.0)
- **Bachelor (Hons) in Civil Engineering**, Monash University, Australia

<a href="{{ '/education/' | relative_url }}">See details →</a>

---

## 🔗 Online Profiles

- 📌 **Google Scholar**: [View Profile](https://scholar.google.com/citations?user=bU_mv-8AAAAJ&hl=en)
- 🔗 **LinkedIn**: [View Profile](https://www.linkedin.com/in/minh-hoang-nguyen-521500175/)
- 🧬 **ORCID**: [0000-0002-8134-3341](https://orcid.org/0000-0002-8134-3341)
- 💻 **GitHub**: [mhngu23](https://github.com/mhngu23)
- 🤗 **Hugging Face**: [bi199797](https://huggingface.co/bi199797)
- 📧 **Email**: [minhhoangnguyen0911@gmail.com](mailto:minhhoangnguyen0911@gmail.com)

---

## 💼 Experience

<div class="recent-pub">
  <span style="color:#2563eb; margin-right:6px;">▸</span><strong>Machine Learning Engineer</strong> &mdash; Atlassian · Full-time
</div>
<div class="recent-pub">
  <span style="color:#2563eb; margin-right:6px;">▸</span><strong>Senior Machine Learning Engineer</strong> &mdash; VinRobotics · Full-time
</div>
<div class="recent-pub">
  <span style="color:#2563eb; margin-right:6px;">▸</span><strong>Machine Learning (PhD) Engineer</strong> &mdash; Atlassian · Internship
</div>
<div class="recent-pub">
  <span style="color:#2563eb; margin-right:6px;">▸</span><strong>Research Assistant</strong> &mdash; Deakin University · Contract
</div>
<div class="recent-pub">
  <span style="color:#2563eb; margin-right:6px;">▸</span><strong>Python Developer</strong> &mdash; Hyperion Fintech AG · Freelance
</div>

<a href="{{ '/experience/' | relative_url }}">See details →</a>

---

## 📖 Recent Publications

<div class="recent-pub">
  <span style="color:#2563eb; margin-right:6px;">▸</span><strong>AAMAS 2027</strong> &mdash; <em>CLAP: Multi-Step Action-to-Goal Planning via Causality-Guided LLM Agents</em>
</div>

<div class="recent-pub">
  <span style="color:#2563eb; margin-right:6px;">▸</span><strong>AAMAS 2027</strong> &mdash; <em>Steering Frozen Vision-Language Models with Retrieved Action Labels</em>
</div>

<div class="recent-pub">
  <span style="color:#2563eb; margin-right:6px;">▸</span><strong>TMLR 2026</strong> &mdash; <a href="https://arxiv.org/pdf/2508.13721"><em>CausalPlan: Empowering Efficient LLM Multi-Agent Collaboration Through Causality-Driven Planning</em></a>
</div>

<a href="{{ '/publications/' | relative_url }}">View all publications →</a>

---

## 🎬 Demos

Short blog posts with video walkthroughs of my projects and papers.

{% assign recent_demos = site.demos | sort: "date" | reverse %}
{% for demo in recent_demos limit: 3 %}
<div class="recent-pub">
  <span style="color:#2563eb; margin-right:6px;">▸</span><a href="{{ demo.url | relative_url }}"><strong>{{ demo.title }}</strong></a>{% if demo.venue %} &mdash; <em>{{ demo.venue }}</em>{% endif %}
</div>
{% endfor %}

<a href="{{ '/demos/' | relative_url }}">View all demos →</a>

---

🤝 I'm always open to **collaboration** and **new opportunities** in AI/ML research and applied projects. Feel free to reach out!
