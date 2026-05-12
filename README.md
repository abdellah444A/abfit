<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Abdellah Zamel — Fitness Coach</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;900&family=Bebas+Neue&family=Playfair+Display:wght@700;900&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --red: #D92B2B;
    --red-dark: #AA1F1F;
    --red-light: #FF4444;
    --white: #FFFFFF;
    --off-white: #F8F6F3;
    --light-gray: #F0EDEA;
    --mid-gray: #E2DFDB;
    --dark-gray: #888;
    --text: #1A1A1A;
    --text2: #555;
    --text3: #999;
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Cairo', sans-serif;
    background: var(--white);
    color: var(--text);
    overflow-x: hidden;
  }

  /* ─── SCROLLBAR ─── */
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--light-gray); }
  ::-webkit-scrollbar-thumb { background: var(--red); }

  /* ─── NAV ─── */
  nav {
    position: fixed; top: 0; width: 100%; z-index: 1000;
    background: rgba(255,255,255,0.97);
    border-bottom: 1px solid var(--mid-gray);
    backdrop-filter: blur(12px);
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 3rem; height: 72px;
    transition: box-shadow .3s;
  }
  nav.scrolled { box-shadow: 0 4px 30px rgba(0,0,0,.08); }
  .nav-logo { display: flex; flex-direction: column; line-height: 1; }
  .nav-logo-main { font-family: 'Bebas Neue', sans-serif; font-size: 1.5rem; letter-spacing: 3px; color: var(--text); }
  .nav-logo-main span { color: var(--red); }
  .nav-logo-sub { font-size: .6rem; letter-spacing: 5px; color: var(--text3); font-weight: 300; text-transform: uppercase; margin-top: 2px; }
  .nav-links { display: flex; gap: .25rem; list-style: none; }
  .nav-links a {
    text-decoration: none; color: var(--text2); font-size: .82rem;
    font-weight: 600; padding: .5rem 1rem; letter-spacing: 1px;
    position: relative; transition: color .2s;
  }
  .nav-links a::after {
    content: ''; position: absolute; bottom: 0; right: 50%; left: 50%;
    height: 2px; background: var(--red); transition: all .25s;
  }
  .nav-links a:hover, .nav-links a.active { color: var(--red); }
  .nav-links a:hover::after, .nav-links a.active::after { right: 0; left: 0; }
  .nav-cta {
    background: var(--red); color: #fff; border: none;
    padding: .6rem 1.6rem; font-family: 'Cairo', sans-serif;
    font-weight: 700; font-size: .82rem; cursor: pointer;
    letter-spacing: 1px; transition: background .2s;
  }
  .nav-cta:hover { background: var(--red-dark); }

  /* ─── PAGES ─── */
  .page { display: none; padding-top: 72px; min-height: 100vh; }
  .page.active { display: block; }

  /* ─── SECTION HEADERS ─── */
  .sec-eyebrow { font-size: .65rem; letter-spacing: 6px; color: var(--red); font-weight: 700; text-transform: uppercase; margin-bottom: .6rem; display: block; }
  .sec-title { font-family: 'Bebas Neue', sans-serif; font-size: clamp(2rem, 4vw, 3.2rem); letter-spacing: 2px; line-height: 1; color: var(--text); }
  .sec-title span { color: var(--red); }
  .sec-desc { font-size: .9rem; color: var(--text2); line-height: 1.8; margin-top: .7rem; }

  /* ═══════════════════════════════
     HOME PAGE
  ═══════════════════════════════ */

  /* HERO */
  .hero {
    position: relative; min-height: calc(100vh - 72px);
    display: grid; grid-template-columns: 1fr 1fr; overflow: hidden;
  }
  .hero-left {
    background: var(--text);
    display: flex; flex-direction: column; justify-content: center;
    padding: 5rem 4rem; position: relative; z-index: 1;
  }
  .hero-left::after {
    content: ''; position: absolute; top: 0; left: 0;
    width: 100%; height: 4px; background: var(--red);
  }
  .hero-tag {
    display: inline-flex; align-items: center; gap: .5rem;
    font-size: .65rem; letter-spacing: 5px; color: var(--red);
    font-weight: 700; margin-bottom: 1.5rem; text-transform: uppercase;
  }
  .hero-tag::before { content: ''; width: 24px; height: 1px; background: var(--red); }
  .hero-h1 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(3.5rem, 7vw, 6rem); letter-spacing: 3px;
    line-height: .95; color: #fff; margin-bottom: 1.5rem;
  }
  .hero-h1 em { color: var(--red); font-style: normal; display: block; }
  .hero-desc { font-size: .95rem; color: #aaa; line-height: 1.8; max-width: 380px; margin-bottom: 2.5rem; }
  .hero-btns { display: flex; gap: 1rem; flex-wrap: wrap; }
  .btn-primary {
    background: var(--red); color: #fff; border: none;
    padding: .85rem 2.2rem; font-family: 'Cairo', sans-serif;
    font-weight: 700; font-size: .9rem; cursor: pointer;
    letter-spacing: 1px; transition: background .2s;
    display: inline-flex; align-items: center; gap: .5rem;
  }
  .btn-primary:hover { background: var(--red-light); }
  .btn-ghost {
    background: transparent; color: #fff;
    border: 1px solid rgba(255,255,255,.25);
    padding: .85rem 2.2rem; font-family: 'Cairo', sans-serif;
    font-weight: 600; font-size: .9rem; cursor: pointer;
    letter-spacing: 1px; transition: all .2s;
  }
  .btn-ghost:hover { border-color: var(--red); color: var(--red); }
  .hero-stats {
    display: flex; gap: 2.5rem; margin-top: 3rem;
    border-top: 1px solid rgba(255,255,255,.08); padding-top: 2rem;
  }
  .hero-stat-num { font-family: 'Bebas Neue', sans-serif; font-size: 2.2rem; color: var(--red); letter-spacing: 2px; line-height: 1; }
  .hero-stat-label { font-size: .68rem; color: #666; letter-spacing: 2px; margin-top: .25rem; }

  .hero-right { position: relative; overflow: hidden; }
  .hero-right img { width: 100%; height: 100%; object-fit: cover; object-position: center top; filter: grayscale(20%); }
  .hero-right::before {
    content: ''; position: absolute; inset: 0; z-index: 1;
    background: linear-gradient(to right, rgba(26,26,26,.3) 0%, transparent 40%);
  }
  .hero-right-badge {
    position: absolute; bottom: 2.5rem; right: 2rem; z-index: 2;
    background: var(--red); color: #fff; padding: 1rem 1.5rem;
    text-align: center;
  }
  .hero-badge-num { font-family: 'Bebas Neue', sans-serif; font-size: 2.5rem; letter-spacing: 2px; line-height: 1; }
  .hero-badge-text { font-size: .65rem; letter-spacing: 3px; font-weight: 600; opacity: .9; }

  /* TICKER */
  .ticker { background: var(--red); padding: .9rem 0; overflow: hidden; white-space: nowrap; }
  .ticker-inner { display: inline-flex; gap: 3rem; animation: ticker 20s linear infinite; }
  .ticker-inner span { font-family: 'Bebas Neue', sans-serif; font-size: 1rem; letter-spacing: 4px; color: #fff; }
  .ticker-inner span::before { content: '◆ '; opacity: .6; }
  @keyframes ticker { from { transform: translateX(0); } to { transform: translateX(-50%); } }

  /* SERVICES */
  .services { padding: 6rem 3rem; background: var(--white); }
  .services-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1.5rem; margin-top: 3rem; }
  .service-card {
    background: var(--off-white); padding: 2rem;
    border: 1px solid var(--mid-gray);
    transition: all .3s; position: relative; overflow: hidden;
  }
  .service-card::before {
    content: ''; position: absolute; bottom: 0; right: 0; left: 0;
    height: 3px; background: var(--red); transform: scaleX(0);
    transform-origin: right; transition: transform .3s;
  }
  .service-card:hover { border-color: var(--red); background: #fff; }
  .service-card:hover::before { transform: scaleX(1); }
  .service-card:hover { box-shadow: 0 8px 40px rgba(217,43,43,.08); }
  .service-num { font-family: 'Bebas Neue', sans-serif; font-size: 3rem; color: var(--mid-gray); line-height: 1; margin-bottom: .8rem; letter-spacing: 2px; }
  .service-icon { font-size: 1.8rem; margin-bottom: .8rem; display: block; }
  .service-title { font-size: 1rem; font-weight: 700; margin-bottom: .5rem; }
  .service-desc { font-size: .82rem; color: var(--text2); line-height: 1.7; }

  /* MOTIVATION SECTION */
  .motivation-section {
    background: var(--text); padding: 5rem 3rem;
    display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; align-items: center;
  }
  .motivation-img { position: relative; }
  .motivation-img img { width: 100%; height: 420px; object-fit: cover; object-position: top; }
  .motivation-img-overlay {
    position: absolute; bottom: 1.5rem; right: 1.5rem;
    background: var(--red); padding: 1.2rem 1.5rem;
  }
  .mio-text { font-family: 'Bebas Neue', sans-serif; font-size: 1.3rem; letter-spacing: 2px; color: #fff; }
  .motivation-content .sec-title { color: #fff; }
  .motivation-content .sec-desc { color: #aaa; }
  .motivation-quote {
    border-right: 3px solid var(--red); padding-right: 1.5rem;
    margin: 2rem 0; font-size: 1.1rem; font-style: italic; color: #ccc; line-height: 1.7;
  }
  .motivation-quote strong { color: var(--red); font-style: normal; }
  .motivation-list { list-style: none; display: flex; flex-direction: column; gap: .8rem; margin-top: 1.5rem; }
  .motivation-list li { display: flex; align-items: center; gap: .8rem; font-size: .88rem; color: #ccc; }
  .motivation-list li::before { content: '✓'; background: var(--red); color: #fff; width: 20px; height: 20px; display: flex; align-items: center; justify-content: center; font-size: .7rem; font-weight: 700; flex-shrink: 0; }

  /* TESTIMONIALS */
  .testimonials { padding: 5rem 3rem; background: var(--off-white); }
  .test-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1.5rem; margin-top: 3rem; }
  .test-card {
    background: #fff; padding: 2rem;
    border: 1px solid var(--mid-gray); position: relative;
  }
  .test-quote-mark { font-family: 'Playfair Display', serif; font-size: 5rem; color: var(--red); line-height: .5; opacity: .15; position: absolute; top: 1rem; right: 1.5rem; }
  .test-text { font-size: .88rem; color: var(--text2); line-height: 1.8; margin-bottom: 1.2rem; font-style: italic; }
  .test-author { display: flex; align-items: center; gap: .8rem; }
  .test-avatar { width: 44px; height: 44px; border-radius: 50%; overflow: hidden; flex-shrink: 0; }
  .test-avatar img { width: 100%; height: 100%; object-fit: cover; }
  .test-name { font-size: .85rem; font-weight: 700; }
  .test-goal { font-size: .72rem; color: var(--red); letter-spacing: 1px; }
  .test-stars { color: var(--red); font-size: .8rem; margin-bottom: .8rem; }

  /* ═══════════════════════════════
     ABOUT PAGE
  ═══════════════════════════════ */
  .about-hero-section {
    display: grid; grid-template-columns: 1fr 1fr; min-height: 80vh; overflow: hidden;
  }
  .about-img-col { position: relative; overflow: hidden; }
  .about-img-col img { width: 100%; height: 100%; object-fit: cover; object-position: top; }
  .about-img-col::after {
    content: ''; position: absolute; inset: 0;
    background: linear-gradient(to left, rgba(26,26,26,.1) 0%, transparent 60%);
  }
  .about-content-col {
    background: var(--white); padding: 5rem 4rem;
    display: flex; flex-direction: column; justify-content: center;
  }
  .about-name { font-family: 'Bebas Neue', sans-serif; font-size: clamp(2.5rem, 5vw, 4rem); letter-spacing: 3px; line-height: .95; margin: .5rem 0; }
  .about-name span { color: var(--red); }
  .about-role { font-size: .7rem; letter-spacing: 5px; color: var(--red); font-weight: 700; text-transform: uppercase; }
  .about-bio { font-size: .92rem; color: var(--text2); line-height: 1.9; margin-top: 1.5rem; }
  .about-creds-strip { display: grid; grid-template-columns: repeat(4,1fr); border-top: 1px solid var(--mid-gray); border-bottom: 1px solid var(--mid-gray); }
  .about-cred { padding: 1.5rem 1rem; text-align: center; border-left: 1px solid var(--mid-gray); }
  .about-cred:last-child { border-left: none; }
  .about-cred-icon { font-size: 1.4rem; margin-bottom: .4rem; }
  .about-cred-title { font-size: .8rem; font-weight: 700; margin-bottom: .2rem; }
  .about-cred-sub { font-size: .68rem; color: var(--text3); }

  .philosophy-section { padding: 5rem 3rem; background: var(--off-white); }
  .philo-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 1.5rem; margin-top: 3rem; }
  .philo-card {
    background: #fff; padding: 2rem; border: 1px solid var(--mid-gray);
    position: relative; overflow: hidden;
  }
  .philo-card::after {
    content: ''; position: absolute; top: 0; right: 0; left: 0;
    height: 3px; background: var(--red);
  }
  .philo-number { font-family: 'Bebas Neue', sans-serif; font-size: 3.5rem; color: var(--light-gray); line-height: 1; letter-spacing: 2px; }
  .philo-title { font-size: .95rem; font-weight: 700; margin: .5rem 0; }
  .philo-desc { font-size: .8rem; color: var(--text2); line-height: 1.7; }

  .contact-section { padding: 5rem 3rem; background: var(--text); }
  .contact-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1.5rem; margin-top: 3rem; }
  .contact-card {
    border: 1px solid rgba(255,255,255,.1); padding: 2rem;
    display: flex; align-items: flex-start; gap: 1.2rem;
    transition: border-color .3s;
  }
  .contact-card:hover { border-color: var(--red); }
  .contact-icon-wrap {
    background: var(--red); width: 44px; height: 44px; flex-shrink: 0;
    display: flex; align-items: center; justify-content: center; font-size: 1.2rem;
  }
  .contact-label { font-size: .68rem; letter-spacing: 3px; color: #777; text-transform: uppercase; margin-bottom: .4rem; }
  .contact-val { font-size: .95rem; font-weight: 700; color: #fff; }
  .contact-val a { color: var(--red); text-decoration: none; }
  .contact-val a:hover { text-decoration: underline; }

  /* ═══════════════════════════════
     EXERCISES PAGE
  ═══════════════════════════════ */
  .exercises-page { background: var(--white); }
  .exercises-header { background: var(--text); padding: 4rem 3rem; }
  .muscles-selector { display: grid; grid-template-columns: repeat(6, 1fr); gap: 1px; background: var(--mid-gray); margin-top: 3rem; }
  .muscle-btn {
    background: var(--white); padding: 1.5rem 1rem; text-align: center;
    cursor: pointer; transition: all .2s; border: none; font-family: 'Cairo', sans-serif;
  }
  .muscle-btn:hover, .muscle-btn.active { background: var(--red); }
  .muscle-btn:hover .mb-name, .muscle-btn.active .mb-name { color: #fff; }
  .muscle-btn:hover .mb-count, .muscle-btn.active .mb-count { color: rgba(255,255,255,.7); }
  .mb-icon { font-size: 1.8rem; margin-bottom: .4rem; display: block; }
  .mb-name { font-size: .82rem; font-weight: 700; color: var(--text); display: block; }
  .mb-count { font-size: .65rem; color: var(--text3); margin-top: .2rem; display: block; }

  .exercises-content { padding: 3rem; }
  .level-tabs { display: flex; gap: .5rem; margin-bottom: 2rem; flex-wrap: wrap; }
  .level-tab {
    background: transparent; border: 1px solid var(--mid-gray);
    color: var(--text2); padding: .5rem 1.3rem; font-family: 'Cairo', sans-serif;
    font-size: .8rem; font-weight: 600; cursor: pointer; letter-spacing: 1px;
    transition: all .2s;
  }
  .level-tab.active, .level-tab:hover { background: var(--red); border-color: var(--red); color: #fff; }

  .ex-cards { display: grid; grid-template-columns: repeat(auto-fill, minmax(290px, 1fr)); gap: 1.5rem; }
  .ex-card2 {
    background: var(--white); border: 1px solid var(--mid-gray); overflow: hidden;
    transition: all .3s; cursor: pointer;
  }
  .ex-card2:hover { box-shadow: 0 12px 40px rgba(0,0,0,.1); transform: translateY(-4px); border-color: var(--red); }
  .ex-card2-img { height: 200px; overflow: hidden; position: relative; }
  .ex-card2-img img { width: 100%; height: 100%; object-fit: cover; transition: transform .4s; }
  .ex-card2:hover .ex-card2-img img { transform: scale(1.05); }
  .ex-card2-img-overlay {
    position: absolute; inset: 0;
    background: linear-gradient(to top, rgba(0,0,0,.5) 0%, transparent 60%);
  }
  .ex-level-badge {
    position: absolute; top: .8rem; right: .8rem;
    font-size: .62rem; font-weight: 700; letter-spacing: 2px;
    padding: .3rem .7rem; text-transform: uppercase;
  }
  .badge-b { background: #22C55E; color: #fff; }
  .badge-i { background: var(--red); color: #fff; }
  .badge-a { background: #1A1A1A; color: #fff; }
  .ex-card2-body { padding: 1.2rem 1.5rem; }
  .ex-card2-muscle { font-size: .65rem; color: var(--red); letter-spacing: 3px; font-weight: 700; margin-bottom: .4rem; }
  .ex-card2-name { font-size: 1rem; font-weight: 700; margin-bottom: .6rem; }
  .ex-card2-desc { font-size: .8rem; color: var(--text2); line-height: 1.7; margin-bottom: 1rem; }
  .ex-card2-stats { display: grid; grid-template-columns: repeat(3,1fr); gap: .5rem; background: var(--off-white); padding: .7rem; }
  .ecs { text-align: center; }
  .ecs-val { font-family: 'Bebas Neue', sans-serif; font-size: 1.3rem; letter-spacing: 1px; color: var(--red); }
  .ecs-label { font-size: .62rem; color: var(--text3); margin-top: .1rem; }

  /* ═══════════════════════════════
     NUTRITION PAGE
  ═══════════════════════════════ */
  .nutrition-page { background: var(--white); }
  .nutrition-hero-section {
    background: var(--off-white); padding: 4rem 3rem;
    display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; align-items: center;
  }
  .nutrition-hero-img { position: relative; }
  .nutrition-hero-img img { width: 100%; height: 380px; object-fit: cover; }
  .nutrition-hero-img::before {
    content: ''; position: absolute; top: -1rem; right: -1rem;
    width: 60%; height: 60%; border: 3px solid var(--red); z-index: -1;
  }
  .nutrition-quote-box {
    background: var(--red); padding: 2rem; margin-top: 2rem;
  }
  .nqb-text { font-size: .95rem; color: #fff; font-style: italic; line-height: 1.7; }
  .nqb-author { font-size: .72rem; color: rgba(255,255,255,.7); letter-spacing: 3px; margin-top: .8rem; font-weight: 700; }

  .meals-section { padding: 5rem 3rem; }
  .meals-grid2 { display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 1.5rem; margin-top: 3rem; }
  .meal-card3 { border: 1px solid var(--mid-gray); overflow: hidden; transition: box-shadow .3s; }
  .meal-card3:hover { box-shadow: 0 8px 30px rgba(0,0,0,.08); }
  .meal-card3-img { height: 180px; overflow: hidden; position: relative; }
  .meal-card3-img img { width: 100%; height: 100%; object-fit: cover; transition: transform .4s; }
  .meal-card3:hover .meal-card3-img img { transform: scale(1.04); }
  .meal-time-badge {
    position: absolute; bottom: 0; right: 0; left: 0;
    background: rgba(26,26,26,.8); padding: .6rem 1rem;
    display: flex; justify-content: space-between; align-items: center;
  }
  .meal-time-text { font-size: .65rem; letter-spacing: 3px; color: #fff; font-weight: 700; text-transform: uppercase; }
  .meal-kcal-badge { background: var(--red); color: #fff; font-size: .65rem; font-weight: 700; padding: .25rem .7rem; letter-spacing: 1px; }
  .meal-card3-body { padding: 1.2rem 1.5rem; }
  .meal-card3-name { font-size: 1rem; font-weight: 700; margin-bottom: 1rem; }
  .ingredient { display: flex; justify-content: space-between; align-items: center; padding: .45rem 0; border-bottom: 1px solid var(--light-gray); font-size: .82rem; }
  .ingredient:last-of-type { border-bottom: none; }
  .ing-name2 { color: var(--text); }
  .ing-macros2 { font-size: .72rem; color: var(--text3); }
  .ing-macros2 b { color: var(--red); }
  .meal-macro-bar { display: grid; grid-template-columns: repeat(3,1fr); background: var(--off-white); margin-top: 1rem; }
  .mmb-item { padding: .6rem; text-align: center; }
  .mmb-val { font-family: 'Bebas Neue', sans-serif; font-size: 1.3rem; color: var(--red); letter-spacing: 1px; }
  .mmb-label { font-size: .6rem; color: var(--text3); }

  .nutrition-rules { padding: 5rem 3rem; background: var(--text); }
  .rules-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1px; background: #333; margin-top: 3rem; }
  .rule-item { background: #1C1C1C; padding: 2rem 1.5rem; }
  .rule-num { font-family: 'Bebas Neue', sans-serif; font-size: 2.5rem; color: var(--red); line-height: 1; margin-bottom: .5rem; letter-spacing: 2px; }
  .rule-title { font-size: .88rem; font-weight: 700; color: #fff; margin-bottom: .5rem; }
  .rule-text { font-size: .78rem; color: #888; line-height: 1.7; }

  /* ═══════════════════════════════
     REGISTER PAGE
  ═══════════════════════════════ */
  .register-page { background: var(--off-white); }
  .register-hero {
    background: var(--text); padding: 4rem 3rem;
    display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; align-items: center;
  }
  .register-hero-img img { width: 100%; height: 340px; object-fit: cover; object-position: top; }
  .register-hero .sec-title { color: #fff; }
  .register-hero .sec-desc { color: #aaa; }

  .register-body { padding: 4rem 3rem; }
  .register-grid { display: grid; grid-template-columns: 1fr 1.3fr; gap: 3rem; align-items: start; }
  .register-benefits {}
  .benefit-item { display: flex; gap: 1rem; align-items: flex-start; margin-bottom: 1.5rem; }
  .benefit-icon { background: var(--red); color: #fff; width: 40px; height: 40px; display: flex; align-items: center; justify-content: center; font-size: 1rem; flex-shrink: 0; }
  .benefit-title { font-size: .9rem; font-weight: 700; margin-bottom: .3rem; }
  .benefit-desc { font-size: .8rem; color: var(--text2); line-height: 1.6; }

  .register-form-wrap { background: #fff; padding: 2.5rem; border: 1px solid var(--mid-gray); }
  .form-section-head {
    font-family: 'Bebas Neue', sans-serif; font-size: 1rem; letter-spacing: 3px;
    color: var(--red); margin: 1.5rem 0 .8rem; padding-bottom: .5rem;
    border-bottom: 1px solid var(--light-gray);
  }
  .form-section-head:first-child { margin-top: 0; }
  .f2-row { display: grid; grid-template-columns: 1fr 1fr; gap: .8rem; margin-bottom: .8rem; }
  .f2-group { margin-bottom: .8rem; }
  .f2-label { display: block; font-size: .68rem; letter-spacing: 3px; color: var(--text3); margin-bottom: .4rem; text-transform: uppercase; }
  .f2-input {
    width: 100%; background: var(--off-white); border: 1px solid var(--mid-gray);
    border-bottom: 2px solid var(--mid-gray); color: var(--text);
    padding: .75rem 1rem; font-family: 'Cairo', sans-serif; font-size: .88rem;
    outline: none; transition: border-color .2s;
  }
  .f2-input:focus { border-bottom-color: var(--red); background: #fff; }
  .f2-input option { background: #fff; }
  .submit-btn3 {
    width: 100%; background: var(--red); color: #fff; border: none;
    padding: 1rem; font-family: 'Cairo', sans-serif; font-weight: 700;
    font-size: 1rem; cursor: pointer; letter-spacing: 2px;
    transition: background .2s; margin-top: .5rem;
  }
  .submit-btn3:hover { background: var(--red-dark); }

  .prog-result3 { display: none; background: var(--text); padding: 2rem; margin-top: 1.5rem; }
  .prog-result3.show { display: block; }
  .pr3-greeting { font-family: 'Bebas Neue', sans-serif; font-size: 1.4rem; letter-spacing: 2px; color: var(--red); margin-bottom: 1.2rem; padding-bottom: .8rem; border-bottom: 1px solid #333; }
  .pr3-stats { display: grid; grid-template-columns: repeat(3,1fr); gap: .8rem; margin-bottom: 1.2rem; }
  .pr3-stat { background: #222; padding: .8rem; text-align: center; }
  .pr3-val { font-family: 'Bebas Neue', sans-serif; font-size: 1.5rem; color: var(--red); letter-spacing: 1px; }
  .pr3-lbl { font-size: .62rem; color: #777; margin-top: .2rem; }
  .pr3-week { display: flex; flex-direction: column; gap: .5rem; }
  .pr3-day { display: flex; align-items: center; gap: .8rem; background: #222; padding: .7rem 1rem; border-right: 3px solid var(--red); }
  .pr3-dnum { width: 32px; height: 32px; background: rgba(217,43,43,.15); border: 1px solid var(--red); display: flex; align-items: center; justify-content: center; font-family: 'Bebas Neue', sans-serif; font-size: 1rem; color: var(--red); flex-shrink: 0; }
  .pr3-dname { font-size: .85rem; font-weight: 700; color: #fff; }
  .pr3-dmuscles { font-size: .7rem; color: #777; margin-top: .15rem; }

  /* ─── FOOTER ─── */
  footer {
    background: #0D0D0D; border-top: 3px solid var(--red);
    padding: 3rem; display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 2rem; align-items: center;
  }
  .footer-logo-main { font-family: 'Bebas Neue', sans-serif; font-size: 1.8rem; letter-spacing: 4px; color: #fff; }
  .footer-logo-main span { color: var(--red); }
  .footer-logo-sub { font-size: .62rem; letter-spacing: 5px; color: #555; margin-top: .3rem; }
  .footer-links { display: flex; flex-direction: column; gap: .5rem; }
  .footer-links a { color: #888; text-decoration: none; font-size: .82rem; transition: color .2s; }
  .footer-links a:hover { color: var(--red); }
  .footer-contact { text-align: left; }
  .footer-contact p { font-size: .82rem; color: #888; margin-bottom: .4rem; }
  .footer-contact a { color: var(--red); text-decoration: none; }
  .footer-copy { text-align: center; padding: 1.2rem; background: #0D0D0D; border-top: 1px solid #1a1a1a; font-size: .72rem; color: #555; }

  /* ─── ANIMATIONS ─── */
  @keyframes fadeUp { from { opacity: 0; transform: translateY(24px); } to { opacity: 1; transform: translateY(0); } }
  .animate-in { animation: fadeUp .5s ease forwards; }
  .animate-in:nth-child(2) { animation-delay: .1s; }
  .animate-in:nth-child(3) { animation-delay: .2s; }
  .animate-in:nth-child(4) { animation-delay: .3s; }

  /* ─── RESPONSIVE ─── */
  @media (max-width: 768px) {
    nav { padding: 0 1rem; }
    .nav-links { display: none; }
    .hero, .motivation-section, .about-hero-section, .nutrition-hero-section, .register-hero { grid-template-columns: 1fr; }
    .hero-left { padding: 3rem 1.5rem; }
    .hero-right { height: 320px; }
    .muscles-selector { grid-template-columns: repeat(3,1fr); }
    footer { grid-template-columns: 1fr; }
    .register-grid { grid-template-columns: 1fr; }
    .services, .motivation-section, .testimonials, .philosophy-section, .contact-section, .exercises-content, .meals-section, .nutrition-rules, .register-body { padding: 3rem 1.5rem; }
  }
</style>
</head>
<body>

<!-- ══════════ NAVIGATION ══════════ -->
<nav id="mainNav">
  <div class="nav-logo">
    <div class="nav-logo-main">ABDELLAH <span>ZAMEL</span></div>
    <div class="nav-logo-sub">Fitness &amp; Nutrition Coach</div>
  </div>
  <ul class="nav-links">
    <li><a href="#" class="active" onclick="showPage('home',this)">الرئيسية</a></li>
    <li><a href="#" onclick="showPage('about',this)">المدرب</a></li>
    <li><a href="#" onclick="showPage('exercises',this)">التمارين</a></li>
    <li><a href="#" onclick="showPage('nutrition',this)">التغذية</a></li>
    <li><a href="#" onclick="showPage('register',this)">سجّل</a></li>
  </ul>
  <button class="nav-cta" onclick="showPage('register', document.querySelectorAll('.nav-links a')[4])">ابدأ الآن</button>
</nav>

<!-- ══════════════════════════════════════
     HOME PAGE
══════════════════════════════════════ -->
<div id="page-home" class="page active">

  <!-- HERO -->
  <section class="hero">
    <div class="hero-left">
      <div class="hero-tag">Personal Fitness Coach</div>
      <h1 class="hero-h1">جسمك<br>مشروعك<br><em>الأول</em></h1>
      <p class="hero-desc">مدرب شخصي متخصص في بناء الجسم والتغذية الرياضية — برامج مخصصة بنتائج حقيقية ومتابعة احترافية</p>
      <div class="hero-btns">
        <button class="btn-primary" onclick="showPage('register', document.querySelectorAll('.nav-links a')[4])">ابدأ رحلتك ←</button>
        <button class="btn-ghost" onclick="showPage('about', document.querySelectorAll('.nav-links a')[1])">تعرف علي</button>
      </div>
      <div class="hero-stats">
        <div><div class="hero-stat-num">+500</div><div class="hero-stat-label">عميل ناجح</div></div>
        <div><div class="hero-stat-num">7+</div><div class="hero-stat-label">سنوات خبرة</div></div>
        <div><div class="hero-stat-num">100%</div><div class="hero-stat-label">نتائج حقيقية</div></div>
      </div>
    </div>
    <div class="hero-right">
      <img src="https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b?w=900&q=85" alt="fitness training">
      <div class="hero-right-badge">
        <div class="hero-badge-num">7+</div>
        <div class="hero-badge-text">YEARS EXPERIENCE</div>
      </div>
    </div>
  </section>

  <!-- TICKER -->
  <div class="ticker">
    <div class="ticker-inner">
      <span>NO PAIN NO GAIN</span><span>TRAIN HARD</span><span>STAY CONSISTENT</span>
      <span>EAT CLEAN</span><span>ABDELLAH ZAMEL</span><span>BUILD YOUR BODY</span>
      <span>NO EXCUSES</span><span>GET STRONGER</span>
      <span>NO PAIN NO GAIN</span><span>TRAIN HARD</span><span>STAY CONSISTENT</span>
      <span>EAT CLEAN</span><span>ABDELLAH ZAMEL</span><span>BUILD YOUR BODY</span>
      <span>NO EXCUSES</span><span>GET STRONGER</span>
    </div>
  </div>

  <!-- SERVICES -->
  <section class="services">
    <div style="max-width:500px">
      <span class="sec-eyebrow">ما أقدمه لك</span>
      <h2 class="sec-title">خدمات <span>مخصصة</span><br>لكل هدف</h2>
    </div>
    <div class="services-grid">
      <div class="service-card animate-in">
        <div class="service-num">01</div>
        <span class="service-icon">🏋️</span>
        <div class="service-title">برنامج تدريبي مخصص</div>
        <div class="service-desc">برنامج أسبوعي مصمم بناءً على جسمك وهدفك ومستواك — لا أحجام موحدة، كل شخص له برنامجه الخاص</div>
      </div>
      <div class="service-card animate-in">
        <div class="service-num">02</div>
        <span class="service-icon">🥗</span>
        <div class="service-title">خطة غذائية متكاملة</div>
        <div class="service-desc">وجبات يومية محسوبة بدقة علمية — بروتين، كربوهيدرات، دهون — كل شيء محسوب لخدمة هدفك</div>
      </div>
      <div class="service-card animate-in">
        <div class="service-num">03</div>
        <span class="service-icon">📊</span>
        <div class="service-title">متابعة أسبوعية</div>
        <div class="service-desc">قياس التقدم وتعديل البرنامج كل أسبوع — نتكيف مع جسمك لضمان أفضل النتائج في أقصر وقت</div>
      </div>
      <div class="service-card animate-in">
        <div class="service-num">04</div>
        <span class="service-icon">💡</span>
        <div class="service-title">تعليم رياضي</div>
        <div class="service-desc">تفهم جسمك وتتعلم الطريقة الصحيحة للتمرين والتغذية — المعرفة هي السلاح الأقوى</div>
      </div>
    </div>
  </section>

  <!-- MOTIVATION -->
  <section class="motivation-section">
    <div class="motivation-img">
      <img src="https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=800&q=85" alt="gym motivation">
      <div class="motivation-img-overlay">
        <div class="mio-text">NEVER STOP<br>PUSHING</div>
      </div>
    </div>
    <div class="motivation-content">
      <span class="sec-eyebrow">فلسفة التدريب</span>
      <h2 class="sec-title" style="color:#fff">لماذا <span>أنا</span><br>مختلف؟</h2>
      <blockquote class="motivation-quote">
        "الجسم يتحمل تقريباً أي شيء — <strong>العقل هو الذي يحتاج إلى الإقناع.</strong> مهمتي ليست فقط تدريب جسمك، بل بناء عقلية بطل"
      </blockquote>
      <ul class="motivation-list">
        <li>برامج مبنية على علم فسيولوجيا الجسم وليس التخمين</li>
        <li>تغذية محسوبة بدقة لكل هدف ولكل نوع جسم</li>
        <li>متابعة شخصية ومستمرة حتى تصل للنتيجة</li>
        <li>أكثر من 7 سنوات من الخبرة الميدانية</li>
      </ul>
    </div>
  </section>

  <!-- TESTIMONIALS -->
  <section class="testimonials">
    <div style="text-align:center">
      <span class="sec-eyebrow">آراء العملاء</span>
      <h2 class="sec-title">نتائج <span>حقيقية</span></h2>
    </div>
    <div class="test-grid">
      <div class="test-card">
        <div class="test-quote-mark">"</div>
        <div class="test-stars">★★★★★</div>
        <div class="test-text">في 3 أشهر فقد كاين فرق كبير — خسيت 12 كيلو وبنيت عضلات. البرنامج كان مخصص ليا بالكامل وعبد الله كان دايما معايا</div>
        <div class="test-author">
          <div class="test-avatar"><img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=100&q=80" alt="client"></div>
          <div><div class="test-name">يوسف المصطفى</div><div class="test-goal">خسارة وزن — 12kg</div></div>
        </div>
      </div>
      <div class="test-card">
        <div class="test-quote-mark">"</div>
        <div class="test-stars">★★★★★</div>
        <div class="test-text">كنت مبتدئ ومعندي أي دراية — عبد الله علمني كل شي من الصفر، الطريقة الصحيحة للتمرين والتغذية. نتائج ما توقعتهاش</div>
        <div class="test-author">
          <div class="test-avatar"><img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=100&q=80" alt="client"></div>
          <div><div class="test-name">كريم بوهلال</div><div class="test-goal">بناء عضلات — مبتدئ</div></div>
        </div>
      </div>
      <div class="test-card">
        <div class="test-quote-mark">"</div>
        <div class="test-stars">★★★★★</div>
        <div class="test-text">الخطة الغذائية هي اللي غيرت كل شي — ما كنت نعرف أكل صح، دابا جسمي تبدل بالكامل وعندي طاقة مزيانة طول اليوم</div>
        <div class="test-author">
          <div class="test-avatar"><img src="https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=100&q=80" alt="client"></div>
          <div><div class="test-name">سعد الحراق</div><div class="test-goal">تغيير نمط الحياة</div></div>
        </div>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div>
      <div class="footer-logo-main">ABDELLAH <span>ZAMEL</span></div>
      <div class="footer-logo-sub">FITNESS &amp; NUTRITION COACH</div>
    </div>
    <div class="footer-links">
      <a href="#" onclick="showPage('home',document.querySelectorAll('.nav-links a')[0])">الرئيسية</a>
      <a href="#" onclick="showPage('about',document.querySelectorAll('.nav-links a')[1])">عن المدرب</a>
      <a href="#" onclick="showPage('exercises',document.querySelectorAll('.nav-links a')[2])">التمارين</a>
      <a href="#" onclick="showPage('nutrition',document.querySelectorAll('.nav-links a')[3])">التغذية</a>
      <a href="#" onclick="showPage('register',document.querySelectorAll('.nav-links a')[4])">سجّل الآن</a>
    </div>
    <div class="footer-contact">
      <p>📞 <a href="tel:+212688485608">+212 688-485608</a></p>
      <p>📸 <a href="https://www.instagram.com/a7_idrissi_/" target="_blank">@a7_idrissi_</a></p>
      <p style="color:#555;margin-top:.8rem;font-size:.72rem;">المغرب — متاح للتدريب أونلاين</p>
    </div>
  </footer>
  <div class="footer-copy">© 2025 Abdellah Zamel — جميع الحقوق محفوظة</div>
</div>

<!-- ══════════════════════════════════════
     ABOUT PAGE
══════════════════════════════════════ -->
<div id="page-about" class="page">
  <section class="about-hero-section">
    <div class="about-img-col">
      <img src="https://images.unsplash.com/photo-1583454110551-21f2fa2afe61?w=900&q=85" alt="coach abdellah zamel">
    </div>
    <div class="about-content-col">
      <span class="sec-eyebrow">Personal Coach</span>
      <h1 class="about-name">ABDELLAH<br><span>ZAMEL</span></h1>
      <div class="about-role">Fitness &amp; Nutrition Coach</div>
      <p class="about-bio">مدرب شخصي متخصص في بناء الجسم والتغذية الرياضية منذ أكثر من 7 سنوات. ساعدت أكثر من 500 شخص على تحقيق أهدافهم — من خسارة الوزن إلى بناء الكتلة العضلية وتطوير الأداء الرياضي.</p>
      <p class="about-bio" style="margin-top:.8rem">أؤمن بأن كل شخص يستحق برنامجاً مصمماً خصيصاً له، لأن لا وجود لحل واحد يناسب الجميع. عملي ليس فقط إعطاء تمارين — هو بناء عادات صحية تدوم مدى الحياة.</p>
      <div style="margin-top:2rem;display:flex;gap:1rem">
        <button class="btn-primary" onclick="showPage('register',document.querySelectorAll('.nav-links a')[4])">ابدأ معي الآن</button>
        <a href="https://www.instagram.com/a7_idrissi_/" target="_blank" class="btn-ghost" style="text-decoration:none;display:inline-flex;align-items:center">📸 Instagram</a>
      </div>
    </div>
  </section>
  <div class="about-creds-strip">
    <div class="about-cred"><div class="about-cred-icon">🎓</div><div class="about-cred-title">ISSA Certified</div><div class="about-cred-sub">مدرب معتمد دولياً</div></div>
    <div class="about-cred"><div class="about-cred-icon">🏆</div><div class="about-cred-title">بطولات محلية</div><div class="about-cred-sub">مشاركة Bodybuilding</div></div>
    <div class="about-cred"><div class="about-cred-icon">📱</div><div class="about-cred-title">Online Coaching</div><div class="about-cred-sub">المغرب والخارج</div></div>
    <div class="about-cred"><div class="about-cred-icon">🍎</div><div class="about-cred-title">دبلوم تغذية</div><div class="about-cred-sub">تغذية رياضية متخصصة</div></div>
  </div>
  <section class="philosophy-section">
    <span class="sec-eyebrow">منهج العمل</span>
    <h2 class="sec-title">كيف <span>أشتغل</span> معاك</h2>
    <div class="philo-grid">
      <div class="philo-card"><div class="philo-number">01</div><div class="philo-title">التقييم الشامل</div><div class="philo-desc">نحلل وضعك الحالي كاملاً — طول، وزن، مستوى، هدف، وأي قيود صحية قبل أي شيء</div></div>
      <div class="philo-card"><div class="philo-number">02</div><div class="philo-title">البرنامج المخصص</div><div class="philo-desc">نبني برنامج تدريب وتغذية مصمم خصيصاً لجسمك وأهدافك وجدولك اليومي</div></div>
      <div class="philo-card"><div class="philo-number">03</div><div class="philo-title">التنفيذ والمتابعة</div><div class="philo-desc">نتابع التقدم أسبوعياً ونعدل البرنامج لضمان أفضل النتائج دون توقف</div></div>
      <div class="philo-card"><div class="philo-number">04</div><div class="philo-title">الاستدامة</div><div class="philo-desc">نبني عادات صحية تدوم مدى الحياة، لأن الهدف هو الصحة الدائمة لا النتيجة المؤقتة</div></div>
    </div>
  </section>
  <section class="contact-section">
    <span class="sec-eyebrow" style="color:#D92B2B">تواصل معي</span>
    <h2 class="sec-title" style="color:#fff">أنا هنا <span>لمساعدتك</span></h2>
    <div class="contact-grid">
      <div class="contact-card"><div class="contact-icon-wrap">📞</div><div><div class="contact-label">هاتف / واتساب</div><div class="contact-val"><a href="tel:+212688485608">+212 688-485608</a></div></div></div>
      <div class="contact-card"><div class="contact-icon-wrap">📸</div><div><div class="contact-label">Instagram</div><div class="contact-val"><a href="https://www.instagram.com/a7_idrissi_/" target="_blank">@a7_idrissi_</a></div></div></div>
      <div class="contact-card"><div class="contact-icon-wrap">🕐</div><div><div class="contact-label">أوقات الرد</div><div class="contact-val" style="color:#ccc">كل يوم 8ص — 10م</div></div></div>
      <div class="contact-card"><div class="contact-icon-wrap">🌍</div><div><div class="contact-label">التدريب</div><div class="contact-val" style="color:#ccc">حضوري وأونلاين</div></div></div>
    </div>
  </section>
</div>

<!-- ══════════════════════════════════════
     EXERCISES PAGE
══════════════════════════════════════ -->
<div id="page-exercises" class="page exercises-page">
  <div class="exercises-header">
    <span class="sec-eyebrow">Training Program</span>
    <h2 class="sec-title" style="color:#fff">اختر العضلة <span>وتعلم التمرين</span></h2>
    <p class="sec-desc" style="color:#888;max-width:500px">كل عضلة مع شرح مفصل للتمارين، الطريقة الصحيحة، عدد المجموعات والتكرارات</p>
    <div class="muscles-selector">
      <button class="muscle-btn active" onclick="selMuscle('chest',this)"><span class="mb-icon">💪</span><span class="mb-name">الصدر</span><span class="mb-count">6 تمارين</span></button>
      <button class="muscle-btn" onclick="selMuscle('back',this)"><span class="mb-icon">🏋️</span><span class="mb-name">الظهر</span><span class="mb-count">6 تمارين</span></button>
      <button class="muscle-btn" onclick="selMuscle('legs',this)"><span class="mb-icon">🦵</span><span class="mb-name">الأرجل</span><span class="mb-count">6 تمارين</span></button>
      <button class="muscle-btn" onclick="selMuscle('shoulders',this)"><span class="mb-icon">🤸</span><span class="mb-name">الأكتاف</span><span class="mb-count">6 تمارين</span></button>
      <button class="muscle-btn" onclick="selMuscle('biceps',this)"><span class="mb-icon">⚡</span><span class="mb-name">الكوع</span><span class="mb-count">5 تمارين</span></button>
      <button class="muscle-btn" onclick="selMuscle('abs',this)"><span class="mb-icon">🔥</span><span class="mb-name">البطن</span><span class="mb-count">6 تمارين</span></button>
    </div>
  </div>
  <div class="exercises-content">
    <div class="level-tabs">
      <button class="level-tab active" onclick="setLvl('all',this)">الكل</button>
      <button class="level-tab" onclick="setLvl('b',this)">مبتدئ</button>
      <button class="level-tab" onclick="setLvl('i',this)">متوسط</button>
      <button class="level-tab" onclick="setLvl('a',this)">متقدم</button>
    </div>
    <div class="ex-cards" id="exCards"></div>
  </div>
</div>

<!-- ══════════════════════════════════════
     NUTRITION PAGE
══════════════════════════════════════ -->
<div id="page-nutrition" class="page nutrition-page">
  <section class="nutrition-hero-section">
    <div class="nutrition-hero-img">
      <img src="https://images.unsplash.com/photo-1490645935967-10de6ba17061?w=800&q=85" alt="healthy food nutrition">
      <div class="nutrition-quote-box">
        <div class="nqb-text">"جسمك مش محرك بنزين — هو مختبر كيمياء دقيق. ما تاكلو هو الوقود الذي يحدد كل شيء"</div>
        <div class="nqb-author">— ABDELLAH ZAMEL</div>
      </div>
    </div>
    <div>
      <span class="sec-eyebrow">Nutrition Science</span>
      <h2 class="sec-title">التغذية <span>أساس</span><br>كل نتيجة</h2>
      <p class="sec-desc">70% من نتائجك تجي من المطبخ. التمرين مهم لكن التغذية الصحيحة هي التي تبني الجسم وتحرق الدهون وتجعل طاقتك لا تنتهي</p>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-top:2rem">
        <div style="background:var(--off-white);padding:1rem;border-right:3px solid var(--red)"><div style="font-family:'Bebas Neue',sans-serif;font-size:1.8rem;color:var(--red)">70%</div><div style="font-size:.75rem;color:var(--text2)">من النتائج تجي من التغذية</div></div>
        <div style="background:var(--off-white);padding:1rem;border-right:3px solid var(--red)"><div style="font-family:'Bebas Neue',sans-serif;font-size:1.8rem;color:var(--red)">3x</div><div style="font-size:.75rem;color:var(--text2)">وجبات رئيسية يومياً كحد أدنى</div></div>
      </div>
    </div>
  </section>

  <section class="meals-section">
    <span class="sec-eyebrow">Meal Plan</span>
    <h2 class="sec-title">وجبات <span>محسوبة</span> بدقة</h2>
    <div class="meals-grid2">
      <div class="meal-card3">
        <div class="meal-card3-img">
          <img src="https://images.unsplash.com/photo-1525351484163-7529414344d8?w=600&q=80" alt="breakfast">
          <div class="meal-time-badge"><span class="meal-time-text">الفطور — 07:00</span><span class="meal-kcal-badge">580 kcal</span></div>
        </div>
        <div class="meal-card3-body">
          <div class="meal-card3-name">وجبة الفطور القوية</div>
          <div class="ingredient"><span class="ing-name2">بيض مسلوق ×3</span><span class="ing-macros2">بروتين <b>18غ</b></span></div>
          <div class="ingredient"><span class="ing-name2">شوفان 80غ</span><span class="ing-macros2">كارب <b>54غ</b></span></div>
          <div class="ingredient"><span class="ing-name2">موزة متوسطة</span><span class="ing-macros2">سكر طبيعي <b>14غ</b></span></div>
          <div class="ingredient"><span class="ing-name2">حليب 250مل</span><span class="ing-macros2">بروتين <b>8غ</b></span></div>
          <div class="meal-macro-bar">
            <div class="mmb-item"><div class="mmb-val">47غ</div><div class="mmb-label">بروتين</div></div>
            <div class="mmb-item"><div class="mmb-val">68غ</div><div class="mmb-label">كارب</div></div>
            <div class="mmb-item"><div class="mmb-val">18غ</div><div class="mmb-label">دهون</div></div>
          </div>
        </div>
      </div>
      <div class="meal-card3">
        <div class="meal-card3-img">
          <img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=600&q=80" alt="lunch">
          <div class="meal-time-badge"><span class="meal-time-text">الغداء — 13:00</span><span class="meal-kcal-badge">720 kcal</span></div>
        </div>
        <div class="meal-card3-body">
          <div class="meal-card3-name">وجبة الغداء المتوازنة</div>
          <div class="ingredient"><span class="ing-name2">صدر دجاج مشوي 200غ</span><span class="ing-macros2">بروتين <b>46غ</b></span></div>
          <div class="ingredient"><span class="ing-name2">أرز بني 200غ</span><span class="ing-macros2">كارب <b>46غ</b></span></div>
          <div class="ingredient"><span class="ing-name2">بروكلي 150غ</span><span class="ing-macros2">ألياف <b>4غ</b></span></div>
          <div class="ingredient"><span class="ing-name2">زيت زيتون ملعقة</span><span class="ing-macros2">دهون صحية <b>14غ</b></span></div>
          <div class="meal-macro-bar">
            <div class="mmb-item"><div class="mmb-val">52غ</div><div class="mmb-label">بروتين</div></div>
            <div class="mmb-item"><div class="mmb-val">55غ</div><div class="mmb-label">كارب</div></div>
            <div class="mmb-item"><div class="mmb-val">22غ</div><div class="mmb-label">دهون</div></div>
          </div>
        </div>
      </div>
      <div class="meal-card3">
        <div class="meal-card3-img">
          <img src="https://images.unsplash.com/photo-1467003909585-2f8a72700288?w=600&q=80" alt="dinner">
          <div class="meal-time-badge"><span class="meal-time-text">العشاء — 20:00</span><span class="meal-kcal-badge">480 kcal</span></div>
        </div>
        <div class="meal-card3-body">
          <div class="meal-card3-name">وجبة العشاء الخفيفة</div>
          <div class="ingredient"><span class="ing-name2">تونة بالماء 150غ</span><span class="ing-macros2">بروتين <b>35غ</b></span></div>
          <div class="ingredient"><span class="ing-name2">بطاطا حلوة 150غ</span><span class="ing-macros2">كارب <b>27غ</b></span></div>
          <div class="ingredient"><span class="ing-name2">سلطة خضراء 100غ</span><span class="ing-macros2">ألياف <b>3غ</b></span></div>
          <div class="ingredient"><span class="ing-name2">جبن قريش 100غ</span><span class="ing-macros2">بروتين <b>11غ</b></span></div>
          <div class="meal-macro-bar">
            <div class="mmb-item"><div class="mmb-val">46غ</div><div class="mmb-label">بروتين</div></div>
            <div class="mmb-item"><div class="mmb-val">35غ</div><div class="mmb-label">كارب</div></div>
            <div class="mmb-item"><div class="mmb-val">9غ</div><div class="mmb-label">دهون</div></div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section class="nutrition-rules">
    <span class="sec-eyebrow" style="color:var(--red)">القواعد الذهبية</span>
    <h2 class="sec-title" style="color:#fff">قواعد <span>لا تتفاوض</span> عليها</h2>
    <div class="rules-grid">
      <div class="rule-item"><div class="rule-num">01</div><div class="rule-title">الماء أولاً دائماً</div><div class="rule-text">3 لترات ماء على الأقل يومياً — الجفاف يضعف الأداء والتعافي بشكل كبير</div></div>
      <div class="rule-item"><div class="rule-num">02</div><div class="rule-title">بروتين في كل وجبة</div><div class="rule-text">1.8 إلى 2.2 غرام بروتين لكل كيلو من وزن الجسم يومياً للبناء العضلي الأمثل</div></div>
      <div class="rule-item"><div class="rule-num">03</div><div class="rule-title">لا تتخطى الوجبات</div><div class="rule-text">3 وجبات رئيسية على الأقل مع وجبة ما قبل وما بعد التمرين لاستمرارية الطاقة</div></div>
      <div class="rule-item"><div class="rule-num">04</div><div class="rule-title">الكارب بعد التمرين</div><div class="rule-text">أفضل وقت للكربوهيدرات مباشرة بعد التمرين لاستعادة الجليكوجين وتسريع التعافي</div></div>
    </div>
  </section>
</div>

<!-- ══════════════════════════════════════
     REGISTER PAGE
══════════════════════════════════════ -->
<div id="page-register" class="page register-page">
  <section class="register-hero">
    <div>
      <span class="sec-eyebrow">Start Your Journey</span>
      <h2 class="sec-title" style="color:#fff">سجّل بياناتك<br>واحصل على <span>برنامجك</span></h2>
      <p class="sec-desc" style="color:#aaa">أدخل معلوماتك ويقوم النظام بتحليل وضعك وتوليد برنامج أسبوعي مخصص لك مجاناً</p>
    </div>
    <div class="register-hero-img">
      <img src="https://images.unsplash.com/photo-1517836357463-d25dfeac3438?w=800&q=85" alt="fitness register">
    </div>
  </section>
  <div class="register-body">
    <div class="register-grid">
      <div class="register-benefits">
        <h3 style="font-family:'Bebas Neue',sans-serif;font-size:1.5rem;letter-spacing:2px;margin-bottom:1.5rem">ماذا ستحصل عليه</h3>
        <div class="benefit-item"><div class="benefit-icon">📊</div><div><div class="benefit-title">تحليل جسمك</div><div class="benefit-desc">حساب BMI، الوزن المثالي، والسعرات الحرارية اليومية المناسبة لهدفك</div></div></div>
        <div class="benefit-item"><div class="benefit-icon">📅</div><div><div class="benefit-title">برنامج أسبوعي كامل</div><div class="benefit-desc">جدول تدريبي أسبوعي مخصص لهدفك ومستواك مع تحديد العضلات لكل يوم</div></div></div>
        <div class="benefit-item"><div class="benefit-icon">🍽️</div><div><div class="benefit-title">توجيهات غذائية</div><div class="benefit-desc">إرشادات غذائية مبنية على بياناتك لتحقيق هدفك بأسرع وقت ممكن</div></div></div>
        <div class="benefit-item"><div class="benefit-icon">📞</div><div><div class="benefit-title">تواصل مباشر</div><div class="benefit-desc">تقدر تتواصل مع عبد الله مباشرة عبر الواتساب أو الانستغرام للمتابعة</div></div></div>
      </div>
      <div class="register-form-wrap">
        <div class="form-section-head">PERSONAL INFO</div>
        <div class="f2-row">
          <div class="f2-group"><label class="f2-label">الاسم الكامل</label><input class="f2-input" id="r-name" placeholder="مثال: أحمد المحمدي"></div>
          <div class="f2-group"><label class="f2-label">الكنية / اللقب</label><input class="f2-input" id="r-nick" placeholder="مثال: أبو يوسف"></div>
        </div>
        <div class="form-section-head">BODY STATS</div>
        <div class="f2-row">
          <div class="f2-group"><label class="f2-label">الطول (سم)</label><input class="f2-input" id="r-h" type="number" placeholder="175"></div>
          <div class="f2-group"><label class="f2-label">الوزن (كغ)</label><input class="f2-input" id="r-w" type="number" placeholder="75"></div>
        </div>
        <div class="f2-row">
          <div class="f2-group"><label class="f2-label">العمر</label><input class="f2-input" id="r-age" type="number" placeholder="25"></div>
          <div class="f2-group"><label class="f2-label">الجنس</label><select class="f2-input" id="r-gender"><option value="">اختر</option><option value="m">ذكر</option><option value="f">أنثى</option></select></div>
        </div>
        <div class="form-section-head">YOUR GOAL</div>
        <div class="f2-group"><label class="f2-label">الهدف الرئيسي</label>
          <select class="f2-input" id="r-goal"><option value="">اختر هدفك</option><option value="bulk">بناء كتلة عضلية</option><option value="cut">حرق الدهون</option><option value="maintain">الحفاظ على الوزن</option><option value="strength">زيادة القوة</option></select>
        </div>
        <div class="f2-group"><label class="f2-label">مستوى اللياقة</label>
          <select class="f2-input" id="r-level"><option value="">اختر مستواك</option><option value="b">مبتدئ — أقل من 6 أشهر</option><option value="i">متوسط — 6 أشهر إلى سنتين</option><option value="a">متقدم — أكثر من سنتين</option></select>
        </div>
        <button class="submit-btn3" onclick="calcR()">احسب برنامجي المخصص ←</button>
        <div class="prog-result3" id="rResult">
          <div class="pr3-greeting" id="rGreet"></div>
          <div class="pr3-stats">
            <div class="pr3-stat"><div class="pr3-val" id="rBmi">—</div><div class="pr3-lbl">مؤشر BMI</div></div>
            <div class="pr3-stat"><div class="pr3-val" id="rIdeal">—</div><div class="pr3-lbl">الوزن المثالي</div></div>
            <div class="pr3-stat"><div class="pr3-val" id="rCals">—</div><div class="pr3-lbl">سعرات/يوم</div></div>
          </div>
          <div class="pr3-week" id="rWeek"></div>
          <div style="margin-top:1.5rem;padding:1rem;background:#1C1C1C;border-right:3px solid var(--red)">
            <div style="font-size:.72rem;color:#777;letter-spacing:2px;margin-bottom:.5rem">للمتابعة الشخصية تواصل مع عبد الله</div>
            <a href="tel:+212688485608" style="color:var(--red);font-weight:700;text-decoration:none;font-size:.9rem">📞 +212 688-485608</a>
            <span style="color:#555;margin:0 .8rem">|</span>
            <a href="https://www.instagram.com/a7_idrissi_/" target="_blank" style="color:var(--red);font-weight:700;text-decoration:none;font-size:.9rem">📸 @a7_idrissi_</a>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<script>
// ─── DATA ───
const EX_DB = {
  chest:[
    {n:'بنش برس بالبار',l:'i',img:'https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=500&q=75',s:4,r:10,d:'الملك بلا منازع لبناء الصدر — ضع البار على مستوى الصدر، انزل ببطء، ارفع بقوة. الظهر ملصق بالمقعد دائماً'},
    {n:'بنش برس بالدمبل',l:'b',img:'https://images.unsplash.com/photo-1583454110551-21f2fa2afe61?w=500&q=75',s:3,r:12,d:'نطاق حركة أوسع من البار — يسمح بتمدد الصدر للحد الأقصى وضغط قوي في الأعلى'},
    {n:'بنش إنكلاين',l:'i',img:'https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b?w=500&q=75',s:4,r:10,d:'يركز على الجزء العلوي من الصدر — الزاوية 30-45 درجة، الكوعان لا ينزلان تحت مستوى الكتفين'},
    {n:'فلاي بالدمبل',l:'i',img:'https://images.unsplash.com/photo-1517836357463-d25dfeac3438?w=500&q=75',s:3,r:15,d:'تمرين عزل ممتاز — تخيل أنك تعانق شجرة، حافظ على انحناء بسيط في الكوع'},
    {n:'ضغط أرضي',l:'b',img:'https://images.unsplash.com/photo-1598971639058-fab3c3109a29?w=500&q=75',s:4,r:20,d:'لا يحتاج معدات — مثالي للمبتدئين، يديك أعرض من الكتفين قليلاً، جسمك خط مستقيم'},
    {n:'كروس أوفر كابل',l:'a',img:'https://images.unsplash.com/photo-1581009146145-b5ef050c2e1e?w=500&q=75',s:4,r:12,d:'لعزل كامل الصدر من زوايا متعددة — ضغط مستمر وانقباض قوي في قمة الحركة'},
  ],
  back:[
    {n:'ديد ليفت',l:'a',img:'https://images.unsplash.com/photo-1526506118085-60ce8714f8c5?w=500&q=75',s:4,r:6,d:'أقوى تمرين في الصالة — ظهرك مستقيم دائماً، الحركة من الورك، الأوزان تلامس الساق'},
    {n:'سحب بالعقلة',l:'i',img:'https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=500&q=75',s:4,r:8,d:'لبناء عرض الظهر — تخيل أنك تحاول إدخال أكواعك في جيبك الخلفي'},
    {n:'تجديف بالدمبل',l:'b',img:'https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b?w=500&q=75',s:3,r:12,d:'ركع على المقعد، ظهرك موازي للأرض — اسحب الدمبل للورك لا للكتف'},
    {n:'لات بول داون',l:'b',img:'https://images.unsplash.com/photo-1583454110551-21f2fa2afe61?w=500&q=75',s:4,r:12,d:'بديل ممتاز للعقلة — اسحب البار لأعلى الصدر، ميّل الجذع قليلاً للخلف'},
    {n:'هايبر إكستنشن',l:'b',img:'https://images.unsplash.com/photo-1517836357463-d25dfeac3438?w=500&q=75',s:3,r:15,d:'لأسفل الظهر والأردافين — لا تمد الجسم أكثر من مستوى مستقيم لحماية الفقرات'},
    {n:'فيس بول',l:'b',img:'https://images.unsplash.com/photo-1581009146145-b5ef050c2e1e?w=500&q=75',s:3,r:15,d:'الأفضل لصحة الكتف والوضعية — اسحب الحبل نحو وجهك مع توجيه الأكواع للخلف'},
  ],
  legs:[
    {n:'سكوات بالبار',l:'i',img:'https://images.unsplash.com/photo-1526506118085-60ce8714f8c5?w=500&q=75',s:5,r:8,d:'أب التمارين — الركبتان في اتجاه أصابع القدم، النزول حتى الفخذ موازٍ للأرض'},
    {n:'ليج برس',l:'b',img:'https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=500&q=75',s:4,r:12,d:'قدماك على الحافة العلوية للمنصة للعمل على الأردافين — لا تقفل الركبتين في الأعلى'},
    {n:'لانجز',l:'b',img:'https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b?w=500&q=75',s:3,r:12,d:'الركبة الأمامية لا تتجاوز أصابع القدم — خطوة كبيرة وظهر مستقيم'},
    {n:'ليج كيرل',l:'b',img:'https://images.unsplash.com/photo-1583454110551-21f2fa2afe61?w=500&q=75',s:4,r:15,d:'يستهدف بايسبس الفخذ — الحركة التامة من المد الكامل للثني الكامل'},
    {n:'ليج إكستنشن',l:'b',img:'https://images.unsplash.com/photo-1517836357463-d25dfeac3438?w=500&q=75',s:4,r:15,d:'يستهدف الكواديسبس — مد كامل في الأعلى مع الإمساك ثانية، نزول تحكمي بطيء'},
    {n:'كالف ريزز',l:'b',img:'https://images.unsplash.com/photo-1581009146145-b5ef050c2e1e?w=500&q=75',s:5,r:20,d:'الحركة الكاملة من أسفل لأعلى ما يمكن — امسك ثانيتين في القمة'},
  ],
  shoulders:[
    {n:'أوفر هيد برس',l:'i',img:'https://images.unsplash.com/photo-1526506118085-60ce8714f8c5?w=500&q=75',s:4,r:8,d:'يبني الكتف بالكامل — الكوعان أمام الجسم قليلاً، البار يمر أمام الوجه'},
    {n:'لاترال ريزز',l:'b',img:'https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=500&q=75',s:4,r:15,d:'لتوسيع الكتفين — ارفع حتى مستوى الأكتاف، الإبهام لأسفل قليلاً كأنك تصب ماء'},
    {n:'فرونت ريزز',l:'b',img:'https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b?w=500&q=75',s:3,r:12,d:'للجزء الأمامي من الكتف — ارفع حتى مستوى العينين، لا تتأرجح'},
    {n:'ريير ديلت فلاي',l:'i',img:'https://images.unsplash.com/photo-1583454110551-21f2fa2afe61?w=500&q=75',s:4,r:15,d:'للجزء الخلفي — ميّل الجذع للأمام، ارفع الأكواع للجانبين والخلف'},
    {n:'أرنولد برس',l:'i',img:'https://images.unsplash.com/photo-1517836357463-d25dfeac3438?w=500&q=75',s:4,r:10,d:'يعمل على الكتف بالكامل بحركة دورانية — ابدأ بالكفين نحوك وادور أثناء الرفع'},
    {n:'شراغز',l:'b',img:'https://images.unsplash.com/photo-1581009146145-b5ef050c2e1e?w=500&q=75',s:4,r:15,d:'للشبوط — ارفع الكتفين مباشرة للأعلى، امسك ثانيتين في القمة'},
  ],
  biceps:[
    {n:'كيرل بالبار',l:'b',img:'https://images.unsplash.com/photo-1526506118085-60ce8714f8c5?w=500&q=75',s:4,r:12,d:'الكلاسيكي الأول للكوع — الكوعان ثابتان على الجسم، ارفع ببطء وانزل أبطأ'},
    {n:'هامر كيرل',l:'b',img:'https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=500&q=75',s:4,r:12,d:'لعرض الكوع وقوته — الإبهام للأعلى طوال الحركة مثل حمل المطرقة'},
    {n:'كيرل تركيز',l:'i',img:'https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b?w=500&q=75',s:3,r:12,d:'لشكل ذروة الكوع — استند الكوع على الفخذ الداخلي، حركة نظيفة تامة'},
    {n:'سبايدر كيرل',l:'a',img:'https://images.unsplash.com/photo-1583454110551-21f2fa2afe61?w=500&q=75',s:3,r:12,d:'لأقصى تمدد وانقباض — استلق على المقعد المائل بطنك للأسفل'},
    {n:'كيرل بالكابل',l:'i',img:'https://images.unsplash.com/photo-1517836357463-d25dfeac3438?w=500&q=75',s:3,r:15,d:'ضغط مستمر طوال الحركة — ثبّت الكوع واشتغل ببطء ودقة'},
  ],
  abs:[
    {n:'كرانش',l:'b',img:'https://images.unsplash.com/photo-1581009146145-b5ef050c2e1e?w=500&q=75',s:4,r:25,d:'لا ترفع الظهر كله — فقط الكتفين للأعلى، ركز على الانقباض لا على الحركة'},
    {n:'بلانك',l:'b',img:'https://images.unsplash.com/photo-1526506118085-60ce8714f8c5?w=500&q=75',s:3,r:45,u:'ث',d:'جسمك خط مستقيم من الرأس للعقب — لا ترفع الأرداف ولا تنزلها'},
    {n:'ليج ريز',l:'i',img:'https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=500&q=75',s:4,r:15,d:'للبطن السفلي — ظهرك ملصق بالأرض، ارفع الرجلين مستقيمتين حتى 90 درجة'},
    {n:'روسيان تويست',l:'i',img:'https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b?w=500&q=75',s:3,r:20,d:'للبطن الجانبية — الكعبان مرفوعان، الدوران من الخصر لا من الكتفين فقط'},
    {n:'مانتين كلايمبر',l:'b',img:'https://images.unsplash.com/photo-1598971639058-fab3c3109a29?w=500&q=75',s:3,r:30,d:'كارديو وبطن في وقت واحد — موضع الضغط، جلب الركبتين للصدر بسرعة متناوبة'},
    {n:'هانغينغ نيز',l:'a',img:'https://images.unsplash.com/photo-1583454110551-21f2fa2afe61?w=500&q=75',s:4,r:12,d:'الأصعب والأفضل — علّق بالعقلة وارفع الركبتين للصدر، لا تتأرجح'},
  ],
};
const MN = {chest:'الصدر',back:'الظهر',legs:'الأرجل',shoulders:'الأكتاف',biceps:'الكوع',abs:'البطن'};
const LB = {b:'مبتدئ',i:'متوسط',a:'متقدم'};
const LC = {b:'badge-b',i:'badge-i',a:'badge-a'};
let cM='chest', cL='all';

function showPage(id, el) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.nav-links a').forEach(a => a.classList.remove('active'));
  document.getElementById('page-'+id).classList.add('active');
  if(el) el.classList.add('active');
  window.scrollTo(0,0);
}

function selMuscle(m, el) {
  cM = m;
  document.querySelectorAll('.muscle-btn').forEach(b => b.classList.remove('active'));
  el.classList.add('active');
  renderEx();
}

function setLvl(l, el) {
  cL = l;
  document.querySelectorAll('.level-tab').forEach(b => b.classList.remove('active'));
  el.classList.add('active');
  renderEx();
}

function renderEx() {
  const data = EX_DB[cM] || [];
  const filtered = cL === 'all' ? data : data.filter(e => e.l === cL);
  document.getElementById('exCards').innerHTML = filtered.map(e => `
    <div class="ex-card2">
      <div class="ex-card2-img">
        <img src="${e.img}" alt="${e.n}" loading="lazy">
        <div class="ex-card2-img-overlay"></div>
        <span class="ex-level-badge ${LC[e.l]}">${LB[e.l]}</span>
      </div>
      <div class="ex-card2-body">
        <div class="ex-card2-muscle">${MN[cM]}</div>
        <div class="ex-card2-name">${e.n}</div>
        <div class="ex-card2-desc">${e.d}</div>
        <div class="ex-card2-stats">
          <div class="ecs"><div class="ecs-val">${e.s}</div><div class="ecs-label">مجموعات</div></div>
          <div class="ecs"><div class="ecs-val">${e.r}</div><div class="ecs-label">${e.u||'تكرارات'}</div></div>
          <div class="ecs"><div class="ecs-val">60s</div><div class="ecs-label">راحة</div></div>
        </div>
      </div>
    </div>
  `).join('') || '<p style="color:#999;padding:3rem;text-align:center;grid-column:1/-1">لا توجد تمارين لهذا المستوى في هذه العضلة</p>';
}

function calcR() {
  const name = document.getElementById('r-name').value.trim();
  const nick = document.getElementById('r-nick').value.trim();
  const h = +document.getElementById('r-h').value;
  const w = +document.getElementById('r-w').value;
  const age = +document.getElementById('r-age').value;
  const gender = document.getElementById('r-gender').value;
  const goal = document.getElementById('r-goal').value;
  const level = document.getElementById('r-level').value;
  if(!name||!h||!w||!age||!gender||!goal||!level){ alert('يرجى ملء جميع الحقول'); return; }
  const bmi = (w/((h/100)**2)).toFixed(1);
  const ideal = Math.round(22*((h/100)**2));
  let bmr = gender==='f' ? 10*w+6.25*h-5*age-161 : 10*w+6.25*h-5*age+5;
  let cals = Math.round(bmr*1.55 + (goal==='bulk'?400:goal==='cut'?-400:0));
  document.getElementById('rBmi').textContent = bmi;
  document.getElementById('rIdeal').textContent = ideal+'كغ';
  document.getElementById('rCals').textContent = cals;
  document.getElementById('rGreet').textContent = `مرحباً ${nick||name}! هذا برنامجك الأسبوعي`;
  const plans = {
    bulk:[{d:'الاثنين',n:'الصدر + الكوع الأمامي',m:'بنش برس، فلاي، كيرل بار'},
      {d:'الثلاثاء',n:'الظهر + الكوع الخلفي',m:'ديد ليفت، سحب، ترايسبس'},
      {d:'الأربعاء',n:'الأرجل كاملة',m:'سكوات، ليج برس، ليج كيرل'},
      {d:'الخميس',n:'راحة نشطة',m:'مشي خفيف وتمدد'},
      {d:'الجمعة',n:'الأكتاف + البطن',m:'أوفر هيد، لاترال، كرانش'},
      {d:'السبت',n:'ذراعين كاملين',m:'بايسبس + ترايسبس'},
      {d:'الأحد',n:'راحة تامة',m:'تعافي واسترخاء'}],
    cut:[{d:'الاثنين',n:'HIIT + الصدر',m:'20 دقيقة كارديو + صدر كامل'},
      {d:'الثلاثاء',n:'HIIT + الظهر',m:'20 دقيقة جري + ظهر كامل'},
      {d:'الأربعاء',n:'HIIT + الأرجل',m:'25 دقيقة دراجة + أرجل'},
      {d:'الخميس',n:'راحة نشطة',m:'يوغا + تمدد'},
      {d:'الجمعة',n:'HIIT + الأكتاف',m:'20 دقيقة HIIT + أكتاف'},
      {d:'السبت',n:'Full Body Circuit',m:'جميع المجموعات العضلية'},
      {d:'الأحد',n:'راحة تامة',m:'تعافي واسترخاء'}],
    strength:[{d:'الاثنين',n:'سكوات + بنش',m:'تحميل قوي 3-5 تكرارات'},
      {d:'الثلاثاء',n:'ديد ليفت + سحب',m:'تحميل قوي 3-5 تكرارات'},
      {d:'الأربعاء',n:'راحة تامة',m:'تعافي كامل'},
      {d:'الخميس',n:'أوفر هيد + أكسسوارات',m:'أكتاف + ذراعين'},
      {d:'الجمعة',n:'تكرار الأساسيات',m:'سكوات + بنش + ديد'},
      {d:'السبت',n:'كارديو خفيف',m:'30 دقيقة مشي أو دراجة'},
      {d:'الأحد',n:'راحة تامة',m:'تعافي واسترخاء'}],
    maintain:[{d:'الاثنين',n:'جسم علوي',m:'صدر + ظهر + أكتاف'},
      {d:'الثلاثاء',n:'جسم سفلي',m:'أرجل + أردافين'},
      {d:'الأربعاء',n:'كارديو + بطن',m:'30 دقيقة + بطن كامل'},
      {d:'الخميس',n:'راحة',m:'تعافي'},
      {d:'الجمعة',n:'جسم علوي',m:'صدر + ظهر + ذراعين'},
      {d:'السبت',n:'كارديو',m:'45 دقيقة'},
      {d:'الأحد',n:'راحة تامة',m:''}],
  };
  document.getElementById('rWeek').innerHTML = (plans[goal]||plans.maintain).map((d,i) => `
    <div class="pr3-day">
      <div class="pr3-dnum">${i+1}</div>
      <div><div class="pr3-dname">${d.d} — ${d.n}</div><div class="pr3-dmuscles">${d.m}</div></div>
    </div>
  `).join('');
  const r = document.getElementById('rResult');
  r.classList.add('show');
  r.scrollIntoView({behavior:'smooth'});
}

// Nav scroll effect
window.addEventListener('scroll', () => {
  document.getElementById('mainNav').classList.toggle('scrolled', window.scrollY > 20);
});

renderEx();
</script>
</body>
</html>
