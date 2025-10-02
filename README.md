<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>PlayMetrics — Short Business Plan</title>
  <meta name="description" content="PlayMetrics: AI-powered football training platform — short business plan & pitch site." />
  <style>
    /* Simple, modern single-file style for a GitHub Pages site */
    :root{
      --bg:#0b1220; --card:#0f1724; --accent:#e53935; --muted:#94a3b8; --glass:rgba(255,255,255,0.03);
      --maxWidth:1100px;
    }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial;color:#e6eef8;background:linear-gradient(180deg,#071227 0%, #061226 100%)}
    .container{max-width:var(--maxWidth);margin:28px auto;padding:24px}
    header{display:flex;gap:16px;align-items:center}
    .logo{width:64px;height:64px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#ff7043);display:flex;align-items:center;justify-content:center;font-weight:700;font-size:20px;color:white}
    h1{margin:0;font-size:24px}
    p.lead{margin:6px 0 18px;color:var(--muted)}
    .grid{display:grid;grid-template-columns:1fr 320px;gap:18px;margin-top:18px}
    .card{background:linear-gradient(180deg,rgba(255,255,255,0.02),rgba(255,255,255,0.01));padding:18px;border-radius:12px;border:1px solid rgba(255,255,255,0.03)}
    h2{margin:0 0 8px;font-size:18px}
    ul{margin:8px 0 0;padding-left:18px;color:#cfe6ff}
    .aside{position:sticky;top:24px}
    .cta{display:inline-block;margin-top:12px;padding:10px 14px;border-radius:10px;background:var(--accent);color:white;text-decoration:none;font-weight:600}
    footer{margin-top:22px;color:var(--muted);font-size:13px}
    pre{background:#071621;padding:12px;border-radius:8px;overflow:auto;color:#bfe8ff}

    /* Responsive */
    @media (max-width:900px){
      .grid{grid-template-columns:1fr;}
      .aside{position:static}
    }
    .pill{display:inline-block;background:var(--glass);color:var(--muted);padding:6px 10px;border-radius:999px;font-size:13px;margin-right:8px}
    .section{margin-bottom:14px}
    .small{font-size:14px;color:var(--muted)}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="logo">PM</div>
      <div>
        <h1>PlayMetrics — Short Business Plan</h1>
        <p class="lead">AI-powered football training platform: wearable + app + talent discovery. Ready for GitHub Pages.</p>
      </div>
    </header>

    <div class="grid">
      <main class="card">

        <section class="section">
          <h2>Executive Summary</h2>
          <p class="small">PlayMetrics democratises pro-level football analytics for grassroots players, coaches and scouts via an affordable wearable and AI-driven app. Mission: level the playing field in player development.</p>
        </section>

        <section class="section">
          <h2>Problem</h2>
          <ul>
            <li>Grassroots players lack access to objective performance tools.</li>
            <li>Coaches lack easy-to-use analytics for player development.</li>
            <li>Scouts miss hidden talent due to limited exposure.</li>
          </ul>
        </section>

        <section class="section">
          <h2>Solution / Product</h2>
          <ul>
            <li>Wearable sensor (shinguard or band) captures football-specific metrics.</li>
            <li>Mobile app with AI gives instant feedback, drills & growth plans.</li>
            <li>Coach dashboard for team analytics and player comparison.</li>
            <li>Scouting portal to surface promising players to clubs & academies.</li>
          </ul>
        </section>

        <section class="section">
          <h2>Business Model</h2>
          <ul>
            <li>Subscriptions: club & individual tiers (monthly/annual).</li>
            <li>Hardware sales: one-time device purchase.</li>
            <li>Premium data services for scouts and partners.</li>
            <li>Partnerships & sponsorships with sports brands.</li>
          </ul>
        </section>

        <section class="section">
          <h2>Go-to-Market & Growth</h2>
          <ul>
            <li>Pilot with local academies and schools.</li>
            <li>Leverage influencer youth campaigns and grassroots leagues.</li>
            <li>Content marketing: training tips, player success stories, demo videos.</li>
            <li>Partnerships with federations and brand sponsors.</li>
          </ul>
        </section>

        <section class="section">
          <h2>Competition & Differentiation</h2>
          <p class="small">General fitness trackers and elite scouting platforms exist, but PlayMetrics focuses on affordability, football-specific analytics, and talent discovery for grassroots levels.</p>
        </section>

        <section class="section">
          <h2>Financial Snapshot (3-year)</h2>
          <ul>
            <li>Year 1: Product development & pilot; initial hardware costs.</li>
            <li>Year 2: Scale subscriptions; expand to regions; start monetising scouting data.</li>
            <li>Year 3: Global expansion; target profitability through recurring revenue.</li>
          </ul>
        </section>

        <section class="section">
          <h2>Vision & Impact</h2>
          <p class="small">Enable equal opportunity in player development by providing data-driven coaching and a transparent pathway to exposure for undiscovered talent.</p>
        </section>

        <section class="section">
          <h2>Developer / Embed Code</h2>
          <p class="small">Copy this HTML file into your GitHub repository (e.g., <code>index.html</code>) and enable GitHub Pages for the repo to host the site.</p>
          <pre><code>&lt;!doctype html&gt;
&lt;!-- Save this file as index.html and push to GitHub --&gt;
&lt;!-- PlayMetrics short site --&gt;
</code></pre>
        </section>

      </main>

      <aside class="aside">
        <div class="card">
          <div class="pill">USP</div>
          <h2>AI football training for grassroots</h2>
          <p class="small">Affordable wearable + AI feedback + scouting network.</p>

          <div style="margin-top:12px">
            <div class="pill">Target</div>
            <p class="small">Grassroots clubs, academies, young players, scouts</p>
          </div>

          <a class="cta" href="#" onclick="downloadSite()">Download HTML</a>

          <div style="margin-top:12px;font-size:13px;color:var(--muted)">Tip: Host this page on GitHub Pages for free. Create a repo, add <code>index.html</code>, commit & enable Pages.</div>
        </div>

        <div class="card" style="margin-top:14px">
          <h2>Quick Pitch</h2>
          <p class="small">"PlayMetrics gives grassroots players pro-level analytics — wearable sensors + app + a scouting marketplace to connect talent with opportunity."</p>
        </div>

      </aside>
    </div>

    <footer class="card" style="margin-top:18px">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap">
        <div>
          <strong>PlayMetrics</strong> — Short Business Plan • © 2025
        </div>
        <div class="small">Built for GitHub Pages • Edit the HTML to customise content & branding.</div>
      </div>
    </footer>
  </div>

  <script>
    function downloadSite(){
      const html = document.documentElement.outerHTML;
      const blob = new Blob([html], {type: 'text/html'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url; a.download = 'PlayMetrics_index.html'; document.body.appendChild(a); a.click(); a.remove();
      URL.revokeObjectURL(url);
    }
  </script>
</body>
</html>
