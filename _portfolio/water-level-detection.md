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
    <p>The existing methods for water-level recognition often suffer from inaccurate readings in complex environments, which limits their practicality and reliability. In this paper, we propose a novel approach that combines an improved version of the YOLOv5m model with contextual knowledge for water-level identification.</p>
    <p>We employ the adaptive threshold Canny operator and Hough transform for skew detection and correction of water-level images. The improved YOLOv5m model is employed to extract the water-level gauge from the input image, followed by refinement of the segmentation results using contextual priors. Additionally, we utilize a linear regression model to predict the water-level value based on the pixel height of the water-level gauge.</p>
    <p>Extensive experiments conducted in real-world environments encompassing daytime, nighttime, occlusion, and lighting variations demonstrate that our proposed method achieves an average error of less than 2 cm.</p>

    <div class="paper-contributions">
      <article>
        <h3>Automatic gauge correction</h3>
        <p>Adaptive-threshold Canny edges and Hough lines detect gauge skew before affine correction.</p>
      </article>
      <article>
        <h3>Robust gauge segmentation</h3>
        <p>The improved YOLOv5m extracts and segments the water-level gauge from the corrected image.</p>
      </article>
      <article>
        <h3>Context-assisted prediction</h3>
        <p>Contextual priors refine the detected height before linear regression predicts the water level.</p>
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
        <p>Object detection extracts the gauge region. Median-based adaptive Canny thresholds (σ = 0.33) and Hough lines estimate its tilt before affine correction.</p>
      </article>
      <article>
        <h3>Gauge segmentation</h3>
        <p>The improved YOLOv5m replaces selected C3 modules with Bottleneck modules to reduce parameters and computational complexity while preventing overfitting.</p>
      </article>
      <article>
        <h3>Context assistance</h3>
        <p>The height difference between consecutive frames is compared with a threshold to detect and adjust abnormal readings caused by nighttime obstruction.</p>
      </article>
      <article>
        <h3>Level estimation</h3>
        <p>A least-squares linear-regression model maps normalized gauge height to the final water-level value using y = wx + b.</p>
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
    <p class="paper-section-intro">Comparative experiments evaluate the proposed method against traditional image-processing methods and previous state-of-the-art approaches under six environmental conditions.</p>

    <div class="paper-dataset">
      <article>
        <h3>Dataset</h3>
        <p>Images were collected at a location in Ningbo over 10 days at five-minute intervals. The dataset contains 2,556 images: the first 1,776 images are used as training data and the final 780 images as testing data.</p>
      </article>
      <article>
        <h3>Environmental conditions</h3>
        <p>The captured images span sunny, cloudy, rainy, and typhoon weather from day to night, including rapid water-level changes, nighttime obstruction, lighting variation, and mud blockage.</p>
      </article>
      <article>
        <h3>Comparison</h3>
        <p>The proposed method achieves a 1.7 cm average error and 46% of readings within 1 cm—21 percentage points higher and 0.2 cm lower in average error than the second-best method.</p>
      </article>
    </div>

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
