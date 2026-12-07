---
layout: project
title: "Research System 研究系统"
permalink: /projects/research-system/
collection: portfolio
date: 2026-10-11
author_profile: false
excerpt: "一个本地优先的研究信息平台，用于采集、核验、组织与分析研究证据。"
header:
  teaser: projects/research-system/teaser.svg
---

<main class="software-project" id="research-system">
  <nav class="software-nav" aria-label="项目导航">
    <div class="software-container software-nav__inner">
      <a class="software-brand" href="{{ '/' | relative_url }}" aria-label="李佳东个人主页">
        <span>RS</span><strong>Research System</strong>
      </a>
      <div>
        <a href="#overview">项目概述</a>
        <a href="#workflow">工作流程</a>
        <a href="#architecture">系统架构</a>
        <a href="#engineering">工程设计</a>
      </div>
    </div>
  </nav>

  <header class="software-hero">
    <div class="software-container software-hero__grid">
      <div class="software-hero__copy">
        <p class="software-kicker">软件工程项目</p>
        <h1>面向<em>证据驱动研究</em>的本地优先工作空间。</h1>
        <p class="software-hero__lead">Research System 将来源采集、文档核验、AI 辅助分析与研究资料库管理整合为一套可追溯的桌面工作流程。</p>
        <div class="software-actions">
          <a class="software-button software-button--primary" href="#workflow">查看工作流程</a>
          <a class="software-button" href="#architecture">查看系统架构</a>
        </div>
        <ul class="software-tech" aria-label="核心技术">
          <li>React</li><li>TypeScript</li><li>FastAPI</li><li>SQLAlchemy</li><li>SQLite</li>
        </ul>
      </div>

      <div class="software-window" aria-label="Research System 界面预览">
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
              <div><small>研究工作空间</small><h2>研究总览</h2></div>
              <span><i></i>本地服务已连接</span>
            </div>
            <div class="software-metrics">
              <article><small>已验证论文来源</small><strong>11</strong></article>
              <article><small>机构目录</small><strong>82</strong></article>
              <article><small>AI 服务商预设</small><strong>8+</strong></article>
            </div>
            <div class="software-dashboard__grid">
              <section>
                <header><strong>证据处理流程</strong><span>运行中</span></header>
                <ol>
                  <li class="is-done"><i></i><span><b>来源发现</b><small>受控来源与研究范围</small></span></li>
                  <li class="is-done"><i></i><span><b>核验与去重</b><small>标题、PDF、身份与版本</small></span></li>
                  <li><i></i><span><b>AI 分析</b><small>版本化提示词与结果审计</small></span></li>
                </ol>
              </section>
              <section>
                <header><strong>研究资料</strong><span>本地存储</span></header>
                <div class="software-document"><i></i><span><b>已核验论文</b><small>PDF · 元数据 · 来源记录</small></span></div>
                <div class="software-document"><i></i><span><b>分析报告</b><small>Markdown · 提示词指纹</small></span></div>
                <div class="software-document"><i></i><span><b>月度综述</b><small>关联证据 · 可追溯输入</small></span></div>
              </section>
            </div>
          </div>
        </div>
      </div>
    </div>
  </header>

  <section class="software-facts" aria-label="当前实现情况">
    <div class="software-container">
      <article><strong>15</strong><span>已注册全文论文来源</span></article>
      <article><strong>11</strong><span>已完成端到端验证</span></article>
      <article><strong>82</strong><span>已收录研究机构</span></article>
      <article><strong>5</strong><span>已启用官方财经 RSS 源</span></article>
    </div>
  </section>

  <section class="software-section software-overview" id="overview">
    <div class="software-container software-heading-split">
      <p class="software-label">项目概述</p>
      <div>
        <h2>研究资料需要清晰的来源与处理记录。</h2>
        <p>有价值的研究证据可能来自论文库、会议论文集、官方信息源、机构网站和本地文件。Research System 将这些材料纳入受控的全生命周期管理，而不是把它们作为彼此孤立的下载文件。</p>
      </div>
    </div>
    <div class="software-container software-evidence-chain">
      <article><span>来源</span><strong>资料从哪里获得？</strong><p>每个来源适配器都明确记录目标主机、用途、请求边界与验证状态。</p></article>
      <i></i>
      <article><span>身份</span><strong>是否为同一项成果？</strong><p>通过 DOI、官方链接、规范化标题、作者与发表时间进行分层去重。</p></article>
      <i></i>
      <article><span>分析</span><strong>结果是如何生成的？</strong><p>生成的报告保留来源链接、功能版本与提示词指纹。</p></article>
    </div>
  </section>

  <section class="software-section software-workflow" id="workflow">
    <div class="software-container">
      <div class="software-section-heading">
        <p class="software-label">端到端工作流程</p>
        <h2>从发现到综合分析，形成完整证据链。</h2>
        <p>每个处理阶段都会补充上下文，同时保留与原始资料的关联。</p>
      </div>
      <div class="software-flow">
        <article><span>定义</span><h3>设定研究范围</h3><p>选择研究方向、时间区间、启用来源与执行模式。</p></article>
        <article><span>采集</span><h3>读取受控来源</h3><p>通过专用适配器采集学术元数据、PDF 文档和官方信息条目。</p></article>
        <article><span>核验</span><h3>验证并去重</h3><p>检查成果身份、文档类型、标题、文件完整性和潜在重复项。</p></article>
        <article><span>分析</span><h3>执行版本化 AI 任务</h3><p>使用选定功能生成论文摘要、研究报告和研究对话。</p></article>
        <article><span>归档</span><h3>审阅关联成果</h3><p>原始资料与分析结果在可恢复的本地资料库中保持关联。</p></article>
      </div>
    </div>
  </section>

  <section class="software-section software-module">
    <div class="software-container software-module__grid">
      <div class="software-module__copy">
        <p class="software-label">来源治理</p>
        <h2>技术上可访问，不代表已获准启用。</h2>
        <p>每个学术来源分别维护实现、验证、授权与轮换状态。一个来源即使已经注册并存在可用接口，也不能在未经验证和授权的情况下运行。</p>
        <ul>
          <li>固定目标主机，并审查文档访问路径</li>
          <li>分别验证元数据与 PDF 文件</li>
          <li>设置请求频率限制、审计记录与显式启用机制</li>
          <li>不回退到未验证镜像，不绕过访问控制</li>
        </ul>
      </div>
      <div class="software-ledger" aria-label="学术来源状态">
        <header><span>来源台账</span><small>当前实现状态</small></header>
        <div class="is-ready"><span><i></i>已验证全文来源</span><strong>11</strong></div>
        <div class="is-paused"><span><i></i>已实现，暂停验证</span><strong>4</strong></div>
        <div class="is-index"><span><i></i>发现与元数据服务</span><strong>2</strong></div>
        <div class="is-pending"><span><i></i>待接入出版索引</span><strong>3</strong></div>
        <p><strong>默认规则</strong> 未经验证的来源保持禁用。</p>
      </div>
    </div>
  </section>

  <section class="software-section software-module software-module--dark">
    <div class="software-container software-module__grid software-module__grid--reverse">
      <div class="software-ai-route" aria-label="AI 任务执行流程">
        <header><span>AI 任务流程</span><small>配置与审计</small></header>
        <div><small>功能</small><strong>论文综合分析</strong><code>版本化提示词</code></div>
        <i></i>
        <div><small>服务商</small><strong>用户选择的模型</strong><code>受保护凭据</code></div>
        <i></i>
        <div><small>输出</small><strong>Markdown 报告</strong><code>关联研究证据</code></div>
        <footer><span>保留提示词指纹</span><span>保留输入来源记录</span></footer>
      </div>
      <div class="software-module__copy">
        <p class="software-label">AI 工作空间</p>
        <h2>AI 是可配置的基础设施，而不是不可见的捷径。</h2>
        <p>服务商、模型、功能、提示词文本、任务绑定和输出彼此分离。即使当前使用的模型发生变化，既有结果仍会保留当时的执行上下文。</p>
        <ul>
          <li>支持多个服务商与协议预设</li>
          <li>使用版本化提示词文件与审计指纹</li>
          <li>流式对话与研究资料库相互隔离</li>
          <li>默认使用操作系统凭据存储</li>
        </ul>
      </div>
    </div>
  </section>

  <section class="software-section software-library">
    <div class="software-container software-heading-split">
      <p class="software-label">研究资料库</p>
      <div>
        <h2>原始证据与衍生分析始终保持关联。</h2>
        <p>资料库将原始材料与生成的研究成果分开管理，同时保留论文、摘要、月度综述、财经分析和技术报告之间的关系。</p>
      </div>
    </div>
    <div class="software-container software-library__map">
      <section><header><span>原始材料</span><small>来源身份</small></header><div><b>科技论文</b><small>PDF · 元数据 · 来源</small></div><div><b>财经信息</b><small>官方新闻与政策信息源</small></div><div><b>科技资料</b><small>机构动态与研究进展</small></div></section>
      <div><i></i><span>关联来源记录</span><i></i></div>
      <section class="is-analysis"><header><span>研究分析</span><small>版本化输出</small></header><div><b>论文摘要</b><small>Markdown · 提示词指纹</small></div><div><b>月度综述</b><small>输入集合哈希 · 关联报告</small></div><div><b>专题报告</b><small>结构化研究成果</small></div></section>
    </div>
  </section>

  <section class="software-section software-architecture" id="architecture">
    <div class="software-container">
      <div class="software-section-heading"><p class="software-label">系统架构</p><h2>边界清晰的模块化单体架构。</h2><p>领域决策与 HTTP 客户端、数据库、文件系统和 AI 服务商保持解耦，同时确保完整系统能够在本地直接运行。</p></div>
      <div class="software-architecture__diagram" aria-label="Research System 系统架构">
        <div class="software-architecture__node is-client"><small>客户端</small><strong>React + TypeScript</strong><span>独立研究工作空间</span></div>
        <i></i>
        <div class="software-architecture__node"><small>API</small><strong>FastAPI</strong><span>参数验证 · 权限控制 · HTTP 映射</span></div>
        <i></i>
        <div class="software-architecture__services"><div><small>应用层</small><strong>信息采集</strong></div><div><small>应用层</small><strong>资料核验</strong></div><div><small>应用层</small><strong>AI 运行时</strong></div><div><small>应用层</small><strong>资料库生命周期</strong></div></div>
        <i></i>
        <div class="software-architecture__node is-domain"><small>领域层</small><strong>实体 · 仓储协议 · 业务不变量</strong><span>与框架无关的决策层</span></div>
        <i></i>
        <div class="software-architecture__services is-infrastructure"><div><small>基础设施层</small><strong>SQLAlchemy</strong></div><div><small>基础设施层</small><strong>来源适配器</strong></div><div><small>基础设施层</small><strong>文档存储</strong></div><div><small>基础设施层</small><strong>AI 服务商</strong></div></div>
        <footer><span>SQLite / WAL</span><span>PDF + Markdown</span><span>配置与审计</span></footer>
      </div>
    </div>
  </section>

  <section class="software-section software-engineering" id="engineering">
    <div class="software-container software-heading-split">
      <p class="software-label">工程设计决策</p>
      <div><h2>先建立可信基础，再考虑规模扩展。</h2><p>系统优先采用显式控制、可恢复机制与可检查状态，而不是隐藏的自动化流程。</p></div>
    </div>
    <div class="software-container software-decisions">
      <article><span>本地优先</span><h3>研究数据保留在用户设备中。</h3><p>SQLite 数据库、PDF、Markdown 报告、提示词和对话均存放于不纳入版本控制的本地目录。外部 AI 服务仅在用户主动选择后启用。</p></article>
      <article><span>人工参与</span><h3>关键操作必须体现用户意图。</h3><p>由用户选择启用来源、执行模式、AI 功能、存储位置、恢复操作与永久删除。</p></article>
      <article><span>可恢复生命周期</span><h3>将移除操作与永久销毁分开。</h3><p>统一回收站支持资料恢复，永久删除则要求输入完全匹配的确认文本。</p></article>
      <article><span>独立运行环境</span><h3>保持清晰的产品边界。</h3><p>系统独立管理前端、后端、数据库迁移、端口与运行时配置。</p></article>
    </div>
    <div class="software-container software-boundaries">
      <div><p class="software-label">当前边界</p><h2>系统未作出的能力声明。</h2></div>
      <ul><li><strong>面向本地单用户。</strong>当前版本不是托管式多租户服务。</li><li><strong>自动化依赖本地运行。</strong>本地服务关闭后，定时采集任务不会继续执行。</li><li><strong>验证优先于覆盖数量。</strong>四个已实现的论文来源因实时验证未通过而保持禁用。</li><li><strong>不重新分发 PDF。</strong>文档保留在本地，并遵循其原始权利与使用约束。</li></ul>
    </div>
  </section>

  <footer class="software-footer">
    <div class="software-container"><span><b>Research System</b><small>软件工程项目</small></span><div><a href="{{ '/portfolio/' | relative_url }}">全部项目</a><a href="{{ '/' | relative_url }}">李佳东</a></div></div>
  </footer>
</main>
