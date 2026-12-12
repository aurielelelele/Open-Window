
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Нээлттэй Цонх | Эрүүл мэндийн мэдээллийн платформ</title>
<meta name="description" content="Нээлттэй Цонх - эрүүл мэндийн мэдээлэл, ашиглах заавар, жижиг судалгаа.">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 240 240'%3E%3Crect width='240' height='240' rx='48' fill='%23000'/%3E%3Cg fill='none' stroke='%23e6e6e6' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M74 56L35 72V176L74 186M166 56L205 72V176L166 186' stroke-width='11.5'/%3E%3Cpath d='M120 48V192M74 114H166' stroke-width='11'/%3E%3Crect x='74' y='48' width='92' height='144' rx='10' stroke-width='12'/%3E%3C/g%3E%3C/svg%3E">
<style>
  :root {
    --bg: #fbfbfd;
    --surface: #ffffff;
    --alt: #f5f5f7;
    --text: #1d1d1f;
    --muted: #6e6e73;
    --accent: #0071e3;
    --accent-2: #30b0c7;
    --border: rgba(0,0,0,.08);
    --shadow: 0 10px 40px rgba(0,0,0,.08);
  }
  @media all {
    :root {
      color-scheme: dark;
      --bg: #000000;
      --surface: #1c1c1e;
      --alt: #111113;
      --text: #f5f5f7;
      --muted: #a1a1a6;
      --accent: #2997ff;
      --accent-2: #64d2ff;
      --border: rgba(255,255,255,.12);
      --shadow: 0 10px 40px rgba(0,0,0,.5);
    }
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    background: var(--bg); color: var(--text);
    line-height: 1.55; -webkit-font-smoothing: antialiased;
  }
  a { color: var(--accent); text-decoration: none; }
  .wrap { max-width: 980px; margin: 0 auto; padding: 0 22px; }
  section { padding: 96px 0; }
  .alt { background: var(--alt); }
  .eyebrow { color: var(--accent); font-weight: 600; font-size: .95rem; margin-bottom: 8px; }
  h2 { font-size: clamp(1.9rem, 5vw, 3rem); letter-spacing: -.02em; line-height: 1.1; margin-bottom: 14px; }
  .lead { color: var(--muted); font-size: clamp(1.05rem, 2.4vw, 1.3rem); max-width: 640px; }
  .center { text-align: center; }
  .center .lead { margin: 0 auto; }

  /* Nav */
  header {
    position: sticky; top: 0; z-index: 50;
    background: color-mix(in srgb, var(--bg) 72%, transparent);
    -webkit-backdrop-filter: saturate(180%) blur(20px); backdrop-filter: saturate(180%) blur(20px);
    border-bottom: 1px solid var(--border);
  }
  nav { height: 52px; display: flex; align-items: center; justify-content: space-between; }
  .brand { font-weight: 600; color: var(--text); letter-spacing: -.01em; }
  .links { display: flex; gap: 22px; }
  .links a { color: var(--muted); font-size: .85rem; transition: color .2s; }
  .links a:hover { color: var(--text); }
  #menu { display: none; background: none; border: 0; color: var(--text); font-size: 1.3rem; cursor: pointer; }

  /* Hero */
  .hero { padding: 120px 0 90px; text-align: center; }
  .hero h1 {
    font-size: clamp(2.8rem, 9vw, 5.5rem); letter-spacing: -.035em; line-height: 1.03; font-weight: 700;
    background: linear-gradient(135deg, var(--text) 30%, var(--accent) 100%);
    -webkit-background-clip: text; background-clip: text; color: transparent;
    margin-bottom: 18px;
  }
  .hero .lead { margin: 0 auto 30px; }
  .pill {
    display: inline-block; padding: 12px 26px; border-radius: 980px; font-size: 1.02rem;
    background: var(--accent); color: #fff; transition: transform .2s, filter .2s;
  }
  .pill:hover { transform: scale(1.03); filter: brightness(1.08); }
  .pill.ghost { background: transparent; color: var(--accent); margin-left: 8px; }
  .orb {
    width: 15rem; height: 15rem; margin: 3.5rem auto 0; border-radius: 50%;
    background: radial-gradient(circle at 30% 30%, #fff, var(--accent-2) 35%, var(--accent) 80%);
    box-shadow: 0 30px 80px color-mix(in srgb, var(--accent) 40%, transparent);
    animation: float 6s ease-in-out infinite;
  }
  @keyframes float { 50% { transform: translateY(-14px); } }

  /* Cards */
  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(16.25rem, 1fr)); gap: 18px; margin-top: 44px; }
  .card {
    background: var(--surface); border-radius: 24px; padding: 30px; box-shadow: var(--shadow);
    transition: transform .3s; border: 1px solid var(--border);
  }
  .card:hover { transform: translateY(-4px); }
  .card .ico { font-size: 2rem; margin-bottom: 14px; }
  .card h3 { font-size: 1.25rem; letter-spacing: -.01em; margin-bottom: 6px; }
  .card p { color: var(--muted); font-size: .98rem; }
  .card .more { display: inline-block; margin-top: 14px; font-weight: 500; }
  .card .more::after { content: " ›"; }

  /* Steps */
  .steps { counter-reset: s; display: grid; gap: 14px; margin-top: 44px; max-width: 720px; margin-left: auto; margin-right: auto; }
  .step {
    counter-increment: s; background: var(--surface); border-radius: 20px; padding: 22px 24px 22px 76px;
    position: relative; border: 1px solid var(--border);
  }
  .step::before {
    content: counter(s); position: absolute; left: 22px; top: 50%; transform: translateY(-50%);
    width: 36px; height: 36px; border-radius: 50%; background: var(--accent); color: #fff;
    display: grid; place-items: center; font-weight: 600;
  }
  .step h3 { font-size: 1.05rem; margin-bottom: 2px; }
  .step p { color: var(--muted); font-size: .95rem; }

  /* Video */
  .video {
    margin: 44px auto 0; max-width: 820px; aspect-ratio: 16/9; border-radius: 28px; overflow: hidden;
    box-shadow: var(--shadow); background: #000; position: relative;
  }
  .video iframe { width: 100%; height: 100%; border: 0; display: block; }
  .video .ph {
    position: absolute; inset: 0; display: grid; place-items: center; text-align: center; color: #fff; padding: 24px;
    background: linear-gradient(135deg, #1d1d1f, #0071e3);
  }
  .video .ph b { display: block; font-size: 3rem; margin-bottom: 8px; }
  .video .ph code { background: rgba(255,255,255,.18); padding: 2px 8px; border-radius: 6px; }

  /* Survey */
  .survey { max-width: 640px; margin: 44px auto 0; background: var(--surface); border-radius: 28px; padding: 34px; box-shadow: var(--shadow); border: 1px solid var(--border); }
  fieldset { border: 0; margin-bottom: 26px; }
  legend { font-weight: 600; margin-bottom: 10px; font-size: 1.05rem; }
  .opts { display: flex; flex-wrap: wrap; gap: 8px; }
  .opts label { cursor: pointer; }
  .opts input { position: absolute; opacity: 0; pointer-events: none; }
  .opts span {
    display: inline-block; padding: 9px 18px; border-radius: 980px; background: var(--alt);
    border: 1px solid var(--border); font-size: .94rem; transition: all .2s;
  }
  .opts input:checked + span { background: var(--accent); color: #fff; border-color: var(--accent); }
  .opts input:focus-visible + span { outline: 2px solid var(--accent); outline-offset: 2px; }
  button.pill { border: 0; cursor: pointer; font: inherit; font-size: 1.02rem; }
  .result { margin-top: 30px; display: none; }
  .result.show { display: block; }
  .result h3 { margin-bottom: 14px; }
  .bar { margin-bottom: 14px; }
  .bar .row { display: flex; justify-content: space-between; font-size: .9rem; color: var(--muted); margin-bottom: 4px; }
  .track { height: 10px; border-radius: 99px; background: var(--alt); overflow: hidden; }
  .fill { height: 100%; width: 0; border-radius: 99px; background: linear-gradient(90deg, var(--accent-2), var(--accent)); transition: width .8s cubic-bezier(.2,.8,.2,1); }
  .note { color: var(--muted); font-size: .85rem; margin-top: 12px; }
  .tip { background: var(--alt); border-radius: 16px; padding: 14px 16px; margin-top: 14px; font-size: .95rem; }

  /* Emergency */
  .emergency {
    background: linear-gradient(135deg, #ff453a, #ff9f0a); color: #fff; border-radius: 28px;
    padding: 36px; display: flex; flex-wrap: wrap; gap: 20px; align-items: center; justify-content: space-between;
  }
  .emergency h3 { font-size: 1.6rem; letter-spacing: -.02em; }
  .emergency p { opacity: .92; }
  .emergency a.call { background: #fff; color: #d70015; padding: 14px 30px; border-radius: 980px; font-weight: 700; font-size: 1.3rem; }

  footer { padding: 36px 0; text-align: center; color: var(--muted); font-size: .82rem; border-top: 1px solid var(--border); }
  footer p { max-width: 640px; margin: 0 auto 6px; }

  .reveal { opacity: 0; transform: translateY(28px); transition: opacity .8s, transform .8s cubic-bezier(.2,.8,.2,1); }
  .reveal.show { opacity: 1; transform: none; }
  @media (prefers-reduced-motion: reduce) { .reveal { opacity: 1; transform: none; transition: none; } .orb { animation: none; } }

  /* ===== Нээлттэй Цонх лого ===== */
  .open-window-btn { display: inline-flex; align-items: center; justify-content: center; background: transparent; border: none; padding: 0; cursor: pointer; color: var(--text); }
  .open-window-svg { overflow: visible; transition: transform 0.5s cubic-bezier(0.22, 1, 0.36, 1); }
  .open-window-svg .shutter-left { transform-box: view-box; transform-origin: 74px 120px; transition: transform 0.6s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.4s ease; }
  .open-window-svg .shutter-right { transform-box: view-box; transform-origin: 166px 120px; transition: transform 0.6s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.4s ease; }
  .open-window-svg .window-glow { opacity: 0.35; transform-origin: 120px 120px; transform: scale(0.92); transition: opacity 0.55s ease, transform 0.55s ease; }
  .open-window-btn:not(.is-open) .shutter-left { transform: perspective(420px) rotateY(76deg) scaleX(0.35); opacity: 0.85; }
  .open-window-btn:not(.is-open) .shutter-right { transform: perspective(420px) rotateY(-76deg) scaleX(0.35); opacity: 0.85; }
  .open-window-btn:not(.is-open) .window-glow { opacity: 0; transform: scale(0.85); }
  .open-window-btn.is-open .shutter-left { transform: perspective(420px) rotateY(-28deg) translateX(-2px); }
  .open-window-btn.is-open .shutter-right { transform: perspective(420px) rotateY(28deg) translateX(2px); }
  .open-window-btn.is-open .window-glow { opacity: 1; transform: scale(1.08); }
  .brand { display: flex; align-items: center; gap: 8px; }
  .brand { cursor: pointer; font-weight: 600; }
  .brand .open-window-svg { width: 34px; height: 34px; }
  .brand:hover .open-window-svg, .brand:focus-visible .open-window-svg { transform: scale(1.12); }
  .brand:hover .open-window-btn.is-open .shutter-left, .brand:focus-visible .open-window-btn.is-open .shutter-left { transform: perspective(420px) rotateY(-44deg) translateX(-5px); }
  .brand:hover .open-window-btn.is-open .shutter-right, .brand:focus-visible .open-window-btn.is-open .shutter-right { transform: perspective(420px) rotateY(44deg) translateX(5px); }
  .brand:hover .open-window-btn.is-open .window-glow, .brand:focus-visible .open-window-btn.is-open .window-glow { opacity: 1; transform: scale(1.3); }
  .brand:hover .open-window-btn:not(.is-open) .shutter-left { transform: perspective(420px) rotateY(58deg) scaleX(.55); }
  .brand:hover .open-window-btn:not(.is-open) .shutter-right { transform: perspective(420px) rotateY(-58deg) scaleX(.55); }
  .hero .open-window-btn { margin-top: 48px; }
  /* ===== Загвар: гэгээтэй / өнгө ялгах (харанхуй нь үндсэн) ===== */
  html[data-theme="light"] {
    color-scheme: light;
    --bg: #fbfbfd; --surface: #ffffff; --alt: #f5f5f7; --text: #1d1d1f; --muted: #5c5c61;
    --accent: #0066cc; --accent-2: #30b0c7; --border: rgba(0,0,0,.1); --shadow: 0 10px 40px rgba(0,0,0,.08);
  }
  /* Өнгө ялгах бэрхшээлтэй хүмүүст: Okabe–Ito палитр, өндөр контраст, өнгөнөөс гадна зураас/тэмдэг ашиглана */
  html[data-theme="cb"] {
    --accent: #56b4e9; --accent-2: #e69f00; --text: #ffffff; --muted: #d4d4d4;
    --alt: #0a0a0a; --surface: #151515; --border: rgba(255,255,255,.4);
  }
  html[data-theme="cb"] a:not(.pill):not(.call):not(.brand):not(.skip) { text-decoration: underline; text-underline-offset: 3px; }
  html[data-theme="cb"] .pill:not(.ghost), html[data-theme="cb"] .step::before,
  html[data-theme="cb"] .opts input:checked + span { color: #000; }
  html[data-theme="cb"] .emergency { background: #d55e00; }
  html[data-theme="cb"] .emergency a.call { color: #000; }
  html[data-theme="cb"] .fill { background: var(--accent); }
  html[data-theme="cb"] .track { border: 1px solid var(--border); }
  .opts input:checked + span::before { content: "✓ "; }

  /* ===== Хандалтын самбар ===== */
  .nav-tools { display: flex; align-items: center; gap: 6px; }
  #a11y-btn {
    width: 36px; height: 36px; border-radius: 50%; border: 1px solid var(--border); background: transparent;
    color: var(--text); font: inherit; font-weight: 600; font-size: .85rem; cursor: pointer; transition: background .2s;
  }
  #a11y-btn:hover, #a11y-btn[aria-expanded="true"] { background: var(--alt); }
  .a11y-panel {
    position: absolute; right: 22px; top: calc(100% + 8px); width: min(21rem, calc(100vw - 32px)); z-index: 70;
    background: var(--surface); border: 1px solid var(--border); border-radius: 22px; padding: 20px; box-shadow: var(--shadow);
  }
  .a11y-panel[hidden] { display: none; }
  .a11y-panel h3 { font-size: .8rem; text-transform: uppercase; letter-spacing: .06em; color: var(--muted); margin: 0 0 10px; font-weight: 600; }
  .seg { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; margin-bottom: 20px; }
  .seg button, .sizebar button {
    border: 1px solid var(--border); background: var(--alt); color: var(--text); border-radius: 12px; padding: 10px 6px;
    font: inherit; font-size: .85rem; cursor: pointer; transition: all .2s; line-height: 1.25;
  }
  .seg button span { display: block; font-size: 1.3rem; margin-bottom: 2px; }
  .seg button[aria-pressed="true"] { background: var(--accent); color: #fff; border-color: var(--accent); font-weight: 600; }
  html[data-theme="cb"] .seg button[aria-pressed="true"] { color: #000; }
  .seg button[aria-pressed="true"]::after { content: " ✓"; }
  .sizebar { display: grid; grid-template-columns: 1fr auto 1fr; gap: 8px; align-items: center; margin-bottom: 10px; }
  .sizebar output { min-width: 56px; text-align: center; font-weight: 600; }
  .sizebar button { font-size: 1rem; }
  .sizebar button:disabled { opacity: .4; cursor: not-allowed; }
  .a11y-panel .reset { width: 100%; background: none; border: 0; color: var(--accent); font: inherit; font-size: .9rem; cursor: pointer; padding: 6px; }
  .a11y-panel .tiny { color: var(--muted); font-size: .8rem; margin-bottom: 8px; }
  @media (min-width: 1024px) { #a11y-btn { width: 42px; height: 42px; font-size: .95rem; margin-left: 20px; } .a11y-panel { right: 40px; } }

  /* ===== Газрын зураг ===== */
  .map-wrap { display: grid; grid-template-columns: 1fr; gap: 1.25rem; margin-top: 2.75rem; }
  @media (min-width: 1024px) { .map-wrap { grid-template-columns: 22rem 1fr; } }
  .map-side { background: var(--surface); border: 1px solid var(--border); border-radius: 1.5rem; padding: 1.25rem; box-shadow: var(--shadow); display: flex; flex-direction: column; min-width: 0; }
  .map-form { display: flex; gap: .5rem; margin-bottom: .75rem; }
  .map-form input { flex: 1; min-width: 0; padding: .7rem .9rem; border-radius: .8rem; border: 1px solid var(--border); background: var(--alt); color: var(--text); font: inherit; }
  .map-form input:focus { outline: 2px solid var(--accent); border-color: transparent; }
  .map-form .pill { padding: .6rem 1.2rem; border: 0; cursor: pointer; font: inherit; }
  .map-form .pill:disabled { opacity: .55; cursor: wait; }
  .chips { display: flex; flex-wrap: wrap; gap: .4rem; margin-bottom: .75rem; }
  .chip { border: 1px solid var(--border); background: var(--alt); color: var(--text); border-radius: 99px; padding: .4rem .85rem; font: inherit; font-size: .85rem; cursor: pointer; transition: border-color .2s, background .2s; }
  .chip:hover { border-color: var(--accent); }
  .map-list { list-style: none; overflow: auto; max-height: 20rem; display: grid; gap: .4rem; margin-top: .5rem; padding-right: 2px; }
  .map-list button { width: 100%; text-align: left; border: 1px solid var(--border); background: var(--alt); color: var(--text); border-radius: .9rem; padding: .65rem .8rem; font: inherit; cursor: pointer; transition: border-color .2s; }
  .map-list button:hover { border-color: var(--accent); }
  .map-list strong { display: block; font-size: .95rem; }
  .map-list small { color: var(--muted); font-size: .8rem; display: block; margin-top: 2px; }
  #map-canvas { height: 32rem; border-radius: 1.5rem; overflow: hidden; border: 1px solid var(--border); box-shadow: var(--shadow); background: var(--alt); position: relative; z-index: 0; isolation: isolate; }
  .map-fallback { padding: 2rem; text-align: center; color: var(--muted); }
  .leaflet-popup-content { color: #1d1d1f; font-family: inherit; }
  .leaflet-popup-content a { color: #0066cc; }
  html:not([data-theme="light"]) .leaflet-tile-pane { filter: invert(1) hue-rotate(180deg) brightness(.9) contrast(.85) saturate(.8); }

  .vgrid { display: grid; grid-template-columns: repeat(auto-fit, minmax(18.75rem, 1fr)); gap: 24px; margin-top: 44px; }
  .vitem iframe, .vthumb { width: 100%; aspect-ratio: 16/9; border: 0; display: block; border-radius: 22px; box-shadow: var(--shadow); background: #000; }
  .vthumb { position: relative; padding: 0; overflow: hidden; cursor: pointer; transition: transform .3s; }
  .vthumb:hover { transform: scale(1.015); }
  .vthumb img { width: 100%; height: 100%; object-fit: cover; display: block; }
  .vthumb .play {
    position: absolute; inset: 0; margin: auto; width: 64px; height: 64px; border-radius: 50%;
    display: grid; place-items: center; color: #fff; font-size: 1.4rem; padding-left: 4px;
    background: rgba(0,0,0,.45); -webkit-backdrop-filter: blur(10px); backdrop-filter: blur(10px);
  }
  .vcap { display: flex; justify-content: space-between; align-items: center; padding: 10px 6px 0; font-weight: 500; }
  .vcap a { font-size: .9rem; }
  /* Үндсэн хэмжээ = дэлгэцийн масштаб × хэрэглэгчийн сонгосон (A− / A+) масштаб */
  html { font-size: calc(100% * var(--user-scale, 1) * var(--screen-scale, 1)); }
  @media (min-width: 1024px) { :root { --screen-scale: 1.125; } }
  @media (min-width: 1440px) { :root { --screen-scale: 1.25; } }
  @media (min-width: 1920px) { :root { --screen-scale: 1.375; } }
  html { scroll-padding-top: 70px; }
  .progress { position: fixed; top: 0; left: 0; height: 3px; width: 0; z-index: 100; background: linear-gradient(90deg, var(--accent-2), var(--accent)); }
  .skip { position: absolute; left: -999px; top: 8px; background: var(--accent); color: #fff; padding: 8px 14px; border-radius: 8px; z-index: 200; }
  .skip:focus { left: 8px; }
  a:focus-visible, button:focus-visible { outline: 3px solid color-mix(in srgb, var(--accent) 60%, transparent); outline-offset: 3px; border-radius: 8px; }
  .links a { position: relative; padding: 4px 0; }
  .links a::after { content: ""; position: absolute; left: 0; right: 0; bottom: -2px; height: 2px; border-radius: 2px; background: var(--accent); transform: scaleX(0); transition: transform .25s; }
  .links a:hover::after, .links a.active::after { transform: scaleX(1); }
  .links a.active { color: var(--text); }
  .totop {
    position: fixed; right: 24px; bottom: 24px; width: 46px; height: 46px; border-radius: 50%; z-index: 60;
    border: 1px solid var(--border); background: var(--surface); color: var(--text); box-shadow: var(--shadow);
    font-size: 1.2rem; cursor: pointer; opacity: 0; pointer-events: none; transition: opacity .25s, transform .2s;
  }
  .totop.show { opacity: 1; pointer-events: auto; }
  .totop:hover { transform: translateY(-2px); }
  kbd {
    display: inline-block; min-width: 26px; text-align: center; padding: 2px 8px; border-radius: 6px; font: inherit; font-size: .85rem;
    background: var(--alt); border: 1px solid var(--border); border-bottom-width: 2px; color: var(--text);
  }
  .hint { display: none; }
  .hint button { background: none; border: 0; color: var(--accent); font: inherit; cursor: pointer; }
  dialog { border: 0; border-radius: 24px; padding: 30px; background: var(--surface); color: var(--text); box-shadow: var(--shadow); max-width: 420px; width: calc(100% - 40px); margin: auto; }
  dialog::backdrop { background: rgba(0,0,0,.4); -webkit-backdrop-filter: blur(6px); backdrop-filter: blur(6px); }
  dialog h3 { margin-bottom: 16px; }
  dialog ul { list-style: none; display: grid; gap: 10px; margin-bottom: 20px; }
  dialog li { display: flex; justify-content: space-between; gap: 12px; color: var(--muted); }

  @media (min-width: 1024px) {
    .wrap { max-width: 73.75rem; padding: 0 2.5rem; }
    section { padding: 7.5rem 0; }
    .hero { padding: 9.375rem 0 6.875rem; }
    nav { height: 4.75rem; }
    html { scroll-padding-top: 5.625rem; }
    .brand { font-size: 1.2rem; gap: .875rem; }
    .brand .open-window-svg { width: 3.5rem; height: 3.5rem; }
    .links a { font-size: .98rem; }
    .links { gap: 34px; }
    .grid { gap: 24px; }
    .card { padding: 36px; }
    .steps { max-width: none; grid-template-columns: 1fr 1fr; gap: 18px; }
    .video { max-width: 61.25rem; }
    .survey { max-width: 57.5rem; padding: 3rem; display: grid; grid-template-columns: 1fr 1fr; gap: 6px 44px; }
    .survey button.pill, .survey .result { grid-column: 1 / -1; }
    .survey button.pill { justify-self: start; }
    .hint { display: block; margin-top: 10px; }
  }

  @media (max-width: 720px) {
    section { padding: 64px 0; }
    #menu { display: block; }
    .links { position: absolute; top: 52px; left: 0; right: 0; flex-direction: column; gap: 0; background: var(--bg); border-bottom: 1px solid var(--border); display: none; }
    .links.open { display: flex; }
    .links a { padding: 14px 22px; font-size: 1rem; }
    .pill.ghost { margin: 10px 0 0; }
    .survey { padding: 24px; }
    .emergency { padding: 26px; }
  }
</style>
<script>
  /* Хадгалсан загвар, үсгийн хэмжээг хуудас зурагдахаас өмнө хэрэглэнэ (гялсхийхээс сэргийлнэ) */
  try {
    var t = localStorage.getItem('nt_theme');
    if (t === 'light' || t === 'cb') document.documentElement.setAttribute('data-theme', t);
    var s = parseInt(localStorage.getItem('nt_size'), 10);
    if (s >= 80 && s <= 160) document.documentElement.style.setProperty('--user-scale', s / 100);
  } catch (e) {}
</script>
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
</head>
<body>

<div class="progress" id="progress" aria-hidden="true"></div>
<a class="skip" href="#top">Үндсэн агуулга руу шилжих</a>
<header>
  <nav class="wrap">
    <a class="brand" href="#top" aria-label="Нээлттэй Цонх - нүүр" title="Нүүр хуудас · лого дээр дарж цонхыг нээх/хаах">
      <span class="open-window-btn is-open" aria-hidden="true">
        <svg class="open-window-svg" viewBox="0 0 240 240" fill="none" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <radialGradient id="windowGlowNav" cx="50%" cy="50%" r="55%">
              <stop offset="0%" stop-color="#ffffff" stop-opacity="0.22" />
              <stop offset="100%" stop-color="#ffffff" stop-opacity="0" />
            </radialGradient>
          </defs>
          <rect class="window-glow" x="64" y="38" width="112" height="164" rx="16" fill="url(#windowGlowNav)" />
          <g class="shutter-left"><path d="M74 56 L35 72 V176 L74 186" stroke="currentColor" stroke-width="11.5" stroke-linecap="round" stroke-linejoin="round" /></g>
          <g class="shutter-right"><path d="M166 56 L205 72 V176 L166 186" stroke="currentColor" stroke-width="11.5" stroke-linecap="round" stroke-linejoin="round" /></g>
          <line x1="120" y1="48" x2="120" y2="192" stroke="currentColor" stroke-width="11" stroke-linecap="round" />
          <line x1="74" y1="114" x2="166" y2="114" stroke="currentColor" stroke-width="11" stroke-linecap="round" />
          <rect x="74" y="48" width="92" height="144" rx="10" stroke="currentColor" stroke-width="12" stroke-linejoin="round" />
        </svg>
      </span>
      Нээлттэй Цонх
    </a>
    <div class="links" id="links">
      <a href="#about">Танилцуулга</a>
      <a href="#guide">Ашиглах заавар</a>
      <a href="#video">Youtube Бичлэг</a>
      <a href="#survey">Судалгаа</a>
      <a href="#resources">Холбоос</a>
      <a href="#map">Газрын зураг</a>
    </div>
    <div class="nav-tools">
      <button type="button" id="a11y-btn" aria-label="Харагдах байдал ба хандалтын тохиргоо" aria-expanded="false" aria-controls="a11y-panel" title="Харагдах байдал">Aa</button>
      <button id="menu" aria-label="Цэс">☰</button>
    </div>
  </nav>
  <div class="a11y-panel" id="a11y-panel" role="group" aria-label="Харагдах байдлын тохиргоо" hidden>
    <h3>Загвар</h3>
    <div class="seg" id="theme-seg">
      <button type="button" data-theme-opt="dark" aria-pressed="true"><span>🌙</span>Харанхуй</button>
      <button type="button" data-theme-opt="light" aria-pressed="false"><span>☀️</span>Гэгээтэй</button>
      <button type="button" data-theme-opt="cb" aria-pressed="false"><span>👁</span>Өнгө ялгах</button>
    </div>
    <h3>Үсгийн хэмжээ</h3>
    <div class="sizebar">
      <button type="button" id="size-dec" aria-label="Үсгийг жижигрүүлэх">A−</button>
      <output id="size-val" aria-live="polite">100%</output>
      <button type="button" id="size-inc" aria-label="Үсгийг томруулах">A+</button>
    </div>
    <p class="tiny">"Өнгө ялгах" горим нь өнгө ялгахад бэрхшээлтэй хүмүүст зориулсан палитр, өндөр контраст, холбоос дор зураас, сонгосон хариултад ✓ тэмдэг ашиглана.</p>
    <button type="button" class="reset" id="a11y-reset">Анхны тохиргоо руу буцаах</button>
  </div>
</header>

<main id="top">
  <!-- Hero -->
  <section class="hero">
    <div class="wrap reveal">
      <p class="eyebrow">Эрүүл мэндийн мэдээллийн платформ</p>
      <h1>Нээлттэй Цонх.</h1>
      <p class="lead">Эрүүл мэндийн найдвартай мэдээлэл, шаардлагатай үед хандах газар, өөрийн төлөвөө шалгах энгийн арга нэг дор.</p>
      <a href="#guide" class="pill">Хэрхэн ашиглах</a>
      <a href="#survey" class="pill ghost">Судалгаанд оролцох ›</a>
      <div class="orb" aria-hidden="true"></div>
    </div>
  </section>

  <!-- About -->
  <section id="about" class="alt">
    <div class="wrap">
      <div class="center reveal">
        <p class="eyebrow">Танилцуулга</p>
        <h2>Эрүүл мэндэд<br>нээлттэй хандъя.</h2>
        <p class="lead">Бие махбодь болон сэтгэл санааны эрүүл мэндийн талаар ил тод ярьж, зөв мэдээлэл, зөв үйлчилгээнд хүргэх нь бидний зорилго.</p>
      </div>
      <div class="grid">
        <div class="card reveal">
          <div class="ico">🚑</div>
          <h3>Яаралтай тусламж</h3>
          <p>Нэн шаардлагатай үед түргэн тусламжийн 103 дугаар болон үйлчилгээний мэдээлэл.</p>
        </div>
        <div class="card reveal">
          <div class="ico">🧠</div>
          <h3>Сэтгэцийн эрүүл мэнд</h3>
          <p>Сэтгэл санааны асуудалд мэргэжлийн тусламж авах хаяг, мэдээллийн эх сурвалж.</p>
        </div>
        <div class="card reveal">
          <div class="ico">📋</div>
          <h3>Өөрийгөө шалгах</h3>
          <p>Нойр, стресс, хөдөлгөөний талаарх богино судалгаагаар өдөр тутмын хэвшлээ харна.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Guide -->
  <section id="guide">
    <div class="wrap">
      <div class="center reveal">
        <p class="eyebrow">Ашиглах заавар</p>
        <h2>4 алхамаар<br>энгийн.</h2>
        <p class="lead">Сайтыг ашиглахад тусгай бүртгэл шаардлагагүй.</p>
      </div>
      <div class="steps">
        <div class="step reveal"><h3>Мэдээллээ уншина</h3><p>"Танилцуулга" хэсгээс сайтын чиглэл, боломжуудтай танилцана.</p></div>
        <div class="step reveal"><h3>Бичлэгүүдийг үзнэ</h3><p>"Youtube Бичлэг" хэсгээс эрүүл мэндийн бичлэгүүдийг үзнэ.</p></div>
        <div class="step reveal"><h3>Судалгаанд оролцоно</h3><p>4 асуултад хариулаад нэгдсэн дүнтэй танилцана. Нэр, дугаар асуухгүй.</p></div>
        <div class="step reveal"><h3>Шаардлагатай үед холбогдоно</h3><p>"Холбоос" хэсгээс 103 болон Сэтгэцийн эрүүл мэндийн төвийн сайтад шилжинэ.</p></div>
      </div>
    </div>
  </section>

  <!-- Video -->
  <section id="video" class="alt">
    <div class="wrap">
      <div class="center reveal">
        <p class="eyebrow">Youtube Бичлэг</p>
        <h2>Үзээд ойлго.</h2>
        <p class="lead">Эрүүл мэндийн талаарх бичлэгүүд. Дарж тоглуулна уу.</p>
      </div>
      <div class="vgrid" id="vgrid"></div>
    </div>
  </section>

  <!-- Survey -->
  <section id="survey">
    <div class="wrap">
      <div class="center reveal">
        <p class="eyebrow">Жижиг судалгаа</p>
        <h2>Таны өдөр<br>хэр байна?</h2>
        <p class="lead">Дөрвөн богино асуулт. Хариулт нэргүй бөгөөд нэр, утасны дугаар цуглуулахгүй.</p>
      </div>

      <form class="survey reveal" id="survey-form">
        <fieldset>
          <legend>1. Сүүлийн долоо хоногт өдөрт дунджаар хэдэн цаг унтсан бэ?</legend>
          <div class="opts" data-q="sleep">
            <label><input type="radio" name="sleep" value="Хоёр хүртэл" required><span>&lt; 5 цаг</span></label>
            <label><input type="radio" name="sleep" value="5-6 цаг"><span>5–6 цаг</span></label>
            <label><input type="radio" name="sleep" value="7-8 цаг"><span>7–8 цаг</span></label>
            <label><input type="radio" name="sleep" value="9+ цаг"><span>9+ цаг</span></label>
          </div>
        </fieldset>
        <fieldset>
          <legend>2. Стрессийн түвшин хэр байна?</legend>
          <div class="opts">
            <label><input type="radio" name="stress" value="Бага" required><span>Бага</span></label>
            <label><input type="radio" name="stress" value="Дунд"><span>Дунд</span></label>
            <label><input type="radio" name="stress" value="Өндөр"><span>Өндөр</span></label>
          </div>
        </fieldset>
        <fieldset>
          <legend>3. Долоо хоногт хэд хоног биеийн хөдөлгөөн хийдэг вэ?</legend>
          <div class="opts">
            <label><input type="radio" name="move" value="0-1 өдөр" required><span>0–1</span></label>
            <label><input type="radio" name="move" value="2-3 өдөр"><span>2–3</span></label>
            <label><input type="radio" name="move" value="4+ өдөр"><span>4+</span></label>
          </div>
        </fieldset>
        <fieldset>
          <legend>4. Шаардлагатай үед эмчид хандахаас хойш тавьдаг уу?</legend>
          <div class="opts">
            <label><input type="radio" name="delay" value="Үгүй" required><span>Үгүй</span></label>
            <label><input type="radio" name="delay" value="Заримдаа"><span>Заримдаа</span></label>
            <label><input type="radio" name="delay" value="Ихэвчлэн"><span>Ихэвчлэн</span></label>
          </div>
        </fieldset>
        <fieldset>
          <legend>5. Таны насны ангилал?</legend>
          <div class="opts">
            <label><input type="radio" name="age" value="under_18" required><span>18-аас доош</span></label>
            <label><input type="radio" name="age" value="18-24"><span>18–24</span></label>
            <label><input type="radio" name="age" value="25-34"><span>25–34</span></label>
            <label><input type="radio" name="age" value="35-44"><span>35–44</span></label>
            <label><input type="radio" name="age" value="45-59"><span>45–59</span></label>
            <label><input type="radio" name="age" value="60+"><span>60+</span></label>
          </div>
        </fieldset>
        <button type="submit" class="pill" id="submit-btn">Илгээх</button>
        <p class="note" id="status" role="status" style="grid-column:1/-1"></p>

        <div class="result" id="result" aria-live="polite">
          <h3 id="res-title">Баярлалаа!</h3>
          <p class="note" id="score" style="margin:0 0 14px"></p>
          <div id="bars"></div>
          <div class="tip" id="tip"></div>
          <p class="note">Энэ судалгаа оношлогоо биш, зөвхөн мэдээллийн зорилготой. Санаа зовоосон шинж тэмдэг байвал эмчид хандаарай.</p>
        </div>
      </form>
    </div>
  </section>

  <!-- Resources -->
  <section id="resources" class="alt">
    <div class="wrap">
      <div class="center reveal">
        <p class="eyebrow">Холбоос</p>
        <h2>Тусламж<br>хэрэгтэй үед.</h2>
      </div>
      <div class="grid">
        <div class="card reveal">
          <div class="ico">🚑</div>
          <h3>103 – Түргэн тусламж</h3>
          <p>Улаанбаатар хотын түргэн тусламжийн албаны албан ёсны сайт.</p>
          <a class="more" href="https://www.103.ub.gov.mn/" target="_blank" rel="noopener">103.ub.gov.mn</a>
        </div>
        <div class="card reveal">
          <div class="ico">🧠</div>
          <h3>Сэтгэцийн эрүүл мэндийн үндэсний төв</h3>
          <p>Сэтгэцийн эрүүл мэндийн мэдээлэл, үйлчилгээний албан ёсны сайт.</p>
          <a class="more" href="https://ncmh.gov.mn/" target="_blank" rel="noopener">ncmh.gov.mn</a>
        </div>
      </div>
      <div class="emergency reveal" style="margin-top:22px">
        <div>
          <h3>Амь насанд аюултай нөхцөл байна уу?</h3>
          <p>Яаралтай түргэн тусламж дуудна уу.</p>
        </div>
        <a class="call" href="tel:103">📞 103</a>
      </div>
    </div>
  </section>
  <!-- Map -->
  <section id="map">
    <div class="wrap">
      <div class="center reveal">
        <p class="eyebrow">Газрын зураг</p>
        <h2>Ойролцоох<br>эмнэлэг, эмийн сан.</h2>
        <p class="lead">Нэрээр эсвэл төрлөөр хайна уу. Хайлтыг OpenStreetMap-ийн Nominatim үйлчилгээ гүйцэтгэнэ.</p>
      </div>
      <div class="map-wrap reveal">
        <div class="map-side">
          <form class="map-form" id="map-form" role="search">
            <input type="search" id="map-q" placeholder="Жишээ: Нэгдүгээр эмнэлэг" aria-label="Газар хайх" autocomplete="off">
            <button type="submit" class="pill" id="map-go">Хайх</button>
          </form>
          <div class="chips">
            <button type="button" class="chip" data-q="hospital in Ulaanbaatar">🏥 Эмнэлэг</button>
            <button type="button" class="chip" data-q="pharmacy in Ulaanbaatar">💊 Эмийн сан</button>
            <button type="button" class="chip" data-q="clinic in Ulaanbaatar">🩺 Клиник</button>
            <button type="button" class="chip" data-q="dentist in Ulaanbaatar">🦷 Шүдний эмнэлэг</button>
            <button type="button" class="chip" id="map-locate">📍 Миний байршил</button>
          </div>
          <p class="note" id="map-status" role="status" style="margin-top:0">Дээрх товчнуудаас сонгох эсвэл хайх газраа бичнэ үү.</p>
          <ul class="map-list" id="map-list"></ul>
        </div>
        <div id="map-canvas" role="region" aria-label="Газрын зураг"></div>
      </div>
      <p class="note center">Хайлт: OpenStreetMap Nominatim · Газрын зураг: © OpenStreetMap contributors. Байршлыг зөвхөн хайлтын бүсийг тодорхойлоход ашиглана.</p>
    </div>
  </section>
</main>

<footer>
  <div class="wrap">
    <p>© <span id="year"></span> Нээлттэй Цонх. Энэ сайтын мэдээлэл нь ерөнхий мэдээллийн шинжтэй бөгөөд эмчийн зөвлөгөөг орлохгүй.</p>
  </div>
  <div class="wrap hint">
    <p>Гарын товчлол: <kbd>1</kbd>–<kbd>6</kbd> хэсэг рүү шилжих · <button type="button" id="help-open"><kbd>?</kbd> бүгдийг харах</button></p>
  </div>
</footer>

<button class="totop" id="totop" aria-label="Дээш буцах">↑</button>

<dialog id="help">
  <h3>Гарын товчлол</h3>
  <ul>
    <li><span>Танилцуулга</span><kbd>1</kbd></li>
    <li><span>Ашиглах заавар</span><kbd>2</kbd></li>
    <li><span>Youtube Бичлэг</span><kbd>3</kbd></li>
    <li><span>Судалгаа</span><kbd>4</kbd></li>
    <li><span>Холбоос</span><kbd>5</kbd></li>
    <li><span>Газрын зураг</span><kbd>6</kbd></li>
    <li><span>Дээд хэсэг</span><kbd>T</kbd></li>
    <li><span>Энэ цонх</span><kbd>?</kbd></li>
    <li><span>Хаах</span><kbd>Esc</kbd></li>
  </ul>
  <button type="button" class="pill" id="help-close" style="border:0;cursor:pointer;font:inherit">Ойлголоо</button>
</dialog>

<script>
  /* ===== YouTube бичлэгүүд: шинээр нэмэх бол энд ID-г нэмнэ ===== */
  // https://youtu.be/XXXXXXXXXXX  ->  ID = "XXXXXXXXXXX"
  const VIDEOS = [
    { id: 'hway-Vk7La0' },
    { id: '06E26Uvr18I' },
    { id: 'l2NSSHjOXXw' },
    { id: 'K0ejEgyejPo' }
  ];

  const vgrid = document.getElementById('vgrid');
  VIDEOS.forEach((v, i) => {
    const item = document.createElement('div');
    item.className = 'vitem reveal';
    const thumb = document.createElement('button');
    thumb.type = 'button';
    thumb.className = 'vthumb';
    thumb.setAttribute('aria-label', 'Бичлэг ' + (i + 1) + ' тоглуулах');
    thumb.innerHTML = '<img src="https://i.ytimg.com/vi/' + encodeURIComponent(v.id) + '/hqdefault.jpg" alt="" loading="lazy"><span class="play">▶</span>';
    thumb.addEventListener('click', () => {
      const f = document.createElement('iframe');
      f.src = 'https://www.youtube-nocookie.com/embed/' + encodeURIComponent(v.id) + '?autoplay=1&rel=0';
      f.title = 'Бичлэг ' + (i + 1);
      f.allow = 'autoplay; accelerometer; encrypted-media; picture-in-picture; fullscreen';
      f.allowFullscreen = true;
      thumb.replaceWith(f);
    });
    const cap = document.createElement('div');
    cap.className = 'vcap';
    cap.innerHTML = '<span>Бичлэг ' + (i + 1) + '</span><a href="https://youtu.be/' + encodeURIComponent(v.id) + '" target="_blank" rel="noopener">YouTube дээр үзэх ›</a>';
    item.appendChild(thumb);
    item.appendChild(cap);
    vgrid.appendChild(item);
  });

  /* ===== Лого: дарахад цонх нээгдэж/хаагдана ===== */
  document.querySelectorAll('button.open-window-btn').forEach(btn => {
    btn.addEventListener('click', () => {
      const isOpen = btn.classList.toggle('is-open');
      btn.setAttribute('aria-expanded', String(isOpen));
    });
  });

  /* ===== Газрын зураг: Leaflet + OpenStreetMap + Nominatim ===== */
  (function () {
    const canvas = document.getElementById('map-canvas');
    if (!canvas) return;
    if (!window.L) {
      canvas.innerHTML = '<p class="map-fallback">Газрын зургийг ачаалж чадсангүй. Интернэт холболтоо шалгана уу.</p>';
      return;
    }

    const map = L.map(canvas, { scrollWheelZoom: false }).setView([47.9184, 106.9177], 12); // Улаанбаатар
    L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
      maxZoom: 19,
      attribution: '&copy; <a href="https://www.openstreetmap.org/copyright" target="_blank" rel="noopener">OpenStreetMap</a> contributors'
    }).addTo(map);
    // Хуудас гүйлгэхэд саад болохгүйн тулд зургийг дарсны дараа л хулганын дугуйгаар томруулна
    map.on('click', () => map.scrollWheelZoom.enable());
    canvas.addEventListener('mouseleave', () => map.scrollWheelZoom.disable());

    const layer = L.layerGroup().addTo(map);
    const form = document.getElementById('map-form');
    const input = document.getElementById('map-q');
    const go = document.getElementById('map-go');
    const list = document.getElementById('map-list');
    const status = document.getElementById('map-status');

    let lastRequest = 0;
    let userMarker = null;
    let bias = '106.70,48.05,107.20,47.80'; // viewbox: зүүн,дээд,баруун,доод (Улаанбаатар)
    const cache = new Map();
    const sleep = ms => new Promise(r => setTimeout(r, ms));

    // Nominatim-ийн журам: секундэд 1-ээс илүүгүй хүсэлт, давтан хүсэлтийг кэшлэнэ
    async function geocode(q) {
      const key = q + '|' + bias;
      if (cache.has(key)) return cache.get(key);
      const wait = 1100 - (Date.now() - lastRequest);
      if (wait > 0) await sleep(wait);
      lastRequest = Date.now();
      const params = new URLSearchParams({
        q: q, format: 'jsonv2', limit: '10', countrycodes: 'mn', 'accept-language': 'mn', viewbox: bias
      });
      const res = await fetch('https://nominatim.openstreetmap.org/search?' + params);
      if (!res.ok) { const err = new Error('HTTP ' + res.status); err.status = res.status; throw err; }
      const data = await res.json();
      cache.set(key, data);
      return data;
    }

    function show(results) {
      layer.clearLayers();
      list.innerHTML = '';
      const pts = [];
      results.forEach(r => {
        const lat = parseFloat(r.lat), lon = parseFloat(r.lon);
        if (isNaN(lat) || isNaN(lon)) return;
        const parts = String(r.display_name || '').split(',');
        const title = r.name || parts[0] || 'Нэргүй газар';
        const addr = parts.slice(1).join(',').trim();

        const pop = document.createElement('div');
        const strong = document.createElement('strong');
        strong.textContent = title;
        pop.appendChild(strong);
        if (addr) {
          const p = document.createElement('div');
          p.textContent = addr;
          p.style.margin = '4px 0';
          pop.appendChild(p);
        }
        const link = document.createElement('a');
        link.href = 'https://www.openstreetmap.org/?mlat=' + lat + '&mlon=' + lon + '#map=18/' + lat + '/' + lon;
        link.target = '_blank';
        link.rel = 'noopener';
        link.textContent = 'OpenStreetMap дээр нээх';
        pop.appendChild(link);

        const marker = L.marker([lat, lon]).bindPopup(pop).addTo(layer);
        pts.push([lat, lon]);

        const li = document.createElement('li');
        const btn = document.createElement('button');
        btn.type = 'button';
        const t = document.createElement('strong');
        t.textContent = title;
        btn.appendChild(t);
        if (addr) {
          const s = document.createElement('small');
          s.textContent = addr;
          btn.appendChild(s);
        }
        btn.addEventListener('click', () => {
          if (window.innerWidth < 1024) canvas.scrollIntoView({ behavior: 'smooth', block: 'center' });
          map.setView([lat, lon], 17);
          marker.openPopup();
        });
        li.appendChild(btn);
        list.appendChild(li);
      });
      if (pts.length === 1) map.setView(pts[0], 16);
      else if (pts.length) map.fitBounds(pts, { padding: [40, 40], maxZoom: 16 });
      return pts.length;
    }

    async function run(q) {
      q = q.trim();
      if (!q) return;
      go.disabled = true;
      status.textContent = 'Хайж байна…';
      try {
        const n = show(await geocode(q));
        status.textContent = n ? n + ' илэрц олдлоо.' : 'Илэрц олдсонгүй. Өөр түлхүүр үгээр оролдоно уу.';
      } catch (err) {
        console.error(err);
        status.textContent = err.status === 429
          ? 'Хэт олон хүсэлт илгээгдлээ. Түр хүлээгээд дахин оролдоно уу.'
          : 'Хайлт амжилтгүй боллоо. Интернэт холболтоо шалгана уу.';
      } finally {
        go.disabled = false;
      }
    }

    form.addEventListener('submit', e => { e.preventDefault(); run(input.value); });
    document.querySelectorAll('.chip[data-q]').forEach(chip =>
      chip.addEventListener('click', () => { input.value = chip.dataset.q; run(chip.dataset.q); }));

    document.getElementById('map-locate').addEventListener('click', () => {
      if (!navigator.geolocation) {
        status.textContent = 'Таны хөтөч байршил тодорхойлохыг дэмжихгүй байна.';
        return;
      }
      status.textContent = 'Байршил тодорхойлж байна…';
      navigator.geolocation.getCurrentPosition(pos => {
        const lat = pos.coords.latitude, lon = pos.coords.longitude;
        bias = [lon - 0.1, lat + 0.1, lon + 0.1, lat - 0.1].map(n => n.toFixed(4)).join(',');
        map.setView([lat, lon], 15);
        if (userMarker) userMarker.remove();
        userMarker = L.circleMarker([lat, lon], { radius: 8, color: '#ffffff', weight: 3, fillColor: '#0071e3', fillOpacity: 1 })
          .addTo(map).bindPopup('Таны байршил');
        status.textContent = 'Байршил олдлоо. Одоо "Эмнэлэг" зэрэг товчийг дарж ойролцоох газруудыг хайна уу.';
      }, () => {
        status.textContent = 'Байршлын зөвшөөрөл өгөөгүй эсвэл тодорхойлж чадсангүй.';
      }, { timeout: 10000 });
    });
  })();

  /* ===== Харагдах байдал: загвар, үсгийн хэмжээ ===== */
  (function () {
    const root = document.documentElement;
    const THEMES = ['dark', 'light', 'cb'];
    const MIN = 80, MAX = 150, STEP = 10;
    const get = k => { try { return localStorage.getItem(k); } catch (e) { return null; } };
    const set = (k, v) => { try { localStorage.setItem(k, v); } catch (e) {} };

    let theme = get('nt_theme');
    if (!THEMES.includes(theme)) theme = 'dark';
    let size = parseInt(get('nt_size'), 10);
    if (!(size >= MIN && size <= MAX)) size = 100;

    const btn = document.getElementById('a11y-btn');
    const panel = document.getElementById('a11y-panel');
    const dec = document.getElementById('size-dec');
    const inc = document.getElementById('size-inc');
    const val = document.getElementById('size-val');

    function apply() {
      root.setAttribute('data-theme', theme);
      root.style.setProperty('--user-scale', size / 100);
      document.querySelectorAll('[data-theme-opt]').forEach(b =>
        b.setAttribute('aria-pressed', String(b.dataset.themeOpt === theme)));
      val.textContent = size + '%';
      dec.disabled = size <= MIN;
      inc.disabled = size >= MAX;
      set('nt_theme', theme);
      set('nt_size', String(size));
    }

    document.querySelectorAll('[data-theme-opt]').forEach(b =>
      b.addEventListener('click', () => { theme = b.dataset.themeOpt; apply(); }));
    dec.addEventListener('click', () => { size = Math.max(MIN, size - STEP); apply(); });
    inc.addEventListener('click', () => { size = Math.min(MAX, size + STEP); apply(); });
    document.getElementById('a11y-reset').addEventListener('click', () => { theme = 'dark'; size = 100; apply(); });

    function toggle(open) {
      const show = open === undefined ? panel.hidden : open;
      panel.hidden = !show;
      btn.setAttribute('aria-expanded', String(show));
    }
    btn.addEventListener('click', e => { e.stopPropagation(); toggle(); });
    panel.addEventListener('click', e => e.stopPropagation());
    document.addEventListener('click', () => toggle(false));
    document.addEventListener('keydown', e => { if (e.key === 'Escape' && !panel.hidden) { toggle(false); btn.focus(); } });

    apply();
  })();

  /* Дээд цэсний лого: хулганаар заахад цонх өргөн нээгдэнэ, дарахад хаагдана/нээгдэнэ */
  const brand = document.querySelector('.brand');
  brand.addEventListener('click', () => brand.querySelector('.open-window-btn').classList.toggle('is-open'));

  /* ===== Цэс ===== */
  const links = document.getElementById('links');
  document.getElementById('menu').addEventListener('click', () => links.classList.toggle('open'));
  links.querySelectorAll('a').forEach(a => a.addEventListener('click', () => links.classList.remove('open')));

  /* ===== Scroll reveal ===== */
  const io = new IntersectionObserver(es => es.forEach(e => {
    if (e.isIntersecting) { e.target.classList.add('show'); io.unobserve(e.target); }
  }), { threshold: .12 });
  document.querySelectorAll('.reveal').forEach(el => io.observe(el));
  document.getElementById('year').textContent = new Date().getFullYear();

  /* ===== Компьютер дээр ашиглахад: прогресс, идэвхтэй цэс, гарын товчлол ===== */
  const secIds = ['about', 'guide', 'video', 'survey', 'resources', 'map'];
  const navLinks = Array.from(document.querySelectorAll('.links a'));
  const bar = document.getElementById('progress');
  const toTop = document.getElementById('totop');
  const help = document.getElementById('help');

  function onScroll() {
    const h = document.documentElement;
    const max = h.scrollHeight - h.clientHeight;
    bar.style.width = (max > 0 ? h.scrollTop / max * 100 : 0) + '%';
    toTop.classList.toggle('show', h.scrollTop > 600);
    let cur = '';
    secIds.forEach(id => {
      const el = document.getElementById(id);
      if (el && el.getBoundingClientRect().top <= window.innerHeight * 0.35) cur = id;
    });
    navLinks.forEach(a => a.classList.toggle('active', a.getAttribute('href') === '#' + cur));
  }
  window.addEventListener('scroll', onScroll, { passive: true });
  onScroll();

  toTop.addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));
  document.getElementById('help-open').addEventListener('click', () => help.showModal());
  document.getElementById('help-close').addEventListener('click', () => help.close());

  document.addEventListener('keydown', e => {
    if (e.metaKey || e.ctrlKey || e.altKey) return;
    if (e.target.matches && e.target.matches('input, textarea, select')) return;
    const n = parseInt(e.key, 10);
    if (n >= 1 && n <= secIds.length) {
      document.getElementById(secIds[n - 1]).scrollIntoView({ behavior: 'smooth' });
    } else if (e.key === 't' || e.key === 'T') {
      window.scrollTo({ top: 0, behavior: 'smooth' });
    } else if (e.key === '?') {
      help.open ? help.close() : help.showModal();
    }
  });

  /* ===== Судалгаа (хариултыг зөвхөн энэ төхөөрөмжийн localStorage-д хадгална) ===== */
  const KEY = 'nt_survey_v1';
  const LABELS = { sleep: 'Нойр', stress: 'Стресс', move: 'Хөдөлгөөн', delay: 'Эмчид хандахаас хойш тавих' };
  const ORDER = {
    sleep: ['Хоёр хүртэл', '5-6 цаг', '7-8 цаг', '9+ цаг'],
    stress: ['Бага', 'Дунд', 'Өндөр'],
    move: ['0-1 өдөр', '2-3 өдөр', '4+ өдөр'],
    delay: ['Үгүй', 'Заримдаа', 'Ихэвчлэн']
  };
  const DISPLAY = { 'Хоёр хүртэл': '5 цагаас бага' };

  function load() { try { return JSON.parse(localStorage.getItem(KEY)) || []; } catch (e) { return []; } }
  function save(list) { try { localStorage.setItem(KEY, JSON.stringify(list)); } catch (e) {} }

  /* ===== Supabase тохиргоо ===== */
  // Supabase > Project Settings > API хэсгээс авна. (anon key нь нийтэд ил байхаар зохиогдсон түлхүүр)
  const SUPABASE_URL = 'ТАНЫ_PROJECT_URL';       // жишээ: https://abcd1234.supabase.co
  const SUPABASE_ANON_KEY = 'ТАНЫ_ANON_KEY';
  const SURVEY_ID = 1;

  const sb = (window.supabase && SUPABASE_URL.startsWith('https://'))
    ? window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY)
    : null; // тохируулаагүй бол энэ төхөөрөмж дээр туршилтын горимоор ажиллана

  // Нийт оноо (0–8): өдөр тутмын хэвшлийн ерөнхий үзүүлэлт, оношлогоо биш
  const SCORE = {
    sleep: { 'Хоёр хүртэл': 0, '5-6 цаг': 1, '7-8 цаг': 2, '9+ цаг': 1 },
    stress: { 'Бага': 2, 'Дунд': 1, 'Өндөр': 0 },
    move: { '0-1 өдөр': 0, '2-3 өдөр': 1, '4+ өдөр': 2 },
    delay: { 'Үгүй': 2, 'Заримдаа': 1, 'Ихэвчлэн': 0 }
  };
  const calcScore = a => Object.keys(SCORE).reduce((s, q) => s + (SCORE[q][a[q]] || 0), 0);

  async function submitSurvey(ageGroup, answersObject, score) {
    const { error } = await sb.from('responses').insert([{
      survey_id: SURVEY_ID,
      age_group: ageGroup,
      answers: answersObject,
      total_score: score
    }]);
    if (error) throw error;
  }

  async function fetchStats() {
    const { data, error } = await sb.rpc('survey_summary', { p_survey_id: SURVEY_ID });
    if (error) throw error;
    return { total: data.total, counts: { sleep: data.sleep, stress: data.stress, move: data.move, delay: data.delay } };
  }

  function localStats() {
    const all = load();
    const counts = {};
    Object.keys(ORDER).forEach(q => {
      counts[q] = {};
      all.forEach(a => { counts[q][a[q]] = (counts[q][a[q]] || 0) + 1; });
    });
    return { total: all.length, counts };
  }

  document.getElementById('survey-form').addEventListener('submit', async e => {
    e.preventDefault();
    const btn = document.getElementById('submit-btn');
    const status = document.getElementById('status');
    const f = new FormData(e.target);
    const answers = { sleep: f.get('sleep'), stress: f.get('stress'), move: f.get('move'), delay: f.get('delay') };
    const score = calcScore(answers);

    btn.disabled = true;
    status.textContent = 'Илгээж байна…';
    let stats = null;

    if (sb) {
      try {
        await submitSurvey(f.get('age'), answers, score);
      } catch (err) {
        console.error('Алдаа гарлаа:', err);
        status.textContent = 'Илгээж чадсангүй. Интернэт холболтоо шалгаад дахин оролдоно уу.';
        btn.disabled = false;
        return;
      }
      try { stats = await fetchStats(); } catch (err) { console.error(err); }
      status.textContent = stats ? '' : 'Хариулт хадгалагдлаа. Нэгтгэсэн дүнг одоохондоо ачаалж чадсангүй.';
    } else {
      const all = load(); all.push(answers); save(all);
      stats = localStats();
      status.textContent = 'Туршилтын горим: өгөгдлийн сан холбогдоогүй тул хариулт зөвхөн энэ төхөөрөмжид хадгалагдлаа.';
    }

    document.getElementById('score').textContent = 'Таны хэвшлийн оноо: ' + score + ' / 8';
    if (stats) {
      document.getElementById('res-title').textContent = 'Баярлалаа! Нийт ' + stats.total + ' хариултын дүнтэй харьцуулбал:';
      render(stats, answers);
    } else {
      document.getElementById('res-title').textContent = 'Судалгаанд оролцсонд баярлалаа!';
      document.getElementById('bars').innerHTML = '';
      document.getElementById('result').classList.add('show');
    }
  });

  function render(stats, mine) {
    const bars = document.getElementById('bars');
    bars.innerHTML = '';
    Object.keys(ORDER).forEach(q => {
      const counts = ORDER[q].map(o => (stats.counts[q] && stats.counts[q][o]) || 0);
      const total = stats.total || 1;
      const topIdx = ORDER[q].indexOf(mine[q]);
      const pct = Math.round(counts[topIdx] / total * 100);
      const d = document.createElement('div');
      d.className = 'bar';
      d.innerHTML = '<div class="row"><span>' + LABELS[q] + ': ' + (DISPLAY[mine[q]] || mine[q]) +
        '</span><span>' + pct + '%</span></div><div class="track"><div class="fill"></div></div>';
      bars.appendChild(d);
      requestAnimationFrame(() => requestAnimationFrame(() => d.querySelector('.fill').style.width = pct + '%'));
    });

    const tips = [];
    if (['Хоёр хүртэл', '5-6 цаг'].includes(mine.sleep)) tips.push('Нойр багатай байна. Тогтмол цагт унтах, унтахын өмнө дэлгэцээс түр хол байхыг оролдоорой.');
    if (mine.stress === 'Өндөр') tips.push('Стресс өндөр байна. Сэтгэл санааны дарамт удаан үргэлжилбэл мэргэжлийн тусламж авахыг бодоорой (доорх "Холбоос" хэсгийг үзнэ үү).');
    if (mine.move === '0-1 өдөр') tips.push('Өдөр тутмын богино алхалт ч ашигтай. Бага зэрэг хөдөлгөөнөөс эхлээрэй.');
    if (mine.delay !== 'Үгүй') tips.push('Эрүүл мэндийн шинж тэмдгийг хойш тавихгүй байх нь чухал. Санаа зовбол эмчид үзүүлээрэй.');
    document.getElementById('tip').textContent = tips.length ? tips.join(' ') : 'Сайн байна! Одоогийн хэвшлээ үргэлжлүүлээрэй.';

    const r = document.getElementById('result');
    r.classList.add('show');
    r.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
  }
</script>
</body>
</html>
