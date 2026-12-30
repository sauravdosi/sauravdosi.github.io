---
layout: page
permalink: /experience/
title: Experience
description: Walk through my career journey, from solving real-world puzzles to crafting innovative solutions that matter. 💼🚀
nav: true
nav_order: 3
---

{% assign xp = site.data.experience %}

<div class="xp">
  {% include affiliations.liquid anchors=true %}

  <div class="xp-toolbar">
    <div class="xp-filter" role="group" aria-label="Show">
      <button type="button" data-filter="all" aria-pressed="true">All</button>
      <button type="button" data-filter="research" aria-pressed="false"><span class="xp-dot research"></span>Research</button>
      <button type="button" data-filter="industry" aria-pressed="false"><span class="xp-dot industry"></span>Industry</button>
    </div>
    <button type="button" class="xp-expand" aria-expanded="false">Expand all</button>
  </div>

  <ol class="xp-list" data-filter="all">
    {% for job in xp.jobs %}
      <li class="xp-card {{ job.type }}" id="{{ job.anchor }}">
        <div class="xp-logo">
          {% if job.logo %}
            <img src="{{ job.logo | prepend: '/assets/img/affiliations/' | relative_url }}" alt="{{ job.org }} logo" loading="lazy">
          {% else %}
            <span>{{ job.initials }}</span>
          {% endif %}
        </div>
        <div class="xp-body">
          {% for role in job.roles %}
            {% if forloop.first %}
              <div class="xp-role">
                <h3>{{ role.title }}</h3>
                <span class="xp-dates">{{ role.dates }}</span>
              </div>
            {% else %}
              <div class="xp-role xp-role--past">
                <span><span class="xp-was">Earlier</span>{{ role.title }}</span>
                <span class="xp-dates">{{ role.dates }}</span>
              </div>
            {% endif %}
          {% endfor %}
          <div class="xp-org">
            <a href="{{ job.url }}" target="_blank" rel="noopener">{{ job.org }}</a>
            {%- if job.unit %} · {{ job.unit }}{% endif %}
          </div>
          <p class="xp-summary">{{ job.summary }}</p>
          {% if job.outputs %}
            <div class="xp-chips">
              {% for out in job.outputs %}
                <a class="xp-out" href="{{ out.url }}" target="_blank" rel="noopener"
                  ><b>{{ out.name }}</b><span>{{ out.venue }}</span></a
                >
              {% endfor %}
            </div>
          {% endif %}
          {% if job.metrics %}
            <div class="xp-chips">
              {% for m in job.metrics %}
                <span class="xp-metric"><b>{{ m.value }}</b>{{ m.label }}</span>
              {% endfor %}
            </div>
          {% endif %}
          <details class="xp-details">
            <summary>Details</summary>
            <ul>
              {% for point in job.points %}
                <li>{{ point }}</li>
              {% endfor %}
            </ul>
            <div class="xp-tags">
              {% for tag in job.tags %}
                <span>{{ tag }}</span>
              {% endfor %}
            </div>
          </details>
        </div>
      </li>
    {% endfor %}
  </ol>

  <h2 class="xp-h2" id="teaching-service">Teaching and Service</h2>
  <ul class="xp-rows">
    {% for item in xp.service %}
      <li>
        <span class="xp-eyebrow">{{ item.kind }}</span>
        <div>
          <div class="xp-row-title">{{ item.title }}</div>
          {% if item.org or item.when %}
            <div class="xp-row-meta">
              {{- item.org -}}
              {%- if item.org and item.when %} · {% endif -%}
              {{- item.when -}}
            </div>
          {% endif %}
          {% if item.detail %}<div class="xp-row-detail">{{ item.detail }}</div>{% endif %}
        </div>
      </li>
    {% endfor %}
  </ul>

  <h2 class="xp-h2" id="education">Education</h2>
  <ul class="xp-rows xp-rows--edu">
    {% for edu in xp.education %}
      <li id="{{ edu.anchor }}">
        <div class="xp-logo xp-logo--sm">
          <img src="{{ edu.logo | prepend: '/assets/img/affiliations/' | relative_url }}" alt="{{ edu.org }} logo" loading="lazy">
        </div>
        <div>
          <div class="xp-role">
            <div class="xp-row-title">{{ edu.degree }}</div>
            <span class="xp-dates">{{ edu.dates }}</span>
          </div>
          <div class="xp-row-meta"><a href="{{ edu.url }}" target="_blank" rel="noopener">{{ edu.org }}</a></div>
          <div class="xp-row-detail">
            {%- if edu.link -%}
              <a href="{{ edu.link }}" target="_blank" rel="noopener">{{ edu.detail }}</a>
            {%- else -%}
              {{ edu.detail }}
            {%- endif -%}
          </div>
        </div>
      </li>
    {% endfor %}
  </ul>
</div>

<style>
  .xp {
    --xp-research: var(--global-theme-color);
    --xp-industry: #1d9e75;
  }
  .xp-toolbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin: 0.25rem 0 1.25rem;
  }
  .xp-filter {
    display: inline-flex;
    gap: 2px;
    padding: 3px;
    border: 1px solid var(--global-divider-color);
    border-radius: 999px;
  }
  .xp-filter button,
  .xp-expand {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    padding: 0.3rem 0.85rem;
    border: 0;
    border-radius: 999px;
    background: none;
    color: var(--global-text-color-light);
    font-size: 0.85rem;
    cursor: pointer;
  }
  .xp-filter button[aria-pressed="true"] {
    background: var(--global-theme-color);
    color: #fff;
  }
  .xp-expand {
    border: 1px solid var(--global-divider-color);
    font-size: 0.8rem;
  }
  .xp-expand:hover,
  .xp-filter button:hover {
    color: var(--global-text-color);
  }
  .xp-filter button[aria-pressed="true"]:hover {
    color: #fff;
  }
  .xp-dot {
    display: inline-block;
    width: 8px;
    height: 8px;
    border-radius: 50%;
  }
  .xp-dot.research {
    background: var(--xp-research);
  }
  .xp-dot.industry {
    background: var(--xp-industry);
  }
  .xp-filter button[aria-pressed="true"] .xp-dot {
    box-shadow: 0 0 0 1.5px #fff;
  }

  /* one line runs through the logos, like the logo row above */
  .xp-list {
    position: relative;
    list-style: none;
    margin: 0;
    padding: 0;
  }
  .xp-list::before {
    content: "";
    position: absolute;
    left: 21px;
    top: 1.5rem;
    bottom: 1.5rem;
    border-left: 2px solid var(--global-divider-color);
  }
  .xp-list[data-filter="research"] .xp-card.industry,
  .xp-list[data-filter="industry"] .xp-card.research {
    display: none;
  }
  .xp-card {
    position: relative;
    display: grid;
    grid-template-columns: 44px minmax(0, 1fr);
    gap: 1rem;
    margin-bottom: 1rem;
    scroll-margin-top: 90px;
  }
  .xp-logo {
    position: relative;
    z-index: 1;
    width: 44px;
    height: 44px;
    margin-top: 0.85rem;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 50%;
    border: 2px solid var(--xp-research);
    background: #fff; /* keeps dark logos readable in dark mode */
    overflow: hidden;
  }
  .xp-card.industry .xp-logo {
    border-color: var(--xp-industry);
  }
  .xp-logo img {
    width: 32px;
    height: 32px;
    object-fit: contain;
  }
  .xp-logo span {
    font-size: 0.75rem;
    font-weight: 700;
    color: #333;
  }
  .xp-body {
    padding: 0.9rem 1.1rem;
    border: 1px solid var(--global-divider-color);
    border-left: 3px solid var(--xp-research);
    border-radius: 10px;
    background: var(--global-card-bg-color);
    transition: box-shadow 0.4s ease;
  }
  .xp-card.industry .xp-body {
    border-left-color: var(--xp-industry);
  }
  .xp-card.is-flash .xp-body {
    box-shadow: 0 0 0 2px var(--global-theme-color);
  }
  .xp-role {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    flex-wrap: wrap;
    gap: 0.15rem 0.75rem;
  }
  .xp-role h3 {
    margin: 0;
    font-size: 1.05rem;
    font-weight: 600;
  }
  .xp-role--past {
    margin-top: 0.15rem;
    font-size: 0.85rem;
    color: var(--global-text-color-light);
  }
  .xp-was {
    margin-right: 0.4rem;
    font-size: 0.68rem;
    letter-spacing: 0.06em;
    text-transform: uppercase;
  }
  .xp-dates {
    font-size: 0.82rem;
    white-space: nowrap;
    color: var(--global-text-color-light);
  }
  .xp-org {
    margin-top: 0.2rem;
    font-size: 0.9rem;
    color: var(--global-text-color-light);
  }
  .xp-summary {
    margin: 0.45rem 0 0;
    font-size: 0.93rem;
  }
  .xp-chips {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
    margin-top: 0.6rem;
  }
  .xp-out {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    padding: 0.18rem 0.65rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 999px;
    font-size: 0.78rem;
    color: var(--global-text-color);
  }
  .xp-out span {
    color: var(--global-theme-color);
  }
  .xp-out:hover {
    border-color: var(--global-theme-color);
    color: var(--global-text-color);
    text-decoration: none;
  }
  .xp-metric {
    padding: 0.18rem 0.6rem;
    border-radius: 6px;
    background: rgba(29, 158, 117, 0.12);
    font-size: 0.78rem;
  }
  .xp-metric b {
    margin-right: 0.3rem;
    color: var(--xp-industry);
  }
  .xp-details {
    margin-top: 0.55rem;
  }
  .xp-details summary {
    display: inline-flex;
    align-items: center;
    gap: 0.3rem;
    list-style: none;
    font-size: 0.8rem;
    color: var(--global-theme-color);
    cursor: pointer;
  }
  .xp-details summary::-webkit-details-marker {
    display: none;
  }
  .xp-details summary::before {
    content: "▸";
    transition: transform 0.15s ease;
  }
  .xp-details[open] summary::before {
    transform: rotate(90deg);
  }
  .xp-details ul {
    margin: 0.45rem 0 0;
    padding-left: 1.1rem;
    font-size: 0.9rem;
  }
  .xp-details li {
    margin: 0.2rem 0;
  }
  .xp-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.35rem;
    margin-top: 0.55rem;
  }
  .xp-tags span {
    padding: 0.1rem 0.5rem;
    border-radius: 999px;
    background: rgba(127, 127, 127, 0.14);
    font-size: 0.72rem;
    color: var(--global-text-color-light);
  }

  /* teaching, service and education */
  .xp-h2 {
    margin: 2.25rem 0 0.9rem;
    font-size: 1.3rem;
  }
  .xp-rows {
    display: grid;
    gap: 0.85rem;
    list-style: none;
    margin: 0;
    padding: 0;
  }
  .xp-rows > li {
    display: grid;
    grid-template-columns: 7rem minmax(0, 1fr);
    gap: 1rem;
    align-items: baseline;
    scroll-margin-top: 90px;
  }
  .xp-rows--edu > li {
    grid-template-columns: 44px minmax(0, 1fr);
    align-items: start;
  }
  .xp-logo--sm {
    margin-top: 0;
    border-color: var(--global-divider-color);
  }
  .xp-eyebrow {
    font-size: 0.7rem;
    font-weight: 600;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--global-text-color-light);
  }
  .xp-row-title {
    font-weight: 600;
    font-size: 0.97rem;
  }
  .xp-row-meta,
  .xp-row-detail {
    font-size: 0.88rem;
    color: var(--global-text-color-light);
  }

  @media (max-width: 576px) {
    .xp-list::before {
      left: 16px;
    }
    .xp-card {
      grid-template-columns: 34px minmax(0, 1fr);
      gap: 0.6rem;
    }
    .xp-logo {
      width: 34px;
      height: 34px;
    }
    .xp-logo img {
      width: 24px;
      height: 24px;
    }
    .xp-body {
      padding: 0.75rem 0.85rem;
    }
    .xp-rows > li {
      grid-template-columns: minmax(0, 1fr);
      gap: 0.15rem;
    }
    .xp-rows--edu > li {
      grid-template-columns: 34px minmax(0, 1fr);
      gap: 0.6rem;
    }
  }
</style>

<script>
  (function () {
    var list = document.querySelector(".xp-list");
    if (!list) return;
    var filters = document.querySelectorAll(".xp-filter button");
    function setFilter(f) {
      list.setAttribute("data-filter", f);
      filters.forEach(function (b) {
        b.setAttribute("aria-pressed", b.getAttribute("data-filter") === f ? "true" : "false");
      });
    }
    filters.forEach(function (b) {
      b.addEventListener("click", function () {
        setFilter(b.getAttribute("data-filter"));
      });
    });

    var expand = document.querySelector(".xp-expand");
    var details = document.querySelectorAll(".xp-details");
    expand.addEventListener("click", function () {
      var open = expand.getAttribute("aria-expanded") !== "true";
      details.forEach(function (d) {
        d.open = open;
      });
      expand.setAttribute("aria-expanded", open ? "true" : "false");
      expand.textContent = open ? "Collapse all" : "Expand all";
    });

    // a logo in the strip opens its card, even when the filter hides it
    document.querySelectorAll(".affiliation[data-jump]").forEach(function (a) {
      a.addEventListener("click", function (e) {
        var target = document.getElementById(a.getAttribute("data-jump"));
        if (!target) return;
        e.preventDefault();
        if (getComputedStyle(target).display === "none") setFilter("all");
        var d = target.querySelector(".xp-details");
        if (d) d.open = true;
        target.scrollIntoView({ behavior: "smooth", block: "start" });
        history.replaceState(null, "", "#" + target.id);
        target.classList.remove("is-flash");
        void target.offsetWidth;
        target.classList.add("is-flash");
        setTimeout(function () {
          target.classList.remove("is-flash");
        }, 1600);
      });
    });
  })();
</script>
