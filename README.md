<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Forge Digital — A product design studio crafting bold brands, high-performance websites, and digital products that grow businesses." />
  <title>Forge Digital — Product Design Studio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="style.css" />
</head>
<body>

  <!-- ============================================
       FIXED NAVBAR
       - Transparent + white text  →  at top of page
       - Solid white + dark text   →  after scrolling
       - Glowing hover pill effect on every link
       ============================================ -->
  <header class="navbar" id="navbar" role="banner">
    <div class="nav-wrap">

      <a href="#home" class="logo" id="logo-link" aria-label="Forge Digital home">
        <svg class="logo-icon" width="28" height="28" viewBox="0 0 28 28" fill="none" aria-hidden="true">
          <polygon points="14,2 26,26 2,26" fill="url(#lg)" />
          <defs>
            <linearGradient id="lg" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stop-color="#818cf8"/>
              <stop offset="100%" stop-color="#06b6d4"/>
            </linearGradient>
          </defs>
        </svg>
        <span class="logo-text">Forge<strong>Digital</strong></span>
      </a>

      <nav class="nav-links" id="nav-links" aria-label="Primary navigation">
        <a href="#home"     class="nav-link" id="nl-home">Home</a>
        <a href="#about"    class="nav-link" id="nl-about">About</a>
        <a href="#services" class="nav-link" id="nl-services">Services</a>
        <a href="#contact"  class="nav-link" id="nl-contact">Contact</a>
      </nav>

      <div class="nav-end">
        <a href="#contact" class="nav-btn" id="nav-cta">Start a Project</a>
        <button class="burger" id="burger" aria-label="Toggle menu" aria-expanded="false">
          <span></span><span></span><span></span>
        </button>
      </div>
    </div>

    <!-- Mobile menu -->
    <div class="mob-menu" id="mob-menu" aria-hidden="true">
      <a href="#home"     class="mob-link" id="ml-home">Home</a>
      <a href="#about"    class="mob-link" id="ml-about">About</a>
      <a href="#services" class="mob-link" id="ml-services">Services</a>
      <a href="#contact"  class="mob-link" id="ml-contact">Contact</a>
      <a href="#contact"  class="mob-cta"  id="ml-cta">Start a Project →</a>
    </div>
  </header>

  <main>

    <!-- ============ HOME ============ -->
    <section id="home" class="home-section">
      <div class="hero-glow g1" aria-hidden="true"></div>
      <div class="hero-glow g2" aria-hidden="true"></div>
      <div class="hero-glow g3" aria-hidden="true"></div>

      <div class="hero-inner">
        <span class="hero-eyebrow" id="hero-eyebrow">
          <span class="dot" aria-hidden="true"></span> Now booking Q3 2026
        </span>

        <h1 class="hero-title">
          We design<br />
          <span class="word-swap" id="word-swap" aria-live="polite">brands</span><br />
          that <span class="hero-italic">convert.</span>
        </h1>

        <p class="hero-body">
          Forge Digital is a boutique product design studio. We work with
          ambitious teams to build websites, brands, and digital products
          that perform — not just look pretty.
        </p>

        <div class="hero-btns">
          <a href="#services" class="btn-solid" id="hero-services-btn">See Our Services</a>
          <a href="#about"    class="btn-outline" id="hero-about-btn">About Us</a>
        </div>

        <div class="hero-trust">
          <span class="trust-label">Trusted by:</span>
          <div class="trust-logos" aria-label="Trusted by companies">
            <span class="tlogo">Astra</span>
            <span class="tlogo">Novacore</span>
            <span class="tlogo">Lumix</span>
            <span class="tlogo">Zephyr</span>
          </div>
        </div>
      </div>

      <div class="scroll-cue" aria-hidden="true">
        <div class="scroll-arrow"></div>
        <span>Scroll</span>
      </div>
    </section>

    <!-- ============ ABOUT ============ -->
    <section id="about" class="about-section">
      <div class="container">
        <div class="about-grid">
          <div class="about-left fade-up">
            <span class="eyebrow">Who We Are</span>
            <h2 class="section-title">Built different.<br />Designed to last.</h2>
            <p class="section-body">
              We're a team of 12 obsessive designers and developers who left large agencies
              to build something better — a studio where quality comes first and every
              client gets senior-level attention, every time.
            </p>
            <p class="section-body">
              Since 2017, we've partnered with startups and scale-ups across 20+ countries,
              helping them launch faster and look sharper than their competitors.
            </p>
            <a href="#contact" class="btn-solid" id="about-cta">Work With Us</a>
          </div>

          <div class="about-right">
            <div class="stat-box fade-up" style="--d:.1s">
              <div class="stat-num">150<span>+</span></div>
              <div class="stat-lbl">Projects Shipped</div>
            </div>
            <div class="stat-box fade-up" style="--d:.2s">
              <div class="stat-num">98<span>%</span></div>
              <div class="stat-lbl">Client Satisfaction</div>
            </div>
            <div class="stat-box fade-up" style="--d:.3s">
              <div class="stat-num">9<span>yrs</span></div>
              <div class="stat-lbl">Industry Experience</div>
            </div>
            <div class="stat-box accent fade-up" style="--d:.4s">
              <div class="stat-num">24<span>h</span></div>
              <div class="stat-lbl">Response Time</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ============ SERVICES ============ -->
    <section id="services" class="services-section">
      <div class="container">
        <div class="sec-header fade-up">
          <span class="eyebrow">What We Do</span>
          <h2 class="section-title center">Everything you need<br />to launch and grow</h2>
        </div>

        <div class="svc-grid">
          <article class="svc-card fade-up" id="svc-1" tabindex="0" style="--d:.05s">
            <div class="svc-top">
              <div class="svc-num">01</div>
              <div class="svc-icon indigo">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/></svg>
              </div>
            </div>
            <h3>Brand Identity</h3>
            <p>Logos, colour systems, typography, and brand guidelines that give your company an unmistakable voice.</p>
            <div class="svc-tags"><span>Logo Design</span><span>Style Guide</span><span>Packaging</span></div>
          </article>

          <article class="svc-card fade-up" id="svc-2" tabindex="0" style="--d:.1s">
            <div class="svc-top">
              <div class="svc-num">02</div>
              <div class="svc-icon cyan">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><rect x="2" y="3" width="20" height="14" rx="2"/><path d="M8 21h8M12 17v4"/></svg>
              </div>
            </div>
            <h3>Web Design & Development</h3>
            <p>Responsive, accessible websites and web apps designed for conversion and built to be fast everywhere.</p>
            <div class="svc-tags"><span>UI/UX</span><span>Front-End Dev</span><span>CMS</span></div>
          </article>

          <article class="svc-card fade-up" id="svc-3" tabindex="0" style="--d:.15s">
            <div class="svc-top">
              <div class="svc-num">03</div>
              <div class="svc-icon rose">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><circle cx="12" cy="12" r="3"/><path d="M19.07 4.93a10 10 0 0 1 0 14.14M4.93 4.93a10 10 0 0 0 0 14.14"/></svg>
              </div>
            </div>
            <h3>Digital Marketing</h3>
            <p>SEO, content strategy, paid ads, and social campaigns — built around your growth goals, not vanity metrics.</p>
            <div class="svc-tags"><span>SEO</span><span>Paid Ads</span><span>Analytics</span></div>
          </article>

          <article class="svc-card fade-up" id="svc-4" tabindex="0" style="--d:.2s">
            <div class="svc-top">
              <div class="svc-num">04</div>
              <div class="svc-icon indigo">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><polygon points="5 3 19 12 5 21 5 3"/></svg>
              </div>
            </div>
            <h3>Motion & Animation</h3>
            <p>Micro-interactions, explainer videos, and branded animations that make your product feel alive and premium.</p>
            <div class="svc-tags"><span>UI Animation</span><span>Lottie</span><span>Video</span></div>
          </article>

          <article class="svc-card fade-up" id="svc-5" tabindex="0" style="--d:.25s">
            <div class="svc-top">
              <div class="svc-num">05</div>
              <div class="svc-icon cyan">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M17 3a2.85 2.85 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5Z"/></svg>
              </div>
            </div>
            <h3>UX Strategy</h3>
            <p>User research, wireframes, prototypes, and usability testing — so you build the right thing, not just a thing.</p>
            <div class="svc-tags"><span>Research</span><span>Prototyping</span><span>Testing</span></div>
          </article>

          <article class="svc-card fade-up" id="svc-6" tabindex="0" style="--d:.3s">
            <div class="svc-top">
              <div class="svc-num">06</div>
              <div class="svc-icon rose">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>
              </div>
            </div>
            <h3>Design Consulting</h3>
            <p>Embedded design leadership, system audits, and team coaching for companies scaling their in-house design.</p>
            <div class="svc-tags"><span>Workshops</span><span>Design Systems</span><span>Audits</span></div>
          </article>
        </div>
      </div>
    </section>

    <!-- ============ CONTACT ============ -->
    <section id="contact" class="contact-section">
      <div class="container">
        <div class="contact-grid">
          <div class="contact-left fade-up">
            <span class="eyebrow light">Get In Touch</span>
            <h2 class="section-title light">Ready to build<br />something great?</h2>
            <p class="section-body light">
              We take on a limited number of projects each quarter to ensure
              every client gets our full attention. Tell us about your project
              and let's see if we're a good fit.
            </p>
            <div class="contact-info">
              <div class="ci"><span class="ci-icon">📧</span><span>hello@forgedigital.co</span></div>
              <div class="ci"><span class="ci-icon">📍</span><span>Mumbai, India · Remote worldwide</span></div>
              <div class="ci"><span class="ci-icon">⏰</span><span>Mon–Fri, 9 AM – 6 PM IST</span></div>
            </div>
          </div>

          <div class="contact-right fade-up" style="--d:.15s">
            <form class="cf" id="contact-form" novalidate>
              <div class="cf-row">
                <div class="cf-field">
                  <label for="cf-name">Full Name</label>
                  <input id="cf-name" type="text" name="name" placeholder="Your name" required autocomplete="name" />
                </div>
                <div class="cf-field">
                  <label for="cf-email">Email</label>
                  <input id="cf-email" type="email" name="email" placeholder="you@company.com" required autocomplete="email" />
                </div>
              </div>
              <div class="cf-field">
                <label for="cf-service">Service</label>
                <select id="cf-service" name="service">
                  <option value="">Select a service…</option>
                  <option>Brand Identity</option>
                  <option>Web Design & Development</option>
                  <option>Digital Marketing</option>
                  <option>Motion & Animation</option>
                  <option>UX Strategy</option>
                  <option>Design Consulting</option>
                </select>
              </div>
              <div class="cf-field">
                <label for="cf-msg">Your Message</label>
                <textarea id="cf-msg" name="message" rows="4" placeholder="Tell us about your project…" required></textarea>
              </div>
              <button type="submit" class="btn-solid full" id="cf-submit">
                <span id="cf-btn-text">Send Message</span>
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" aria-hidden="true"><path d="M22 2L11 13M22 2l-7 20-4-9-9-4 20-7z"/></svg>
              </button>
              <p class="cf-msg" id="cf-msg-out" role="alert" aria-live="polite"></p>
            </form>
          </div>
        </div>
      </div>
    </section>

  </main>

  <footer class="footer">
    <div class="container footer-inner">
      <div class="footer-logo">
        <svg width="20" height="20" viewBox="0 0 28 28" fill="none" aria-hidden="true">
          <polygon points="14,2 26,26 2,26" fill="url(#lg2)" />
          <defs>
            <linearGradient id="lg2" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stop-color="#818cf8"/>
              <stop offset="100%" stop-color="#06b6d4"/>
            </linearGradient>
          </defs>
        </svg>
        <span>Forge<strong>Digital</strong></span>
      </div>
      <nav class="footer-nav" aria-label="Footer links">
        <a href="#home" id="fl-home">Home</a>
        <a href="#about" id="fl-about">About</a>
        <a href="#services" id="fl-services">Services</a>
        <a href="#contact" id="fl-contact">Contact</a>
      </nav>
      <p class="footer-copy">© 2026 Forge Digital. All rights reserved.</p>
    </div>
  </footer>

  <button class="totop" id="totop" aria-label="Back to top" hidden>↑</button>

  <script src="app.js"></script>
</body>
</html>
