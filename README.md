<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Business Touch Holding – O Ecossistema Empresarial Mais Poderoso de África</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
  <!-- Lucide Icons CDN -->
  <script src="https://unpkg.com/lucide@latest/dist/umd/lucide.js"></script>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --red: #D0021B; --red-dark: #a50116;
      --black: #0a0a0a; --dark: #111111;
      --gray-900: #1a1a1a; --gray-800: #2a2a2a;
      --gray-600: #555; --gray-400: #999;
      --gray-200: #e8e8e8; --gray-100: #f5f5f5;
      --white: #ffffff;
      --font: 'Poppins', sans-serif;
    }
    html { scroll-behavior: smooth; }
    body { font-family: var(--font); color: var(--black); background: var(--white); line-height: 1.6; overflow-x: hidden; }

    /* ── PAGE SYSTEM ── */
    .page { display: none; min-height: 100vh; }
    .page.active { display: block; }

    /* ── TOP BAR ── */
    .topbar { background: var(--red); color: var(--white); font-size: 12px; padding: 6px 0; }
    .topbar-inner { max-width: 1200px; margin: 0 auto; padding: 0 24px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; }
    .topbar a { color: var(--white); text-decoration: none; margin-right: 16px; }
    .topbar a:hover { text-decoration: underline; }
    .topbar-right { display: flex; align-items: center; gap: 16px; }
    .lang-switch span { cursor: pointer; font-weight: 600; }
    .lang-switch span + span::before { content: ' | '; }

    /* ── NAV ── */
    nav { background: var(--white); border-bottom: 1px solid var(--gray-200); position: sticky; top: 0; z-index: 200; box-shadow: 0 2px 12px rgba(0,0,0,.06); }
    .nav-inner { max-width: 1200px; margin: 0 auto; padding: 0 24px; display: flex; align-items: center; justify-content: space-between; height: 68px; }
    .logo { display: flex; align-items: center; gap: 10px; text-decoration: none; cursor: pointer; }
    .logo-icon { width: 44px; height: 44px; background: var(--red); border-radius: 50%; display: flex; align-items: center; justify-content: center; color: white; font-weight: 900; font-size: 11px; line-height: 1.1; text-align: center; }
    .logo-text { font-size: 13px; font-weight: 800; line-height: 1.2; color: var(--black); }
    .logo-text span { display: block; color: var(--red); font-size: 10px; font-weight: 500; letter-spacing: 1px; text-transform: uppercase; }
    .nav-links { display: flex; align-items: center; gap: 4px; list-style: none; }
    .nav-links a, .nav-links button { text-decoration: none; color: var(--black); font-size: 14px; font-weight: 500; padding: 8px 14px; border-radius: 6px; transition: background .15s; cursor: pointer; background: none; border: none; font-family: var(--font); }
    .nav-links a:hover, .nav-links button:hover { background: var(--gray-100); }

    /* Dropdown */
    .dropdown { position: relative; }
    .dropdown-menu { display: none; position: absolute; top: calc(100% + 8px); left: 0; background: var(--white); border: 1px solid var(--gray-200); border-radius: 10px; min-width: 260px; box-shadow: 0 8px 32px rgba(0,0,0,.12); padding: 8px; z-index: 300; }
    .dropdown:hover .dropdown-menu { display: block; }
    .dropdown-item { display: flex; align-items: center; gap: 12px; padding: 10px 12px; border-radius: 7px; cursor: pointer; transition: background .12s; text-decoration: none; color: var(--black); }
    .dropdown-item:hover { background: var(--gray-100); }
    .dropdown-item-icon { width: 36px; height: 36px; border-radius: 8px; background: var(--gray-100); display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
    .dropdown-item-icon svg { width: 18px; height: 18px; stroke: var(--red); }
    .dropdown-item-name { font-size: 13px; font-weight: 600; }
    .dropdown-item-desc { font-size: 11px; color: var(--gray-600); }

    .btn-nav { background: var(--red) !important; color: var(--white) !important; padding: 10px 20px !important; border-radius: 6px !important; font-weight: 600 !important; }
    .btn-nav:hover { background: var(--red-dark) !important; }
    .hamburger { display: none; flex-direction: column; gap: 5px; cursor: pointer; padding: 8px; background: none; border: none; }
    .hamburger span { display: block; width: 22px; height: 2px; background: var(--black); border-radius: 2px; }

    /* ── BUTTONS ── */
    .btn-primary { background: var(--red); color: var(--white); padding: 13px 24px; border-radius: 6px; font-size: 14px; font-weight: 600; text-decoration: none; display: inline-flex; align-items: center; gap: 8px; transition: background .15s, transform .15s; cursor: pointer; border: none; font-family: var(--font); }
    .btn-primary:hover { background: var(--red-dark); transform: translateY(-1px); }
    .btn-outline { border: 1.5px solid rgba(255,255,255,.35); color: var(--white); padding: 13px 24px; border-radius: 6px; font-size: 14px; font-weight: 500; text-decoration: none; display: inline-flex; align-items: center; gap: 8px; transition: border-color .15s, background .15s; cursor: pointer; background: none; font-family: var(--font); }
    .btn-outline:hover { border-color: var(--white); background: rgba(255,255,255,.05); }
    .btn-sm { display: inline-flex; align-items: center; gap: 6px; border: 1.5px solid var(--black); color: var(--black); padding: 9px 16px; border-radius: 6px; font-size: 13px; font-weight: 600; text-decoration: none; transition: background .15s, color .15s; cursor: pointer; background: none; font-family: var(--font); }
    .btn-sm:hover { background: var(--black); color: var(--white); }
    .section-label { font-size: 11px; font-weight: 700; letter-spacing: 2px; text-transform: uppercase; color: var(--red); margin-bottom: 14px; }

    /* ══════════════════════════════════
       HOME PAGE
    ══════════════════════════════════ */

    /* HERO */
    .hero { background: var(--black); min-height: 580px; position: relative; overflow: hidden; display: flex; align-items: center; }
    .hero-bg { position: absolute; inset: 0; background: radial-gradient(ellipse at 70% 50%, #2a0a0a 0%, #000 60%); }
    .hero-network { position: absolute; inset: 0; background-image: radial-gradient(circle, rgba(208,2,27,.15) 1px, transparent 1px); background-size: 40px 40px; opacity: .5; }
    .hero-inner { max-width: 1200px; margin: 0 auto; padding: 80px 24px; display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center; position: relative; z-index: 2; }
    .hero-label { font-size: 11px; font-weight: 700; letter-spacing: 2px; text-transform: uppercase; color: var(--red); margin-bottom: 16px; }
    .hero h1 { font-size: clamp(32px, 4vw, 52px); font-weight: 800; color: var(--white); line-height: 1.1; margin-bottom: 20px; }
    .hero p { color: rgba(255,255,255,.7); font-size: 16px; line-height: 1.7; margin-bottom: 36px; max-width: 480px; }
    .hero-btns { display: flex; gap: 14px; flex-wrap: wrap; }
    .hero-visual { display: flex; justify-content: center; align-items: center; }
    .africa-shape { width: 340px; height: 340px; background: linear-gradient(135deg, #1a0a0a, #2d0808); border-radius: 30% 40% 45% 35% / 40% 30% 50% 40%; border: 1px solid rgba(208,2,27,.3); display: flex; align-items: center; justify-content: center; position: relative; overflow: hidden; }
    .africa-shape::before { content: ''; position: absolute; inset: 0; background: radial-gradient(circle at 40% 40%, rgba(208,2,27,.2), transparent 60%); }
    .africa-globe { position: relative; z-index: 1; }
    .africa-globe svg { width: 120px; height: 120px; stroke: rgba(255,255,255,.15); fill: none; }

    /* STATS */
    .stats { background: var(--white); border-bottom: 1px solid var(--gray-200); padding: 48px 0; }
    .stats-inner { max-width: 1200px; margin: 0 auto; padding: 0 24px; display: grid; grid-template-columns: repeat(5, 1fr); gap: 32px; }
    .stat-item { text-align: center; }
    .stat-icon { display: flex; justify-content: center; margin-bottom: 10px; }
    .stat-icon svg { width: 28px; height: 28px; stroke: var(--red); }
    .stat-number { font-size: 28px; font-weight: 800; color: var(--black); display: block; margin-bottom: 4px; }
    .stat-label { font-size: 12px; color: var(--gray-600); line-height: 1.4; }

    /* ECOSYSTEM */
    .ecosystem { padding: 80px 0; }
    .ecosystem-inner { max-width: 1200px; margin: 0 auto; padding: 0 24px; }
    .ecosystem-header { display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: start; margin-bottom: 52px; }
    .ecosystem-header h2 { font-size: clamp(26px, 3vw, 38px); font-weight: 800; line-height: 1.15; }
    .ecosystem-header p { color: var(--gray-600); line-height: 1.7; font-size: 15px; }
    .ecosystem-grid { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 24px; }
    .eco-card { border: 1px solid var(--gray-200); border-radius: 10px; padding: 28px; background: var(--white); }
    .eco-card-label { font-size: 10px; font-weight: 700; letter-spacing: 1.5px; text-transform: uppercase; color: var(--red); margin-bottom: 20px; padding-bottom: 12px; border-bottom: 1px solid var(--gray-200); }
    .company-item { display: flex; align-items: flex-start; gap: 14px; margin-bottom: 20px; cursor: pointer; }
    .company-item:hover .company-name { color: var(--red); }
    .company-icon { width: 40px; height: 40px; border-radius: 8px; background: var(--gray-100); display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
    .company-icon svg { width: 20px; height: 20px; stroke: var(--red); }
    .company-name { font-size: 13px; font-weight: 700; margin-bottom: 3px; transition: color .15s; }
    .company-desc { font-size: 12px; color: var(--gray-600); line-height: 1.5; }
    .eco-card-events { border: 1px solid var(--gray-200); border-radius: 10px; padding: 28px; background: var(--white); display: flex; flex-direction: column; justify-content: space-between; }
    .expo-badge { background: var(--black); color: var(--white); padding: 20px; border-radius: 8px; margin-bottom: 16px; }
    .expo-small { font-size: 11px; font-weight: 700; letter-spacing: 2px; color: rgba(255,255,255,.6); }
    .expo-big { font-size: 30px; font-weight: 900; line-height: 1; }
    .expo-red { color: var(--red); }
    .expo-desc { font-size: 13px; color: var(--gray-600); line-height: 1.6; margin-bottom: 20px; }

    /* DARK SPLIT */
    .dark-split { background: var(--black); }
    .dark-split-inner { max-width: 1200px; margin: 0 auto; display: grid; grid-template-columns: 1fr 1fr; min-height: 400px; }
    .split-block { padding: 64px 48px; display: flex; flex-direction: column; justify-content: center; }
    .split-block:first-child { border-right: 1px solid rgba(255,255,255,.08); }
    .split-label { font-size: 10px; font-weight: 700; letter-spacing: 2px; text-transform: uppercase; color: var(--red); margin-bottom: 16px; }
    .split-visual { margin-bottom: 20px; }
    .split-visual svg { width: 52px; height: 52px; stroke: rgba(255,255,255,.2); }
    .split-block h3 { font-size: clamp(22px, 2.5vw, 30px); font-weight: 800; color: var(--white); margin-bottom: 16px; line-height: 1.2; }
    .split-block p { color: rgba(255,255,255,.6); font-size: 15px; line-height: 1.7; margin-bottom: 32px; }

    /* EVENTS SECTION */
    .events-section { padding: 80px 0; }
    .events-inner { max-width: 1200px; margin: 0 auto; padding: 0 24px; }
    .events-header { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 36px; flex-wrap: wrap; gap: 16px; }
    .events-header h2 { font-size: clamp(24px, 3vw, 36px); font-weight: 800; }
    .events-header p { color: var(--gray-600); font-size: 14px; margin-top: 4px; }
    .events-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
    .event-card { border-radius: 10px; overflow: hidden; border: 1px solid var(--gray-200); }
    .event-img { height: 180px; display: flex; align-items: center; justify-content: center; position: relative; }
    .event-img.img1 { background: linear-gradient(135deg, #1a1a2e, #16213e); }
    .event-img.img2 { background: linear-gradient(135deg, #0d1b2a, #1b263b); }
    .event-img.img3 { background: linear-gradient(135deg, #0f3460, #16213e); }
    .event-img svg { width: 52px; height: 52px; stroke: rgba(255,255,255,.3); }
    .event-body { padding: 20px; }
    .event-title { font-size: 15px; font-weight: 700; margin-bottom: 6px; line-height: 1.35; }
    .event-desc { font-size: 13px; color: var(--gray-600); line-height: 1.5; margin-bottom: 14px; }
    .event-meta { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 8px; }
    .event-info { font-size: 11px; color: var(--gray-600); display: flex; gap: 10px; flex-wrap: wrap; }
    .event-info span { display: flex; align-items: center; gap: 4px; }
    .event-info svg { width: 11px; height: 11px; stroke: var(--gray-600); }
    .event-link { width: 30px; height: 30px; border-radius: 6px; border: 1px solid var(--gray-200); display: flex; align-items: center; justify-content: center; text-decoration: none; color: var(--black); transition: background .15s; cursor: pointer; background: none; }
    .event-link svg { width: 14px; height: 14px; }
    .event-link:hover { background: var(--black); color: var(--white); }
    .event-link:hover svg { stroke: white; }

    /* ABOUT on home */
    .about-home { padding: 80px 0; background: var(--gray-100); }
    .about-home-inner { max-width: 1200px; margin: 0 auto; padding: 0 24px; display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: center; }
    .about-home h2 { font-size: clamp(20px, 2.5vw, 28px); font-weight: 800; margin-bottom: 16px; }
    .about-home p { color: var(--gray-600); font-size: 15px; line-height: 1.7; margin-bottom: 24px; }
    .founder-card { background: var(--white); border-radius: 12px; padding: 32px; border: 1px solid var(--gray-200); display: flex; gap: 24px; align-items: flex-start; }
    .founder-avatar { width: 72px; height: 72px; border-radius: 50%; background: linear-gradient(135deg, #1a1a1a, #333); display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
    .founder-avatar svg { width: 32px; height: 32px; stroke: rgba(255,255,255,.5); }
    .founder-name { font-size: 16px; font-weight: 700; margin-bottom: 2px; }
    .founder-role { font-size: 12px; color: var(--red); font-weight: 600; margin-bottom: 4px; }
    .founder-divider { width: 32px; height: 2px; background: var(--red); margin: 10px 0; }
    .founder-bio { font-size: 13px; color: var(--gray-600); line-height: 1.6; }

    /* SUBSCRIBE on home */
    .subscribe-home { padding: 64px 0; background: var(--black); }
    .subscribe-home-inner { max-width: 600px; margin: 0 auto; padding: 0 24px; text-align: center; }
    .subscribe-home h2 { font-size: clamp(22px, 3vw, 30px); font-weight: 800; color: var(--white); margin-bottom: 10px; }
    .subscribe-home p { color: rgba(255,255,255,.6); font-size: 15px; margin-bottom: 28px; }
    .subscribe-form { display: flex; gap: 10px; flex-wrap: wrap; justify-content: center; }
    .subscribe-form input { flex: 1; min-width: 220px; padding: 13px 16px; border-radius: 6px; border: 1px solid rgba(255,255,255,.15); background: rgba(255,255,255,.08); color: var(--white); font-size: 14px; font-family: var(--font); outline: none; }
    .subscribe-form input:focus { border-color: var(--red); }
    .subscribe-form input::placeholder { color: rgba(255,255,255,.4); }

    /* FOOTER */
    footer { background: var(--black); color: var(--white); padding: 60px 0 0; }
    .footer-inner { max-width: 1200px; margin: 0 auto; padding: 0 24px 48px; display: grid; grid-template-columns: 1.6fr 1fr 1fr 1fr 1.4fr; gap: 48px; }
    .footer-brand p { color: rgba(255,255,255,.5); font-size: 13px; line-height: 1.7; margin-top: 14px; }
    .footer-col h4 { font-size: 12px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; color: rgba(255,255,255,.5); margin-bottom: 16px; }
    .footer-col ul { list-style: none; }
    .footer-col ul li { margin-bottom: 10px; }
    .footer-col ul li a, .footer-col ul li button { color: rgba(255,255,255,.7); text-decoration: none; font-size: 13px; transition: color .15s; background: none; border: none; cursor: pointer; font-family: var(--font); padding: 0; }
    .footer-col ul li a:hover, .footer-col ul li button:hover { color: var(--white); }
    .newsletter p { color: rgba(255,255,255,.5); font-size: 13px; line-height: 1.6; margin-bottom: 16px; }
    .newsletter-form { display: flex; gap: 8px; }
    .newsletter-form input { flex: 1; background: rgba(255,255,255,.08); border: 1px solid rgba(255,255,255,.15); border-radius: 6px; padding: 10px 14px; font-size: 13px; color: var(--white); outline: none; font-family: var(--font); }
    .newsletter-form input:focus { border-color: var(--red); }
    .newsletter-form button { background: var(--red); color: var(--white); border: none; border-radius: 6px; padding: 10px 16px; font-size: 13px; font-weight: 600; cursor: pointer; transition: background .15s; font-family: var(--font); }
    .newsletter-form button:hover { background: var(--red-dark); }
    .footer-bottom { border-top: 1px solid rgba(255,255,255,.08); padding: 20px 0; max-width: 1200px; margin: 0 auto; padding: 20px 24px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px; }
    .footer-bottom p { font-size: 12px; color: rgba(255,255,255,.4); }
    .footer-bottom a { color: rgba(255,255,255,.4); text-decoration: none; font-size: 12px; }
    .footer-bottom a:hover { color: var(--white); }

    /* ══════════════════════════════════
       EMPRESA PAGE
    ══════════════════════════════════ */
    .page-hero { background: var(--black); padding: 72px 0 64px; }
    .page-hero-inner { max-width: 1200px; margin: 0 auto; padding: 0 24px; }
    .page-back { display: inline-flex; align-items: center; gap: 8px; color: rgba(255,255,255,.5); font-size: 13px; font-weight: 500; cursor: pointer; background: none; border: none; font-family: var(--font); margin-bottom: 24px; transition: color .15s; }
    .page-back:hover { color: var(--white); }
    .page-back svg { width: 16px; height: 16px; stroke: currentColor; }
    .page-hero h1 { font-size: clamp(28px, 4vw, 48px); font-weight: 800; color: var(--white); line-height: 1.1; margin-bottom: 14px; }
    .page-hero p { color: rgba(255,255,255,.6); font-size: 16px; line-height: 1.7; max-width: 600px; }

    .empresa-grid { max-width: 1200px; margin: 0 auto; padding: 64px 24px; display: grid; grid-template-columns: repeat(2, 1fr); gap: 24px; }
    .empresa-card { border: 1px solid var(--gray-200); border-radius: 14px; padding: 36px; background: var(--white); transition: box-shadow .2s, transform .2s; }
    .empresa-card:hover { box-shadow: 0 8px 32px rgba(0,0,0,.1); transform: translateY(-2px); }
    .empresa-card-icon { width: 56px; height: 56px; border-radius: 12px; background: #fff0f0; display: flex; align-items: center; justify-content: center; margin-bottom: 20px; }
    .empresa-card-icon svg { width: 28px; height: 28px; stroke: var(--red); }
    .empresa-card h3 { font-size: 18px; font-weight: 700; margin-bottom: 8px; }
    .empresa-card .ec-tag { font-size: 11px; font-weight: 600; letter-spacing: 1px; text-transform: uppercase; color: var(--red); margin-bottom: 14px; }
    .empresa-card p { font-size: 14px; color: var(--gray-600); line-height: 1.7; margin-bottom: 20px; }
    .empresa-card ul { list-style: none; margin-bottom: 24px; }
    .empresa-card ul li { font-size: 13px; color: var(--gray-600); padding: 6px 0; border-bottom: 1px solid var(--gray-100); display: flex; align-items: center; gap: 8px; }
    .empresa-card ul li::before { content: ''; width: 6px; height: 6px; border-radius: 50%; background: var(--red); flex-shrink: 0; }

    /* ══════════════════════════════════
       EVENTOS CALENDAR PAGE
    ══════════════════════════════════ */
    .calendar-section { max-width: 1200px; margin: 0 auto; padding: 64px 24px; }
    .calendar-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; margin-bottom: 48px; }
    .cal-event { border: 1px solid var(--gray-200); border-radius: 12px; overflow: hidden; transition: box-shadow .2s, transform .2s; }
    .cal-event:hover { box-shadow: 0 8px 24px rgba(0,0,0,.1); transform: translateY(-2px); }
    .cal-event-header { padding: 20px 20px 0; display: flex; align-items: flex-start; justify-content: space-between; }
    .cal-date-badge { background: var(--red); color: var(--white); border-radius: 8px; padding: 8px 12px; text-align: center; min-width: 54px; }
    .cal-date-badge .day { font-size: 22px; font-weight: 800; line-height: 1; }
    .cal-date-badge .month { font-size: 10px; font-weight: 600; letter-spacing: 1px; text-transform: uppercase; opacity: .85; }
    .cal-status { font-size: 11px; font-weight: 600; padding: 4px 10px; border-radius: 20px; }
    .cal-status.open { background: #e8f5e9; color: #2e7d32; }
    .cal-status.coming { background: #fff3e0; color: #e65100; }
    .cal-status.closed { background: var(--gray-100); color: var(--gray-600); }
    .cal-event-body { padding: 16px 20px 20px; }
    .cal-event-title { font-size: 15px; font-weight: 700; margin-bottom: 6px; }
    .cal-event-desc { font-size: 13px; color: var(--gray-600); line-height: 1.5; margin-bottom: 14px; }
    .cal-event-meta { display: flex; flex-direction: column; gap: 5px; margin-bottom: 16px; }
    .cal-meta-item { display: flex; align-items: center; gap: 7px; font-size: 12px; color: var(--gray-600); }
    .cal-meta-item svg { width: 13px; height: 13px; stroke: var(--gray-400); flex-shrink: 0; }

    /* ADERIR MODAL */
    .modal-overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,.6); z-index: 1000; align-items: center; justify-content: center; padding: 24px; }
    .modal-overlay.open { display: flex; }
    .modal { background: var(--white); border-radius: 14px; width: 100%; max-width: 480px; overflow: hidden; box-shadow: 0 24px 64px rgba(0,0,0,.3); }
    .modal-header { background: var(--black); padding: 28px 28px 24px; }
    .modal-header h3 { font-size: 18px; font-weight: 700; color: var(--white); margin-bottom: 4px; }
    .modal-header p { font-size: 13px; color: rgba(255,255,255,.5); }
    .modal-close { position: absolute; top: 16px; right: 16px; background: rgba(255,255,255,.1); border: none; border-radius: 6px; width: 32px; height: 32px; cursor: pointer; display: flex; align-items: center; justify-content: center; color: white; }
    .modal-close svg { width: 16px; height: 16px; stroke: white; }
    .modal-header { position: relative; }
    .modal-body { padding: 28px; }
    .modal-body .form-group { margin-bottom: 14px; }
    .modal-body label { font-size: 12px; font-weight: 600; color: var(--gray-600); display: block; margin-bottom: 5px; letter-spacing: .3px; }
    .modal-body input, .modal-body select { width: 100%; border: 1px solid var(--gray-200); border-radius: 6px; padding: 11px 14px; font-size: 14px; font-family: var(--font); color: var(--black); outline: none; transition: border-color .15s; }
    .modal-body input:focus, .modal-body select:focus { border-color: var(--red); }
    .modal-event-name { font-size: 13px; font-weight: 700; color: var(--black); background: var(--gray-100); padding: 10px 14px; border-radius: 6px; margin-bottom: 18px; }

    /* ══════════════════════════════════
       SOBRE (HOLDING) PAGE
    ══════════════════════════════════ */
    .sobre-content { max-width: 1200px; margin: 0 auto; padding: 64px 24px; }
    .sobre-intro { display: grid; grid-template-columns: 1fr 1fr; gap: 72px; align-items: center; margin-bottom: 80px; }
    .sobre-intro h2 { font-size: clamp(24px, 3vw, 36px); font-weight: 800; margin-bottom: 20px; line-height: 1.2; }
    .sobre-intro p { color: var(--gray-600); font-size: 15px; line-height: 1.8; margin-bottom: 16px; }
    .sobre-visual { background: linear-gradient(135deg, #0a0a0a, #1a0a0a); border-radius: 16px; height: 340px; display: flex; align-items: center; justify-content: center; }
    .sobre-visual svg { width: 100px; height: 100px; stroke: rgba(208,2,27,.4); }
    .sobre-valores { margin-bottom: 80px; }
    .sobre-valores h2 { font-size: clamp(22px, 2.5vw, 32px); font-weight: 800; margin-bottom: 36px; }
    .valores-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
    .valor-card { border: 1px solid var(--gray-200); border-radius: 12px; padding: 28px; }
    .valor-icon { width: 48px; height: 48px; border-radius: 10px; background: #fff0f0; display: flex; align-items: center; justify-content: center; margin-bottom: 16px; }
    .valor-icon svg { width: 24px; height: 24px; stroke: var(--red); }
    .valor-card h4 { font-size: 15px; font-weight: 700; margin-bottom: 8px; }
    .valor-card p { font-size: 13px; color: var(--gray-600); line-height: 1.6; }
    .sobre-timeline { margin-bottom: 80px; }
    .sobre-timeline h2 { font-size: clamp(22px, 2.5vw, 32px); font-weight: 800; margin-bottom: 36px; }
    .timeline { position: relative; padding-left: 32px; }
    .timeline::before { content: ''; position: absolute; left: 8px; top: 0; bottom: 0; width: 2px; background: var(--gray-200); }
    .timeline-item { position: relative; margin-bottom: 32px; }
    .timeline-item::before { content: ''; position: absolute; left: -28px; top: 4px; width: 12px; height: 12px; border-radius: 50%; background: var(--red); border: 3px solid var(--white); box-shadow: 0 0 0 2px var(--red); }
    .timeline-year { font-size: 11px; font-weight: 700; color: var(--red); letter-spacing: 1px; margin-bottom: 4px; }
    .timeline-title { font-size: 15px; font-weight: 700; margin-bottom: 4px; }
    .timeline-desc { font-size: 13px; color: var(--gray-600); line-height: 1.6; }
    .sobre-equipa { }
    .sobre-equipa h2 { font-size: clamp(22px, 2.5vw, 32px); font-weight: 800; margin-bottom: 36px; }
    .equipa-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
    .equipa-card { border: 1px solid var(--gray-200); border-radius: 12px; padding: 28px; text-align: center; }
    .equipa-avatar { width: 80px; height: 80px; border-radius: 50%; background: linear-gradient(135deg, #1a1a1a, #333); display: flex; align-items: center; justify-content: center; margin: 0 auto 16px; }
    .equipa-avatar svg { width: 36px; height: 36px; stroke: rgba(255,255,255,.4); }
    .equipa-name { font-size: 15px; font-weight: 700; margin-bottom: 4px; }
    .equipa-role { font-size: 12px; color: var(--red); font-weight: 600; margin-bottom: 8px; }
    .equipa-bio { font-size: 12px; color: var(--gray-600); line-height: 1.5; }

    /* ══════════════════════════════════
       CONTACTO PAGE
    ══════════════════════════════════ */
    .contacto-grid { max-width: 1200px; margin: 0 auto; padding: 64px 24px; display: grid; grid-template-columns: 1fr 1fr; gap: 64px; }
    .contacto-form h2 { font-size: clamp(22px, 2.5vw, 30px); font-weight: 800; margin-bottom: 8px; }
    .contacto-form > p { color: var(--gray-600); font-size: 14px; margin-bottom: 28px; }
    .form-group { margin-bottom: 14px; }
    .form-group label { font-size: 12px; font-weight: 600; color: var(--gray-600); display: block; margin-bottom: 5px; }
    .form-row-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 14px; }
    .form-group input, .form-group textarea, .form-group select { width: 100%; border: 1px solid var(--gray-200); border-radius: 6px; padding: 11px 14px; font-size: 14px; font-family: var(--font); color: var(--black); background: var(--white); outline: none; transition: border-color .15s; }
    .form-group input:focus, .form-group textarea:focus, .form-group select:focus { border-color: var(--red); }
    .form-group textarea { min-height: 120px; resize: vertical; }
    ::placeholder { color: var(--gray-400); }
    .contacto-info { }
    .contacto-info h3 { font-size: 18px; font-weight: 700; margin-bottom: 24px; }
    .ci-group { margin-bottom: 32px; }
    .ci-group h4 { font-size: 12px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; color: var(--red); margin-bottom: 14px; }
    .ci-item { display: flex; align-items: flex-start; gap: 12px; margin-bottom: 14px; }
    .ci-icon { width: 36px; height: 36px; border-radius: 8px; background: #fff0f0; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
    .ci-icon svg { width: 16px; height: 16px; stroke: var(--red); }
    .ci-detail strong { display: block; font-size: 12px; font-weight: 700; margin-bottom: 2px; }
    .ci-detail a, .ci-detail span { font-size: 13px; color: var(--gray-600); text-decoration: none; display: block; }
    .ci-detail a:hover { color: var(--red); }
    .map-placeholder { background: var(--gray-100); border-radius: 12px; height: 200px; display: flex; align-items: center; justify-content: center; flex-direction: column; gap: 10px; margin-top: 24px; border: 1px solid var(--gray-200); }
    .map-placeholder svg { width: 36px; height: 36px; stroke: var(--gray-400); }
    .map-placeholder p { font-size: 13px; color: var(--gray-600); }

    /* ══════════════════════════════════
       RESPONSIVE
    ══════════════════════════════════ */
    @media (max-width: 768px) {
      .nav-links { display: none; }
      .nav-links.open { display: flex; flex-direction: column; position: absolute; top: 68px; left: 0; right: 0; background: var(--white); padding: 16px 24px; box-shadow: 0 8px 24px rgba(0,0,0,.1); gap: 4px; }
      .dropdown-menu { position: static; box-shadow: none; border: none; padding: 8px 0 0 16px; }
      .hamburger { display: flex; }
      .hero-inner { grid-template-columns: 1fr; text-align: center; }
      .hero-visual { display: none; }
      .stats-inner { grid-template-columns: repeat(2, 1fr); }
      .stats-inner .stat-item:last-child { grid-column: span 2; }
      .ecosystem-header, .dark-split-inner, .about-home-inner, .sobre-intro, .contacto-grid { grid-template-columns: 1fr; gap: 32px; }
      .split-block:first-child { border-right: none; border-bottom: 1px solid rgba(255,255,255,.08); }
      .split-block { padding: 40px 24px; }
      .ecosystem-grid, .events-grid, .calendar-grid, .empresa-grid, .valores-grid, .equipa-grid { grid-template-columns: 1fr; }
      .footer-inner { grid-template-columns: 1fr 1fr; gap: 32px; }
      .footer-inner > .footer-brand, .footer-inner > .newsletter { grid-column: span 2; }
      .form-row-2 { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

<!-- ═══════════ HOME PAGE ═══════════ -->
<div class="page active" id="page-home">

  <div class="topbar">
    <div class="topbar-inner">
      <div>
        <a href="tel:+258847059786">+258 847 059 786</a>
        <a href="tel:+258878059786">878 059 786</a>
        <a href="mailto:networking@businesstouch.co.mz">networking@businesstouch.co.mz</a>
      </div>
      <div class="topbar-right">
        <span>📍 Maputo, Moçambique</span>
        <div class="lang-switch"><span>PT</span><span>EN</span></div>
      </div>
    </div>
  </div>

  <nav>
    <div class="nav-inner">
      <div class="logo" onclick="showPage('home')">
        <div class="logo-icon">BT<br>H</div>
        <div class="logo-text">BUSINESS TOUCH<span>HOLDING</span></div>
      </div>
      <ul class="nav-links" id="navLinks">
        <li><button onclick="showPage('sobre')">Holding</button></li>
        <li class="dropdown">
          <button>Empresas ▾</button>
          <div class="dropdown-menu">
            <div class="dropdown-item" onclick="showPage('empresas')">
              <div class="dropdown-item-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M12 2L2 7l10 5 10-5-10-5z"/><path d="M2 17l10 5 10-5"/><path d="M2 12l10 5 10-5"/></svg></div>
              <div><div class="dropdown-item-name">The SCHOOL OF Mastermind Academy</div><div class="dropdown-item-desc">Formação e desenvolvimento de líderes</div></div>
            </div>
            <div class="dropdown-item" onclick="showPage('empresas')">
              <div class="dropdown-item-icon"><svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><path d="M2 12h20M12 2a15.3 15.3 0 010 20M12 2a15.3 15.3 0 000 20"/></svg></div>
              <div><div class="dropdown-item-name">Global BUSINESS Network Agency</div><div class="dropdown-item-desc">Expansão e posicionamento de negócios</div></div>
            </div>
            <div class="dropdown-item" onclick="showPage('empresas')">
              <div class="dropdown-item-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M12 2v20M17 5H9.5a3.5 3.5 0 000 7h5a3.5 3.5 0 010 7H6"/></svg></div>
              <div><div class="dropdown-item-name">Global BUSINESS Investment</div><div class="dropdown-item-desc">Ligação entre negócios e capital</div></div>
            </div>
            <div class="dropdown-item" onclick="showPage('empresas')">
              <div class="dropdown-item-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M21 16V8a2 2 0 00-1-1.73l-7-4a2 2 0 00-2 0l-7 4A2 2 0 003 8v8a2 2 0 001 1.73l7 4a2 2 0 002 0l7-4A2 2 0 0021 16z"/></svg></div>
              <div><div class="dropdown-item-name">XAVAQ</div><div class="dropdown-item-desc">Comércio e integração de mercados africanos</div></div>
            </div>
          </div>
        </li>
        <li><button>Network & Club ▾</button></li>
        <li><button onclick="showPage('eventos')">Eventos</button></li>
        <li><button onclick="showPage('contacto')">Contacto</button></li>
        <li><button class="btn-nav" onclick="showPage('contacto')">Entrar no Ecossistema</button></li>
      </ul>
      <button class="hamburger" id="hamburger" onclick="toggleMenu()">
        <span></span><span></span><span></span>
      </button>
    </div>
  </nav>

  <!-- HERO -->
  <section class="hero">
    <div class="hero-bg"></div>
    <div class="hero-network"></div>
    <div class="hero-inner">
      <div>
        <div class="hero-label">Business Touch Holding</div>
        <h1>Construindo o Ecossistema Empresarial Mais Poderoso de África</h1>
        <p>Holding estratégica que integra empresas, plataformas e investimento para desenvolver, conectar e escalar negócios em África.</p>
        <div class="hero-btns">
          <button class="btn-primary" onclick="showPage('contacto')">Entrar no Ecossistema →</button>
          <button class="btn-outline" onclick="showPage('contacto')">Agendar Chamada Estratégica</button>
        </div>
      </div>
      <div class="hero-visual">
        <div class="africa-shape">
          <div class="africa-globe">
            <svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><path d="M2 12h20M12 2a15.3 15.3 0 010 20M12 2a15.3 15.3 0 000 20"/></svg>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- STATS -->
  <section class="stats">
    <div class="stats-inner">
      <div class="stat-item">
        <div class="stat-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M22 10v6M2 10l10-5 10 5-10 5z"/><path d="M6 12v5c3 3 9 3 12 0v-5"/></svg></div>
        <span class="stat-number">+5.000</span>
        <span class="stat-label">Pessoas formadas<br>(2021 – 2026)</span>
      </div>
      <div class="stat-item">
        <div class="stat-icon"><svg viewBox="0 0 24 24" fill="none"><rect x="3" y="4" width="18" height="18" rx="2"/><path d="M16 2v4M8 2v4M3 10h18"/></svg></div>
        <span class="stat-number">+25</span>
        <span class="stat-label">Eventos BUSINESS Expo<br>realizados (2022 – 2026)</span>
      </div>
      <div class="stat-item">
        <div class="stat-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75"/></svg></div>
        <span class="stat-number">+100</span>
        <span class="stat-label">Membros ativos<br>nos Clubs</span>
      </div>
      <div class="stat-item">
        <div class="stat-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M20.84 4.61a5.5 5.5 0 00-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 00-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 000-7.78z"/></svg></div>
        <span class="stat-number">+50</span>
        <span class="stat-label">Parcerias estratégicas<br>estabelecidas</span>
      </div>
      <div class="stat-item">
        <div class="stat-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M3 9l9-7 9 7v11a2 2 0 01-2 2H5a2 2 0 01-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg></div>
        <span class="stat-number">2015</span>
        <span class="stat-label">Ano de fundação da<br>BUSINESS TOUCH HOLDING</span>
      </div>
    </div>
  </section>

  <!-- ECOSYSTEM -->
  <section class="ecosystem">
    <div class="ecosystem-inner">
      <div class="ecosystem-header">
        <div>
          <div class="section-label">O Nosso Ecossistema</div>
          <h2>Um Ecossistema.<br>Múltiplas Empresas.<br>Um Só Propósito.</h2>
        </div>
        <p>A BUSINESS TOUCH HOLDING integra empresas independentes e plataformas estratégicas que atuam de forma complementar para impulsionar o desenvolvimento económico de África.</p>
      </div>
      <div class="ecosystem-grid">
        <div class="eco-card">
          <div class="eco-card-label">Empresas Independentes</div>
          <div class="company-item" onclick="showPage('empresas')">
            <div class="company-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M22 10v6M2 10l10-5 10 5-10 5z"/><path d="M6 12v5c3 3 9 3 12 0v-5"/></svg></div>
            <div>
              <div class="company-name">The SCHOOL OF Mastermind Academy</div>
              <div class="company-desc">Formação e desenvolvimento de líderes e empreendedores.</div>
            </div>
          </div>
          <div class="company-item" onclick="showPage('empresas')">
            <div class="company-icon"><svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><path d="M2 12h20M12 2a15.3 15.3 0 010 20M12 2a15.3 15.3 0 000 20"/></svg></div>
            <div>
              <div class="company-name">Global BUSINESS Network Agency</div>
              <div class="company-desc">Desenvolvimento, posicionamento e expansão de negócios.</div>
            </div>
          </div>
          <div class="company-item" onclick="showPage('empresas')">
            <div class="company-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M12 2v20M17 5H9.5a3.5 3.5 0 000 7h5a3.5 3.5 0 010 7H6"/></svg></div>
            <div>
              <div class="company-name">Global BUSINESS Investment</div>
              <div class="company-desc">Ligação entre oportunidades de negócio e capital.</div>
            </div>
          </div>
          <div class="company-item" onclick="showPage('empresas')">
            <div class="company-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M21 16V8a2 2 0 00-1-1.73l-7-4a2 2 0 00-2 0l-7 4A2 2 0 003 8v8a2 2 0 001 1.73l7 4a2 2 0 002 0l7-4A2 2 0 0021 16z"/></svg></div>
            <div>
              <div class="company-name">XAVAQ</div>
              <div class="company-desc">Comércio e integração de mercados africanos.</div>
            </div>
          </div>
        </div>
        <div class="eco-card">
          <div class="eco-card-label">Plataformas & Clubs</div>
          <div class="company-item">
            <div class="company-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75"/></svg></div>
            <div>
              <div class="company-name">Network Club</div>
              <div class="company-desc">Conexões estratégicas que geram oportunidades de negócio e parcerias.</div>
            </div>
          </div>
          <div class="company-item">
            <div class="company-icon"><svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><path d="M9.09 9a3 3 0 015.83 1c0 2-3 3-3 3M12 17h.01"/></svg></div>
            <div>
              <div class="company-name">Mastermind CLUB</div>
              <div class="company-desc">Comunidade de líderes e visionários focados em crescimento contínuo.</div>
            </div>
          </div>
        </div>
        <div class="eco-card-events">
          <div>
            <div class="eco-card-label">Eventos</div>
            <div class="expo-badge">
              <div class="expo-small">BUSINESS</div>
              <div class="expo-big">EXPO <span class="expo-red">→</span></div>
            </div>
            <div class="expo-desc">Conferências, exposições e experiências empresariais que conectam e transformam.</div>
          </div>
          <button class="btn-sm" onclick="showPage('eventos')">Ver Eventos →</button>
        </div>
      </div>
    </div>
  </section>

  <!-- DARK SPLIT -->
  <section class="dark-split">
    <div class="dark-split-inner">
      <div class="split-block">
        <div class="split-visual"><svg viewBox="0 0 24 24" fill="none"><path d="M22 10v6M2 10l10-5 10 5-10 5z"/><path d="M6 12v5c3 3 9 3 12 0v-5"/></svg></div>
        <div class="split-label">Formação & Liderança</div>
        <h3>The SCHOOL OF Mastermind Academy</h3>
        <p>Onde líderes são formados e negócios são desenvolvidos. Programas de alta performance, mentoria e inteligência aplicada para empreendedores e profissionais que querem ir além.</p>
        <button class="btn-primary" onclick="showPage('empresas')">Explorar Programas →</button>
      </div>
      <div class="split-block">
        <div class="split-visual"><svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><path d="M2 12h20M12 2a15.3 15.3 0 010 20M12 2a15.3 15.3 0 000 20"/></svg></div>
        <div class="split-label">Networking & Parcerias</div>
        <h3>Network Club & Mastermind CLUB</h3>
        <p>Mais do que uma rede. Criamos conexões que geram negócios, parcerias e crescimento real.</p>
        <button class="btn-primary" onclick="showPage('contacto')">Entrar no Clube →</button>
      </div>
    </div>
  </section>

  <!-- EVENTS PREVIEW -->
  <section class="events-section">
    <div class="events-inner">
      <div class="events-header">
        <div>
          <h2>Eventos Estratégicos</h2>
          <p>Plataformas que conectam, inspiram e impulsionam negócios em África.</p>
        </div>
        <button class="btn-sm" onclick="showPage('eventos')">Ver todos os eventos →</button>
      </div>
      <div class="events-grid">
        <div class="event-card">
          <div class="event-img img1"><svg viewBox="0 0 24 24" fill="none"><path d="M13 2L3 14h9l-1 8 10-12h-9l1-8z"/></svg></div>
          <div class="event-body">
            <div class="event-title">Africa Business Evolution Conference</div>
            <div class="event-desc">Conectar. Aprender. Escalar.</div>
            <div class="event-meta">
              <div class="event-info">
                <span><svg viewBox="0 0 24 24" fill="none"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg> Maputo</span>
                <span><svg viewBox="0 0 24 24" fill="none"><rect x="3" y="4" width="18" height="18" rx="2"/><path d="M16 2v4M8 2v4M3 10h18"/></svg> 18 Dez 2024</span>
              </div>
              <button class="event-link" onclick="showPage('eventos')"><svg viewBox="0 0 24 24" fill="none"><path d="M18 13v6a2 2 0 01-2 2H5a2 2 0 01-2-2V8a2 2 0 012-2h6M15 3h6v6M10 14L21 3"/></svg></button>
            </div>
          </div>
        </div>
        <div class="event-card">
          <div class="event-img img2"><svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><path d="M2 12h20M12 2a15.3 15.3 0 010 20M12 2a15.3 15.3 0 000 20"/></svg></div>
          <div class="event-body">
            <div class="event-title">Protagonistas do Desenvolvimento Africano</div>
            <div class="event-desc">Capacitando líderes que moldam o futuro de África.</div>
            <div class="event-meta">
              <div class="event-info">
                <span><svg viewBox="0 0 24 24" fill="none"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg> Maputo</span>
                <span><svg viewBox="0 0 24 24" fill="none"><rect x="3" y="4" width="18" height="18" rx="2"/><path d="M16 2v4M8 2v4M3 10h18"/></svg> 15 Nov 2024</span>
              </div>
              <button class="event-link" onclick="showPage('eventos')"><svg viewBox="0 0 24 24" fill="none"><path d="M18 13v6a2 2 0 01-2 2H5a2 2 0 01-2-2V8a2 2 0 012-2h6M15 3h6v6M10 14L21 3"/></svg></button>
            </div>
          </div>
        </div>
        <div class="event-card">
          <div class="event-img img3"><svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><path d="M9.09 9a3 3 0 015.83 1c0 2-3 3-3 3M12 17h.01"/></svg></div>
          <div class="event-body">
            <div class="event-title">Cimeira de Tecnologia e Inovação</div>
            <div class="event-desc">Impulsionando a transformação digital no continente.</div>
            <div class="event-meta">
              <div class="event-info">
                <span><svg viewBox="0 0 24 24" fill="none"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg> Maputo</span>
                <span><svg viewBox="0 0 24 24" fill="none"><rect x="3" y="4" width="18" height="18" rx="2"/><path d="M16 2v4M8 2v4M3 10h18"/></svg> 25 Nov 2024</span>
              </div>
              <button class="event-link" onclick="showPage('eventos')"><svg viewBox="0 0 24 24" fill="none"><path d="M18 13v6a2 2 0 01-2 2H5a2 2 0 01-2-2V8a2 2 0 012-2h6M15 3h6v6M10 14L21 3"/></svg></button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ABOUT HOME -->
  <section class="about-home">
    <div class="about-home-inner">
      <div>
        <div class="section-label">Sobre a Business Touch Holding</div>
        <h2>Fundada em 2015, uma holding estratégica para África</h2>
        <p>A BUSINESS TOUCH HOLDING é uma holding estratégica dedicada ao desenvolvimento e expansão de negócios em África através de um ecossistema integrado de empresas, plataformas e iniciativas que geram impacto real.</p>
        <button class="btn-primary" onclick="showPage('sobre')">Saiba mais sobre a Holding →</button>
      </div>
      <div>
        <div class="founder-card">
          <div class="founder-avatar"><svg viewBox="0 0 24 24" fill="none"><path d="M20 21v-2a4 4 0 00-4-4H8a4 4 0 00-4 4v2"/><circle cx="12" cy="7" r="4"/></svg></div>
          <div>
            <div class="founder-name">Jorge Duarte Bruno</div>
            <div class="founder-role">Founder & Chief Vision Officer</div>
            <div class="founder-divider"></div>
            <div class="founder-bio">Líder visionário comprometido com a construção de um dos maiores ecossistemas empresariais de África, promovendo crescimento económico, inovação e desenvolvimento sustentável.</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- SUBSCRIBE -->
  <section class="subscribe-home">
    <div class="subscribe-home-inner">
      <div class="section-label" style="color:rgba(208,2,27,.7);">Newsletter</div>
      <h2>Fique ligado ao ecossistema</h2>
      <p>Receba conteúdos exclusivos, novidades de eventos e oportunidades de negócio directamente no seu email.</p>
      <form class="subscribe-form" action="https://formspree.io/f/networking@businesstouch.co.mz" method="POST" onsubmit="handleSubscribe(event, this)">
        <input type="text" name="nome" placeholder="O seu nome" required />
        <input type="email" name="email" placeholder="O seu email" required />
        <input type="hidden" name="_subject" value="Nova subscrição newsletter" />
        <input type="hidden" name="_replyto" value="networking@businesstouch.co.mz" />
        <button type="submit" class="btn-primary">Subscrever</button>
      </form>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="footer-inner">
      <div class="footer-brand">
        <div class="logo" onclick="showPage('home')">
          <div class="logo-icon">BT<br>H</div>
          <div class="logo-text" style="color:white;">BUSINESS TOUCH<span style="color:rgba(255,255,255,.5);">HOLDING</span></div>
        </div>
        <p>Construindo o ecossistema empresarial mais relevante de África.</p>
      </div>
      <div class="footer-col">
        <h4>Holding</h4>
        <ul>
          <li><button onclick="showPage('sobre')">Sobre Nós</button></li>
          <li><button onclick="showPage('sobre')">Estrutura</button></li>
          <li><button onclick="showPage('sobre')">Impacto</button></li>
          <li><button onclick="showPage('sobre')">Carreiras</button></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Empresas</h4>
        <ul>
          <li><button onclick="showPage('empresas')">The SCHOOL OF Mastermind Academy</button></li>
          <li><button onclick="showPage('empresas')">Global BUSINESS Network Agency</button></li>
          <li><button onclick="showPage('empresas')">Global BUSINESS Investment</button></li>
          <li><button onclick="showPage('empresas')">XAVAQ</button></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Recursos</h4>
        <ul>
          <li><a href="#">Blog</a></li>
          <li><a href="#">Notícias</a></li>
          <li><a href="#">Imprensa</a></li>
          <li><a href="#">Materiais</a></li>
        </ul>
      </div>
      <div class="footer-col newsletter">
        <h4>Newsletter</h4>
        <p>Receba conteúdos exclusivos e novidades do nosso ecossistema.</p>
        <form class="newsletter-form" onsubmit="handleNewsletterFooter(event, this)">
          <input type="email" placeholder="O seu email" required />
          <button type="submit">Subscrever</button>
        </form>
      </div>
    </div>
    <div style="max-width:1200px;margin:0 auto;">
      <div class="footer-bottom">
        <p>© 2024 BUSINESS TOUCH HOLDING. Todos os direitos reservados.</p>
        <div style="display:flex;gap:20px;">
          <a href="#">Política de Privacidade</a>
          <a href="#">Termos de Uso</a>
        </div>
      </div>
    </div>
  </footer>
</div><!-- end home -->


<!-- ═══════════ EMPRESAS PAGE ═══════════ -->
<div class="page" id="page-empresas">
  <div class="topbar"><div class="topbar-inner"><div><a href="tel:+258847059786">+258 847 059 786</a><a href="mailto:networking@businesstouch.co.mz">networking@businesstouch.co.mz</a></div><div class="topbar-right"><span>📍 Maputo, Moçambique</span></div></div></div>
  <nav><div class="nav-inner"><div class="logo" onclick="showPage('home')"><div class="logo-icon">BT<br>H</div><div class="logo-text">BUSINESS TOUCH<span>HOLDING</span></div></div><ul class="nav-links"><li><button onclick="showPage('sobre')">Holding</button></li><li><button onclick="showPage('empresas')" style="color:var(--red);font-weight:700;">Empresas</button></li><li><button onclick="showPage('eventos')">Eventos</button></li><li><button onclick="showPage('contacto')">Contacto</button></li><li><button class="btn-nav" onclick="showPage('contacto')">Entrar no Ecossistema</button></li></ul></div></nav>

  <div class="page-hero">
    <div class="page-hero-inner">
      <button class="page-back" onclick="showPage('home')"><svg viewBox="0 0 24 24" fill="none"><path d="M19 12H5M12 19l-7-7 7-7"/></svg> Voltar ao início</button>
      <div class="section-label">Empresas Independentes</div>
      <h1>As Nossas Empresas</h1>
      <p>Quatro empresas especializadas, integradas num único ecossistema, impulsionando o desenvolvimento económico de África.</p>
    </div>
  </div>

  <div class="empresa-grid">
    <div class="empresa-card">
      <div class="empresa-card-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M22 10v6M2 10l10-5 10 5-10 5z"/><path d="M6 12v5c3 3 9 3 12 0v-5"/></svg></div>
      <div class="ec-tag">Formação & Desenvolvimento</div>
      <h3>The SCHOOL OF Mastermind Academy</h3>
      <p>A SCHOOL OF Mastermind Academy é um centro de excelência dedicado à formação de líderes e empreendedores africanos. Através de programas de alta performance, mentoria e inteligência aplicada, capacitamos indivíduos e organizações para crescerem com propósito e estratégia.</p>
      <ul>
        <li>Programas de liderança e alta performance</li>
        <li>Mentoria para empreendedores</li>
        <li>Workshops e masterclasses presenciais e online</li>
        <li>Certificações e desenvolvimento profissional</li>
      </ul>
      <button class="btn-primary" onclick="showPage('contacto')">Saber Mais →</button>
    </div>
    <div class="empresa-card">
      <div class="empresa-card-icon"><svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><path d="M2 12h20M12 2a15.3 15.3 0 010 20M12 2a15.3 15.3 0 000 20"/></svg></div>
      <div class="ec-tag">Expansão & Posicionamento</div>
      <h3>Global BUSINESS Network Agency</h3>
      <p>A Global BUSINESS Network Agency apoia empresas e empreendedores no desenvolvimento, posicionamento e expansão estratégica dos seus negócios em mercados africanos e internacionais, criando redes de valor duradouras.</p>
      <ul>
        <li>Consultoria estratégica de negócios</li>
        <li>Desenvolvimento e expansão de mercado</li>
        <li>Posicionamento e branding corporativo</li>
        <li>Acesso a redes de parceiros internacionais</li>
      </ul>
      <button class="btn-primary" onclick="showPage('contacto')">Saber Mais →</button>
    </div>
    <div class="empresa-card">
      <div class="empresa-card-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M12 2v20M17 5H9.5a3.5 3.5 0 000 7h5a3.5 3.5 0 010 7H6"/></svg></div>
      <div class="ec-tag">Capital & Investimento</div>
      <h3>Global BUSINESS Investment</h3>
      <p>A Global BUSINESS Investment é a ponte entre oportunidades de negócio e capital inteligente. Identificamos, avaliamos e conectamos projectos de alto potencial com investidores estratégicos que acreditam no futuro de África.</p>
      <ul>
        <li>Identificação de oportunidades de investimento</li>
        <li>Ligação entre projectos e investidores</li>
        <li>Due diligence e avaliação de negócios</li>
        <li>Estruturação de parcerias de capital</li>
      </ul>
      <button class="btn-primary" onclick="showPage('contacto')">Saber Mais →</button>
    </div>
    <div class="empresa-card">
      <div class="empresa-card-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M21 16V8a2 2 0 00-1-1.73l-7-4a2 2 0 00-2 0l-7 4A2 2 0 003 8v8a2 2 0 001 1.73l7 4a2 2 0 002 0l7-4A2 2 0 0021 16z"/><polyline points="3.27 6.96 12 12.01 20.73 6.96"/><line x1="12" y1="22.08" x2="12" y2="12"/></svg></div>
      <div class="ec-tag">Comércio & Mercados Africanos</div>
      <h3>XAVAQ</h3>
      <p>A XAVAQ é uma plataforma de comércio e integração de mercados africanos. Facilita a troca de produtos, serviços e oportunidades entre Moçambique e outros mercados do continente, promovendo o comércio intra-africano.</p>
      <ul>
        <li>Plataforma de comércio intra-africano</li>
        <li>Integração de mercados e fornecedores</li>
        <li>Logística e facilitação comercial</li>
        <li>Expansão para mercados da SADC e CPLP</li>
      </ul>
      <button class="btn-primary" onclick="showPage('contacto')">Saber Mais →</button>
    </div>
  </div>

  <footer style="background:var(--black);color:white;padding:32px 0;text-align:center;">
    <p style="color:rgba(255,255,255,.4);font-size:12px;">© 2024 BUSINESS TOUCH HOLDING. Todos os direitos reservados.</p>
  </footer>
</div>


<!-- ═══════════ EVENTOS PAGE ═══════════ -->
<div class="page" id="page-eventos">
  <div class="topbar"><div class="topbar-inner"><div><a href="tel:+258847059786">+258 847 059 786</a><a href="mailto:networking@businesstouch.co.mz">networking@businesstouch.co.mz</a></div><div class="topbar-right"><span>📍 Maputo, Moçambique</span></div></div></div>
  <nav><div class="nav-inner"><div class="logo" onclick="showPage('home')"><div class="logo-icon">BT<br>H</div><div class="logo-text">BUSINESS TOUCH<span>HOLDING</span></div></div><ul class="nav-links"><li><button onclick="showPage('sobre')">Holding</button></li><li><button onclick="showPage('empresas')">Empresas</button></li><li><button onclick="showPage('eventos')" style="color:var(--red);font-weight:700;">Eventos</button></li><li><button onclick="showPage('contacto')">Contacto</button></li><li><button class="btn-nav" onclick="showPage('contacto')">Entrar no Ecossistema</button></li></ul></div></nav>

  <div class="page-hero">
    <div class="page-hero-inner">
      <button class="page-back" onclick="showPage('home')"><svg viewBox="0 0 24 24" fill="none"><path d="M19 12H5M12 19l-7-7 7-7"/></svg> Voltar ao início</button>
      <div class="section-label">Calendário de Eventos</div>
      <h1>Eventos Estratégicos</h1>
      <p>Plataformas que conectam, inspiram e impulsionam negócios em África. Escolha um evento e adira já.</p>
    </div>
  </div>

  <div class="calendar-section">
    <div class="calendar-grid">

      <div class="cal-event">
        <div class="cal-event-header">
          <div class="cal-date-badge"><div class="day">18</div><div class="month">Dez</div></div>
          <span class="cal-status open">Inscrições Abertas</span>
        </div>
        <div class="cal-event-body">
          <div class="cal-event-title">Africa Business Evolution Conference</div>
          <div class="cal-event-desc">A maior conferência de desenvolvimento empresarial de África. Conectar. Aprender. Escalar.</div>
          <div class="cal-event-meta">
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg> Centro de Conferências, Maputo</div>
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg> 09:00 – 18:00</div>
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75"/></svg> Capacidade: 500 lugares</div>
          </div>
          <button class="btn-primary" style="width:100%;justify-content:center;" onclick="openModal('Africa Business Evolution Conference', '18 Dez 2024')">Aderir ao Evento</button>
        </div>
      </div>

      <div class="cal-event">
        <div class="cal-event-header">
          <div class="cal-date-badge"><div class="day">15</div><div class="month">Nov</div></div>
          <span class="cal-status closed">Encerrado</span>
        </div>
        <div class="cal-event-body">
          <div class="cal-event-title">Protagonistas do Desenvolvimento Africano</div>
          <div class="cal-event-desc">Capacitando líderes que moldam o futuro de África. Um encontro de visões e estratégias.</div>
          <div class="cal-event-meta">
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg> Hotel Polana, Maputo</div>
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg> 08:30 – 17:00</div>
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75"/></svg> Capacidade: 300 lugares</div>
          </div>
          <button class="btn-sm" style="width:100%;justify-content:center;" disabled>Inscrições Encerradas</button>
        </div>
      </div>

      <div class="cal-event">
        <div class="cal-event-header">
          <div class="cal-date-badge"><div class="day">25</div><div class="month">Nov</div></div>
          <span class="cal-status closed">Encerrado</span>
        </div>
        <div class="cal-event-body">
          <div class="cal-event-title">Cimeira de Tecnologia e Inovação</div>
          <div class="cal-event-desc">Impulsionando a transformação digital no continente africano com foco em soluções práticas.</div>
          <div class="cal-event-meta">
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg> Radisson Blu, Maputo</div>
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg> 09:00 – 16:00</div>
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75"/></svg> Capacidade: 200 lugares</div>
          </div>
          <button class="btn-sm" style="width:100%;justify-content:center;" disabled>Inscrições Encerradas</button>
        </div>
      </div>

      <div class="cal-event">
        <div class="cal-event-header">
          <div class="cal-date-badge"><div class="day">22</div><div class="month">Jan</div></div>
          <span class="cal-status coming">Em Breve</span>
        </div>
        <div class="cal-event-body">
          <div class="cal-event-title">BUSINESS EXPO 2025 – Maputo</div>
          <div class="cal-event-desc">A maior exposição empresarial de Moçambique. Três dias de negócios, networking e oportunidades.</div>
          <div class="cal-event-meta">
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg> Pavilhão de Exposições, Maputo</div>
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg> 22–24 Jan 2025</div>
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75"/></svg> Capacidade: 2.000 visitantes</div>
          </div>
          <button class="btn-primary" style="width:100%;justify-content:center;" onclick="openModal('BUSINESS EXPO 2025 – Maputo', '22–24 Jan 2025')">Pré-inscrição</button>
        </div>
      </div>

      <div class="cal-event">
        <div class="cal-event-header">
          <div class="cal-date-badge"><div class="day">14</div><div class="month">Mar</div></div>
          <span class="cal-status coming">Em Breve</span>
        </div>
        <div class="cal-event-body">
          <div class="cal-event-title">Mastermind Summit — Liderança & Estratégia</div>
          <div class="cal-event-desc">Um retiro intensivo para líderes e empreendedores que querem elevar o seu nível de performance.</div>
          <div class="cal-event-meta">
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg> Local a confirmar</div>
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg> 14–15 Mar 2025</div>
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75"/></svg> Vagas limitadas: 80 participantes</div>
          </div>
          <button class="btn-primary" style="width:100%;justify-content:center;" onclick="openModal('Mastermind Summit — Liderança & Estratégia', '14–15 Mar 2025')">Pré-inscrição</button>
        </div>
      </div>

      <div class="cal-event">
        <div class="cal-event-header">
          <div class="cal-date-badge"><div class="day">10</div><div class="month">Mai</div></div>
          <span class="cal-status coming">Em Breve</span>
        </div>
        <div class="cal-event-body">
          <div class="cal-event-title">Network Club — Encontro de Investidores</div>
          <div class="cal-event-desc">Conectando empreendedores com investidores estratégicos para criar parcerias de impacto real.</div>
          <div class="cal-event-meta">
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg> Maputo, Moçambique</div>
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg> 10 Mai 2025</div>
            <div class="cal-meta-item"><svg viewBox="0 0 24 24" fill="none"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75"/></svg> Vagas: 150 participantes</div>
          </div>
          <button class="btn-primary" style="width:100%;justify-content:center;" onclick="openModal('Network Club — Encontro de Investidores', '10 Mai 2025')">Pré-inscrição</button>
        </div>
      </div>

    </div>
  </div>

  <footer style="background:var(--black);color:white;padding:32px 0;text-align:center;">
    <p style="color:rgba(255,255,255,.4);font-size:12px;">© 2024 BUSINESS TOUCH HOLDING. Todos os direitos reservados.</p>
  </footer>
</div>


<!-- ═══════════ SOBRE PAGE ═══════════ -->
<div class="page" id="page-sobre">
  <div class="topbar"><div class="topbar-inner"><div><a href="tel:+258847059786">+258 847 059 786</a><a href="mailto:networking@businesstouch.co.mz">networking@businesstouch.co.mz</a></div><div class="topbar-right"><span>📍 Maputo, Moçambique</span></div></div></div>
  <nav><div class="nav-inner"><div class="logo" onclick="showPage('home')"><div class="logo-icon">BT<br>H</div><div class="logo-text">BUSINESS TOUCH<span>HOLDING</span></div></div><ul class="nav-links"><li><button onclick="showPage('sobre')" style="color:var(--red);font-weight:700;">Holding</button></li><li><button onclick="showPage('empresas')">Empresas</button></li><li><button onclick="showPage('eventos')">Eventos</button></li><li><button onclick="showPage('contacto')">Contacto</button></li><li><button class="btn-nav" onclick="showPage('contacto')">Entrar no Ecossistema</button></li></ul></div></nav>

  <div class="page-hero">
    <div class="page-hero-inner">
      <button class="page-back" onclick="showPage('home')"><svg viewBox="0 0 24 24" fill="none"><path d="M19 12H5M12 19l-7-7 7-7"/></svg> Voltar ao início</button>
      <div class="section-label">A Nossa História</div>
      <h1>Sobre a Business Touch Holding</h1>
      <p>Uma holding estratégica nascida em Moçambique com uma visão para todo o continente africano.</p>
    </div>
  </div>

  <div class="sobre-content">
    <div class="sobre-intro">
      <div>
        <h2>Construindo o ecossistema empresarial mais poderoso de África</h2>
        <p>Fundada em 2015 por Jorge Duarte Bruno, a BUSINESS TOUCH HOLDING nasceu com uma visão clara: criar o ecossistema empresarial mais integrado e relevante de África.</p>
        <p>Ao longo de quase uma década, desenvolvemos um conjunto único de empresas, plataformas e iniciativas que funcionam de forma complementar — da formação ao investimento, do networking aos eventos — tudo com um único propósito: acelerar o desenvolvimento económico de África.</p>
        <p>Com mais de 5.000 profissionais formados, +25 eventos realizados e +50 parcerias estratégicas, a Business Touch Holding é hoje uma referência no ecossistema empresarial moçambicano e africano.</p>
        <button class="btn-primary" onclick="showPage('contacto')" style="margin-top:8px;">Fazer parte do ecossistema →</button>
      </div>
      <div class="sobre-visual">
        <svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><path d="M2 12h20M12 2a15.3 15.3 0 010 20M12 2a15.3 15.3 0 000 20"/></svg>
      </div>
    </div>

    <div class="sobre-valores">
      <div class="section-label">Os Nossos Valores</div>
      <h2>O que nos guia</h2>
      <div class="valores-grid">
        <div class="valor-card">
          <div class="valor-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg></div>
          <h4>Excelência</h4>
          <p>Comprometemo-nos com os mais altos padrões em tudo o que fazemos, desde a formação até ao investimento.</p>
        </div>
        <div class="valor-card">
          <div class="valor-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75"/></svg></div>
          <h4>Comunidade</h4>
          <p>Acreditamos que o crescimento individual potencia o crescimento colectivo. Construímos pontes entre pessoas e oportunidades.</p>
        </div>
        <div class="valor-card">
          <div class="valor-icon"><svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="10"/><path d="M2 12h20M12 2a15.3 15.3 0 010 20M12 2a15.3 15.3 0 000 20"/></svg></div>
          <h4>Impacto em África</h4>
          <p>Toda a nossa acção é orientada para criar impacto real e sustentável no desenvolvimento económico do continente africano.</p>
        </div>
        <div class="valor-card">
          <div class="valor-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M13 2L3 14h9l-1 8 10-12h-9l1-8z"/></svg></div>
          <h4>Inovação</h4>
          <p>Desafiamos constantemente o status quo, trazendo novas abordagens e soluções para os desafios do empreendedorismo africano.</p>
        </div>
        <div class="valor-card">
          <div class="valor-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M20.84 4.61a5.5 5.5 0 00-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 00-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 000-7.78z"/></svg></div>
          <h4>Integridade</h4>
          <p>Agimos com transparência, honestidade e responsabilidade em todas as nossas relações com parceiros, clientes e colaboradores.</p>
        </div>
        <div class="valor-card">
          <div class="valor-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M12 2v20M17 5H9.5a3.5 3.5 0 000 7h5a3.5 3.5 0 010 7H6"/></svg></div>
          <h4>Crescimento</h4>
          <p>Estamos comprometidos com o crescimento contínuo — das pessoas, das empresas e do ecossistema como um todo.</p>
        </div>
      </div>
    </div>

    <div class="sobre-timeline">
      <div class="section-label">A Nossa Jornada</div>
      <h2>Uma história de crescimento</h2>
      <div class="timeline">
        <div class="timeline-item">
          <div class="timeline-year">2015</div>
          <div class="timeline-title">Fundação da Business Touch Holding</div>
          <div class="timeline-desc">Jorge Duarte Bruno funda a Business Touch Holding em Maputo, Moçambique, com a visão de criar o maior ecossistema empresarial de África.</div>
        </div>
        <div class="timeline-item">
          <div class="timeline-year">2016</div>
          <div class="timeline-title">Lançamento da SCHOOL OF Mastermind Academy</div>
          <div class="timeline-desc">Abertura da primeira escola de formação de líderes e empreendedores, com programas de alta performance e mentoria.</div>
        </div>
        <div class="timeline-item">
          <div class="timeline-year">2018</div>
          <div class="timeline-title">Primeiro BUSINESS EXPO</div>
          <div class="timeline-desc">Realização do primeiro Business Expo em Maputo, conectando centenas de empreendedores, investidores e empresas.</div>
        </div>
        <div class="timeline-item">
          <div class="timeline-year">2019</div>
          <div class="timeline-title">Criação do Network Club & Mastermind CLUB</div>
          <div class="timeline-desc">Lançamento das plataformas de networking que conectam líderes e visionários para crescimento e parcerias estratégicas.</div>
        </div>
        <div class="timeline-item">
          <div class="timeline-year">2021</div>
          <div class="timeline-title">Expansão: Global BUSINESS Network Agency e Investment</div>
          <div class="timeline-desc">Criação de duas novas empresas para apoiar a expansão de negócios e conectar capital a oportunidades de investimento.</div>
        </div>
        <div class="timeline-item">
          <div class="timeline-year">2023</div>
          <div class="timeline-title">Lançamento da XAVAQ</div>
          <div class="timeline-desc">Plataforma de comércio intra-africano focada na integração de mercados e facilitação do comércio entre países africanos.</div>
        </div>
        <div class="timeline-item">
          <div class="timeline-year">2026</div>
          <div class="timeline-title">+5.000 formados e +50 parcerias estratégicas</div>
          <div class="timeline-desc">A holding consolida-se como referência do ecossistema empresarial africano com presença crescente em vários países do continente.</div>
        </div>
      </div>
    </div>

    <div class="sobre-equipa">
      <div class="section-label">A Nossa Liderança</div>
      <h2>Quem lidera o ecossistema</h2>
      <div class="equipa-grid">
        <div class="equipa-card">
          <div class="equipa-avatar"><svg viewBox="0 0 24 24" fill="none"><path d="M20 21v-2a4 4 0 00-4-4H8a4 4 0 00-4 4v2"/><circle cx="12" cy="7" r="4"/></svg></div>
          <div class="equipa-name">Jorge Duarte Bruno</div>
          <div class="equipa-role">Founder & Chief Vision Officer</div>
          <div class="equipa-bio">Líder visionário comprometido com a construção do maior ecossistema empresarial de África, promovendo crescimento económico, inovação e desenvolvimento sustentável.</div>
        </div>
        <div class="equipa-card">
          <div class="equipa-avatar"><svg viewBox="0 0 24 24" fill="none"><path d="M20 21v-2a4 4 0 00-4-4H8a4 4 0 00-4 4v2"/><circle cx="12" cy="7" r="4"/></svg></div>
          <div class="equipa-name">Equipa de Liderança</div>
          <div class="equipa-role">Direcção Executiva</div>
          <div class="equipa-bio">Uma equipa multidisciplinar dedicada à execução da visão estratégica da holding e ao crescimento de cada uma das suas empresas e plataformas.</div>
        </div>
        <div class="equipa-card">
          <div class="equipa-avatar"><svg viewBox="0 0 24 24" fill="none"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75"/></svg></div>
          <div class="equipa-name">Conselho Consultivo</div>
          <div class="equipa-role">Advisors & Parceiros Estratégicos</div>
          <div class="equipa-bio">Rede de mentores, especialistas e parceiros estratégicos que orientam e apoiam o crescimento do ecossistema Business Touch.</div>
        </div>
      </div>
    </div>
  </div>

  <footer style="background:var(--black);color:white;padding:32px 0;text-align:center;">
    <p style="color:rgba(255,255,255,.4);font-size:12px;">© 2024 BUSINESS TOUCH HOLDING. Todos os direitos reservados.</p>
  </footer>
</div>


<!-- ═══════════ CONTACTO PAGE ═══════════ -->
<div class="page" id="page-contacto">
  <div class="topbar"><div class="topbar-inner"><div><a href="tel:+258847059786">+258 847 059 786</a><a href="mailto:networking@businesstouch.co.mz">networking@businesstouch.co.mz</a></div><div class="topbar-right"><span>📍 Maputo, Moçambique</span></div></div></div>
  <nav><div class="nav-inner"><div class="logo" onclick="showPage('home')"><div class="logo-icon">BT<br>H</div><div class="logo-text">BUSINESS TOUCH<span>HOLDING</span></div></div><ul class="nav-links"><li><button onclick="showPage('sobre')">Holding</button></li><li><button onclick="showPage('empresas')">Empresas</button></li><li><button onclick="showPage('eventos')">Eventos</button></li><li><button onclick="showPage('contacto')" style="color:var(--red);font-weight:700;">Contacto</button></li><li><button class="btn-nav" onclick="showPage('contacto')">Entrar no Ecossistema</button></li></ul></div></nav>

  <div class="page-hero">
    <div class="page-hero-inner">
      <button class="page-back" onclick="showPage('home')"><svg viewBox="0 0 24 24" fill="none"><path d="M19 12H5M12 19l-7-7 7-7"/></svg> Voltar ao início</button>
      <div class="section-label">Fale Connosco</div>
      <h1>Estamos prontos para criar<br>oportunidades juntos.</h1>
      <p>Preencha o formulário ou contacte-nos directamente. Responderemos em 24 horas.</p>
    </div>
  </div>

  <div class="contacto-grid">
    <div class="contacto-form">
      <h2>Envie-nos uma mensagem</h2>
      <p>Preencha os campos abaixo e entraremos em contacto brevemente.</p>
      <form action="https://formspree.io/f/networking@businesstouch.co.mz" method="POST" onsubmit="handleContactForm(event, this)">
        <input type="hidden" name="_replyto" value="networking@businesstouch.co.mz" />
        <input type="hidden" name="_subject" value="Novo contacto – Business Touch Holding" />
        <div class="form-row-2">
          <div class="form-group">
            <label>Nome completo *</label>
            <input type="text" name="nome" placeholder="O seu nome" required />
          </div>
          <div class="form-group">
            <label>Email *</label>
            <input type="email" name="email" placeholder="O seu email" required />
          </div>
        </div>
        <div class="form-row-2">
          <div class="form-group">
            <label>Telefone</label>
            <input type="tel" name="telefone" placeholder="+258 ..." />
          </div>
          <div class="form-group">
            <label>Área de interesse</label>
            <select name="area">
              <option value="">Seleccione...</option>
              <option>Formação & Academia</option>
              <option>Networking & Parcerias</option>
              <option>Investimento</option>
              <option>Eventos</option>
              <option>XAVAQ / Comércio</option>
              <option>Outro</option>
            </select>
          </div>
        </div>
        <div class="form-group">
          <label>Assunto *</label>
          <input type="text" name="assunto" placeholder="Como podemos ajudar?" required />
        </div>
        <div class="form-group">
          <label>Mensagem *</label>
          <textarea name="mensagem" placeholder="Descreva o seu pedido ou oportunidade..." required></textarea>
        </div>
        <button type="submit" class="btn-primary">Enviar Mensagem →</button>
      </form>
    </div>

    <div class="contacto-info">
      <h3>Informações de Contacto</h3>

      <div class="ci-group">
        <h4>Geral</h4>
        <div class="ci-item">
          <div class="ci-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07A19.5 19.5 0 013.07 9.81a19.79 19.79 0 01-3.07-8.63A2 2 0 012 0h3a2 2 0 012 1.72c.127.96.361 1.903.7 2.81a2 2 0 01-.45 2.11L6.91 7.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0121 14h.92"/></svg></div>
          <div class="ci-detail">
            <strong>Telefone</strong>
            <a href="tel:+258847059786">+258 847 059 786</a>
            <a href="tel:+258878059786">+258 878 059 786</a>
          </div>
        </div>
        <div class="ci-item">
          <div class="ci-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg></div>
          <div class="ci-detail">
            <strong>Localização</strong>
            <span>Maputo, Moçambique</span>
          </div>
        </div>
      </div>

      <div class="ci-group">
        <h4>Emails por Departamento</h4>
        <div class="ci-item">
          <div class="ci-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75"/></svg></div>
          <div class="ci-detail">
            <strong>Networking & Parcerias</strong>
            <a href="mailto:networking@businesstouch.co.mz">networking@businesstouch.co.mz</a>
          </div>
        </div>
        <div class="ci-item">
          <div class="ci-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M22 10v6M2 10l10-5 10 5-10 5z"/><path d="M6 12v5c3 3 9 3 12 0v-5"/></svg></div>
          <div class="ci-detail">
            <strong>Formação & Academia</strong>
            <a href="mailto:education@businesstouch.co.mz">education@businesstouch.co.mz</a>
          </div>
        </div>
        <div class="ci-item">
          <div class="ci-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M12 2v20M17 5H9.5a3.5 3.5 0 000 7h5a3.5 3.5 0 010 7H6"/></svg></div>
          <div class="ci-detail">
            <strong>Investimento</strong>
            <a href="mailto:investment@businesstouch.co.mz">investment@businesstouch.co.mz</a>
          </div>
        </div>
        <div class="ci-item">
          <div class="ci-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M21 16V8a2 2 0 00-1-1.73l-7-4a2 2 0 00-2 0l-7 4A2 2 0 003 8v8a2 2 0 001 1.73l7 4a2 2 0 002 0l7-4A2 2 0 0021 16z"/></svg></div>
          <div class="ci-detail">
            <strong>Plataforma XAVAQ</strong>
            <a href="mailto:xavaq@businesstouch.co.mz">xavaq@businesstouch.co.mz</a>
          </div>
        </div>
      </div>

      <div class="map-placeholder">
        <svg viewBox="0 0 24 24" fill="none"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg>
        <p>Maputo, Moçambique</p>
      </div>
    </div>
  </div>

  <footer style="background:var(--black);color:white;padding:32px 0;text-align:center;">
    <p style="color:rgba(255,255,255,.4);font-size:12px;">© 2024 BUSINESS TOUCH HOLDING. Todos os direitos reservados.</p>
  </footer>
</div>


<!-- ═══════════ MODAL ADERIR ═══════════ -->
<div class="modal-overlay" id="modalOverlay" onclick="closeModalOnBg(event)">
  <div class="modal">
    <div class="modal-header">
      <button class="modal-close" onclick="closeModal()"><svg viewBox="0 0 24 24" fill="none"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg></button>
      <div style="font-size:10px;font-weight:700;letter-spacing:2px;text-transform:uppercase;color:rgba(208,2,27,.7);margin-bottom:8px;">Inscrição no Evento</div>
      <h3 id="modal-event-title">Nome do Evento</h3>
      <p id="modal-event-date">Data do Evento</p>
    </div>
    <div class="modal-body">
      <form action="https://formspree.io/f/networking@businesstouch.co.mz" method="POST" onsubmit="handleModalForm(event, this)">
        <input type="hidden" name="_subject" id="modal-subject" value="Inscrição em evento" />
        <input type="hidden" name="_replyto" value="networking@businesstouch.co.mz" />
        <input type="hidden" name="evento" id="modal-evento-hidden" />
        <div class="form-group">
          <label>Nome completo *</label>
          <input type="text" name="nome" placeholder="O seu nome completo" required />
        </div>
        <div class="form-group">
          <label>Email *</label>
          <input type="email" name="email" placeholder="O seu email" required />
        </div>
        <div class="form-group">
          <label>Telefone</label>
          <input type="tel" name="telefone" placeholder="+258 ..." />
        </div>
        <div class="form-group">
          <label>Empresa / Organização</label>
          <input type="text" name="empresa" placeholder="Nome da sua empresa (opcional)" />
        </div>
        <button type="submit" class="btn-primary" style="width:100%;justify-content:center;margin-top:4px;">Confirmar Inscrição →</button>
      </form>
    </div>
  </div>
</div>

<!-- SUCCESS TOAST -->
<div id="toast" style="display:none;position:fixed;bottom:32px;right:32px;background:var(--black);color:white;padding:16px 24px;border-radius:10px;font-size:14px;font-weight:600;z-index:9999;box-shadow:0 8px 32px rgba(0,0,0,.3);border-left:4px solid var(--red);">
  ✓ Mensagem enviada com sucesso!
</div>

<script>
  // ── PAGE NAVIGATION ──
  function showPage(name) {
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    const el = document.getElementById('page-' + name);
    if (el) { el.classList.add('active'); window.scrollTo(0, 0); }
  }

  // ── NAV TOGGLE ──
  function toggleMenu() {
    document.getElementById('navLinks').classList.toggle('open');
  }

  // ── MODAL ──
  function openModal(eventName, eventDate) {
    document.getElementById('modal-event-title').textContent = eventName;
    document.getElementById('modal-event-date').textContent = eventDate;
    document.getElementById('modal-subject').value = 'Inscrição: ' + eventName;
    document.getElementById('modal-evento-hidden').value = eventName;
    document.getElementById('modalOverlay').classList.add('open');
    document.body.style.overflow = 'hidden';
  }
  function closeModal() {
    document.getElementById('modalOverlay').classList.remove('open');
    document.body.style.overflow = '';
  }
  function closeModalOnBg(e) {
    if (e.target === document.getElementById('modalOverlay')) closeModal();
  }

  // ── FORMS → EMAIL via Formspree ──
  async function handleContactForm(e, form) {
    e.preventDefault();
    const btn = form.querySelector('button[type=submit]');
    btn.textContent = 'A enviar...';
    try {
      const res = await fetch('https://formspree.io/f/xbjnonre', {
        method: 'POST',
        headers: { 'Accept': 'application/json' },
        body: new FormData(form)
      });
      if (res.ok) { form.reset(); showToast('Mensagem enviada! Responderemos em 24h.'); }
      else { showToast('Erro ao enviar. Tente: networking@businesstouch.co.mz'); }
    } catch { showToast('Erro. Contacte-nos em: networking@businesstouch.co.mz'); }
    btn.textContent = 'Enviar Mensagem →';
  }

  async function handleModalForm(e, form) {
    e.preventDefault();
    const btn = form.querySelector('button[type=submit]');
    btn.textContent = 'A enviar...';
    try {
      const res = await fetch('https://formspree.io/f/xbjnonre', {
        method: 'POST',
        headers: { 'Accept': 'application/json' },
        body: new FormData(form)
      });
      if (res.ok) { form.reset(); closeModal(); showToast('Inscrição confirmada! Entraremos em contacto.'); }
      else { showToast('Erro ao enviar. Tente: networking@businesstouch.co.mz'); }
    } catch { showToast('Erro. Contacte-nos em: networking@businesstouch.co.mz'); }
    btn.textContent = 'Confirmar Inscrição →';
  }

  async function handleSubscribe(e, form) {
    e.preventDefault();
    const btn = form.querySelector('button[type=submit]');
    btn.textContent = 'A subscrever...';
    try {
      const res = await fetch('https://formspree.io/f/xbjnonre', {
        method: 'POST',
        headers: { 'Accept': 'application/json' },
        body: new FormData(form)
      });
      if (res.ok) { form.reset(); showToast('Subscrição confirmada! Bem-vindo ao ecossistema.'); }
      else { showToast('Erro ao subscrever. Tente novamente.'); }
    } catch { showToast('Erro. Tente novamente mais tarde.'); }
    btn.textContent = 'Subscrever';
  }

  function handleNewsletterFooter(e) {
    e.preventDefault();
    const email = e.target.querySelector('input[type=email]').value;
    if (!email) return;
    fetch('https://formspree.io/f/xbjnonre', {
      method: 'POST',
      headers: { 'Accept': 'application/json', 'Content-Type': 'application/json' },
      body: JSON.stringify({ email, _subject: 'Newsletter footer subscription', _replyto: 'networking@businesstouch.co.mz' })
    }).then(() => { e.target.reset(); showToast('Subscrito com sucesso!'); });
  }

  function showToast(msg) {
    const t = document.getElementById('toast');
    t.textContent = '✓ ' + msg;
    t.style.display = 'block';
    setTimeout(() => { t.style.display = 'none'; }, 4000);
  }
</script>
</body>
</html>
