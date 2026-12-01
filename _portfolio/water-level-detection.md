---
layout: project
title: "A Complex Environmental Water-Level Detection Method Based on Improved YOLOv5m"
permalink: /projects/water-level-detection/
collection: portfolio
date: 2024-08-13
author_profile: false
excerpt: "Robust, camera-based water-level recognition for daylight, night, rain, occlusion, and soiling."
header:
  teaser: projects/water-level-detection/method-pipeline.jpg
---

<main class="research-project" id="project-main">
  <nav class="project-nav" aria-label="Project navigation">
    <a class="project-nav__brand" href="{{ '/' | relative_url }}" aria-label="Jiadong Li homepage">JL</a>
    <div class="project-nav__links">
      <a href="#method">Method</a>
      <a href="#results">Results</a>
      <a href="#citation">Citation</a>
    </div>
    <a class="project-nav__source" href="https://github.com/ssljd/Water-Level-Detection">View source</a>
  </nav>

  <header class="project-hero">
    <div class="project-hero__content">
      <p class="project-eyebrow">Computer vision · Water monitoring · Sensors 2024</p>
      <h1>A Complex Environmental<br><em>Water-Level Detection</em> Method</h1>
      <p class="project-deck">An improved YOLOv5m pipeline that recognizes water levels reliably across daylight, night, rain, occlusion, soiling, and sudden illumination changes.</p>

      <div class="project-authors" aria-label="Authors">
        <span><strong>Jiadong Li</strong><sup>1</sup></span>
        <span>Chunya Tong<sup>1</sup></span>
        <span>Hongxing Yuan<sup>1</sup></span>
        <span>Wennan Huang<sup>2</sup></span>
      </div>
      <p class="project-affiliations"><sup>1</sup> School of Cyber Science and Engineering · <sup>2</sup> School of Electronic and Information Engineering<br>Ningbo University of Technology, China</p>

      <div class="project-actions">
        <a class="project-button project-button--primary" href="{{ '/files/water-level-detection-paper.pdf' | relative_url }}">Read paper</a>
        <a class="project-button" href="https://doi.org/10.3390/s24165235">Publisher</a>
        <a class="project-button" href="https://github.com/ssljd/Water-Level-Detection">Code</a>
      </div>
    </div>

    <div class="project-hero__graphic" aria-hidden="true">
      <span class="project-gauge project-gauge--one"></span>
      <span class="project-gauge project-gauge--two"></span>
      <span class="project-gauge project-gauge--three"></span>
      <div class="project-waterline"><span>1.7 cm</span></div>
      <p>Average error<br>across complex scenes</p>
    </div>
  </header>

  <section class="project-metrics" aria-label="Key results">
    <div><strong>2,556</strong><span>real-world images</span></div>
    <div><strong>1.7 cm</strong><span>overall average error</span></div>
    <div><strong>0.8 cm</strong><span>night average error</span></div>
    <div><strong>6</strong><span>environment conditions</span></div>
  </section>

  <section class="project-section project-abstract" aria-labelledby="abstract-title">
    <div class="project-section__label">Abstract</div>
    <div class="project-section__content">
      <h2 id="abstract-title">Reading the gauge when the environment gets difficult.</h2>
      <p class="project-lead">Existing vision-based water-level systems often become unreliable when a gauge tilts, lighting changes, dirt blocks the scale, or night imagery loses detail.</p>
      <p>This work combines adaptive-threshold Canny edges and Hough-line correction with an improved YOLOv5m segmentation model. A context-assisted strategy repairs implausible frame-to-frame changes, while linear regression converts the visible gauge height into a water-level value. Tests cover sunny, cloudy, rainy, night, soiled, and special conditions, achieving an overall average error of 1.7 cm.</p>
    </div>
  </section>

  <section class="project-demo" aria-labelledby="demo-title">
    <div class="project-demo__heading">
      <p class="project-section__label">Field demonstration</p>
      <h2 id="demo-title">Water-level recognition in motion</h2>
      <p>A recorded example of the detection pipeline operating on field imagery.</p>
    </div>
    <video controls playsinline preload="metadata">
      <source src="{{ '/water-level-detection-demo.mp4' | relative_url }}" type="video/mp4">
      Your browser does not support embedded video.
    </video>
  </section>

  <section class="project-section project-method" id="method" aria-labelledby="method-title">
    <div class="project-section__label">Method</div>
    <div class="project-section__content">
      <h2 id="method-title">A four-stage measurement pipeline.</h2>
      <div class="project-method__steps">
        <article>
          <span>Detect &amp; correct</span>
          <h3>Normalize the view</h3>
          <p>Extract the gauge region, estimate its tilt using adaptive Canny edges and Hough lines, then correct the image with an affine transform.</p>
        </article>
        <article>
          <span>Segment</span>
          <h3>Isolate the gauge</h3>
          <p>An improved YOLOv5m model reduces unnecessary parameters to limit overfitting while retaining multi-scale feature fusion.</p>
        </article>
        <article>
          <span>Stabilize</span>
          <h3>Use temporal context</h3>
          <p>A context-assisted strategy checks consecutive frames and compensates for occlusion or abrupt illumination changes.</p>
        </article>
        <article>
          <span>Measure</span>
          <h3>Predict the level</h3>
          <p>Linear regression maps the segmented gauge height to a physical water-level reading.</p>
        </article>
      </div>
    </div>
  </section>

  <figure class="project-figure project-figure--pipeline">
    <img src="{{ '/images/projects/water-level-detection/method-pipeline.jpg' | relative_url }}" alt="Pipeline showing gauge extraction, image correction, YOLOv5m segmentation, contextual adjustment, and linear-regression prediction">
    <figcaption><strong>System pipeline.</strong> From a raw camera frame to a corrected, segmented, and stabilized water-level estimate.</figcaption>
  </figure>

  <section class="project-network" aria-labelledby="network-title">
    <div class="project-network__copy">
      <p class="project-section__label">Model design</p>
      <h2 id="network-title">Improved YOLOv5m</h2>
      <p>The network preserves multi-scale detection through its backbone, FPN + PAN neck, and three prediction heads. Replacing selected C3 modules with lighter Bottleneck modules reduces model complexity and helps prevent overfitting on water-gauge imagery.</p>
      <div class="project-network__stat"><strong>0.918</strong><span>mAP@0.5–0.95, an improvement of 0.016 over the YOLOv5m baseline</span></div>
    </div>
    <figure>
      <img src="{{ '/images/projects/water-level-detection/model-architecture.jpg' | relative_url }}" alt="Architecture of the improved YOLOv5m network with backbone, head, and three prediction scales">
      <figcaption>Improved YOLOv5m network architecture.</figcaption>
    </figure>
  </section>

  <section class="project-results" id="results" aria-labelledby="results-title">
    <div class="project-results__intro">
      <p class="project-section__label">Evaluation</p>
      <h2 id="results-title">Reliable across changing conditions.</h2>
      <p>The method was evaluated on images gathered over ten days in Ningbo, spanning daytime and night, rain, cloud, soiling, and unusual events.</p>
    </div>

    <div class="project-bars" aria-label="Average error by environmental condition">
      <div><span>Sunny</span><i style="--value: 35%"></i><strong>0.9 cm</strong></div>
      <div><span>Cloudy</span><i style="--value: 73%"></i><strong>1.9 cm</strong></div>
      <div><span>Rainy</span><i style="--value: 85%"></i><strong>2.2 cm</strong></div>
      <div><span>Night</span><i style="--value: 31%"></i><strong>0.8 cm</strong></div>
      <div><span>Soiling</span><i style="--value: 88%"></i><strong>2.3 cm</strong></div>
      <div><span>Special</span><i style="--value: 31%"></i><strong>0.8 cm</strong></div>
    </div>

    <div class="project-result-images">
      <figure>
        <img src="{{ '/images/projects/water-level-detection/comparison-results.png' | relative_url }}" alt="Performance comparison and scene-specific water-level recognition results">
        <figcaption>Comparison with prior methods and results across six scene types.</figcaption>
      </figure>
      <figure>
        <img src="{{ '/images/projects/water-level-detection/ablation-results.png' | relative_url }}" alt="Ablation study of improved YOLOv5m and the context-assisted strategy">
        <figcaption>Ablation results show that both model improvement and context assistance contribute to accuracy.</figcaption>
      </figure>
    </div>
  </section>

  <section class="project-resources" aria-labelledby="resources-title">
    <div>
      <p class="project-section__label">Open resources</p>
      <h2 id="resources-title">Read it. Run it. Build on it.</h2>
    </div>
    <a href="{{ '/files/water-level-detection-paper.pdf' | relative_url }}"><span>Paper</span><strong>PDF · 5.9 MB</strong></a>
    <a href="https://github.com/ssljd/Water-Level-Detection"><span>Implementation</span><strong>Python · YOLOv5m</strong></a>
    <a href="https://doi.org/10.3390/s24165235"><span>Publication</span><strong>Sensors 24(16), 5235</strong></a>
  </section>

  <section class="project-citation" id="citation" aria-labelledby="citation-title">
    <div class="project-citation__heading">
      <p class="project-section__label">Citation</p>
      <h2 id="citation-title">Cite this work</h2>
      <button class="project-copy" type="button" data-copy-citation>Copy BibTeX</button>
    </div>
    <pre><code id="project-bibtex">@article{li2024complex,
  title   = {A Complex Environmental Water-Level Detection Method Based on Improved YOLOv5m},
  author  = {Li, Jiadong and Tong, Chunya and Yuan, Hongxing and Huang, Wennan},
  journal = {Sensors},
  volume  = {24},
  number  = {16},
  pages   = {5235},
  year    = {2024},
  doi     = {10.3390/s24165235}
}</code></pre>
  </section>

  <footer class="project-footer">
    <p>Water-Level Detection · Jiadong Li · 2024</p>
    <a href="{{ '/' | relative_url }}">Back to personal homepage</a>
  </footer>
</main>

<script>
  document.querySelector('[data-copy-citation]')?.addEventListener('click', async function () {
    const citation = document.getElementById('project-bibtex')?.innerText;
    if (!citation) return;
    try {
      await navigator.clipboard.writeText(citation);
      this.textContent = 'Copied';
      window.setTimeout(() => { this.textContent = 'Copy BibTeX'; }, 1800);
    } catch (error) {
      this.textContent = 'Select to copy';
    }
  });
</script>
