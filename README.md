<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Swastik Chakrabarty — GitHub README Draft</title>
  <style>
    :root {
      --bg: #050508;
      --panel: #0c0d14;
      --border: #242636;
      --gold: #D4AF37;
      --gold-soft: rgba(212, 175, 55, 0.14);
      --text: #eceef5;
      --muted: #a1a6bd;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 32px 20px 64px;
      background: var(--bg);
      color: var(--text);
      font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      line-height: 1.65;
    }

    .container {
      max-width: 920px;
      margin: 0 auto;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 36px;
    }

    header {
      border-bottom: 1px solid var(--border);
      padding-bottom: 24px;
      margin-bottom: 28px;
      text-align: center;
    }

    h1 {
      margin: 0 0 8px;
      font-size: 2rem;
      letter-spacing: 0.08em;
      color: var(--gold);
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    .subtitle {
      margin: 0 0 16px;
      font-size: 0.95rem;
      letter-spacing: 0.06em;
      color: var(--muted);
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    .meta-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      font-size: 0.85rem;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    .meta-pill {
      padding: 6px 12px;
      border: 1px solid var(--border);
      border-radius: 6px;
      background: var(--gold-soft);
      color: var(--text);
      text-decoration: none;
    }

    h2 {
      margin: 32px 0 14px;
      font-size: 1.15rem;
      letter-spacing: 0.06em;
      color: var(--gold);
      border-bottom: 1px solid var(--border);
      padding-bottom: 8px;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    pre {
      margin: 0;
      padding: 18px;
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      overflow-x: auto;
      color: #dfe4f5;
      font-size: 0.86rem;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 12px;
      font-size: 0.92rem;
    }

    th, td {
      border: 1px solid var(--border);
      padding: 12px 14px;
      text-align: left;
      vertical-align: top;
    }

    th {
      background: var(--bg);
      color: var(--gold);
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 0.85rem;
    }

    ul {
      margin: 10px 0;
      padding-left: 22px;
    }

    li {
      margin-bottom: 8px;
    }

    strong {
      color: #ffffff;
    }

    code {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 4px;
      padding: 2px 6px;
      color: var(--gold);
      font-size: 0.86em;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }
  </style>
</head>
<body>
  <main class="container">
    <header>
      <h1>SWASTIK CHAKRABARTY</h1>
      <p class="subtitle">FIRST-PRINCIPLES SYSTEMS · APPLIED AI · QUANT &amp; VALUATION ARCHITECTURE</p>
      <div class="meta-bar">
        <a class="meta-pill" href="https://github.com/swastikchakrabarty">GitHub: swastikchakrabarty</a>
        <a class="meta-pill" href="https://morlandchambersvector.com">Morland Chambers Vector</a>
        <span class="meta-pill">GATE 2026: CS AIR 9602 (40.45) | DA AIR 7265 (30+)</span>
        <span class="meta-pill">Jan 2027 Internships: IB · Quant · SWE/Data</span>
      </div>
    </header>

    <section>
      <h2>01 // OPERATING TELEMETRY</h2>
      <pre>swastik@kali-purple:~$ cat /proc/swastik/manifest.conf
--------------------------------------------------------------------------------------------------------
[IDENTITY]      Swastik Chakrabarty // B.Tech CSE (BKBIET Pilani · Roll: 23ebkcs026)
[ENTERPRISE]    Morland Chambers Vector (morlandchambersvector.com · UDYAM-RJ-21-0095426)
[HOST_ENV]      Kali Linux Purple (x86_64) · Antigravity IDE · MCP · Google Stitch · Docker
[CORE_MODES]    Low-level x86-64/C++20 · Air-Gapped Agentic/RAG AI · DCF/M&amp;A &amp; Quant Engineering
[CADENCE]       Deep-work overnight blocks (00:00–06:00 IST) · First-principles hardware &amp; data modeling
[OFF_SCREEN]    6-day Arnold Split · 2364 peak rapid chess · Russian, German &amp; Malayalam · Sketching
[CURRENT_FOCUS] Loony AI · CallCatch AI · Jan 2027 IB/Quant/SWE Internships · GATE 2027 Prep
--------------------------------------------------------------------------------------------------------</pre>
    </section>

    <section>
      <h2>02 // ARCHITECTURE &amp; SHIPPED SYSTEMS</h2>
      <table>
        <thead>
          <tr>
            <th>System / Project</th>
            <th>Stack &amp; Tooling</th>
            <th>Architecture, Engineering &amp; Impact</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>Loony AI</strong></td>
            <td><code>FastAPI</code> <code>Next.js</code> <code>LangGraph</code> <code>ChromaDB</code> <code>spaCy</code> <code>Ollama</code></td>
            <td>Air-gapped, zero-trust legal intelligence and multi-agent adversarial courtroom engine powered by local <code>llama3.2</code> inference, five-tier RBAC, Merkle ledger auditing, PII redaction, hybrid BM25 + dense RAG, and Indian constitutional grounding.</td>
          </tr>
          <tr>
            <td><strong>SIMDPRO</strong></td>
            <td><code>C++20</code> <code>x86-64 SSE2</code> <code>pybind11</code> <code>Python</code></td>
            <td>Just-in-time compiler emitting native SSE2 machine code from mathematical expressions; achieved <code>1.80x–2.01x</code> speedup and <code>2.0x</code> lower peak memory than NumPy across 10,000,000 Monte Carlo simulations.</td>
          </tr>
          <tr>
            <td><strong>SpeculativeGhost</strong></td>
            <td><code>C</code> <code>x86-64</code> <code>_mm_prefetch</code> <code>rdtsc</code></td>
            <td>Empirical x86-64 microarchitecture benchmark using hardware prefetch intrinsics and cycle counters; delivered a <code>30.89%</code> cycle reduction on Selection Sort and a <code>21.4%</code> speedup on pointer-chasing workloads.</td>
          </tr>
          <tr>
            <td><strong>Auto-DCF Pro</strong></td>
            <td><code>FastAPI</code> <code>Next.js</code> <code>Python</code> <code>yfinance</code></td>
            <td>Automated financial valuation platform modeling Discounted Cash Flow (DCF) and M&amp;A accretion/dilution scenarios from market and statement inputs.</td>
          </tr>
          <tr>
            <td><strong>CallCatch AI</strong></td>
            <td><code>FastAPI</code> <code>SQLite</code> <code>Twilio</code> <code>Stripe</code> <code>Gemini</code></td>
            <td>Missed-call-to-WhatsApp automated order recovery application combining webhook pipelines, structured LLM output parsing, and payment checkout flows.</td>
          </tr>
          <tr>
            <td><strong>Morland Chambers Vector &amp; Client Platforms</strong></td>
            <td><code>Next.js 15</code> <code>React</code> <code>Tailwind</code> <code>PostgreSQL</code> <code>Vercel</code></td>
            <td>Production agency platform (<code>morlandchambersvector.com</code>), commercial real estate OS (<code>Vanguard CRE OS</code>), travel booking engine (<code>HotFlightDeals</code>), and custom client web systems (including <code>prakritipath.co.in</code> and <code>Mohka House</code>).</td>
          </tr>
          <tr>
            <td><strong>Albatross AI, Crookshanks, Shelby &amp; Soldier Focus Buddy</strong></td>
            <td><code>Python</code> <code>OpenCV</code> <code>Pygame</code> <code>Web Speech API</code> <code>RAG</code></td>
            <td>Full-stack RAG synthesis with citations and local solvers, real-time messaging with OTP/streaming/media, cyberpunk voice assistant, and local computer-vision distraction monitor.</td>
          </tr>
        </tbody>
      </table>
    </section>

    <section>
      <h2>03 // TECHNICAL ARSENAL</h2>
      <ul>
        <li><strong>Languages &amp; Systems:</strong> <code>C</code> · <code>C++20</code> · <code>Python</code> · <code>TypeScript</code> · <code>JavaScript</code> · <code>SQL</code> · <code>Java</code></li>
        <li><strong>AI, Data &amp; Backend:</strong> <code>FastAPI</code> · <code>Django</code> · <code>Flask</code> · <code>LangGraph</code> · <code>ChromaDB</code> · <code>spaCy</code> · <code>Ollama</code> · <code>PostgreSQL</code> · <code>SQLite</code> · <code>Docker</code></li>
        <li><strong>Frontend &amp; Visuals:</strong> <code>Next.js</code> · <code>React</code> · <code>Tailwind CSS</code> · <code>Framer Motion</code> · <code>GSAP</code> · <code>Three.js</code> (high-contrast obsidian <code>#050508</code> + champagne/metallic gold <code>#D4AF37</code> systems)</li>
        <li><strong>Environment &amp; Security:</strong> <code>Kali Linux Purple</code> · <code>Git</code> · <code>Antigravity IDE</code> · <code>MCP</code> · <code>Google Stitch</code> · <code>Wireshark</code> · <code>Nmap</code> · <code>VirtualBox</code></li>
      </ul>
    </section>

    <section>
      <h2>04 // BENCHMARKS, CREDENTIALS &amp; EXECUTION</h2>
      <ul>
        <li><strong>GATE 2026 Qualified (3rd Year):</strong> Secured <strong>AIR 9602</strong> (<code>40.45</code> marks) in Computer Science &amp; IT and <strong>AIR 7265</strong> (<code>30+</code> marks) in Data Science &amp; AI; actively preparing for <strong>GATE 2027</strong>.</li>
        <li><strong>BITS Pilani Summer Training &amp; Internship:</strong> Completed a 45-day training and internship program at BITS Pilani (May–July 2026).</li>
        <li><strong>Target Roles (Starting January 2027):</strong> Six-month internships across <strong>Investment Banking</strong> (M&amp;A, valuation, deal origination), <strong>Quantitative Finance</strong>, and <strong>Software / Data Engineering</strong>.</li>
        <li><strong>Problem-Solving Style:</strong> Approaches systems from hardware constraints, memory layout, and mathematical structure upward, using AI coding agents as execution force multipliers.</li>
      </ul>
    </section>

    <section>
      <h2>05 // RECOMMENDED PINNED REPOSITORIES &amp; GIT PUSH</h2>
      <ul>
        <li><strong>Pin Priority:</strong> Pin <code>SIMDPRO</code>, <code>SpeculativeGhost</code>, <code>Auto-DCF Pro</code>, <code>CallCatch AI</code>, <code>Loony AI</code> (or your core AI/legal repo), and your flagship web/agency repository.</li>
        <li><strong>Push Command:</strong></li>
      </ul>
      <pre>git add README.md
git commit -m "feat(profile): add systems telemetry, shipped architecture table, and stack"
git push origin main</pre>
    </section>
  </main>
</body>
</html>
