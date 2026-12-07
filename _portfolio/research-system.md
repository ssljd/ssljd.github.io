---
layout: project
title: "Research System"
permalink: /projects/research-system/
collection: portfolio
date: 2026-10-11
author_profile: false
excerpt: "A local-first system for research collection, verification, AI-assisted analysis, and knowledge management."
header:
  teaser: projects/research-system/teaser.svg
---

<main class="software-project" id="research-system">
  <nav class="rs-nav" aria-label="Project navigation">
    <div class="rs-container rs-nav__inner">
      <a class="rs-brand" href="{{ '/' | relative_url }}" aria-label="Back to Jiadong Li's homepage">
        <span aria-hidden="true">R</span>
        <strong>Research System</strong>
      </a>
      <div class="rs-nav__links">
        <a href="#overview">Overview</a>
        <a href="#features">Features</a>
        <a href="#workflow">Workflow</a>
        <a href="#architecture">Architecture</a>
        <a href="#engineering">Engineering</a>
      </div>
    </div>
  </nav>

  <header class="rs-hero">
    <div class="rs-container rs-hero__grid">
      <div class="rs-hero__copy">
        <p class="rs-eyebrow"><span></span> A local-first research workspace</p>
        <h1>From scattered evidence to <em>traceable research.</em></h1>
        <p class="rs-hero__lead">Research System is local software that brings paper and industry-information collection, document verification, AI-assisted analysis, and research-library management into one coherent workflow.</p>
        <div class="rs-actions">
          <a class="rs-button rs-button--primary" href="#features">Explore the features</a>
          <a class="rs-button" href="#architecture">View the architecture</a>
        </div>
        <ul class="rs-hero__principles" aria-label="Project principles">
          <li><i></i>Research data stays local</li>
          <li><i></i>AI services are user-selected</li>
          <li><i></i>Sources and analyses remain linked</li>
        </ul>
      </div>

      <div class="rs-product" aria-label="Research System product interface illustration">
        <div class="rs-product__chrome">
          <span></span><span></span><span></span>
          <small>Research System · local workspace</small>
        </div>
        <div class="rs-product__body">
          <aside class="rs-product__sidebar">
            <div class="rs-product__logo"><b>Research</b><small>SYSTEM</small></div>
            <div class="is-active"><i></i><span>Overview</span></div>
            <div><i></i><span>Collection</span></div>
            <small>Scientific papers</small><small>Financial information</small><small>Institution tracking</small>
            <div><i></i><span>Agentic AI</span></div>
            <div><i></i><span>Research library</span></div>
            <div><i></i><span>Recycle bin</span></div>
          </aside>
          <div class="rs-product__workspace">
            <header>
              <div><small>RESEARCH WORKSPACE</small><strong>Research overview</strong></div>
              <span><i></i>Local service connected</span>
            </header>
            <div class="rs-product__metrics">
              <article><span>Paper sources</span><strong>11</strong><small>validated</small></article>
              <article><span>Institutions</span><strong>82</strong><small>catalogued</small></article>
              <article><span>Official feeds</span><strong>5</strong><small>financial RSS</small></article>
            </div>
            <div class="rs-product__panels">
              <section>
                <header><strong>Current research task</strong><span>ACTIVE</span></header>
                <div class="rs-task is-done"><i></i><p><b>Source collection</b><small>Read approved sources</small></p></div>
                <div class="rs-task is-done"><i></i><p><b>Verify and deduplicate</b><small>Check identity, title, and PDF</small></p></div>
                <div class="rs-task"><i></i><p><b>AI analysis</b><small>Use the bound prompt version</small></p></div>
              </section>
              <section>
                <header><strong>Recent outputs</strong><span>LOCAL</span></header>
                <div class="rs-file"><i></i><p><b>Verified paper</b><small>PDF · metadata · provenance</small></p></div>
                <div class="rs-file"><i></i><p><b>Paper analysis</b><small>Markdown · prompt fingerprint</small></p></div>
                <div class="rs-file"><i></i><p><b>Monthly synthesis</b><small>Linked papers · input record</small></p></div>
              </section>
            </div>
          </div>
        </div>
      </div>
    </div>
  </header>

  <section class="rs-facts" aria-label="Current implementation facts">
    <div class="rs-container">
      <article><strong>15</strong><span>open paper sources registered</span></article>
      <article><strong>11</strong><span>sources validated end to end</span></article>
      <article><strong>82</strong><span>research institutions catalogued</span></article>
      <article><strong>5</strong><span>official financial RSS feeds integrated</span></article>
    </div>
  </section>

  <section class="rs-section rs-overview" id="overview">
    <div class="rs-container">
      <div class="rs-heading rs-heading--split">
        <p class="rs-label">Why this system exists</p>
        <div>
          <h2>The hard part of research is rarely finding a single document.</h2>
          <p>The real cost lies in collecting material continuously, reconciling versions, removing duplicates, recording provenance, and ensuring that later analysis can be traced back to its source. Research System turns those repetitive tasks into an inspectable and recoverable local workflow.</p>
        </div>
      </div>

      <div class="rs-problems">
        <article>
          <span class="rs-problems__mark" aria-hidden="true"></span>
          <h3>Evidence is scattered across many entry points</h3>
          <p>Paper repositories, conference sites, institution pages, official feeds, and local files are disconnected, forcing researchers to switch contexts repeatedly.</p>
        </article>
        <article>
          <span class="rs-problems__mark" aria-hidden="true"></span>
          <h3>Duplicates and versions are difficult to reconcile</h3>
          <p>The same work may appear as a preprint, a published version, and several URLs. File names alone cannot establish identity reliably.</p>
        </article>
        <article>
          <span class="rs-problems__mark" aria-hidden="true"></span>
          <h3>Analysis often loses its execution context</h3>
          <p>Without the source document, prompt, and function version, an AI-generated conclusion is difficult to review or extend.</p>
        </article>
      </div>

      <div class="rs-answer">
        <span>The central idea</span>
        <p>Every analysis should lead back to its source material, and every source should retain its identity, provenance, and processing state.</p>
      </div>
    </div>
  </section>

  <section class="rs-section rs-features" id="features">
    <div class="rs-container">
      <div class="rs-heading">
        <p class="rs-label">Core capabilities</p>
        <h2>A complete path from source collection to research preservation.</h2>
        <p>Features are organised around real research tasks, so users do not need to understand the system's internal architecture before getting started.</p>
      </div>

      <div class="rs-feature-grid">
        <article class="rs-feature rs-feature--wide">
          <div class="rs-feature__copy">
            <span>Information collection</span>
            <h3>Manage paper and research-information sources in one place</h3>
            <p>Collect scientific papers by research direction, time window, and enabled source while also managing official financial information and updates from selected research institutions.</p>
            <ul><li>Paper-source rotation</li><li>Official RSS feeds</li><li>Institution channel catalogue</li></ul>
          </div>
          <div class="rs-source-preview" aria-label="Source configuration illustration">
            <header><span>Source configuration</span><small>validated entries only</small></header>
            <div><i class="is-green"></i><span><b>Open paper sources</b><small>full text and metadata</small></span><em>Enabled</em></div>
            <div><i class="is-blue"></i><span><b>Official financial RSS</b><small>news, policy, and industry data</small></span><em>Manual</em></div>
            <div><i class="is-gold"></i><span><b>Research institutions</b><small>user-selected channels</small></span><em>Configurable</em></div>
          </div>
        </article>

        <article class="rs-feature">
          <span>Document verification</span>
          <h3>Identify the same work and prevent duplicate storage</h3>
          <p>Check DOI, official URL, normalised title, authors, publication time, and file integrity while recording uncertain matches for review.</p>
          <div class="rs-checklist"><i></i><i></i><i></i><i></i><i></i><span>Identity and file checks</span></div>
        </article>

        <article class="rs-feature rs-feature--dark">
          <span>AI-assisted analysis</span>
          <h3>Change the model without losing how a result was produced</h3>
          <p>Providers, models, prompts, and task bindings are configured separately. Reports retain their input provenance and prompt fingerprint.</p>
          <div class="rs-ai-line"><b>Source paper</b><i></i><b>Versioned task</b><i></i><b>Analysis report</b></div>
        </article>

        <article class="rs-feature rs-feature--library">
          <span>Research library</span>
          <h3>Keep original material separate from derived analysis, but connected</h3>
          <p>Papers, financial information, and technology material remain original evidence. Paper summaries, monthly syntheses, and thematic reports are stored as research analysis.</p>
          <div class="rs-library-preview">
            <div><small>Original material</small><b>PDFs</b><b>News</b><b>Institution material</b></div>
            <i></i>
            <div><small>Research analysis</small><b>Paper summaries</b><b>Monthly syntheses</b><b>Thematic reports</b></div>
          </div>
        </article>

        <article class="rs-feature">
          <span>Safety and recovery</span>
          <h3>Preserve a recovery path before destroying research data</h3>
          <p>A shared recycle bin supports restoration, and permanent deletion requires exact confirmation. API keys are stored in the operating-system credential store by default.</p>
          <div class="rs-safety"><span>Local storage</span><span>Recycle bin</span><span>Explicit confirmation</span></div>
        </article>
      </div>
    </div>
  </section>

  <section class="rs-section rs-workflow" id="workflow">
    <div class="rs-container">
      <div class="rs-heading rs-heading--split">
        <p class="rs-label">A practical workflow</p>
        <div>
          <h2>How does one research task move through the system?</h2>
          <p>The example below uses “UAV-based building inspection” to show the complete journey from topic definition to a reviewable report. It illustrates the workflow rather than limiting the system to this research domain.</p>
        </div>
      </div>

      <div class="rs-workflow__track">
        <article><span>Define</span><h3>Set the research scope</h3><p>Enter the direction, keywords, time window, and sources to be used.</p></article>
        <article><span>Collect</span><h3>Read controlled sources</h3><p>Collect paper metadata, PDFs, and related institution or industry information.</p></article>
        <article><span>Verify</span><h3>Establish document identity</h3><p>Check titles, identifiers, version relationships, and file integrity.</p></article>
        <article><span>Analyse</span><h3>Run the selected AI task</h3><p>Use the configured model and prompt to produce a paper summary or thematic analysis.</p></article>
        <article><span>Preserve</span><h3>Review and archive the result</h3><p>Store the source, metadata, and analysis together in the local research library.</p></article>
      </div>

      <div class="rs-workflow__result">
        <div>
          <span>The result is not another download folder</span>
          <h3>It is a set of research outputs that can be searched, reviewed, and extended.</h3>
        </div>
        <ul>
          <li><i></i>Original PDFs with provenance</li>
          <li><i></i>Structured paper metadata</li>
          <li><i></i>Markdown reports with execution records</li>
          <li><i></i>A local library organised by research direction</li>
        </ul>
      </div>
    </div>
  </section>

  <section class="rs-section rs-architecture" id="architecture">
    <div class="rs-container">
      <div class="rs-heading">
        <p class="rs-label">System architecture</p>
        <h2>Clear boundaries without making local operation complicated.</h2>
        <p>The system uses a frontend-backend modular monolith. Business rules do not directly depend on the web framework, database driver, or a specific AI provider, allowing components to be tested and replaced independently.</p>
      </div>

      <div class="rs-architecture__layout">
        <div class="rs-architecture__diagram" aria-label="Research System layered architecture">
          <div class="rs-layer rs-layer--client">
            <small>CLIENT</small><strong>React + TypeScript</strong><span>Overview · collection · AI workspace · research library</span>
          </div>
          <i class="rs-connector"></i>
          <div class="rs-layer rs-layer--api">
            <small>API</small><strong>FastAPI</strong><span>Input validation · access boundaries · HTTP mapping</span>
          </div>
          <i class="rs-connector"></i>
          <div class="rs-layer-group">
            <div><small>APPLICATION</small><strong>Collection</strong></div>
            <div><small>APPLICATION</small><strong>Verification</strong></div>
            <div><small>APPLICATION</small><strong>AI tasks</strong></div>
            <div><small>APPLICATION</small><strong>Library lifecycle</strong></div>
          </div>
          <i class="rs-connector"></i>
          <div class="rs-layer rs-layer--domain">
            <small>DOMAIN</small><strong>Entities · repository protocols · business rules</strong><span>A framework-independent decision layer</span>
          </div>
          <i class="rs-connector"></i>
          <div class="rs-layer-group rs-layer-group--infra">
            <div><small>INFRASTRUCTURE</small><strong>SQLAlchemy</strong></div>
            <div><small>INFRASTRUCTURE</small><strong>Source adapters</strong></div>
            <div><small>INFRASTRUCTURE</small><strong>Document store</strong></div>
            <div><small>INFRASTRUCTURE</small><strong>AI providers</strong></div>
          </div>
          <footer><span>SQLite / WAL</span><span>PDF + Markdown</span><span>Local configuration and audit records</span></footer>
        </div>

        <aside class="rs-architecture__notes">
          <article><span>Why a modular monolith?</span><p>For local single-user software, it is simpler to install and maintain than microservices while still preserving explicit code boundaries.</p></article>
          <article><span>Why isolate the domain layer?</span><p>Collection, verification, and lifecycle rules remain independent of FastAPI and SQLite, making them easier to test and leaving room to replace infrastructure later.</p></article>
          <article><span>Why keep adapters separate?</span><p>Paper sources and AI providers change frequently. Independent adapters prevent one external integration from destabilising the entire system.</p></article>
        </aside>
      </div>
    </div>
  </section>

  <section class="rs-section rs-engineering" id="engineering">
    <div class="rs-container">
      <div class="rs-heading rs-heading--split">
        <p class="rs-label">Engineering approach</p>
        <div>
          <h2>Establish control, recoverability, and inspectable state before expanding automation.</h2>
          <p>Research System currently targets local, single-user research. It distinguishes clearly between what is implemented, what has been validated, and what is not yet available, so experimental modules are not presented as production capabilities.</p>
        </div>
      </div>

      <div class="rs-engineering__grid">
        <article><span>Local first</span><h3>Users retain their own research data</h3><p>SQLite data, PDFs, Markdown reports, prompts, and conversations live in local runtime storage. External AI is enabled only when configured by the user.</p></article>
        <article><span>Human in the loop</span><h3>Consequential operations require intent</h3><p>Source activation, AI tasks, storage locations, restoration, and permanent deletion preserve explicit user-control boundaries.</p></article>
        <article><span>Traceable execution</span><h3>Provenance and execution context are retained</h3><p>Research outputs link back to source material and keep the function version, prompt fingerprint, and required input records.</p></article>
        <article><span>Replaceable integrations</span><h3>Sources and models connect through adapters</h3><p>Paper entry points, document storage, and AI providers remain separate from core business logic, allowing independent verification and replacement.</p></article>
      </div>

      <div class="rs-status">
        <div class="rs-status__heading"><p class="rs-label">Implementation status</p><h2>Current capabilities and boundaries</h2></div>
        <div class="rs-status__table" role="table" aria-label="Current implementation status">
          <div role="row"><span role="cell">Paper collection and source rotation</span><strong role="cell" class="is-ready">Implemented</strong><small role="cell">11 full-text sources validated end to end</small></div>
          <div role="row"><span role="cell">PDF verification and layered deduplication</span><strong role="cell" class="is-ready">Implemented</strong><small role="cell">Identifiers, titles, authors, dates, and version relationships</small></div>
          <div role="row"><span role="cell">AI summaries and research reports</span><strong role="cell" class="is-ready">Implemented</strong><small role="cell">Requires a user-configured external model service</small></div>
          <div role="row"><span role="cell">Research library and recycle bin</span><strong role="cell" class="is-ready">Implemented</strong><small role="cell">Originals, analyses, restoration, and permanent deletion</small></div>
          <div role="row"><span role="cell">Institution and financial-information collection</span><strong role="cell" class="is-progress">Phased validation</strong><small role="cell">Automation is limited to validated official entry points</small></div>
          <div role="row"><span role="cell">Hosted multi-user service</span><strong role="cell" class="is-limit">Not supported</strong><small role="cell">The current product is local, single-user research software</small></div>
        </div>
      </div>

      <div class="rs-boundary">
        <strong>Operating boundaries</strong>
        <p>The system does not bypass source access controls or redistribute paper PDFs. Scheduled collection depends on the local service being active, and sources without live validation remain disabled.</p>
      </div>
    </div>
  </section>

  <footer class="rs-footer">
    <div class="rs-container">
      <div><span>Research System</span><small>Local collection, AI-assisted analysis, and research-output management</small></div>
      <nav aria-label="Footer navigation"><a href="{{ '/portfolio/' | relative_url }}">All projects</a><a href="{{ '/' | relative_url }}">Jiadong Li</a></nav>
    </div>
  </footer>
</main>
