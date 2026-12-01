---
layout: default
title: Ghassan Al-Dmour — Supply Chain Analyst
---

<section id="about" class="section">
  <h2 class="section__label">About</h2>

  <p>
    Seven years of operations experience preceded my move into analytics: inventory
    monitoring and replenishment ordering for a commercial print operation, order
    exception handling at <strong>Amazon</strong>, and vendor purchase order
    coordination at <strong>Newman Windows &amp; Doors</strong>.
  </p>

  <p>
    That grounding shapes how I approach supply chain data. A missing delivery date
    usually indicates a cancelled order rather than a data defect; a negative order
    quantity usually indicates a return. Distinguishing genuine data quality issues
    from normal business conditions is a substantial part of the work, and it is
    difficult to do without having run the operation first.
  </p>

  <p>
    I hold an <strong>M.S. in Supply Chain Analytics</strong> from California State
    University San Marcos and work in Python, SQL, Power BI and Excel. Each project
    below addresses a question a planning or sourcing function would need to answer,
    using real operational data.
  </p>
</section>

<section id="projects" class="section">
  <h2 class="section__label">Projects</h2>

  <article class="entry entry--project">
    <div>
      <img class="entry__thumb"
           src="{{ '/assets/img/projects/service_level_by_band.png' | relative_url }}"
           alt="Optimal service level by price band, against the blanket 95% target">
    </div>
    <div>
      <h3 class="entry__title">
        <a href="https://github.com/ghassandmour/inventory-optimization">Safety Stock Economics</a>
      </h3>
      <p class="entry__finding">
        36.6% fewer stockouts for the same inventory spend — or $852,000 a year freed
        at equal service.
      </p>
      <p class="entry__text">
        A blanket 95% service level is standard practice. Across 400,901 transaction
        records and 387 make-to-stock SKUs, it proves misallocated at both ends of
        the catalogue: low-value parts are under-protected, because buffering them costs
        very little, while high-value, erratic parts are over-protected, because each
        additional point of service on them is expensive. 273 SKUs should go up, 114 should come down.
      </p>
      <ul class="tags">
        <li>Python</li><li>pandas</li><li>NumPy</li><li>SciPy</li><li>Inventory planning</li>
      </ul>
    </div>
  </article>

  <article class="entry entry--project">
    <div>
      <img class="entry__thumb"
           src="{{ '/assets/img/projects/lateness_threshold.png' | relative_url }}"
           alt="Bar chart of bad review rate by delivery lateness">
    </div>
    <div>
      <h3 class="entry__title">
        <a href="https://github.com/ghassandmour/supply-chain-sql">Olist Supply Chain Warehouse</a>
      </h3>
      <p class="entry__finding">
        8% of orders arrive late and cause 34% of all bad reviews — and the damage
        starts at day four.
      </p>
      <p class="entry__text">
        A relational warehouse and SQL KPI layer built from nine raw operational
        extracts: 99,441 orders, 1.55 million rows. Lateness is not a linear
        problem. Orders one to three days late draw bad reviews 19% of the time; past
        four days that triples to 61%, then flattens, as the customer has already
        written the order off. That threshold identifies where expediting spend earns
        a return and where it does not.
      </p>
      <ul class="tags">
        <li>SQL</li><li>SQLite</li><li>Python</li><li>Schema design</li><li>KPI modelling</li>
      </ul>
    </div>
  </article>

  <article class="entry entry--project">
    <div>
      <img class="entry__thumb"
           src="{{ '/assets/img/projects/mode_share.png' | relative_url }}"
           alt="Share of shipments against share of freight spend, by transport family">
    </div>
    <div>
      <h3 class="entry__title">
        <a href="https://github.com/ghassandmour/freight-cost-analytics">Freight Cost Analytics</a>
      </h3>
      <p class="entry__finding">
        At the 30-day close, 56% of freight spend is still uninvoiced — $1.49B of $2.67B.
      </p>
      <p class="entry__text">
        208,799 shipments across nine transportation modes, three regions and five
        manufacturing sites. Freight invoices arrive long after the goods move, so period-end
        close occurs against a figure that is largely still unknown. The exposure is not
        spread evenly: two ocean modes carry 84% of the spend and have the two longest
        invoice lags, which makes this an ocean freight accrual problem rather than a
        network-wide one.
      </p>
      <ul class="tags">
        <li>Python</li><li>pandas</li><li>plotnine</li><li>Power BI</li><li>Cost analysis</li>
      </ul>
      <p class="shots__label">Power BI dashboard</p>
      <div class="shots">
        <a href="{{ '/assets/img/dashboard/powerbi_overview.png' | relative_url }}">
          <img src="{{ '/assets/img/dashboard/powerbi_overview.png' | relative_url }}"
               alt="Dashboard overview page: spend by mode and region with per-city cards">
        </a>
        <a href="{{ '/assets/img/dashboard/powerbi_delay_analysis.png' | relative_url }}">
          <img src="{{ '/assets/img/dashboard/powerbi_delay_analysis.png' | relative_url }}"
               alt="Dashboard delay analysis page: average delay by mode with distributions">
        </a>
        <a href="{{ '/assets/img/dashboard/powerbi_forecast.png' | relative_url }}">
          <img src="{{ '/assets/img/dashboard/powerbi_forecast.png' | relative_url }}"
               alt="Dashboard forecasting page: monthly cost with a 12-month forecast">
        </a>
      </div>
    </div>
  </article>
</section>

<section id="experience" class="section">
  <h2 class="section__label">Experience</h2>

  <article class="entry">
    <p class="entry__when">2024 — 2025</p>
    <div>
      <h3 class="entry__title">Order Processing Coordinator · Newman Windows &amp; Doors</h3>
      <p class="entry__text">
        Coordinated 10–20 customer orders a week from contract review through vendor
        ordering, delivery scheduling and installation hand-off. Placed and managed
        purchase orders through Milgard's vendor portal, tracked confirmations and lead
        times, and escalated delays to protect installation schedules. Redesigned the
        sales contract template with sales and project management to cut incomplete
        order details at intake.
      </p>
      <ul class="tags">
        <li>Purchase orders</li><li>Vendor management</li><li>Order fulfilment</li>
      </ul>
    </div>
  </article>

  <article class="entry">
    <p class="entry__when">2021 — 2024</p>
    <div>
      <h3 class="entry__title">Customer Service Associate · Amazon</h3>
      <p class="entry__text">
        Resolved 65–100 customer contacts a day covering orders, deliveries, returns and
        accounts while holding quality scores above 95%. Investigated order and delivery
        exceptions end to end, documented root causes, and coached teammates on
        procedures and quality standards.
      </p>
      <ul class="tags">
        <li>Order exceptions</li><li>Root cause analysis</li><li>Quality standards</li>
      </ul>
    </div>
  </article>

  <article class="entry">
    <p class="entry__when">2014 — 2019</p>
    <div>
      <h3 class="entry__title">Printing &amp; Business Operations · Kazza Center</h3>
      <p class="entry__text">
        Monitored inventory of printing materials and operating supplies across a
        high-volume commercial print operation, triggering replenishment orders to
        prevent production stoppages. Processed and fulfilled customer print orders
        including engineering drawings, blueprints and large-format promotional
        materials, and delivered commercial projects for corporate clients.
      </p>
      <ul class="tags">
        <li>Inventory monitoring</li><li>Replenishment</li><li>Production</li>
      </ul>
    </div>
  </article>

  <article class="entry">
    <p class="entry__when">2019</p>
    <div>
      <h3 class="entry__title">Asset Management Intern · AB Invest</h3>
      <p class="entry__text">
        Screened company and operational data against investment criteria, shortlisting
        20 hospitals for further evaluation.
      </p>
      <ul class="tags">
        <li>Data screening</li><li>Research</li>
      </ul>
    </div>
  </article>
</section>

<section id="skills" class="section">
  <h2 class="section__label">Skills &amp; Education</h2>

  <div class="skillset">
    <h3>Analytics</h3>
    <p>Python (pandas, NumPy, SciPy), SQL, advanced Excel including PivotTables, XLOOKUP and Power Query</p>
  </div>

  <div class="skillset">
    <h3>Reporting</h3>
    <p>Power BI, dashboard design, KPI definition, executive reporting</p>
  </div>

  <div class="skillset">
    <h3>Planning &amp; sourcing</h3>
    <p>Demand forecasting, exponential smoothing, forecast error evaluation, safety stock, reorder points, service-level optimisation, S&amp;OP inputs, supplier lead-time analysis</p>
  </div>

  <div class="skillset">
    <h3>Operations</h3>
    <p>Purchase order management, supplier follow-up, order fulfilment, discrepancy resolution, inventory replenishment</p>
  </div>

  <div class="skillset">
    <h3>Education</h3>
    <p>
      M.S. Supply Chain Analytics, California State University San Marcos, 2026 — GPA 3.76<br>
      B.S. Financial and Banking Sciences, University of Petra, Jordan, 2019
    </p>
  </div>

  <div class="skillset">
    <h3>Languages</h3>
    <p>Arabic (native), English (fluent)</p>
  </div>
</section>
