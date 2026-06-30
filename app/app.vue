<template>
  <div>
    <header class="site-header">
      <div class="wrap">
        <nav>
          <div class="logo">
            <div class="mark"><span>S</span></div>
            SYNDEE CONSULT
          </div>
          <div class="navlinks">
            <a href="#capabilities">Capabilities</a>
            <a href="#process">Process</a>
            <a href="#work">Work</a>
            <a href="#contact">Contact</a>
          </div>
          <a class="navcta" href="#contact">Start a brief</a>
        </nav>
      </div>
    </header>

    <section class="hero" style="border-top: none">
      <div class="wrap hero-grid">
        <div>
          <div class="eyebrow">SOFTWARE CONSULTANCY — EST. 2016</div>
          <h1 class="headline">
            We build the software your business <em>stands on.</em>
          </h1>
          <p class="sub">
            Syndee Consult is a small team of engineers who design and ship
            production software for companies that can't afford to get the
            foundation wrong.
          </p>
          <div class="hero-ctas">
            <a class="btn-primary" href="#contact">Start a brief</a>
            <a class="btn-ghost" href="#work">See the work</a>
          </div>
        </div>

        <div class="schematic">
          <svg viewBox="0 0 420 360" fill="none">
            <path class="schem-line" d="M40 60 H 200 V 160" />
            <path class="schem-line delay1" d="M200 160 H 340 V 60" />
            <path class="schem-line delay2" d="M200 160 V 280 H 340" />
            <path class="schem-line delay3" d="M200 160 V 280 H 60" />
            <rect
              class="schem-node n1"
              x="20"
              y="42"
              width="40"
              height="36"
              rx="2"
            />
            <rect
              class="schem-node n2"
              x="320"
              y="42"
              width="40"
              height="36"
              rx="2"
            />
            <circle class="schem-node n3" cx="200" cy="160" r="20" />
            <rect
              class="schem-node n4"
              x="320"
              y="262"
              width="40"
              height="36"
              rx="2"
            />
            <rect
              class="schem-node n4"
              x="40"
              y="262"
              width="40"
              height="36"
              rx="2"
            />
            <text class="schem-label" x="14" y="34">CLIENT</text>
            <text class="schem-label" x="306" y="34">API</text>
            <text class="schem-label" x="178" y="146">CORE</text>
            <text class="schem-label" x="304" y="254">DATA</text>
            <text class="schem-label" x="30" y="254">INFRA</text>
          </svg>
        </div>
      </div>
    </section>

    <div class="trust">
      <div class="wrap">
        <span class="trust-label">TRUSTED BY ENGINEERING TEAMS AT</span>
        <div class="trust-logos">
          <span v-for="client in clients" :key="client">{{ client }}</span>
        </div>
      </div>
    </div>

    <section id="capabilities">
      <div class="wrap">
        <div class="section-head">
          <div>
            <div class="tag">§ CAPABILITIES</div>
            <h2 class="section-title">
              Four disciplines, one team. No handoffs between them.
            </h2>
          </div>
        </div>
      </div>
      <div class="wrap" style="padding: 0">
        <div class="spec-grid">
          <div v-for="cap in capabilities" :key="cap.id" class="spec-card">
            <div class="spec-top">
              <span class="spec-id">{{ cap.id }}</span>
            </div>
            <h3 v-html="cap.title" />
            <p class="desc">{{ cap.desc }}</p>
            <div class="spec-rows">
              <div v-for="row in cap.rows" :key="row.label" class="spec-row">
                <span>{{ row.label }}</span
                ><span>{{ row.value }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="process">
      <div class="wrap">
        <div class="section-head">
          <div>
            <div class="tag">§ PROCESS</div>
            <h2 class="section-title">
              Five stages. Every revision logged, nothing built twice.
            </h2>
          </div>
        </div>
        <div class="process-line">
          <div class="process-track">
            <div v-for="step in process" :key="step.num" class="process-step">
              <div class="step-dot">{{ step.num }}</div>
              <h4>{{ step.title }}</h4>
              <p>{{ step.desc }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="work">
      <div class="wrap">
        <div class="section-head">
          <div>
            <div class="tag">§ SELECTED WORK</div>
            <h2 class="section-title">
              Two plates from the last twelve months.
            </h2>
          </div>
        </div>
        <div class="plates">
          <div v-for="plate in plates" :key="plate.tag" class="plate">
            <div class="plate-tag">{{ plate.tag }}</div>
            <h3>{{ plate.title }}</h3>
            <p class="client">{{ plate.client }}</p>
            <p style="color: var(--paper-dim); font-size: 14px">
              {{ plate.desc }}
            </p>
            <div class="plate-metrics">
              <div v-for="m in plate.metrics" :key="m.lbl" class="plate-metric">
                <div class="num">{{ m.num }}</div>
                <div class="lbl">{{ m.lbl }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="quote-section">
      <div class="wrap">
        <blockquote>
          "A plumb line doesn't care what's fashionable. It just tells you
          what's true."
        </blockquote>
        <div class="quote-attr">— Syndee Consult founding principle</div>
      </div>
    </section>

    <section class="cta-section" id="contact">
      <div class="wrap">
        <div
          class="tag"
          style="justify-content: center; display: flex; margin-bottom: 18px"
        >
          § START HERE
        </div>
        <h2>
          Tell us what you're building. We'll tell you if we're the right team
          for it.
        </h2>
        <div class="cta-row">
          <a class="btn-primary" href="mailto:cynthia@trysyndee.com"
            >Email cynthia@trysyndee.com</a
          >
          <a class="btn-ghost" href="#capabilities">Review capabilities</a>
        </div>
      </div>
    </section>

    <footer>
      <div class="wrap">
        <div class="titleblock">
          <div class="tb-row">
            <div class="tb-cell">
              <div class="tb-label">FIRM</div>
              <div class="tb-value">Syndee Consult Software Consultancy</div>
            </div>
            <div class="tb-cell">
              <div class="tb-label">DRAWN BY</div>
              <div class="tb-value">Engineering, Syndee Consult</div>
            </div>
            <div class="tb-cell">
              <div class="tb-label">SCALE</div>
              <div class="tb-value">2-4 engineers / engagement</div>
            </div>
            <div class="tb-cell">
              <div class="tb-label">REV.</div>
              <div class="tb-value">A — {{ year }}</div>
            </div>
          </div>
          <div class="tb-row">
            <div class="tb-cell">
              <div class="tb-label">CONTACT</div>
              <div class="tb-value">
                <a href="mailto:cynthia@trysyndee.com"
                  >cynthia@trysyndee.com</a
                >
              </div>
            </div>
            <div class="tb-cell">
              <div class="tb-label">LOCATION</div>
              <div class="tb-value">Remote-first</div>
            </div>
            <div class="tb-cell">
              <div class="tb-label">FOUNDED</div>
              <div class="tb-value">2016</div>
            </div>
            <div class="tb-cell">
              <div class="tb-label">DWG NO.</div>
              <div class="tb-value">PL-001-IDX</div>
            </div>
          </div>
        </div>
        <div class="footer-bottom">
          <span>© {{ year }} SYNDEE CONSULT</span>
          <span>BUILT TRUE</span>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
const year = new Date().getFullYear();

const clients = [
  "NORTHWIND LOGISTICS",
  "HALCYON HEALTH",
  "FERROVIA BANK",
  "ATLAS RETAIL",
  "KESTREL INSURANCE",
];

const capabilities = [
  {
    id: "§1.0",
    title: "Product engineering",
    desc: "From a whiteboard sketch to a shipped product, built by engineers who stay through launch.",
    rows: [
      { label: "Stack", value: "TypeScript / Node / Postgres" },
      { label: "Typical engagement", value: "3-9 MONTHS" },
      { label: "Team shape", value: "2-4 ENGINEERS" },
    ],
  },
  {
    id: "§2.0",
    title: "Platform &amp; infrastructure",
    desc: "We re-lay foundations under live systems: migrations, scaling, and the work nobody wants to own.",
    rows: [
      { label: "Stack", value: "AWS / Terraform / Kubernetes" },
      { label: "Typical engagement", value: "2-6 MONTHS" },
      { label: "Team shape", value: "1-3 ENGINEERS" },
    ],
  },
  {
    id: "§3.0",
    title: "AI &amp; data systems",
    desc: "Pipelines, models, and applied AI features that earn their place in production, not a demo.",
    rows: [
      { label: "Stack", value: "Python / dbt / PyTorch" },
      { label: "Typical engagement", value: "2-5 MONTHS" },
      { label: "Team shape", value: "1-3 ENGINEERS" },
    ],
  },
  {
    id: "§4.0",
    title: "Design systems",
    desc: "Interfaces and component libraries that hold up across teams, not just the first release.",
    rows: [
      { label: "Stack", value: "Figma / Vue / React" },
      { label: "Typical engagement", value: "1-3 MONTHS" },
      { label: "Team shape", value: "1-2 DESIGNERS" },
    ],
  },
];

const process = [
  {
    num: "01",
    title: "Discover",
    desc: "We map the problem, the constraints, and the people who'll live with the system.",
  },
  {
    num: "02",
    title: "Draft",
    desc: "Architecture and interface sketches, reviewed with you before a line of code ships.",
  },
  {
    num: "03",
    title: "Build",
    desc: "Weekly demos against a visible backlog. You see progress, not promises.",
  },
  {
    num: "04",
    title: "Calibrate",
    desc: "Load testing, security review, and a hard look at what we'd change.",
  },
  {
    num: "05",
    title: "Ship",
    desc: "Deployed, documented, and handed to your team with nothing left implicit.",
  },
];

const plates = [
  {
    tag: "PLATE 01 — LOGISTICS",
    title: "Routing engine rebuild, Northwind",
    client: "Northwind Logistics · 6-month engagement",
    desc: "Replaced a brittle batch system with a real-time routing engine, cutting dispatch decisions from hours to seconds.",
    metrics: [
      { num: "94%", lbl: "faster dispatch" },
      { num: "12K", lbl: "routes / day" },
    ],
  },
  {
    tag: "PLATE 02 — HEALTHCARE",
    title: "Patient intake platform, Halcyon",
    client: "Halcyon Health · 9-month engagement",
    desc: "Designed and built a HIPAA-compliant intake system replacing paper forms across 40 clinics.",
    metrics: [
      { num: "40", lbl: "clinics live" },
      { num: "6min", lbl: "avg. intake time" },
    ],
  },
];

useHead({
  title: "Syndee Consult — Software, built true.",
  meta: [
    {
      name: "description",
      content:
        "Syndee Consult is a software consultancy that builds production software for companies that can't afford to get the foundation wrong.",
    },
  ],
});
</script>
