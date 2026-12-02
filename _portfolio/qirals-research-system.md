---
layout: project
title: "QIRALS Research System"
permalink: /projects/qirals-research-system/
collection: portfolio
date: 2026-10-11
author_profile: false
excerpt: "A local-first research intelligence workspace for collecting, verifying, organizing, and analysing evidence."
header:
  teaser: projects/qirals-research-system/teaser.svg
---

<main class="qirals-project" id="qirals-project">
  <nav class="qirals-nav" aria-label="Project navigation">
    <div class="qirals-container qirals-nav__inner">
      <a class="qirals-wordmark" href="{{ '/' | relative_url }}" aria-label="Jiadong Li home">
        <span>Q</span>
        <strong>QIRALS</strong>
      </a>
      <div class="qirals-nav__links">
        <a href="#overview">Overview</a>
        <a href="#workflow">Workflow</a>
        <a href="#architecture">Architecture</a>
        <a href="#engineering">Engineering</a>
      </div>
    </div>
  </nav>

  <header class="qirals-hero">
    <div class="qirals-container qirals-hero__grid">
      <div class="qirals-hero__copy">
        <p class="qirals-eyebrow">Local-first research infrastructure</p>
        <h1>From scattered sources to <em>traceable evidence.</em></h1>
        <p class="qirals-hero__lead">QIRALS Research System is an evidence-driven workspace that brings scientific-paper collection, source verification, AI-assisted analysis, and research-library management into one auditable local workflow.</p>
        <div class="qirals-hero__actions">
          <a class="qirals-button qirals-button--primary" href="#workflow">Explore the workflow</a>
          <a class="qirals-button" href="#architecture">View the architecture</a>
        </div>
        <ul class="qirals-stack" aria-label="Core technologies">
          <li>React + TypeScript</li>
          <li>FastAPI</li>
          <li>SQLAlchemy</li>
          <li>SQLite / WAL</li>
        </ul>
      </div>

      <div class="qirals-console" aria-label="QIRALS Research System interface preview">
        <div class="qirals-console__bar">
          <span></span><span></span><span></span>
          <small>QIRALS / Research</small>
        </div>
        <div class="qirals-console__body">
          <aside class="qirals-console__sidebar">
            <div class="qirals-console__brand">QIRALS<small>RESEARCH SYSTEM</small></div>
            <b class="is-active"><i class="fas fa-chart-pie" aria-hidden="true"></i> 总览</b>
            <b><i class="fas fa-layer-group" aria-hidden="true"></i> 信息采集</b>
            <span>科技论文</span>
            <span>财经信息</span>
            <span>机构跟踪</span>
            <b><i class="fas fa-sparkles" aria-hidden="true"></i> 智能体 AI</b>
            <b><i class="fas fa-book-open" aria-hidden="true"></i> 研究资料库</b>
            <b><i class="fas fa-trash-alt" aria-hidden="true"></i> 回收站</b>
          </aside>
          <div class="qirals-console__main">
            <div class="qirals-console__heading">
              <div><small>RESEARCH WORKSPACE</small><strong>研究总览</strong></div>
              <span><i></i> 本地服务已连接</span>
            </div>
            <div class="qirals-console__metrics">
              <div><small>已验证论文来源</small><strong>11</strong></div>
              <div><small>机构目录</small><strong>82</strong></div>
              <div><small>AI 服务商预设</small><strong>8+</strong></div>
            </div>
            <div class="qirals-console__panels">
              <section>
                <div class="qirals-console__panel-title"><strong>证据处理流程</strong><span>ACTIVE</span></div>
                <ol>
                  <li><i class="is-done"></i><span><strong>来源发现</strong><small>受控来源与研究范围</small></span></li>
                  <li><i class="is-done"></i><span><strong>核验与去重</strong><small>标题、PDF、身份与版本</small></span></li>
                  <li><i></i><span><strong>AI 分析</strong><small>版本化提示词与结果审计</small></span></li>
                </ol>
              </section>
              <section>
                <div class="qirals-console__panel-title"><strong>研究资料</strong><span>LOCAL</span></div>
                <div class="qirals-console__paper"><i></i><span><strong>Verified paper</strong><small>PDF · metadata · provenance</small></span></div>
                <div class="qirals-console__paper"><i></i><span><strong>Analysis report</strong><small>Markdown · prompt fingerprint</small></span></div>
                <div class="qirals-console__paper"><i></i><span><strong>Monthly synthesis</strong><small>Linked evidence · traceable input</small></span></div>
              </section>
            </div>
          </div>
        </div>
      </div>
    </div>
  </header>

  <section class="qirals-facts" aria-label="Project facts">
    <div class="qirals-container">
      <article><strong>15</strong><span>full-text paper providers registered</span></article>
      <article><strong>11</strong><span>providers validated end to end</span></article>
      <article><strong>82</strong><span>research institutions catalogued</span></article>
      <article><strong>5</strong><span>official financial RSS feeds enabled</span></article>
    </div>
  </section>

  <section class="qirals-section qirals-overview" id="overview">
    <div class="qirals-container qirals-split-heading">
      <p class="qirals-section-label">The problem</p>
      <div>
        <h2>Research work is not a search box.</h2>
        <p>Useful evidence arrives through many channels, in inconsistent formats, with different usage boundaries and uncertain provenance. QIRALS treats research as a controlled lifecycle rather than a folder of downloads.</p>
      </div>
    </div>
    <div class="qirals-container qirals-problem-grid">
      <article>
        <i class="fas fa-globe" aria-hidden="true"></i>
        <h3>Sources are heterogeneous</h3>
        <p>Paper repositories, proceedings, official feeds, institution pages, and local files each need their own validation and access rules.</p>
      </article>
      <article>
        <i class="fas fa-fingerprint" aria-hidden="true"></i>
        <h3>Evidence must stay traceable</h3>
        <p>Metadata, files, prompt versions, AI outputs, and lifecycle actions remain linked so a result can be inspected later.</p>
      </article>
      <article>
        <i class="fas fa-user-check" aria-hidden="true"></i>
        <h3>Automation needs boundaries</h3>
        <p>The system automates repetitive work while keeping source activation, model configuration, review, and permanent deletion under human control.</p>
      </article>
    </div>
  </section>

  <section class="qirals-section qirals-workflow" id="workflow">
    <div class="qirals-container">
      <div class="qirals-section-heading">
        <p class="qirals-section-label">End-to-end workflow</p>
        <h2>One evidence chain, from discovery to synthesis.</h2>
        <p>Each stage adds information without breaking the link to the source material that came before it.</p>
      </div>
      <div class="qirals-flow">
        <article>
          <span><i class="fas fa-compass" aria-hidden="true"></i></span>
          <h3>Define</h3>
          <p>Set research directions, time windows, source rotation, and execution mode.</p>
        </article>
        <article>
          <span><i class="fas fa-satellite-dish" aria-hidden="true"></i></span>
          <h3>Collect</h3>
          <p>Read controlled academic and official sources through dedicated adapters.</p>
        </article>
        <article>
          <span><i class="fas fa-shield-alt" aria-hidden="true"></i></span>
          <h3>Verify</h3>
          <p>Validate identity and PDFs, normalize metadata, and block uncertain duplicates.</p>
        </article>
        <article>
          <span><i class="fas fa-brain" aria-hidden="true"></i></span>
          <h3>Analyse</h3>
          <p>Run versioned AI functions for paper summaries, reports, and conversations.</p>
        </article>
        <article>
          <span><i class="fas fa-archive" aria-hidden="true"></i></span>
          <h3>Preserve</h3>
          <p>Review originals and analyses in a linked library with recoverable lifecycle actions.</p>
        </article>
      </div>
    </div>
  </section>

  <section class="qirals-section qirals-feature">
    <div class="qirals-container qirals-feature__grid">
      <div class="qirals-feature__copy">
        <p class="qirals-section-label">Source governance</p>
        <h2>“Available” is not the same as “approved.”</h2>
        <p>Every source has a declared role, request boundary, validation state, and execution status. Failed end-to-end checks leave a provider disabled instead of silently weakening the rules.</p>
        <ul class="qirals-check-list">
          <li>Fixed hosts and reviewed document paths</li>
          <li>Metadata and PDF validation kept separate</li>
          <li>Rate limits, audit records, and explicit rotation</li>
          <li>No unverified mirror fallback or access-control bypass</li>
        </ul>
      </div>
      <div class="qirals-ledger" aria-label="Current academic source status">
        <div class="qirals-ledger__heading"><span>ACADEMIC SOURCE LEDGER</span><small>current implementation</small></div>
        <div class="qirals-ledger__row is-success"><span><i></i>Validated full-text providers</span><strong>11</strong></div>
        <div class="qirals-ledger__row is-paused"><span><i></i>Implemented, validation paused</span><strong>4</strong></div>
        <div class="qirals-ledger__row is-index"><span><i></i>Discovery / metadata services</span><strong>2</strong></div>
        <div class="qirals-ledger__row is-pending"><span><i></i>Pending publication indexes</span><strong>3</strong></div>
        <div class="qirals-ledger__note"><i class="fas fa-lock" aria-hidden="true"></i><span><strong>Default rule</strong> A source cannot run merely because it has been registered.</span></div>
      </div>
    </div>
  </section>

  <section class="qirals-section qirals-feature qirals-feature--dark">
    <div class="qirals-container qirals-feature__grid qirals-feature__grid--reverse">
      <div class="qirals-ai-panel" aria-label="AI workspace configuration preview">
        <div class="qirals-ai-panel__top"><span>AI WORKSPACE</span><small>configuration + audit</small></div>
        <div class="qirals-ai-panel__route">
          <div><small>FUNCTION</small><strong>Paper synthesis</strong><code>v3 · 7f0a…c92</code></div>
          <i></i>
          <div><small>PROVIDER</small><strong>User-selected model</strong><code>credential protected</code></div>
          <i></i>
          <div><small>OUTPUT</small><strong>Markdown report</strong><code>linked to evidence</code></div>
        </div>
        <div class="qirals-ai-panel__footer"><span><i></i> Prompt body versioned</span><span><i></i> Input provenance retained</span></div>
      </div>
      <div class="qirals-feature__copy">
        <p class="qirals-section-label">AI workspace</p>
        <h2>AI is a configurable stage, not an invisible shortcut.</h2>
        <p>Providers, models, task bindings, prompt text, and generated outputs are managed as separate objects. A user can change the model without losing which function and evidence produced an earlier result.</p>
        <ul class="qirals-check-list">
          <li>OpenAI, DeepSeek, Anthropic, Gemini, Qwen, Kimi, Zhipu, and MiniMax presets</li>
          <li>Versioned prompt files with fingerprints in the audit trail</li>
          <li>Streaming conversations kept separate from the research library</li>
          <li>API keys stored in the operating-system credential store by default</li>
        </ul>
      </div>
    </div>
  </section>

  <section class="qirals-section qirals-library-feature">
    <div class="qirals-container qirals-split-heading">
      <p class="qirals-section-label">Research library</p>
      <div>
        <h2>Original evidence and derived analysis stay connected.</h2>
        <p>The library separates source material from generated research while preserving relationships between papers, summaries, monthly syntheses, financial analyses, and technology reports.</p>
      </div>
    </div>
    <div class="qirals-container qirals-library-map">
      <div class="qirals-library-map__group">
        <header><span>ORIGINAL MATERIAL</span><small>immutable identity</small></header>
        <div><i class="fas fa-file-pdf" aria-hidden="true"></i><span><strong>Scientific papers</strong><small>PDF, metadata, source identity</small></span></div>
        <div><i class="fas fa-newspaper" aria-hidden="true"></i><span><strong>Financial information</strong><small>Official news and policy feeds</small></span></div>
        <div><i class="fas fa-microchip" aria-hidden="true"></i><span><strong>Technology materials</strong><small>Institution and research updates</small></span></div>
      </div>
      <div class="qirals-library-map__link"><span></span><b>linked provenance</b><span></span></div>
      <div class="qirals-library-map__group is-analysis">
        <header><span>RESEARCH ANALYSIS</span><small>versioned output</small></header>
        <div><i class="fas fa-align-left" aria-hidden="true"></i><span><strong>Paper summaries</strong><small>Markdown with prompt fingerprint</small></span></div>
        <div><i class="fas fa-calendar-alt" aria-hidden="true"></i><span><strong>Monthly syntheses</strong><small>Input set hash and linked reports</small></span></div>
        <div><i class="fas fa-project-diagram" aria-hidden="true"></i><span><strong>Thematic reports</strong><small>Structured research artifacts</small></span></div>
      </div>
    </div>
  </section>

  <section class="qirals-section qirals-architecture" id="architecture">
    <div class="qirals-container">
      <div class="qirals-section-heading">
        <p class="qirals-section-label">System architecture</p>
        <h2>A modular monolith with explicit boundaries.</h2>
        <p>The application keeps domain decisions independent from HTTP clients, databases, filesystems, and AI providers while remaining straightforward to run on one machine.</p>
      </div>
      <div class="qirals-architecture__diagram" aria-label="QIRALS Research System architecture">
        <div class="qirals-architecture__node is-client"><small>CLIENT</small><strong>React + TypeScript</strong><span>Research workspace · Vite</span></div>
        <div class="qirals-architecture__connector"></div>
        <div class="qirals-architecture__node is-api"><small>API</small><strong>FastAPI</strong><span>Validation · permissions · HTTP mapping</span></div>
        <div class="qirals-architecture__connector"></div>
        <div class="qirals-architecture__services">
          <div><small>APPLICATION</small><strong>Collection</strong></div>
          <div><small>APPLICATION</small><strong>Verification</strong></div>
          <div><small>APPLICATION</small><strong>AI runtime</strong></div>
          <div><small>APPLICATION</small><strong>Library lifecycle</strong></div>
        </div>
        <div class="qirals-architecture__connector"></div>
        <div class="qirals-architecture__node is-domain"><small>DOMAIN</small><strong>Entities · repositories · business invariants</strong><span>Framework-independent decision layer</span></div>
        <div class="qirals-architecture__connector"></div>
        <div class="qirals-architecture__services is-infrastructure">
          <div><small>INFRASTRUCTURE</small><strong>SQLAlchemy</strong></div>
          <div><small>INFRASTRUCTURE</small><strong>Source adapters</strong></div>
          <div><small>INFRASTRUCTURE</small><strong>Document store</strong></div>
          <div><small>INFRASTRUCTURE</small><strong>AI providers</strong></div>
        </div>
        <div class="qirals-architecture__storage"><span><i class="fas fa-database" aria-hidden="true"></i> SQLite / WAL</span><span><i class="fas fa-folder-open" aria-hidden="true"></i> PDF + Markdown</span><span><i class="fas fa-clipboard-list" aria-hidden="true"></i> Config + audit</span></div>
      </div>
    </div>
  </section>

  <section class="qirals-section qirals-engineering" id="engineering">
    <div class="qirals-container qirals-split-heading">
      <p class="qirals-section-label">Engineering decisions</p>
      <div>
        <h2>Designed for trust before scale.</h2>
        <p>The project favours explicit control, recoverability, and inspectable state over hidden automation.</p>
      </div>
    </div>
    <div class="qirals-container qirals-decisions">
      <article><span>Local-first</span><h3>Keep research data on the user’s machine.</h3><p>SQLite, PDFs, Markdown reports, prompts, and chat records live in ignored local storage. External AI use is opt-in and configurable.</p></article>
      <article><span>Human in the loop</span><h3>Require intent at consequential boundaries.</h3><p>Users choose active sources, execution mode, AI functions, storage location, recovery, and permanent deletion.</p></article>
      <article><span>Recoverable lifecycle</span><h3>Separate removal from destruction.</h3><p>A shared recycle bin supports restoration, while permanent deletion requires an exact confirmation token.</p></article>
      <article><span>Product isolation</span><h3>Keep Research independent.</h3><p>The Research System has its own frontend, backend, migrations, ports, and runtime without importing the Quant execution engine.</p></article>
    </div>

    <div class="qirals-container qirals-boundaries">
      <div>
        <p class="qirals-section-label">Current boundaries</p>
        <h2>What this system does not claim.</h2>
      </div>
      <ul>
        <li><strong>Local single-user scope.</strong> It is not presented as a hosted multi-tenant service.</li>
        <li><strong>Runtime-bound automation.</strong> Scheduled collection does not continue while the local service is shut down.</li>
        <li><strong>Validation over coverage.</strong> Four implemented paper sources remain disabled where live end-to-end checks did not pass.</li>
        <li><strong>No PDF redistribution.</strong> Collected documents remain local and subject to their original rights.</li>
      </ul>
    </div>
  </section>

  <footer class="qirals-footer">
    <div class="qirals-container">
      <div><span class="qirals-wordmark"><span>Q</span><strong>QIRALS</strong></span><small>Research System · engineering project</small></div>
      <div><a href="{{ '/portfolio/' | relative_url }}">All projects</a><a href="{{ '/' | relative_url }}">Jiadong Li</a></div>
    </div>
  </footer>
</main>
