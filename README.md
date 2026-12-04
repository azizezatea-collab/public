<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <meta name="theme-color" content="#071a35">
  <meta name="description" content="NEXORA Browser — a multilingual web search starting point.">
  <link rel="manifest" href="manifest.webmanifest">
  <link rel="icon" href="icon.svg" type="image/svg+xml">
  <title>NEXORA Browser</title>
  <style>input {
  color: white !important;
  caret-color: white !important;
}

input::placeholder {
  color: white !important;
  opacity: 1;
}
    :root{color-scheme:dark;font-family:system-ui,-apple-system,"Segoe UI",sans-serif}
    *{box-sizing:border-box}
    body{margin:0;min-height:100vh;background:radial-gradient(ellipse at 50% 0%,#123d69 0,#071a35 48%,#040d1c 100%);color:#f4f8ff;display:flex;align-items:center;justify-content:center;padding:22px}
    main{width:min(680px,100%);text-align:center}
    .mark{width:76px;height:76px;margin:0 auto 12px;border-radius:24px;background:linear-gradient(145deg,#45d7ff,#1767df);display:grid;place-items:center;box-shadow:0 12px 40px #168cff55}
    .mark svg{width:52px;height:52px}
    h1{font-size:clamp(34px,8vw,54px);letter-spacing:3px;margin:0}
    .sub{color:#9dc9ee;margin:4px 0 34px;letter-spacing:2px;font-size:13px}
    .search{display:flex;gap:8px;background:#fff;padding:7px;border-radius:18px;box-shadow:0 12px 40px #0005}
    input{min-width:0;flex:1;border:0;outline:0;padding:13px 12px;font-size:16px;color:#10243d;border-radius:12px}
    button{border:0;border-radius:13px;padding:0 20px;background:#087ee8;color:white;font-size:15px;font-weight:700}
    .tools{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin:18px 0}
    a,.tools button{color:#cce9ff;background:#12365a;border:1px solid #28618f;text-decoration:none;border-radius:12px;padding:10px 14px;font-size:14px}
    .tools button{cursor:pointer}
    select{margin-top:12px;background:#0e2a49;color:#eaf6ff;border:1px solid #28618f;border-radius:10px;padding:10px;max-width:100%}
    .note{font-size:12px;color:#91abc4;line-height:1.6;margin:28px auto 0;max-width:540px}
    @media(max-width:420px){.search{gap:4px}button{padding:0 14px}}
  </style>

</head>
<body>
<main>
  <div class="mark" aria-hidden="true">
    <svg viewBox="0 0 64 64" fill="none"><path d="M13 48V16l38 32V16" stroke="white" stroke-width="7" stroke-linecap="round" stroke-linejoin="round"/><circle cx="32" cy="32" r="28" stroke="#dff8ff" stroke-width="2" opacity=".65"/></svg>
  </div>
  <h1>NEXORA</h1>
  <div class="sub">B R O W S E R</div>
  <form class="search" id="searchForm">
    <input id="q" type="search" placeholder="Search the web or enter an address" aria-label="Search the web" required>
    <button type="submit">Search</button>
  </form>
  <div class="tools">
    <a href="https://translate.google.com/" target="_blank" rel="noopener">Translate</a>
    <a href="https://www.google.com/" target="_blank" rel="noopener">Google</a>
    <a href="https://www.wikipedia.org/" target="_blank" rel="noopener">Wikipedia</a>
  </div>
  <label for="lang">Interface language</label><br>
  <select id="lang" aria-label="Interface language">
    <option value="en">English</option><option value="fa">فارسی</option><option value="ps">پښتو</option>
    <option value="ar">العربية</option><option value="ur">اردو</option><option value="hi">हिन्दी</option>
    <option value="zh">中文</option><option value="ja">日本語</option><option value="ko">한국어</option>
    <option value="fr">Français</option><option value="es">Español</option><option value="de">Deutsch</option>
    <option value="ru">Русский</option><option value="tr">Türkçe</option><option value="pt">Português</option>
    <option value="bn">বাংলা</option><option value="id">Bahasa Indonesia</option><option value="uz">Oʻzbekcha</option>
  </select>
  <p class="note">Early web-app starter. Search opens results in your device browser. This is not yet a standalone browser engine. Privacy controls, download management, content filtering and advertising will be added only after security and policy review.</p>
</main>
<script>
  const form=document.getElementById('searchForm');
  form.addEventListener('submit',e=>{
    e.preventDefault();
    const q=document.getElementById('q').value.trim();
    if(!q)return;
    const looksLikeAddress=/^(https?:\/\/)?([a-z0-9-]+\.)+[a-z]{2,}([/:?#].*)?$/i.test(q);
    const target=looksLikeAddress?(q.startsWith('http')?q:'https://'+q):'https://www.google.com/search?q='+encodeURIComponent(q);
    window.open(target,'_blank','noopener');
  });
  if('serviceWorker' in navigator){window.addEventListener('load',()=>navigator.serviceWorker.register('./sw.js').catch(()=>{}));}
  document.getElementById('lang').value=(navigator.language||'en').split('-')[0];
</script>
</body>
</html>

