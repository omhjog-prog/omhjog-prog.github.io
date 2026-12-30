---
layout: default
title: Home
---

<section class="hero">
  <h1>Hi, I'm Omkar.</h1>
  <p class="subtitle">Data Engineer &amp; Analyst building reliable pipelines, clean data models, and practical analytics with <strong>Databricks, PySpark, Delta Lake, SQL, and Python</strong>.</p>
  <p class="cta-row">
    <a class="btn" href="#projects">View Projects</a>
    <a class="btn btn-secondary" href="{{ '/blog/' | relative_url }}">Read the Blog</a>
    <a class="btn btn-secondary" href="https://github.com/omhjog-prog" target="_blank" rel="noopener">GitHub</a>
  </p>
</section>

<hr />

<h2 id="projects">Featured Project</h2>

<div class="card">
  <h3>Metro Vancouver Civic Data Medallion Pipeline (Databricks)</h3>
  <p>End-to-end daily <strong>Bronze → Silver → Gold</strong> lakehouse pipeline integrating live municipal APIs across <strong>Vancouver, Surrey, and Burnaby</strong> — deployed as code with Databricks Asset Bundles (<code>databricks.yml</code>).</p>
  <ul>
    <li><strong>Multi-platform API ingestion:</strong> Reusable Python connector supporting Opendatasoft v2.1 and paginated ArcGIS REST FeatureServer/MapServer APIs with retry/backoff and explicit Spark schemas.</li>
    <li><strong>Cross-city schema harmonization:</strong> Standardized 320K+ permit, business-licence, and development-application records across 3 date formats (ISO, compact <code>YYYYMMDD</code>, Unix epoch ms) using Delta <code>MERGE</code> and SHA-256 snapshot hashing.</li>
    <li><strong>Orchestration &amp; observability:</strong> 7-task daily Serverless DAG (4 parallel Bronze tasks → Silver → parallel Gold + automated commercial lead digest) with unified ingestion audit logging.</li>
    <li><strong>Business output:</strong> Executive dashboard plus an automated HTML/CSV lead digest surfacing ~198 high-value permits (~$532M declared value) over a 30-day window.</li>
  </ul>
  <p>
    <a href="https://github.com/omhjog-prog/databricks-medallion-margin-audit" target="_blank" rel="noopener">View Repository →</a>
    &nbsp;&bull;&nbsp;
    <a href="{{ '/blog/metro-vancouver-databricks-pipeline/' | relative_url }}">Read Case Study →</a>
  </p>
</div>

<h2>Core Skills</h2>
<div class="skills-grid">
  <div>
    <h4>Data Engineering</h4>
    <p>Databricks, PySpark, Delta Lake, Unity Catalog, Asset Bundles (DABs), Medallion Architecture, REST API Ingestion</p>
  </div>
  <div>
    <h4>Data Modeling &amp; SQL</h4>
    <p>Star Schema, Grain Definition, Fact &amp; Dimension Tables, Delta <code>MERGE</code>, Data Quality Audits, PostgreSQL</p>
  </div>
  <div>
    <h4>Analytics &amp; Delivery</h4>
    <p>Databricks Dashboards, Python, Pandas, Git/GitHub, Automated HTML/CSV Reporting</p>
  </div>
</div>

<h2>Latest Blog Posts</h2>
<ul class="post-list">
  {% for post in site.posts limit:5 %}
    <li>
      <span class="post-meta">{{ post.date | date: "%Y-%m-%d" }}</span>
      &mdash; <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ul>
