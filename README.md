<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Interests — Jonah Rosenberg</title>
<link rel="stylesheet" href="site.css">
<style>
  .life-feature .eyebrow { margin-bottom: 18px; }
  .life-feature h3 { font-family: var(--serif); font-weight: 400; font-size: clamp(30px, 4.2vw, 50px); line-height: 1.04; letter-spacing: -0.02em; }
  .life-feature p { margin-top: 20px; max-width: 600px; font-size: 17px; line-height: 1.65; color: var(--ink-2); }
  .continents { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 28px; }
  .continents span { font-family: var(--mono); font-size: 11px; letter-spacing: 0.06em; color: var(--soft); border: 1px solid var(--line-2); padding: 5px 11px; border-radius: 999px; }
  .continents span.done { background: var(--ink); color: var(--paper); border-color: var(--ink); }
  .continents span.done::before { content: '\2713\00a0'; }
  .life-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 1px; background: var(--line); border: 1px solid var(--line); margin-top: 50px; }
  .life-grid .item { background: var(--paper); padding: 32px; }
  .life-grid .item .lbl { font-family: var(--mono); font-size: 10.5px; letter-spacing: 0.14em; text-transform: uppercase; color: var(--soft); }
  .life-grid .item h4 { font-family: var(--serif); font-weight: 500; font-size: 24px; margin: 12px 0 8px; line-height: 1.15; }
  .life-grid .item p { font-size: 15px; color: var(--ink-2); line-height: 1.55; }
  @media (max-width: 860px) {
    .life-grid { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>
  <nav class="nav">
    <div class="nav-inner">
      <a class="wm" href="index.html">Jonah <b>Rosenberg</b></a>
      <div class="nav-links">
        <a href="about.html">About</a>
        <a href="experience.html">Experience</a>
        <a href="projects.html">Projects</a>
        <a href="interests.html" class="active">Interests</a>
        <a href="contact.html">Contact</a>
        <a href="assets/Jonah-Rosenberg-Resume.pdf" target="_blank" class="btn-pill">Résumé ↓</a>
      </div>
    </div>
  </nav>

  <header class="page-head">
    <div class="wrap">
      <div class="eyebrow">Interests</div>
      <h1>Beyond the<br>problem set.</h1>
      <p class="sub">The running, music, community, and travel that fill the margins.</p>
    </div>
  </header>

  <section class="section">
    <div class="wrap">
      <div class="life-feature">
        <div class="eyebrow">The long run</div>
        <h3>Four marathons down.<br>Every continent to go.</h3>
        <p>Distance running is my reset button and my favorite kind of hard. I'm a four-time marathoner working toward a standing goal: crossing a finish line on all seven continents — two down, five to go.</p>
        <div class="continents">
          <span class="done">North America</span><span>South America</span><span class="done">Europe</span><span>Africa</span><span>Asia</span><span>Australia</span><span>Antarctica</span>
        </div>
      </div>
      <div class="life-grid">
        <div class="item">
          <div class="lbl">Music</div>
          <h4>Classically trained cellist</h4>
          <p>I've played the cello for years — it's how I think through things without numbers.</p>
        </div>
        <div class="item">
          <div class="lbl">Community</div>
          <h4>Jewish life, wherever I land</h4>
          <p>I seek out and invest in the local Jewish community, most recently as Outreach Co-Chair at Northwestern Hillel.</p>
        </div>
        <div class="item">
          <div class="lbl">Travel</div>
          <h4>Always mapping the next trip</h4>
          <p>Part wanderlust, part marathon logistics — I love finding my footing in a new place.</p>
        </div>
        <div class="item">
          <div class="lbl">Dogs</div>
          <h4>Devoted dog person</h4>
          <p>Will happily stop mid-sentence to greet yours.</p>
        </div>
      </div>
    </div>
  </section>

  <footer class="footer">
    <div class="wrap">
      <div class="footer-grid">
        <div>
          <h3>Jonah Rosenberg</h3>
          <p class="tagline">Data Science &amp; Pure Mathematics at Northwestern University.</p>
        </div>
        <div class="col">
          <div class="col-h">Pages</div>
          <a href="about.html">About</a>
          <a href="experience.html">Experience</a>
          <a href="projects.html">Projects</a>
          <a href="interests.html">Interests</a>
        </div>
        <div class="col">
          <div class="col-h">Elsewhere</div>
          <a href="mailto:jonahrosenberg2027@u.northwestern.edu">Email</a>
          <a href="https://www.linkedin.com/in/jonah-rosenberg-abb2a2299/" target="_blank">LinkedIn</a>
          <a href="https://github.com/jonahrosenberg" target="_blank">GitHub</a>
          <a href="assets/Jonah-Rosenberg-Resume.pdf" target="_blank">Résumé (PDF)</a>
        </div>
      </div>
      <div class="colophon">
        <span>© 2026 Jonah Rosenberg</span>
        <span>Evanston, Illinois</span>
      </div>
    </div>
  </footer>
</body>
</html>
