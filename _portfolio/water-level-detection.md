---
layout: project
title: "A Complex Environmental Water-Level Detection Method Based on Improved YOLOv5m"
permalink: /projects/water-level-detection/
collection: portfolio
date: 2024-08-13
author_profile: false
excerpt: "Robust camera-based water-level recognition for daylight, night, rain, occlusion, and soiling."
header:
  teaser: projects/water-level-detection/method-pipeline.jpg
---

<main class="paper-project" id="paper-project">
  <nav class="paper-nav" aria-label="Project navigation">
    <div class="paper-container paper-nav__inner">
      <a href="{{ '/' | relative_url }}">Jiadong Li</a>
      <div>
        <a href="#abstract">Abstract</a>
        <a href="#method">Method</a>
        <a href="#results">Results</a>
      </div>
    </div>
  </nav>

  <header class="paper-hero paper-container">
    <p class="paper-venue">Sensors 2024</p>
    <h1>A Complex Environmental Water-Level Detection Method Based on <span>Improved YOLOv5m</span></h1>
    <p class="paper-tagline">Reliable camera-based water-level measurement under changing light, rain, occlusion, soiling, and nighttime conditions.</p>

    <div class="paper-authors" aria-label="Authors">
      <span><strong>Jiadong Li</strong><sup>1</sup></span>
      <span>Chunya Tong<sup>1</sup></span>
      <span>Hongxing Yuan<sup>1</sup></span>
      <span>Wennan Huang<sup>2</sup></span>
    </div>
    <p class="paper-affiliations"><sup>1</sup> School of Cyber Science and Engineering &nbsp;·&nbsp; <sup>2</sup> School of Electronic and Information Engineering<br>Ningbo University of Technology, China</p>

    <div class="paper-links" aria-label="Project resources">
      <a href="{{ '/files/water-level-detection-paper.pdf' | relative_url }}"><i class="fas fa-file-pdf" aria-hidden="true"></i><span>Paper</span></a>
      <a href="https://doi.org/10.3390/s24165235"><i class="fas fa-book" aria-hidden="true"></i><span>Publisher</span></a>
      <a href="https://github.com/ssljd/Water-Level-Detection"><i class="fab fa-github" aria-hidden="true"></i><span>Code</span></a>
    </div>
  </header>

  <section class="paper-media paper-container" aria-labelledby="video-title">
    <h2 id="video-title" class="paper-section-title">Video</h2>
    <video controls playsinline preload="metadata">
      <source src="{{ '/water-level-detection-demo.mp4' | relative_url }}" type="video/mp4">
      Your browser does not support embedded video.
    </video>
  </section>

  <section class="paper-section paper-container paper-abstract" id="abstract" aria-labelledby="abstract-title">
    <h2 id="abstract-title" class="paper-section-title">Abstract</h2>
    <p>Camera-based water-level measurement is inexpensive and easy to deploy, but existing methods often become unreliable in complex environments. Gauge tilt, changing illumination, rain, dirt, occlusion, and low-detail nighttime imagery can all produce inaccurate readings.</p>
    <p>We introduce an automatic water-level detection pipeline that combines adaptive-threshold Canny edges and Hough-line correction with an improved YOLOv5m segmentation model. The method isolates and straightens the gauge, segments its visible height, applies temporal context to correct implausible changes, and converts the result into a physical water-level value through linear regression.</p>
    <p>Experiments on 2,556 field images spanning sunny, cloudy, rainy, night, soiled, and unusual conditions achieve an overall average error of 1.7 cm. The improved YOLOv5m reaches 0.918 mAP@0.5–0.95, while the context-assisted strategy reduces the nighttime average error to 0.8 cm.</p>

    <div class="paper-contributions">
      <article>
        <h3>Automatic gauge correction</h3>
        <p>Adaptive edges and Hough lines estimate gauge tilt before affine correction.</p>
      </article>
      <article>
        <h3>Robust gauge segmentation</h3>
        <p>A lighter improved YOLOv5m isolates the gauge across diverse visual conditions.</p>
      </article>
      <article>
        <h3>Context-aware stabilization</h3>
        <p>Adjacent frames compensate for occlusion and abrupt day-to-night changes.</p>
      </article>
    </div>
  </section>

  <section class="paper-highlights paper-container" aria-label="Key results">
    <article><strong>2,556</strong><span>field images</span></article>
    <article><strong>1.7 cm</strong><span>average error</span></article>
    <article><strong>0.8 cm</strong><span>night average error</span></article>
    <article><strong>0.918</strong><span>mAP@0.5–0.95</span></article>
  </section>

  <section class="paper-section paper-container" id="method" aria-labelledby="method-title">
    <h2 id="method-title" class="paper-section-title">Method</h2>
    <p class="paper-section-intro">The system moves from a raw surveillance image to a stable water-level estimate in four stages.</p>

    <figure class="paper-figure paper-figure--large paper-figure--pipeline">
      <img src="{{ '/images/projects/water-level-detection/method-pipeline.jpg' | relative_url }}" alt="Pipeline showing gauge extraction, image correction, YOLOv5m segmentation, contextual adjustment, and linear-regression prediction">
      <figcaption>Overview of the proposed water-level measurement pipeline.</figcaption>
    </figure>

    <div class="paper-steps">
      <article>
        <h3>Gauge correction</h3>
        <p>The gauge region is extracted first. Adaptive Canny edges and Hough lines estimate its tilt, followed by affine correction.</p>
      </article>
      <article>
        <h3>Gauge segmentation</h3>
        <p>An improved YOLOv5m model isolates the visible gauge while reducing unnecessary model complexity and overfitting.</p>
      </article>
      <article>
        <h3>Context assistance</h3>
        <p>Consecutive frames are compared to compensate for occlusion and abrupt illumination changes, especially at night.</p>
      </article>
      <article>
        <h3>Level estimation</h3>
        <p>A linear-regression model maps the segmented gauge height to the final physical water-level value.</p>
      </article>
    </div>
  </section>

  <section class="paper-section paper-section--soft" aria-labelledby="architecture-title">
    <div class="paper-container">
      <h2 id="architecture-title" class="paper-section-title">Improved YOLOv5m</h2>
      <p class="paper-section-intro">The model retains multi-scale feature fusion through its backbone, FPN + PAN neck, and three prediction heads. Replacing selected C3 modules with lighter Bottleneck modules reduces parameters and helps prevent overfitting on water-gauge imagery.</p>
      <figure class="paper-figure paper-figure--large">
        <img src="{{ '/images/projects/water-level-detection/model-architecture.jpg' | relative_url }}" alt="Architecture of the improved YOLOv5m network with backbone, head, and three prediction scales">
        <figcaption>Network architecture of the improved YOLOv5m model.</figcaption>
      </figure>
    </div>
  </section>

  <section class="paper-section paper-container" id="results" aria-labelledby="results-title">
    <h2 id="results-title" class="paper-section-title">Results</h2>
    <p class="paper-section-intro">The evaluation covers sunny, cloudy, rainy, night, soiled, and unusual scenes collected over ten days in Ningbo. The proposed method outperforms the compared approaches and remains below 3 cm average error in every tested condition.</p>

    <div class="paper-results-grid">
      <figure class="paper-figure">
        <img src="{{ '/images/projects/water-level-detection/comparison-results.png' | relative_url }}" alt="Performance comparison and scene-specific water-level recognition results">
        <figcaption>Comparison with previous methods and performance across six environmental conditions.</figcaption>
      </figure>
      <figure class="paper-figure">
        <img src="{{ '/images/projects/water-level-detection/ablation-results.png' | relative_url }}" alt="Ablation study of improved YOLOv5m and the context-assisted strategy">
        <figcaption>Ablation study of the improved model and context-assisted strategy.</figcaption>
      </figure>
    </div>
  </section>

  <section class="paper-section paper-section--soft" id="citation" aria-labelledby="citation-title">
    <div class="paper-container paper-citation">
      <div class="paper-citation__heading">
        <h2 id="citation-title" class="paper-section-title">Citation</h2>
        <button type="button" data-copy-citation>Copy BibTeX</button>
      </div>
      <pre><code id="paper-bibtex">@article{li2024complex,
  title   = {A Complex Environmental Water-Level Detection Method Based on Improved YOLOv5m},
  author  = {Li, Jiadong and Tong, Chunya and Yuan, Hongxing and Huang, Wennan},
  journal = {Sensors},
  volume  = {24},
  number  = {16},
  pages   = {5235},
  year    = {2024},
  doi     = {10.3390/s24165235}
}</code></pre>
    </div>
  </section>

  <footer class="paper-footer">
    <div class="paper-container">
      <span>Water-Level Detection · 2024</span>
      <a href="{{ '/' | relative_url }}">Jiadong Li</a>
    </div>
  </footer>
</main>

<script>
  document.querySelector('[data-copy-citation]')?.addEventListener('click', async function () {
    const text = document.getElementById('paper-bibtex')?.innerText;
    if (!text) return;
    try {
      await navigator.clipboard.writeText(text);
      this.textContent = 'Copied';
      window.setTimeout(() => { this.textContent = 'Copy BibTeX'; }, 1600);
    } catch (error) {
      this.textContent = 'Select and copy';
    }
  });
</script>
