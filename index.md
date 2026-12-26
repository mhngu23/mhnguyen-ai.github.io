---
layout: default
title: Hoang (Henry) Nguyen
---

<section class="hero">
  <div class="hero-text">
    <img class="hero-photo" src="{{ '/assets/images/avatar-small.jpg' | relative_url }}" alt="Portrait of Hoang (Henry) Nguyen" width="520" height="520">
    <h1>Hoang (Henry) Nguyen</h1>
    <p class="hero-role">Machine Learning Engineer at Atlassian. I research decision-making agents, causal reasoning and time-series forecasting.</p>
    {% include profile-links.html %}
  </div>
  <figure class="hero-demo">
    <video controls autoplay muted loop playsinline width="480" height="540" poster="{{ '/assets/images/reward-before-after.jpg' | relative_url }}" aria-label="Two simulated HalfCheetah robots told to run forward. The top one pitches nose-down. The bottom one runs level.">
      <source src="{{ '/assets/videos/prompt2policy/reward-before-after.mp4' | relative_url }}" type="video/mp4">
    </video>
    <script>
      // Leave the video paused for people who ask their device for less motion.
      if (matchMedia('(prefers-reduced-motion: reduce)').matches) {
        const video = document.querySelector('.hero-demo video');
        video.autoplay = false;
        video.pause();
      }
    </script>
    <figcaption>Both robots were trained to run forward, using rewards written by a language model. Top: the original prompt. Bottom: the prompt after automatic improvement. <a class="keep-together" href="{{ '/demos/prompt2policy-gepa/' | relative_url }}">How it works</a></figcaption>
  </figure>
</section>

<section class="home-section">
  <h2>Recent publications</h2>
  <div>
    <ul class="paper-list">
      {%- for paper in site.data.recent_publications %}
      <li>
        <p class="venue">{{ paper.venue }}</p>
        <h3>{% if paper.url %}<a href="{{ paper.url }}">{{ paper.title | escape }}</a>{% else %}{{ paper.title | escape }}{% endif %}</h3>
        <p>{{ paper.summary | escape }}{% if paper.demo %} <a class="keep-together" href="{{ paper.demo | relative_url }}">Watch the demo</a>{% endif %}</p>
      </li>
      {%- endfor %}
    </ul>
    <p class="more"><a href="{{ '/publications/' | relative_url }}">All publications</a></p>
  </div>
</section>

<section class="home-section">
  <h2>Demos</h2>
  <div>
    {% include demo-list.html heading="h3" %}
  </div>
</section>

<section class="home-section">
  <h2>Experience</h2>
  <div>
    <ul class="timeline">
      <li><span class="when">Nov 2026 – Present</span><span><strong>Machine Learning Engineer</strong><br>Atlassian</span></li>
      <li><span class="when">May 2026 – Nov 2026</span><span><strong>Senior Machine Learning Engineer</strong><br>VinRobotics</span></li>
      <li><span class="when">Nov 2025 – Feb 2026</span><span><strong>Machine Learning Engineer</strong><br>Atlassian, internship</span></li>
      <li><span class="when">Mar 2025 – Apr 2026</span><span><strong>Research Assistant</strong><br>Deakin University</span></li>
      <li><span class="when">Jul 2021 – Dec 2021</span><span><strong>Python Developer</strong><br>Hyperion Fintech AG, freelance</span></li>
    </ul>
    <p class="more"><a href="{{ '/experience/' | relative_url }}">Full experience</a></p>
  </div>
</section>

<section class="home-section">
  <h2>Education</h2>
  <div>
    <ul class="timeline">
      <li><span class="when">2023 – 2025</span><span><strong>PhD in Computer Science</strong><br>A²I² - Applied Artificial Intelligence Institute, Deakin University</span></li>
      <li><span class="when">2021 – 2022</span><span><strong>Master of Artificial Intelligence</strong><br>RMIT University, GPA 3.95/4.0</span></li>
      <li><span class="when">2015 – 2019</span><span><strong>Bachelor with Honours in Civil Engineering</strong><br>Monash University</span></li>
    </ul>
    <p class="more"><a href="{{ '/education/' | relative_url }}">Education details</a> <a href="{{ '/awards/' | relative_url }}">Awards</a> <a href="{{ '/service/' | relative_url }}">Professional service</a></p>
  </div>
</section>

<section class="home-section">
  <h2>Contact</h2>
  <div>
    <p>I'm always open to collaboration and new opportunities in AI/ML research and applied projects. Email me at <a href="mailto:minhhoangnguyen0911@gmail.com">minhhoangnguyen0911@gmail.com</a>.</p>
  </div>
</section>
