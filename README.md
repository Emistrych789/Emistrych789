<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Akshit Singh — Full-Stack Developer</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800&family=DM+Mono:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0a;
    --surface: #111111;
    --border: #1e1e1e;
    --accent: #c8f135;
    --accent2: #7c3aed;
    --text: #f0f0f0;
    --muted: #666;
    --card: #141414;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'DM Mono', monospace;
    overflow-x: hidden;
  }

  /* Noise overlay */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.03'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 9999;
    opacity: 0.4;
  }

  /* Grid bg */
  body::after {
    content: '';
    position: fixed;
    inset: 0;
    background-image: linear-gradient(var(--border) 1px, transparent 1px), linear-gradient(90deg, var(--border) 1px, transparent 1px);
    background-size: 60px 60px;
    pointer-events: none;
    z-index: 0;
    opacity: 0.5;
  }

  /* ——— NAV ——— */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1.25rem 3rem;
    border-bottom: 1px solid var(--border);
    background: rgba(10,10,10,0.85);
    backdrop-filter: blur(12px);
  }

  .nav-logo {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: 1.1rem;
    letter-spacing: -0.02em;
    color: var(--text);
    text-decoration: none;
  }

  .nav-logo span { color: var(--accent); }

  .nav-links {
    display: flex;
    gap: 2rem;
    list-style: none;
  }

  .nav-links a {
    font-size: 0.75rem;
    color: var(--muted);
    text-decoration: none;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    transition: color 0.2s;
  }

  .nav-links a:hover { color: var(--accent); }

  .nav-cta {
    font-size: 0.75rem;
    padding: 0.5rem 1.25rem;
    background: var(--accent);
    color: #000;
    border: none;
    cursor: pointer;
    font-family: 'DM Mono', monospace;
    font-weight: 500;
    text-decoration: none;
    letter-spacing: 0.03em;
    transition: opacity 0.2s;
  }

  .nav-cta:hover { opacity: 0.85; }

  /* ——— SECTIONS ——— */
  section { position: relative; z-index: 1; }

  /* ——— HERO ——— */
  #hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding: 6rem 3rem 4rem;
    max-width: 1200px;
    margin: 0 auto;
  }

  .hero-inner { width: 100%; }

  .hero-tag {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    font-size: 0.7rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--accent);
    border: 1px solid var(--accent);
    padding: 0.35rem 0.75rem;
    margin-bottom: 2rem;
    animation: fadeUp 0.6s ease both;
  }

  .hero-tag::before {
    content: '';
    width: 6px; height: 6px;
    background: var(--accent);
    border-radius: 50%;
    animation: pulse 2s infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.3; }
  }

  .hero-name {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: clamp(3.5rem, 9vw, 8rem);
    line-height: 0.95;
    letter-spacing: -0.03em;
    margin-bottom: 1.5rem;
    animation: fadeUp 0.6s 0.1s ease both;
  }

  .hero-name .line2 {
    display: block;
    color: transparent;
    -webkit-text-stroke: 1px var(--muted);
  }

  .hero-desc {
    font-size: 0.9rem;
    color: var(--muted);
    max-width: 500px;
    line-height: 1.8;
    margin-bottom: 3rem;
    animation: fadeUp 0.6s 0.2s ease both;
  }

  .hero-actions {
    display: flex;
    gap: 1rem;
    animation: fadeUp 0.6s 0.3s ease both;
  }

  .btn-primary {
    padding: 0.85rem 2rem;
    background: var(--accent);
    color: #000;
    text-decoration: none;
    font-size: 0.8rem;
    font-family: 'DM Mono', monospace;
    font-weight: 500;
    letter-spacing: 0.05em;
    transition: transform 0.2s, opacity 0.2s;
  }

  .btn-primary:hover { transform: translateY(-2px); opacity: 0.9; }

  .btn-ghost {
    padding: 0.85rem 2rem;
    background: transparent;
    color: var(--text);
    text-decoration: none;
    font-size: 0.8rem;
    font-family: 'DM Mono', monospace;
    letter-spacing: 0.05em;
    border: 1px solid var(--border);
    transition: border-color 0.2s, transform 0.2s;
  }

  .btn-ghost:hover { border-color: var(--muted); transform: translateY(-2px); }

  .hero-scroll {
    position: absolute;
    bottom: 2rem;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    color: var(--muted);
    font-size: 0.65rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    animation: fadeIn 1s 1s ease both;
  }

  .scroll-line {
    width: 1px;
    height: 40px;
    background: linear-gradient(var(--accent), transparent);
    animation: scrollLine 1.5s infinite;
  }

  @keyframes scrollLine {
    0% { transform: scaleY(0); transform-origin: top; }
    50% { transform: scaleY(1); transform-origin: top; }
    51% { transform: scaleY(1); transform-origin: bottom; }
    100% { transform: scaleY(0); transform-origin: bottom; }
  }

  /* ——— STATS BAR ——— */
  .stats-bar {
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
    padding: 1.5rem 3rem;
    display: flex;
    justify-content: space-around;
    background: var(--surface);
    position: relative;
    z-index: 1;
  }

  .stat {
    text-align: center;
  }

  .stat-num {
    font-family: 'Syne', sans-serif;
    font-size: 2rem;
    font-weight: 800;
    color: var(--accent);
  }

  .stat-label {
    font-size: 0.65rem;
    color: var(--muted);
    letter-spacing: 0.1em;
    text-transform: uppercase;
    margin-top: 0.25rem;
  }

  /* ——— SKILLS ——— */
  #skills {
    padding: 6rem 3rem;
    max-width: 1200px;
    margin: 0 auto;
  }

  .section-header {
    display: flex;
    align-items: baseline;
    gap: 1rem;
    margin-bottom: 3rem;
  }

  .section-num {
    font-size: 0.7rem;
    color: var(--accent);
    letter-spacing: 0.1em;
  }

  .section-title {
    font-family: 'Syne', sans-serif;
    font-size: 2.5rem;
    font-weight: 800;
    letter-spacing: -0.02em;
  }

  .skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
    gap: 1px;
    background: var(--border);
    border: 1px solid var(--border);
  }

  .skill-item {
    background: var(--bg);
    padding: 1.5rem 1rem;
    text-align: center;
    transition: background 0.2s;
    cursor: default;
  }

  .skill-item:hover { background: var(--card); }

  .skill-icon {
    font-size: 1.5rem;
    margin-bottom: 0.5rem;
    display: block;
  }

  .skill-name {
    font-size: 0.75rem;
    color: var(--muted);
    letter-spacing: 0.05em;
  }

  .skill-item:hover .skill-name { color: var(--text); }

  /* ——— PROJECTS ——— */
  #projects {
    padding: 6rem 3rem;
    max-width: 1200px;
    margin: 0 auto;
  }

  .projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    gap: 1px;
    background: var(--border);
    border: 1px solid var(--border);
  }

  .project-card {
    background: var(--bg);
    padding: 2rem;
    transition: background 0.2s;
    position: relative;
    overflow: hidden;
  }

  .project-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: var(--accent);
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.3s;
  }

  .project-card:hover::before { transform: scaleX(1); }
  .project-card:hover { background: var(--card); }

  .project-num {
    font-size: 0.65rem;
    color: var(--accent);
    letter-spacing: 0.1em;
    margin-bottom: 1rem;
  }

  .project-title {
    font-family: 'Syne', sans-serif;
    font-size: 1.3rem;
    font-weight: 700;
    margin-bottom: 0.75rem;
    letter-spacing: -0.01em;
  }

  .project-desc {
    font-size: 0.78rem;
    color: var(--muted);
    line-height: 1.8;
    margin-bottom: 1.5rem;
  }

  .project-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
  }

  .tag {
    font-size: 0.65rem;
    padding: 0.25rem 0.6rem;
    background: var(--surface);
    color: var(--muted);
    border: 1px solid var(--border);
    letter-spacing: 0.05em;
  }

  .project-links {
    display: flex;
    gap: 1rem;
  }

  .project-link {
    font-size: 0.7rem;
    color: var(--accent);
    text-decoration: none;
    letter-spacing: 0.05em;
    display: flex;
    align-items: center;
    gap: 0.3rem;
    transition: gap 0.2s;
  }

  .project-link:hover { gap: 0.5rem; }

  /* ——— ABOUT ——— */
  #about {
    padding: 6rem 3rem;
    max-width: 1200px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 4rem;
    align-items: center;
  }

  .about-text p {
    font-size: 0.85rem;
    color: var(--muted);
    line-height: 1.9;
    margin-bottom: 1rem;
  }

  .terminal {
    background: var(--surface);
    border: 1px solid var(--border);
    padding: 1.5rem;
    font-size: 0.78rem;
    line-height: 1.9;
  }

  .terminal-bar {
    display: flex;
    gap: 0.4rem;
    margin-bottom: 1rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid var(--border);
  }

  .dot { width: 10px; height: 10px; border-radius: 50%; }
  .dot.r { background: #ff5f57; }
  .dot.y { background: #febc2e; }
  .dot.g { background: #28c840; }

  .t-line { display: flex; gap: 0.5rem; }
  .t-prompt { color: var(--accent); }
  .t-cmd { color: var(--text); }
  .t-out { color: var(--muted); padding-left: 1rem; }

  /* ——— CONTACT ——— */
  #contact {
    padding: 6rem 3rem;
    max-width: 1200px;
    margin: 0 auto;
    text-align: center;
  }

  .contact-title {
    font-family: 'Syne', sans-serif;
    font-size: clamp(2.5rem, 6vw, 5rem);
    font-weight: 800;
    letter-spacing: -0.03em;
    margin-bottom: 1rem;
  }

  .contact-title span {
    color: transparent;
    -webkit-text-stroke: 1px var(--muted);
  }

  .contact-sub {
    font-size: 0.85rem;
    color: var(--muted);
    margin-bottom: 3rem;
  }

  .contact-links {
    display: flex;
    justify-content: center;
    gap: 1rem;
    flex-wrap: wrap;
  }

  /* ——— FOOTER ——— */
  footer {
    border-top: 1px solid var(--border);
    padding: 2rem 3rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 0.7rem;
    color: var(--muted);
    position: relative;
    z-index: 1;
  }

  /* ——— ANIMATIONS ——— */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  .reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }

  .reveal.visible {
    opacity: 1;
    transform: none;
  }

  /* ——— RESPONSIVE ——— */
  @media (max-width: 768px) {
    nav { padding: 1rem 1.5rem; }
    .nav-links { display: none; }
    #hero, #skills, #projects, #contact { padding: 5rem 1.5rem 3rem; }
    #about { grid-template-columns: 1fr; padding: 3rem 1.5rem; gap: 2rem; }
    .stats-bar { padding: 1.5rem; gap: 1rem; }
    footer { flex-direction: column; gap: 0.5rem; text-align: center; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a class="nav-logo" href="#"><span>//</span> akshit.dev</a>
  <ul class="nav-links">
    <li><a href="#skills">Skills</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a class="nav-cta" href="mailto:akshit@email.com">Hire me →</a>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-inner">
    <div class="hero-tag">Available for opportunities</div>
    <h1 class="hero-name">
      Akshit<br>
      <span class="line2">Singh</span>
    </h1>
    <p class="hero-desc">
      Full-stack developer building clean, performant web applications.
      Passionate about turning ideas into products with great user experiences.
    </p>
    <div class="hero-actions">
      <a class="btn-primary" href="#projects">View Projects</a>
      <a class="btn-ghost" href="https://github.com/akshitsingh" target="_blank">GitHub ↗</a>
    </div>
  </div>
  <div class="hero-scroll">
    <div class="scroll-line"></div>
    <span>scroll</span>
  </div>
</section>

<!-- STATS -->
<div class="stats-bar">
  <div class="stat">
    <div class="stat-num">10+</div>
    <div class="stat-label">Projects Built</div>
  </div>
  <div class="stat">
    <div class="stat-num">5+</div>
    <div class="stat-label">Tech Stacks</div>
  </div>
  <div class="stat">
    <div class="stat-num">100%</div>
    <div class="stat-label">Open to Work</div>
  </div>
  <div class="stat">
    <div class="stat-num">∞</div>
    <div class="stat-label">Curiosity</div>
  </div>
</div>

<!-- SKILLS -->
<section id="skills">
  <div class="section-header reveal">
    <span class="section-num">01 /</span>
    <h2 class="section-title">Tech Stack</h2>
  </div>
  <div class="skills-grid reveal">
    <div class="skill-item"><span class="skill-icon">⚛</span><div class="skill-name">React</div></div>
    <div class="skill-item"><span class="skill-icon">🟩</span><div class="skill-name">Node.js</div></div>
    <div class="skill-item"><span class="skill-icon">🔷</span><div class="skill-name">TypeScript</div></div>
    <div class="skill-item"><span class="skill-icon">🐘</span><div class="skill-name">PostgreSQL</div></div>
    <div class="skill-item"><span class="skill-icon">🍃</span><div class="skill-name">MongoDB</div></div>
    <div class="skill-item"><span class="skill-icon">🐳</span><div class="skill-name">Docker</div></div>
    <div class="skill-item"><span class="skill-icon">☁</span><div class="skill-name">AWS</div></div>
    <div class="skill-item"><span class="skill-icon">🐙</span><div class="skill-name">Git / GitHub</div></div>
    <div class="skill-item"><span class="skill-icon">▲</span><div class="skill-name">Next.js</div></div>
    <div class="skill-item"><span class="skill-icon">🐍</span><div class="skill-name">Python</div></div>
    <div class="skill-item"><span class="skill-icon">💨</span><div class="skill-name">Tailwind CSS</div></div>
    <div class="skill-item"><span class="skill-icon">🔴</span><div class="skill-name">Redis</div></div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <div class="section-header reveal">
    <span class="section-num">02 /</span>
    <h2 class="section-title">Projects</h2>
  </div>
  <div class="projects-grid">
    <div class="project-card reveal">
      <div class="project-num">// 001</div>
      <div class="project-title">DevTask Manager</div>
      <p class="project-desc">A full-stack task management app with real-time collaboration, drag-and-drop boards, and team workspaces. Built with React and Node.js.</p>
      <div class="project-tags">
        <span class="tag">React</span><span class="tag">Node.js</span><span class="tag">Socket.io</span><span class="tag">MongoDB</span>
      </div>
      <div class="project-links">
        <a class="project-link" href="#" target="_blank">Live Demo →</a>
        <a class="project-link" href="#" target="_blank">GitHub →</a>
      </div>
    </div>
    <div class="project-card reveal">
      <div class="project-num">// 002</div>
      <div class="project-title">Weather Dashboard</div>
      <p class="project-desc">A clean weather app with location-based forecasts, interactive maps, and historical data visualization using Chart.js and OpenWeather API.</p>
      <div class="project-tags">
        <span class="tag">React</span><span class="tag">REST API</span><span class="tag">Chart.js</span><span class="tag">CSS</span>
      </div>
      <div class="project-links">
        <a class="project-link" href="#" target="_blank">Live Demo →</a>
        <a class="project-link" href="#" target="_blank">GitHub →</a>
      </div>
    </div>
    <div class="project-card reveal">
      <div class="project-num">// 003</div>
      <div class="project-title">E-Commerce API</div>
      <p class="project-desc">RESTful API for an e-commerce platform with JWT authentication, product management, cart system, and Stripe payment integration.</p>
      <div class="project-tags">
        <span class="tag">Node.js</span><span class="tag">Express</span><span class="tag">PostgreSQL</span><span class="tag">Stripe</span>
      </div>
      <div class="project-links">
        <a class="project-link" href="#" target="_blank">GitHub →</a>
      </div>
    </div>
    <div class="project-card reveal">
      <div class="project-num">// 004</div>
      <div class="project-title">Portfolio v1</div>
      <p class="project-desc">My personal portfolio site — the one you're looking at right now. Built from scratch with vanilla HTML, CSS, and JS. No frameworks needed.</p>
      <div class="project-tags">
        <span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">JavaScript</span>
      </div>
      <div class="project-links">
        <a class="project-link" href="#" target="_blank">GitHub →</a>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="about-text reveal">
    <div class="section-header">
      <span class="section-num">03 /</span>
      <h2 class="section-title">About</h2>
    </div>
    <p>Hey! I'm Akshit Singh, a full-stack developer and CS student who loves building things for the web. I'm passionate about writing clean code and creating experiences that are both functional and beautiful.</p>
    <p>I'm currently looking for internships or entry-level opportunities where I can grow alongside a great team and ship real products.</p>
    <p>When I'm not coding, I'm probably exploring new tech, contributing to open source, or tinkering with side projects.</p>
  </div>
  <div class="terminal reveal">
    <div class="terminal-bar">
      <div class="dot r"></div>
      <div class="dot y"></div>
      <div class="dot g"></div>
    </div>
    <div class="t-line"><span class="t-prompt">~$</span><span class="t-cmd">whoami</span></div>
    <div class="t-out">akshit-singh</div>
    <div class="t-line"><span class="t-prompt">~$</span><span class="t-cmd">cat skills.txt</span></div>
    <div class="t-out">React, Node.js, TypeScript, PostgreSQL</div>
    <div class="t-out">MongoDB, Docker, AWS, Next.js</div>
    <div class="t-line"><span class="t-prompt">~$</span><span class="t-cmd">cat status.txt</span></div>
    <div class="t-out" style="color: #c8f135;">✓ Open to work — let's build something!</div>
    <div class="t-line"><span class="t-prompt">~$</span><span class="t-cmd">cat education.txt</span></div>
    <div class="t-out">B.Tech Computer Science — In progress</div>
    <div class="t-line" style="margin-top: 0.5rem;"><span class="t-prompt">~$</span><span class="t-cmd" style="animation: blink 1s infinite step-end;">_</span></div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="reveal">
    <h2 class="contact-title">Let's <span>Build</span><br>Together.</h2>
    <p class="contact-sub">Open to internships, freelance projects, and full-time opportunities.</p>
    <div class="contact-links">
      <a class="btn-primary" href="mailto:akshit@email.com">Send an Email</a>
      <a class="btn-ghost" href="https://linkedin.com/in/akshitsingh" target="_blank">LinkedIn ↗</a>
      <a class="btn-ghost" href="https://github.com/akshitsingh" target="_blank">GitHub ↗</a>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <span>© 2026 Akshit Singh. All rights reserved.</span>
  <span>Designed & built by Akshit Singh</span>
</footer>

<style>
@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0; }
}
</style>

<script>
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver(entries => {
    entries.forEach((entry, i) => {
      if (entry.isIntersecting) {
        setTimeout(() => entry.target.classList.add('visible'), i * 80);
      }
    });
  }, { threshold: 0.1 });

  reveals.forEach(el => observer.observe(el));
</script>
</body>
</html>
