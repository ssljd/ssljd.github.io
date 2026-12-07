---
layout: project
title: "Research System"
permalink: /projects/research-system/
collection: portfolio
date: 2026-10-11
author_profile: false
excerpt: "A local-first research intelligence platform for collecting, verifying, organizing, and analysing evidence."
header:
  teaser: projects/research-system/teaser.svg
---

<main class="software-project" id="research-system">
  <nav class="software-nav" aria-label="Project navigation">
    <div class="software-container software-nav__inner">
      <a class="software-brand" href="{{ '/' | relative_url }}" aria-label="Jiadong Li home">
        <span>RS</span><strong>Research System</strong>
      </a>
      <div>
        <a href="#overview">Overview</a>
        <a href="#workflow">Workflow</a>
        <a href="#architecture">Architecture</a>
        <a href="#engineering">Engineering</a>
      </div>
    </div>
  </nav>

  <header class="software-hero">
    <div class="software-container software-hero__grid">
      <div class="software-hero__copy">
        <p class="software-kicker">Software engineering project</p>
        <h1>A local-first workspace for <em>evidence-driven research.</em></h1>
        <p class="software-hero__lead">Research System unifies source collection, document verification, AI-assisted analysis, and research-library management in one traceable desktop workflow.</p>
        <div class="software-actions">
          <a class="software-button software-button--primary" href="#workflow">Explore the workflow</a>
          <a class="software-button" href="#architecture">System architecture</a>
        </div>
        <ul class="software-tech" aria-label="Core technologies">
          <li>React</li><li>TypeScript</li><li>FastAPI</li><li>SQLAlchemy</li><li>SQLite</li>
        </ul>
      </div>

      <div class="software-window" aria-label="Research System interface preview">
        <div class="software-window__bar"><i></i><i></i><i></i><span>Research System · localhost</span></div>
        <div class="software-window__body">
          <aside class="software-sidebar">
            <div class="software-sidebar__brand"><b>Research</b><small>SYSTEM</small></div>
            <strong class="is-active"><span>⌂</span>总览</strong>
            <strong><span>▦</span>信息采集</strong>
            <small>科技论文</small><small>财经信息</small><small>机构跟踪</small>
            <strong><span>✦</span>智能体 AI</strong>
            <strong><span>▤</span>研究资料库</strong>
            <strong><span>♲</span>回收站</strong>
          </aside>
          <div class="software-dashboard">
            <div class="software-dashboard__heading">
              <div><small>RESEARCH WORKSPACE</small><h2>研究总览</h2></div>
              <span><i></i>本地服务已连接</span>
            </div>
            <div class="software-metrics">
              <article><small>已验证论文来源</small><strong>11</strong></article>
              <article><small>机构目录</small><strong>82</strong></article>
              <article><small>AI 服务商预设</small><strong>8+</strong></article>
            </div>
            <div class="software-dashboard__grid">
              <section>
                <header><strong>证据处理流程</strong><span>ACTIVE</span></header>
                <ol>
                  <li class="is-done"><i></i><span><b>来源发现</b><small>受控来源与研究范围</small></span></li>
                  <li class="is-done"><i></i><span><b>核验与去重</b><small>标题、PDF、身份与版本</small></span></li>
                  <li><i></i><span><b>AI 分析</b><small>版本化提示词与结果审计</small></span></li>
                </ol>
              </section>
              <section>
                <header><strong>研究资料</strong><span>LOCAL</span></header>
                <div class="software-document"><i></i><span><b>Verified paper</b><small>PDF · metadata · provenance</small></span></div>
                <div class="software-document"><i></i><span><b>Analysis report</b><small>Markdown · prompt fingerprint</small></span></div>
                <div class="software-document"><i></i><span><b>Monthly synthesis</b><small>Linked evidence · traceable input</small></span></div>
              </section>
            </div>
          </div>
        </div>
      </div>
    </div>
  </header>

  <section class="software-facts" aria-label="Current implementation facts">
    <div class="software-container">
      <article><strong>15</strong><span>full-text paper providers registered</span></article>
      <article><strong>11</strong><span>providers validated end to end</span></article>
      <article><strong>82</strong><span>research institutions catalogued</span></article>
      <article><strong>5</strong><span>official financial RSS feeds enabled</span></article>
    </div>
  </section>

  <section class="software-section software-overview" id="overview">
    <div class="software-container software-heading-split">
      <p class="software-label">Overview</p>
      <div>
        <h2>Research has a provenance problem.</h2>
        <p>Useful evidence arrives through repositories, proceedings, official feeds, institution pages, and local files. Research System treats that material as a controlled lifecycle—not a folder of disconnected downloads.</p>
      </div>
    </div>
    <div class="software-container software-evidence-chain">
      <article><span>Source</span><strong>Where did it come from?</strong><p>Each adapter has a declared host, role, request boundary, and validation state.</p></article>
      <i></i>
      <article><span>Identity</span><strong>Is it the same work?</strong><p>DOI, official URL, normalized title, authors, and publication time support layered deduplication.</p></article>
      <i></i>
      <article><span>Analysis</span><strong>How was this result made?</strong><p>Generated reports retain their source links, function version, and prompt fingerprint.</p></article>
    </div>
  </section>

  <section class="software-section software-workflow" id="workflow">
    <div class="software-container">
      <div class="software-section-heading">
        <p class="software-label">End-to-end workflow</p>
        <h2>One evidence chain, from discovery to synthesis.</h2>
        <p>Every stage adds context while preserving the link to the original material.</p>
      </div>
      <div class="software-flow">
        <article><span>Define</span><h3>Set the research scope</h3><p>Choose directions, time windows, active sources, and execution mode.</p></article>
        <article><span>Collect</span><h3>Read controlled sources</h3><p>Dedicated adapters collect academic metadata, PDFs, and official feed entries.</p></article>
        <article><span>Verify</span><h3>Validate and deduplicate</h3><p>Identity, document type, title, file integrity, and possible duplicates are checked.</p></article>
        <article><span>Analyse</span><h3>Run versioned AI tasks</h3><p>Selected functions produce paper summaries, reports, and research conversations.</p></article>
        <article><span>Preserve</span><h3>Review linked outputs</h3><p>Originals and analyses remain connected inside a recoverable local library.</p></article>
      </div>
    </div>
  </section>

  <section class="software-section software-module">
    <div class="software-container software-module__grid">
      <div class="software-module__copy">
        <p class="software-label">Source governance</p>
        <h2>Availability does not imply approval.</h2>
        <p>Every academic source has a separate implementation, validation, authorization, and rotation state. A registered source cannot run merely because an endpoint exists.</p>
        <ul>
          <li>Fixed hosts and reviewed document paths</li>
          <li>Metadata and PDF validation kept separate</li>
          <li>Rate limits, audit records, and explicit activation</li>
          <li>No unverified mirror fallback or access-control bypass</li>
        </ul>
      </div>
      <div class="software-ledger" aria-label="Academic source status">
        <header><span>SOURCE LEDGER</span><small>current implementation</small></header>
        <div class="is-ready"><span><i></i>Validated full-text providers</span><strong>11</strong></div>
        <div class="is-paused"><span><i></i>Implemented, validation paused</span><strong>4</strong></div>
        <div class="is-index"><span><i></i>Discovery / metadata services</span><strong>2</strong></div>
        <div class="is-pending"><span><i></i>Pending publication indexes</span><strong>3</strong></div>
        <p><strong>Default rule</strong> Unverified sources remain disabled.</p>
      </div>
    </div>
  </section>

  <section class="software-section software-module software-module--dark">
    <div class="software-container software-module__grid software-module__grid--reverse">
      <div class="software-ai-route" aria-label="AI task execution route">
        <header><span>AI TASK ROUTE</span><small>configuration + audit</small></header>
        <div><small>FUNCTION</small><strong>Paper synthesis</strong><code>versioned prompt</code></div>
        <i></i>
        <div><small>PROVIDER</small><strong>User-selected model</strong><code>protected credential</code></div>
        <i></i>
        <div><small>OUTPUT</small><strong>Markdown report</strong><code>linked evidence</code></div>
        <footer><span>Prompt fingerprint retained</span><span>Input provenance retained</span></footer>
      </div>
      <div class="software-module__copy">
        <p class="software-label">AI workspace</p>
        <h2>AI is configurable infrastructure, not a hidden shortcut.</h2>
        <p>Providers, models, functions, prompt text, task bindings, and outputs remain separate. Earlier results keep their execution context when the active model changes.</p>
        <ul>
          <li>Multiple provider and protocol presets</li>
          <li>Versioned prompt files and audit fingerprints</li>
          <li>Streaming conversations isolated from the library</li>
          <li>Operating-system credential storage by default</li>
        </ul>
      </div>
    </div>
  </section>

  <section class="software-section software-library">
    <div class="software-container software-heading-split">
      <p class="software-label">Research library</p>
      <div>
        <h2>Original evidence and derived analysis stay connected.</h2>
        <p>The library separates source material from generated research while preserving relationships between papers, summaries, monthly syntheses, financial analyses, and technology reports.</p>
      </div>
    </div>
    <div class="software-container software-library__map">
      <section><header><span>ORIGINAL MATERIAL</span><small>source identity</small></header><div><b>Scientific papers</b><small>PDF · metadata · source</small></div><div><b>Financial information</b><small>Official news and policy feeds</small></div><div><b>Technology materials</b><small>Institution and research updates</small></div></section>
      <div><i></i><span>linked provenance</span><i></i></div>
      <section class="is-analysis"><header><span>RESEARCH ANALYSIS</span><small>versioned output</small></header><div><b>Paper summaries</b><small>Markdown · prompt fingerprint</small></div><div><b>Monthly syntheses</b><small>Input set hash · linked reports</small></div><div><b>Thematic reports</b><small>Structured research artifacts</small></div></section>
    </div>
  </section>

  <section class="software-section software-architecture" id="architecture">
    <div class="software-container">
      <div class="software-section-heading"><p class="software-label">System architecture</p><h2>A modular monolith with explicit boundaries.</h2><p>Domain decisions remain independent from HTTP clients, databases, filesystems, and AI providers while the complete system stays straightforward to run locally.</p></div>
      <div class="software-architecture__diagram" aria-label="Research System architecture">
        <div class="software-architecture__node is-client"><small>CLIENT</small><strong>React + TypeScript</strong><span>Independent research workspace</span></div>
        <i></i>
        <div class="software-architecture__node"><small>API</small><strong>FastAPI</strong><span>Validation · permissions · HTTP mapping</span></div>
        <i></i>
        <div class="software-architecture__services"><div><small>APPLICATION</small><strong>Collection</strong></div><div><small>APPLICATION</small><strong>Verification</strong></div><div><small>APPLICATION</small><strong>AI runtime</strong></div><div><small>APPLICATION</small><strong>Library lifecycle</strong></div></div>
        <i></i>
        <div class="software-architecture__node is-domain"><small>DOMAIN</small><strong>Entities · repository protocols · business invariants</strong><span>Framework-independent decision layer</span></div>
        <i></i>
        <div class="software-architecture__services is-infrastructure"><div><small>INFRASTRUCTURE</small><strong>SQLAlchemy</strong></div><div><small>INFRASTRUCTURE</small><strong>Source adapters</strong></div><div><small>INFRASTRUCTURE</small><strong>Document store</strong></div><div><small>INFRASTRUCTURE</small><strong>AI providers</strong></div></div>
        <footer><span>SQLite / WAL</span><span>PDF + Markdown</span><span>Configuration + audit</span></footer>
      </div>
    </div>
  </section>

  <section class="software-section software-engineering" id="engineering">
    <div class="software-container software-heading-split">
      <p class="software-label">Engineering decisions</p>
      <div><h2>Designed for trust before scale.</h2><p>The system favours explicit control, recoverability, and inspectable state over hidden automation.</p></div>
    </div>
    <div class="software-container software-decisions">
      <article><span>Local-first</span><h3>Keep research data on the user’s machine.</h3><p>SQLite, PDFs, Markdown reports, prompts, and conversations live in ignored local storage. External AI use is opt-in.</p></article>
      <article><span>Human in the loop</span><h3>Require intent at consequential boundaries.</h3><p>Users choose active sources, execution mode, AI functions, storage location, recovery, and permanent deletion.</p></article>
      <article><span>Recoverable lifecycle</span><h3>Separate removal from destruction.</h3><p>A shared recycle bin supports restoration, while permanent deletion requires an exact confirmation token.</p></article>
      <article><span>Independent runtime</span><h3>Keep the product boundary clear.</h3><p>The software owns its frontend, backend, database migrations, ports, and runtime configuration.</p></article>
    </div>
    <div class="software-container software-boundaries">
      <div><p class="software-label">Current boundaries</p><h2>What the system does not claim.</h2></div>
      <ul><li><strong>Local single-user scope.</strong> It is not presented as a hosted multi-tenant service.</li><li><strong>Runtime-bound automation.</strong> Scheduled collection does not continue while the local service is shut down.</li><li><strong>Validation over coverage.</strong> Four implemented paper providers remain disabled where live checks did not pass.</li><li><strong>No PDF redistribution.</strong> Documents remain local and subject to their original rights.</li></ul>
    </div>
  </section>

  <footer class="software-footer">
    <div class="software-container"><span><b>Research System</b><small>Software engineering project</small></span><div><a href="{{ '/portfolio/' | relative_url }}">All projects</a><a href="{{ '/' | relative_url }}">Jiadong Li</a></div></div>
  </footer>
</main>
