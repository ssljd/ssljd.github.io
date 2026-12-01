---
layout: home
permalink: /
title: "Jiadong Li — Personal Homepage"
excerpt: "Projects, research, notes, and ideas in progress."
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<main class="home" id="main-content">
  <section class="home-hero" aria-labelledby="home-title">
    <div class="home-hero__copy">
      <p class="home-kicker"><span aria-hidden="true"></span> Personal homepage / {{ site.time | date: "%Y" }}</p>
      <h1 id="home-title">Jiadong<br><em>Li.</em></h1>
      <p class="home-intro">I’m Jiadong Li, based in China. This is where I document personal projects, notes, and the things I learn while building.</p>
      <div class="home-actions">
        <a class="home-button home-button--primary" href="{{ '/portfolio/' | relative_url }}">Explore projects</a>
        <a class="home-button" href="{{ '/cv/' | relative_url }}">View CV</a>
      </div>
    </div>

    <div class="home-hero__visual" aria-hidden="true">
      <div class="home-orbit home-orbit--outer"></div>
      <div class="home-orbit home-orbit--inner"></div>
      <div class="home-monogram">JL</div>
      <span class="home-coordinate home-coordinate--top">Based in China</span>
      <span class="home-coordinate home-coordinate--side">UTC +08:00</span>
      <span class="home-visual-note">Curiosity<br>in motion</span>
    </div>

    <a class="home-scroll" href="#explore">
      <span>Scroll to explore</span>
      <i aria-hidden="true"></i>
    </a>
  </section>

  <section class="home-index" id="explore" aria-labelledby="explore-title">
    <div class="home-section-heading">
      <p class="home-label">Explore the index</p>
      <h2 id="explore-title">The work,<br>in four directions.</h2>
      <p>Browse what I am building, the questions I am exploring, and the notes collected along the way.</p>
    </div>

    <div class="home-paths">
      <a class="home-path home-path--cobalt" href="{{ '/publications/' | relative_url }}">
        <span class="home-path__mark" aria-hidden="true">R</span>
        <span class="home-path__number">01 / Research</span>
        <strong>Publications</strong>
        <span>Longer investigations and formal work, collected as they develop.</span>
        <span class="home-path__link">Browse research</span>
      </a>

      <a class="home-path home-path--lime" href="{{ '/portfolio/' | relative_url }}">
        <span class="home-path__mark" aria-hidden="true">P</span>
        <span class="home-path__number">02 / Practice</span>
        <strong>Projects</strong>
        <span>Experiments, useful objects, and work made tangible.</span>
        <span class="home-path__link">See the projects</span>
      </a>

      <a class="home-path home-path--coral" href="{{ '/year-archive/' | relative_url }}">
        <span class="home-path__mark" aria-hidden="true">N</span>
        <span class="home-path__number">03 / Notebook</span>
        <strong>Notes</strong>
        <span>Observations, half-formed thoughts, and lessons worth keeping.</span>
        <span class="home-path__link">Open the notebook</span>
      </a>

      <a class="home-path home-path--ink" href="{{ '/cv/' | relative_url }}">
        <span class="home-path__mark" aria-hidden="true">C</span>
        <span class="home-path__number">04 / Context</span>
        <strong>Curriculum vitae</strong>
        <span>A concise record of experience, education, and activity.</span>
        <span class="home-path__link">Read the CV</span>
      </a>
    </div>
  </section>

  <section class="home-about" aria-labelledby="about-title">
    <div class="home-about__aside">
      <p class="home-label">About this space</p>
      <div class="home-about__stamp" aria-hidden="true">
        <span>Updated</span>
        <strong>{{ site.time | date: "%Y" }}</strong>
        <span>Ongoing</span>
      </div>
    </div>
    <div class="home-about__copy">
      <h2 id="about-title">A living archive,<br>not a finished portrait.</h2>
      <p class="home-about__lead">I use this site to keep finished work and unfinished thinking in the same place.</p>
      <div class="home-about__columns">
        <p>Some pages document projects and outcomes. Others keep track of questions, references, and small discoveries. Together, they show how my work develops over time.</p>
        <p>This site will change as the work changes. It is intended to stay useful, personal, and always a little unfinished.</p>
      </div>
    </div>
  </section>

  <section class="home-contact" aria-labelledby="contact-title">
    <p class="home-label">Continue the conversation</p>
    <h2 id="contact-title">Something worth<br>exploring together?</h2>
    <p>The best place to follow my public work and ongoing projects is GitHub.</p>
    <div class="home-contact__links">
      <a href="https://github.com/{{ site.author.github }}" rel="me">GitHub</a>
      <a href="{{ '/cv/' | relative_url }}">Curriculum vitae</a>
    </div>
  </section>
</main>
