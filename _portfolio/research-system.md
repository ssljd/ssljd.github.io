---
layout: project
title: "Research System"
permalink: /projects/research-system/
collection: portfolio
date: 2026-10-11
author_profile: false
excerpt: "面向科研工作的本地资料采集、核验、AI 分析与成果管理系统。"
header:
  teaser: projects/research-system/teaser.svg
---

<main class="software-project" id="research-system">
  <nav class="rs-nav" aria-label="项目导航">
    <div class="rs-container rs-nav__inner">
      <a class="rs-brand" href="{{ '/' | relative_url }}" aria-label="返回李佳东个人主页">
        <span aria-hidden="true">R</span>
        <strong>Research System</strong>
      </a>
      <div class="rs-nav__links">
        <a href="#overview">项目概述</a>
        <a href="#features">核心功能</a>
        <a href="#workflow">使用流程</a>
        <a href="#architecture">系统架构</a>
        <a href="#engineering">工程实现</a>
      </div>
    </div>
  </nav>

  <header class="rs-hero">
    <div class="rs-container rs-hero__grid">
      <div class="rs-hero__copy">
        <p class="rs-eyebrow"><span></span> 本地优先的研究工作台</p>
        <h1>让分散的研究资料，成为<em>可追溯的研究成果。</em></h1>
        <p class="rs-hero__lead">Research System 是一套面向科研工作的本地软件，将论文与行业信息采集、文档核验、AI 辅助分析和研究资料管理整合到同一条工作流程中。</p>
        <div class="rs-actions">
          <a class="rs-button rs-button--primary" href="#features">了解核心功能</a>
          <a class="rs-button" href="#architecture">查看系统架构</a>
        </div>
        <ul class="rs-hero__principles" aria-label="项目特点">
          <li><i></i>研究资料保存在本地</li>
          <li><i></i>AI 服务由用户选择</li>
          <li><i></i>原文与分析始终关联</li>
        </ul>
      </div>

      <div class="rs-product" aria-label="Research System 产品界面示意">
        <div class="rs-product__chrome">
          <span></span><span></span><span></span>
          <small>Research System · 本地工作空间</small>
        </div>
        <div class="rs-product__body">
          <aside class="rs-product__sidebar">
            <div class="rs-product__logo"><b>Research</b><small>SYSTEM</small></div>
            <div class="is-active"><i></i><span>总览</span></div>
            <div><i></i><span>信息采集</span></div>
            <small>科技论文</small><small>财经信息</small><small>机构跟踪</small>
            <div><i></i><span>智能体 AI</span></div>
            <div><i></i><span>研究资料库</span></div>
            <div><i></i><span>回收站</span></div>
          </aside>
          <div class="rs-product__workspace">
            <header>
              <div><small>RESEARCH WORKSPACE</small><strong>研究总览</strong></div>
              <span><i></i>本地服务已连接</span>
            </header>
            <div class="rs-product__metrics">
              <article><span>论文资料</span><strong>11</strong><small>已核验来源</small></article>
              <article><span>研究机构</span><strong>82</strong><small>已登记目录</small></article>
              <article><span>官方信息源</span><strong>5</strong><small>财经 RSS</small></article>
            </div>
            <div class="rs-product__panels">
              <section>
                <header><strong>当前研究任务</strong><span>进行中</span></header>
                <div class="rs-task is-done"><i></i><p><b>资料采集</b><small>读取已启用的受控来源</small></p></div>
                <div class="rs-task is-done"><i></i><p><b>核验与去重</b><small>检查标题、标识与 PDF</small></p></div>
                <div class="rs-task"><i></i><p><b>AI 分析</b><small>使用已绑定的提示词版本</small></p></div>
              </section>
              <section>
                <header><strong>最近成果</strong><span>本地</span></header>
                <div class="rs-file"><i></i><p><b>已核验论文</b><small>PDF · 元数据 · 来源</small></p></div>
                <div class="rs-file"><i></i><p><b>论文分析报告</b><small>Markdown · 提示词指纹</small></p></div>
                <div class="rs-file"><i></i><p><b>月度研究综述</b><small>关联论文 · 输入记录</small></p></div>
              </section>
            </div>
          </div>
        </div>
      </div>
    </div>
  </header>

  <section class="rs-facts" aria-label="当前实现数据">
    <div class="rs-container">
      <article><strong>15</strong><span>个开放论文来源已登记</span></article>
      <article><strong>11</strong><span>个来源完成全文链路验证</span></article>
      <article><strong>82</strong><span>家研究机构纳入目录</span></article>
      <article><strong>5</strong><span>个官方财经 RSS 已接入</span></article>
    </div>
  </section>

  <section class="rs-section rs-overview" id="overview">
    <div class="rs-container">
      <div class="rs-heading rs-heading--split">
        <p class="rs-label">为什么开发这个系统</p>
        <div>
          <h2>研究工作的困难，往往不在“找到一篇资料”。</h2>
          <p>真正耗时的是持续收集、核对版本、清理重复内容、记录来源，并让后续分析能够回到原始材料。Research System 将这些重复工作组织成一套可检查、可恢复的本地流程。</p>
        </div>
      </div>

      <div class="rs-problems">
        <article>
          <span class="rs-problems__mark" aria-hidden="true"></span>
          <h3>资料散落在不同入口</h3>
          <p>论文库、会议网站、机构主页、官方 RSS 和本地文件彼此分离，查找与整理需要反复切换。</p>
        </article>
        <article>
          <span class="rs-problems__mark" aria-hidden="true"></span>
          <h3>重复与版本难以确认</h3>
          <p>同一成果可能同时存在预印本、正式版本和不同链接，单靠文件名无法稳定识别。</p>
        </article>
        <article>
          <span class="rs-problems__mark" aria-hidden="true"></span>
          <h3>分析结果缺少上下文</h3>
          <p>如果没有记录原文、提示词和执行版本，AI 生成的结论很难复核，也不便继续研究。</p>
        </article>
      </div>

      <div class="rs-answer">
        <span>系统的核心思路</span>
        <p>每一份分析结果都能找到对应的原始资料；每一份资料都保留来源、身份和处理状态。</p>
      </div>
    </div>
  </section>

  <section class="rs-section rs-features" id="features">
    <div class="rs-container">
      <div class="rs-heading">
        <p class="rs-label">核心功能</p>
        <h2>从采集到归档，覆盖研究资料的完整处理过程。</h2>
        <p>功能按照真实研究任务组织，用户不需要先理解系统内部的技术概念。</p>
      </div>

      <div class="rs-feature-grid">
        <article class="rs-feature rs-feature--wide">
          <div class="rs-feature__copy">
            <span>资料采集</span>
            <h3>统一管理论文与研究信息来源</h3>
            <p>根据研究方向、时间范围和已启用来源采集科技论文，同时管理官方财经信息和重点研究机构动态。</p>
            <ul><li>论文来源轮换</li><li>官方 RSS</li><li>机构渠道目录</li></ul>
          </div>
          <div class="rs-source-preview" aria-label="来源配置示意">
            <header><span>来源配置</span><small>仅运行已验证入口</small></header>
            <div><i class="is-green"></i><span><b>开放论文来源</b><small>全文与元数据</small></span><em>已启用</em></div>
            <div><i class="is-blue"></i><span><b>官方财经 RSS</b><small>新闻、政策与行业数据</small></span><em>手动</em></div>
            <div><i class="is-gold"></i><span><b>重点研究机构</b><small>用户主动选择渠道</small></span><em>可配置</em></div>
          </div>
        </article>

        <article class="rs-feature">
          <span>文档核验</span>
          <h3>识别同一成果，避免重复保存</h3>
          <p>检查 DOI、官方链接、规范化标题、作者、发表时间和文件完整性，并记录疑似重复项。</p>
          <div class="rs-checklist"><i></i><i></i><i></i><i></i><i></i><span>身份与文件检查</span></div>
        </article>

        <article class="rs-feature rs-feature--dark">
          <span>AI 辅助分析</span>
          <h3>模型可以更换，分析过程仍然可追踪</h3>
          <p>服务商、模型、提示词和任务绑定分别配置，报告保留提示词指纹与输入来源。</p>
          <div class="rs-ai-line"><b>原始论文</b><i></i><b>版本化任务</b><i></i><b>分析报告</b></div>
        </article>

        <article class="rs-feature rs-feature--library">
          <span>研究资料库</span>
          <h3>原始材料与研究分析分开保存、相互关联</h3>
          <p>论文、财经信息和科技资料归入原始材料；论文总结、月度综述和专题报告归入研究分析。</p>
          <div class="rs-library-preview">
            <div><small>原始资料</small><b>PDF</b><b>资讯</b><b>机构资料</b></div>
            <i></i>
            <div><small>研究分析</small><b>论文总结</b><b>月度综述</b><b>专题报告</b></div>
          </div>
        </article>

        <article class="rs-feature">
          <span>安全与恢复</span>
          <h3>删除资料之前，保留明确的恢复路径</h3>
          <p>统一回收站支持恢复；永久删除需要精确确认。API 密钥默认写入操作系统凭据库。</p>
          <div class="rs-safety"><span>本地存储</span><span>回收站</span><span>显式确认</span></div>
        </article>
      </div>
    </div>
  </section>

  <section class="rs-section rs-workflow" id="workflow">
    <div class="rs-container">
      <div class="rs-heading rs-heading--split">
        <p class="rs-label">实际使用流程</p>
        <div>
          <h2>一次研究任务，如何在系统中完成？</h2>
          <p>下面以“无人机建筑巡检”为示例方向，展示从设定主题到形成可复核报告的完整过程。示例用于解释工作方式，不代表系统只服务于该研究领域。</p>
        </div>
      </div>

      <div class="rs-workflow__track">
        <article><span>设定主题</span><h3>定义研究范围</h3><p>填写方向、关键词、时间窗口与计划使用的资料来源。</p></article>
        <article><span>采集资料</span><h3>读取受控入口</h3><p>采集论文元数据、PDF 和相关机构或行业信息。</p></article>
        <article><span>核验去重</span><h3>确认资料身份</h3><p>检查标题、标识、版本关系和文件完整性。</p></article>
        <article><span>AI 分析</span><h3>执行选定任务</h3><p>使用已配置的模型与提示词生成论文总结或专题分析。</p></article>
        <article><span>审阅归档</span><h3>保存研究成果</h3><p>将原文、元数据和分析报告关联保存到本地资料库。</p></article>
      </div>

      <div class="rs-workflow__result">
        <div>
          <span>最终得到的不是一个下载文件夹</span>
          <h3>而是一组能够继续检索、复核和扩展的研究成果。</h3>
        </div>
        <ul>
          <li><i></i>原始 PDF 与来源信息</li>
          <li><i></i>结构化论文元数据</li>
          <li><i></i>带执行记录的 Markdown 报告</li>
          <li><i></i>按研究方向组织的本地资料库</li>
        </ul>
      </div>
    </div>
  </section>

  <section class="rs-section rs-architecture" id="architecture">
    <div class="rs-container">
      <div class="rs-heading">
        <p class="rs-label">系统架构</p>
        <h2>保留清晰边界，同时保持本地运行足够简单。</h2>
        <p>系统采用前后端分离的模块化单体架构。业务规则不直接依赖网页框架、数据库驱动或具体 AI 服务商，因此各部分可以单独测试和替换。</p>
      </div>

      <div class="rs-architecture__layout">
        <div class="rs-architecture__diagram" aria-label="Research System 分层架构">
          <div class="rs-layer rs-layer--client">
            <small>用户界面</small><strong>React + TypeScript</strong><span>总览 · 信息采集 · AI 工作台 · 研究资料库</span>
          </div>
          <i class="rs-connector"></i>
          <div class="rs-layer rs-layer--api">
            <small>接口层</small><strong>FastAPI</strong><span>参数验证 · 权限边界 · HTTP 映射</span>
          </div>
          <i class="rs-connector"></i>
          <div class="rs-layer-group">
            <div><small>应用服务</small><strong>资料采集</strong></div>
            <div><small>应用服务</small><strong>核验去重</strong></div>
            <div><small>应用服务</small><strong>AI 任务</strong></div>
            <div><small>应用服务</small><strong>资料生命周期</strong></div>
          </div>
          <i class="rs-connector"></i>
          <div class="rs-layer rs-layer--domain">
            <small>领域层</small><strong>实体 · 仓储协议 · 业务规则</strong><span>与框架无关的核心决策层</span>
          </div>
          <i class="rs-connector"></i>
          <div class="rs-layer-group rs-layer-group--infra">
            <div><small>基础设施</small><strong>SQLAlchemy</strong></div>
            <div><small>基础设施</small><strong>来源适配器</strong></div>
            <div><small>基础设施</small><strong>文档存储</strong></div>
            <div><small>基础设施</small><strong>AI 服务商</strong></div>
          </div>
          <footer><span>SQLite / WAL</span><span>PDF + Markdown</span><span>本地配置与审计记录</span></footer>
        </div>

        <aside class="rs-architecture__notes">
          <article><span>为什么使用模块化单体？</span><p>对本地单用户软件而言，它比微服务更容易安装和维护，同时仍然可以保持清晰的代码边界。</p></article>
          <article><span>为什么分离领域层？</span><p>采集、核验和资料生命周期规则不绑定 FastAPI 或 SQLite，便于测试，也为后续替换基础设施保留空间。</p></article>
          <article><span>为什么保留适配器？</span><p>论文来源和 AI 服务商变化频繁，独立适配器可以避免单个外部接口影响整个系统。</p></article>
        </aside>
      </div>
    </div>
  </section>

  <section class="rs-section rs-engineering" id="engineering">
    <div class="rs-container">
      <div class="rs-heading rs-heading--split">
        <p class="rs-label">工程实现</p>
        <div>
          <h2>先保证可控、可恢复和可检查，再扩大自动化范围。</h2>
          <p>Research System 当前面向本地单用户研究场景。系统明确区分“已经实现”“已验证”和“尚未开放”，避免把实验模块描述为生产能力。</p>
        </div>
      </div>

      <div class="rs-engineering__grid">
        <article><span>本地优先</span><h3>数据由用户自己保存</h3><p>SQLite、PDF、Markdown 报告、提示词和对话存放在本地运行目录，外部 AI 使用由用户主动配置。</p></article>
        <article><span>人工参与</span><h3>关键操作需要明确意图</h3><p>来源启用、AI 任务、存储位置、资料恢复和永久删除均保留用户确认边界。</p></article>
        <article><span>过程可追踪</span><h3>保留来源和执行上下文</h3><p>研究成果关联原始材料，并记录功能版本、提示词指纹和必要的输入信息。</p></article>
        <article><span>外部能力可替换</span><h3>来源与模型通过适配器接入</h3><p>论文入口、文档存储和 AI 服务商与核心业务逻辑分离，便于独立验证和更换。</p></article>
      </div>

      <div class="rs-status">
        <div class="rs-status__heading"><p class="rs-label">当前完成情况</p><h2>功能状态与项目边界</h2></div>
        <div class="rs-status__table" role="table" aria-label="当前功能状态">
          <div role="row"><span role="cell">论文采集与来源轮换</span><strong role="cell" class="is-ready">已实现</strong><small role="cell">11 个全文来源已完成端到端验证</small></div>
          <div role="row"><span role="cell">PDF 核验与分层去重</span><strong role="cell" class="is-ready">已实现</strong><small role="cell">覆盖标识、标题、作者、时间与版本关系</small></div>
          <div role="row"><span role="cell">AI 总结与研究报告</span><strong role="cell" class="is-ready">已实现</strong><small role="cell">需要用户配置可用的外部模型服务</small></div>
          <div role="row"><span role="cell">研究资料库与回收站</span><strong role="cell" class="is-ready">已实现</strong><small role="cell">支持原始资料、分析成果、恢复和永久删除</small></div>
          <div role="row"><span role="cell">机构与财经信息采集</span><strong role="cell" class="is-progress">分阶段验证</strong><small role="cell">自动化仅适用于已完成验证的官方入口</small></div>
          <div role="row"><span role="cell">托管式多用户服务</span><strong role="cell" class="is-limit">当前不支持</strong><small role="cell">现阶段定位为本地单用户研究软件</small></div>
        </div>
      </div>

      <div class="rs-boundary">
        <strong>使用边界</strong>
        <p>本系统不会绕过数据源访问控制，也不重新分发论文 PDF。定时采集依赖本地服务运行；未经实时验证的来源保持禁用。</p>
      </div>
    </div>
  </section>

  <footer class="rs-footer">
    <div class="rs-container">
      <div><span>Research System</span><small>本地资料采集、AI 分析与研究成果管理</small></div>
      <nav aria-label="页脚导航"><a href="{{ '/portfolio/' | relative_url }}">全部项目</a><a href="{{ '/' | relative_url }}">李佳东个人主页</a></nav>
    </div>
  </footer>
</main>
