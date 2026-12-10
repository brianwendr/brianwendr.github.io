---
layout: page
permalink: /research/
title: Research Lab
description: Enterprise Decision Intelligence Lab — independent research, mentorship, and collaboration.
nav: true
nav_order: 4
---

<style>
.edil-overview { margin: .7rem 0 1.5rem; font-family: Calibri, Carlito, Arial, sans-serif; }
.edil-overview a { display: block; overflow: hidden; border: 1px solid #c7d0d8; border-radius: 5px; background: #fff; }
.edil-overview img { display: block; width: 100%; height: auto; }
.edil-overview figcaption { margin-top: .45rem; text-align: right; color: var(--global-text-color-light); font-size: .85rem; }
.post article .edil-intro { margin: 0 0 1.3rem; padding: .3rem 0 .2rem; background: transparent; border: 0; }
.post article .edil-intro h2 { font-family: Calibri, Carlito, Arial, sans-serif; font-size: clamp(1.35rem, 3vw, 1.8rem); font-weight: 700; line-height: 1.25; margin: 0 0 .7rem; }
.edil-intro p { margin-bottom: .65rem; }
.edil-overview ~ .research-domains { gap: .8rem; margin-top: 1rem; margin-bottom: 2rem; }
.edil-overview ~ .research-domains > div { border-top: 3px solid #092f58; border-radius: 4px; }
.edil-overview ~ .research-domains h3 { font-family: Calibri, Carlito, Arial, sans-serif; font-weight: 700; font-size: 1.1rem; }
.edil-overview ~ .research-paper { gap: 1.25rem; margin-top: 1.25rem; padding-bottom: 1.5rem; }
.edil-overview ~ .research-paper h3, .edil-overview ~ .research-note h3 { font-family: Calibri, Carlito, Arial, sans-serif; font-weight: 700; }
.edil-overview ~ .research-note { border-left-color: #7890a3; }
@media (max-width: 575px) {
  .edil-overview { margin-bottom: 1.05rem; }
  .edil-overview figcaption { text-align: left; }
  .edil-overview ~ .research-domains { gap: .65rem; }
  .edil-overview ~ .research-paper { gap: .9rem; }
}
</style>

<figure class="edil-overview">
  <a href="{{ '/assets/img/edil-research-overview.svg' | relative_url }}" aria-label="Open full-size EDIL research overview">
    <img src="{{ '/assets/img/edil-research-overview.svg' | relative_url | bust_file_cache }}" alt="EDIL research overview: decision science and operations research, simulation, FinTech, and computational learning support enterprise governance, resource allocation, operational resilience, and risk management." width="1200" height="676">
  </a>
  <figcaption><a href="{{ '/assets/img/edil-research-overview.svg' | relative_url }}" style="display:inline; border:0; background:transparent;">View full-size research overview</a></figcaption>
</figure>

<section class="research-hero edil-intro">
  <h2>Researching how enterprises turn uncertain technical, operational, and market signals into better decisions.</h2>
  <p>
    The lab connects decision science and operations research, system simulation, financial technology, and computational learning
    to support evidence-based governance for automation, service innovation, product strategy, and
    risk-aware enterprise transformation.
  </p>
  <p>EDIL is an independent research and mentorship initiative founded and led by Yen-Chun Wen.</p>
</section>

<section class="research-domains" aria-label="Research domains">
  <div>
    <h3>Decision Science &amp; Operations Research</h3>
    <p>Mathematical optimization, multi-criteria decision analysis, stochastic decision models, resource allocation, and governance frameworks for complex product, process, and platform choices.</p>
  </div>
  <div>
    <h3>Simulation</h3>
    <p>System reliability, scenario modeling, and process-flow evaluation for validating enterprise architecture and operational alternatives.</p>
  </div>
  <div>
    <h3>FinTech</h3>
    <p>Analytical methods for digital finance, platform risk, service quality, and data-driven resource allocation in technology-intensive markets.</p>
  </div>
  <div>
    <h3>Computational Learning</h3>
    <p>Machine learning, neural networks, survival analysis, and predictive modeling for transforming enterprise data into decision signals.</p>
  </div>
</section>

## Research Frameworks

<div class="research-paper">
  <div class="research-paper-copy">
    <p class="research-eyebrow">Resilience Optimization / Service Recovery</p>
    <h3>Service Dependency Recovery and Resilience Optimization</h3>
    <p>
      This work studies how to restore critical services after an outage. It models surviving links,
      failed dependencies, and the cost of individual repair actions as a directed service graph.
    </p>
    <p>
      Repair actions are grouped into recovery certificates to examine where they reinforce one another
      or lose coverage. Exact and approximation methods then identify which dependencies to repair
      to restore critical service reachability. The resulting plans support cloud service restoration
      and dependency repair.
    </p>
    <ul>
      <li>Focus: primitive recovery actions, critical terminal reachability, and service-dependency repair.</li>
      <li>Method: certificate-loss decomposition, complementarity analysis, FPT exact recovery, and condensation reduction.</li>
      <li>Managerial use: auditable restoration planning for service outages, dependency failures, and operational resilience.</li>
    </ul>
  </div>
  <figure class="research-figure">
    <img src="{{ '/assets/img/research-pdr-framework.svg' | relative_url | bust_file_cache }}" alt="Service dependency recovery framework linking service graphs, recovery certificates, and repair decisions">
    <figcaption>Service dependency recovery through certificate-based optimization.</figcaption>
  </figure>
</div>

<div class="research-paper">
  <div class="research-paper-copy">
    <p class="research-eyebrow">Decision Science / Simulation / Automation</p>
    <h3>Automation Decision Intelligence: TOPSIS Design Analytics and Microservice Quality Assessment</h3>
    <p>
      This work brings together two studies on automation: choosing product and process designs with
      TOPSIS, and assessing microservice quality through data modeling, multilayer perceptron (MLP)
      prediction, and Kaplan–Meier reliability analysis.
    </p>
    <p>
      Product, process, and service data are used to compare design options, assess reliability, and
      guide automation investment, service architecture choices, and quality improvement.
    </p>
    <ul>
      <li>Focus: product innovation, process design, microservice architecture, reliability, and service quality.</li>
      <li>Method: TOPSIS ranking, data modeling, MLP prediction, Kaplan–Meier analysis, and system simulation.</li>
      <li>Managerial use: automation investment, architecture selection, and quality improvement.</li>
    </ul>
  </div>
  <figure class="research-figure">
    <img src="{{ '/assets/img/research-automation-framework.svg' | relative_url | bust_file_cache }}" alt="Automation research framework linking operational data, TOPSIS ranking, learning, and reliability analysis">
    <figcaption>TOPSIS design comparison and microservice quality assessment for automation.</figcaption>
  </figure>
</div>

<section class="research-note">
  <h3>Lab Direction</h3>
  <p>
    Enterprise Decision Intelligence Lab develops practical analytical frameworks for technology managers,
    executives, and researchers who need to decide under uncertainty. The long-term research direction is to
    integrate decision science and computational learning into simulation-based governance systems that can
    evaluate innovation, reliability, market risk, and digital transformation strategy before organizations commit
    major resources.
  </p>
</section>

## Mentorship & Collaboration

<section class="research-note">
  <h3>Student Mentorship</h3>
  <p>
    Students interested in applying analytical methods to practical problems are welcome to discuss
    potential projects, including data analytics, artificial intelligence, business case competitions,
    decision modelling, and applied optimisation. Projects may focus on practical learning, prototypes,
    or competition preparation; academic publication is not a requirement.
  </p>
  <h3>Academic Collaboration</h3>
  <p>
    EDIL welcomes enquiries from researchers and educators interested in collaborative research,
    interdisciplinary projects, and potential joint student mentorship. Formal thesis supervision and
    institutional arrangements are subject to the relevant university requirements and approvals.
  </p>
  <p>
    Participation is voluntary and independent of course assessment. Prospective students and
    collaborators are welcome to get in touch through the contact details on this personal website
    to discuss potential opportunities, subject to availability and applicable institutional policies.
  </p>
</section>

<section class="research-note">
  <h3>Lab Leadership &amp; Status</h3>
  <p><strong>Yen-Chun Wen, PhD</strong> — Founder &amp; Research Lead</p>
  <p>
    EDIL is an independent academic research and mentorship initiative. It is not an officially
    established research unit of National Taipei University or of any employer, and does not
    represent or imply institutional sponsorship or endorsement.
  </p>
</section>
