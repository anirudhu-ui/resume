<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Anirudh Upadhyay — Frontend Developer</title>
<link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Caveat:wght@700&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<style>:root{--bg:#f3ede1;--ink:#1d1a16;--pk:#e4572e;--ye:#e9b44c;--cy:#2b4a7a;--head:'Instrument Serif',Georgia,serif;--hand:'Caveat',cursive;--mono:'JetBrains Mono',ui-monospace,monospace;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*,*::before,*::after{box-sizing:inherit}
html,body{margin:0;background:var(--bg);color:var(--ink);font:400 14px/1.65 var(--mono)}
body{height:620vh}
body::after{content:"";position:fixed;inset:0;z-index:0;pointer-events:none;opacity:.09;mix-blend-mode:multiply;background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2'/%3E%3C/filter%3E%3Crect width='160' height='160' filter='url(%23n)'/%3E%3C/svg%3E")}
a{color:inherit}
canvas#bg{position:fixed;inset:0;width:100%;height:100%;z-index:0}
.stage{position:fixed;inset:0;z-index:1;perspective:900px;overflow:hidden}
.st{position:absolute;inset:0;display:grid;place-items:center;padding:84px 4vw calc(clamp(90px,15vh,140px) + 36px);opacity:0;pointer-events:none;will-change:transform,opacity}
.st.on{pointer-events:auto}
.in{width:min(1060px,100%);max-height:100%;overflow:auto;scrollbar-width:none;padding:10px}
.in::-webkit-scrollbar{display:none}
.tag{display:inline-block;font:700 28px var(--hand);color:var(--pk);transform:rotate(-3deg);margin-bottom:6px}
h1,h2{font-family:var(--head);margin:0;font-weight:400;line-height:.92;letter-spacing:-.02em}
h1{font-size:clamp(56px,13vw,170px)}
h1 span{display:block;width:fit-content}
h1 .b{font-style:italic;background:linear-gradient(transparent 64%,var(--ye) 64% 92%,transparent 92%);padding:0 .08em;margin-left:-.04em}
h2{font-size:clamp(40px,7vw,86px);margin-bottom:24px}
h2::after{content:"";display:block;height:6px;width:1.6em;background:var(--pk);margin-top:8px;transform:rotate(-1.5deg);border-radius:4px}
.lead{font-size:clamp(14px,1.7vw,17px);max-width:52ch;margin:16px 0}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{border:1.5px solid var(--ink);border-radius:6px;padding:3px 12px;font-size:12px;background:#fffaf0;transition:.2s}
.chip:nth-child(odd){transform:rotate(-1deg)}.chip:nth-child(even){transform:rotate(1.2deg)}
.chip:hover{background:var(--ye);transform:rotate(0) translateY(-3px)}
.btn{display:inline-block;background:var(--ink);color:#fffaf0;border-radius:6px;padding:9px 18px;font-weight:700;text-decoration:none;font:700 13px var(--mono);transition:.2s;cursor:pointer;border:0;margin:0 6px 6px 0}
.btn:hover{background:var(--pk);transform:translateY(-3px) rotate(-1deg)}
.btn.c{background:transparent;color:var(--ink);box-shadow:inset 0 0 0 1.5px var(--ink)}.btn.c:hover{color:#fff}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:22px}
.card{position:relative;background:#fffaf0;border:1.5px solid var(--ink);border-radius:4px;box-shadow:4px 5px 0 rgba(29,26,22,.15);transition:transform .35s cubic-bezier(.2,1.4,.4,1);transform-style:preserve-3d;padding-top:6px}
.card:nth-child(odd){transform:rotate(-1.1deg)}.card:nth-child(even){transform:rotate(.9deg)}
.card::before{content:"";position:absolute;top:-10px;left:50%;width:64px;height:20px;margin-left:-32px;background:var(--c,var(--ye));opacity:.85;transform:rotate(-3deg)}
.card:hover{transform:perspective(700px) rotateX(4deg) rotateY(-6deg) translateY(-8px)}
.card h3{margin:0;padding:12px 18px 0;font:400 32px var(--head);letter-spacing:-.01em}
.card p{margin:0;padding:6px 18px 4px;font-size:12.5px}.card small{display:block;padding:0 18px 10px;color:#7a7266;font-size:11px}
.card .l{padding:0 18px 16px;display:flex;gap:8px}.card .btn{padding:5px 12px;font-size:11px}
.stats,.sk:nth-of-type(4){display:none}
.grid .card:nth-child(5),.quest .q:nth-child(n+5){display:none}
.sk{margin:0 0 18px}.sk h3{margin:0 0 8px;font:700 24px var(--hand);color:var(--pk)}
.quest{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:18px}
.q{background:#fffaf0;border:1.5px solid var(--ink);border-radius:4px;border-left:8px solid var(--c,var(--pk));padding:12px 16px;font-size:12.5px;box-shadow:3px 4px 0 rgba(29,26,22,.12)}.q b{display:block;font:400 24px/1.1 var(--head);margin-bottom:4px}
.mail{display:block;font:400 clamp(28px,6vw,72px) var(--head);font-style:italic;color:var(--pk);text-decoration:underline wavy var(--ye) 3px;text-underline-offset:8px;word-break:break-all;margin:6px 0 20px;width:fit-content;max-width:100%}
.hud{position:fixed;z-index:5;top:max(14px,env(safe-area-inset-top));left:50%;transform:translateX(-50%);display:flex;align-items:center;width:min(560px,90vw)}
.hud i{flex:1;height:0;border-top:2px dashed rgba(29,26,22,.3);position:relative}
.hud i::after{content:"";position:absolute;left:0;right:0;top:-2px;border-top:2px solid var(--pk);transform-origin:left;transform:scaleX(var(--f,0))}
.nd{width:28px;height:28px;flex:none;border:1.5px solid var(--ink);border-radius:50%;background:var(--bg);display:grid;place-items:center;font:700 11px var(--mono);cursor:pointer;color:var(--ink);padding:0;transition:.25s}
.nd.on{background:var(--ink);color:#fff;transform:scale(1.25) rotate(-6deg)}
.nd.done{background:var(--pk);border-color:var(--pk);color:#fff}
.nm{position:fixed;z-index:5;top:56px;left:50%;transform:translateX(-50%);font:700 20px var(--hand);color:var(--ink);white-space:nowrap;text-transform:lowercase}
.xp{position:fixed;z-index:5;right:16px;bottom:16px}
#me{position:fixed;z-index:6;bottom:max(10px,env(safe-area-inset-bottom));left:var(--x,4%);width:0;height:0}
#ch{position:absolute;bottom:0;left:0;transform-origin:bottom center;background:none;border:0;padding:0;cursor:pointer;filter:drop-shadow(3px 4px 0 rgba(29,26,22,.3))}
#ch svg{display:block;height:clamp(100px,16vh,150px);width:auto;overflow:visible;transition:transform .25s}
#ch.flip svg{transform:scaleX(-1)}
.legB,.legF{transform-origin:62px 138px}.armB,.armF{transform-origin:61px 96px}.hd{transform-origin:62px 82px}.eyes{transform-origin:68px 59px;animation:bl 4s infinite}.bod{transform-origin:62px 198px}
.pp,.sp,.mo{opacity:0}
.walk .legB{animation:lg .55s ease-in-out infinite alternate}.walk .legF{animation:lg .55s ease-in-out infinite alternate-reverse}
.walk .armB{animation:ar .55s ease-in-out infinite alternate-reverse}.walk .armF{animation:ar .55s ease-in-out infinite alternate}
.walk .bod{animation:bw .275s ease-in-out infinite alternate}.walk .hd{animation:hw .55s ease-in-out infinite alternate}
.idle .bod{animation:br 2.4s ease-in-out infinite}.idle .hd{animation:nod 2.4s ease-in-out infinite}
.idle .armF{transform:rotate(-135deg);animation:wv .55s ease-in-out infinite alternate}.idle .armB{transform:rotate(3deg)}
.act .armF{transform:rotate(-118deg)}.act .armB{transform:rotate(-30deg)}.act .pp{opacity:1;animation:pp .55s cubic-bezier(.2,1.8,.4,1)}.act .sp{opacity:1;animation:tw .3s steps(2) infinite}
.act .mo{opacity:1}.act .mouth{opacity:0}.act .legB{transform:rotate(-14deg)}.act .legF{transform:rotate(14deg)}
#ch.act svg{transform:scale(1.35);transform-origin:50% 100%;animation:jmp .7s ease-out}
@keyframes lg{from{transform:rotate(-28deg)}to{transform:rotate(28deg)}}@keyframes ar{from{transform:rotate(-24deg)}to{transform:rotate(24deg)}}
@keyframes bw{to{transform:translateY(-3px)}}@keyframes hw{from{transform:rotate(-2deg)}to{transform:rotate(2deg)}}
@keyframes br{50%{transform:scaleY(1.025)}}@keyframes nod{50%{transform:rotate(2.5deg) translateY(1px)}}
@keyframes wv{from{transform:rotate(-118deg)}to{transform:rotate(-158deg)}}
@keyframes bl{0%,93%,100%{transform:scaleY(1)}96%{transform:scaleY(.1)}}
@keyframes pp{from{transform:translateY(30px) scale(.2);opacity:0}}@keyframes tw{to{transform:translateY(-4px) scale(1.3)}}
@keyframes jmp{35%{translate:0 -26px}}
@keyframes bob{50%{transform:translateY(-6px)}}@keyframes step{50%{transform:translateY(-4px)}}@keyframes pop{from{transform:scale(.6) rotate(-6deg)}}
#bub{position:absolute;bottom:calc(clamp(90px,15vh,140px) + 14px);left:20px;width:max-content;max-width:210px;background:#fffaf0;color:var(--ink);border:1.5px solid var(--ink);border-radius:10px;padding:6px 12px;font:700 21px/1.1 var(--hand);box-shadow:3px 4px 0 rgba(29,26,22,.2);opacity:0;transform:scale(.4) rotate(-4deg);transform-origin:bottom left;transition:.35s cubic-bezier(.2,1.8,.4,1);cursor:pointer}
#bub.show{opacity:1;transform:rotate(-2deg);animation:bb 1.4s ease-in-out infinite .4s}
#bub::after{content:"";position:absolute;left:18px;bottom:-11px;border:8px solid transparent;border-top:11px solid var(--ink);border-bottom:0}
#me.r #bub{left:auto;right:-50px;transform-origin:bottom right}#me.r #bub::after{left:auto;right:30px}
@keyframes bb{50%{translate:0 -5px}}
.res{position:fixed;inset:0;z-index:20;background:rgba(29,26,22,.7);display:none;place-items:center;padding:14px}
.res.open{display:grid;animation:fade .3s}
@keyframes fade{from{opacity:0}}
.paper{position:relative;background:#fffaf0;color:var(--ink);width:min(820px,100%);max-height:94vh;overflow:auto;border:1.5px solid var(--ink);border-radius:4px;box-shadow:10px 12px 0 rgba(0,0,0,.25);padding:clamp(22px,4vw,44px);animation:wipe .9s cubic-bezier(.7,0,.2,1)}
@keyframes wipe{from{clip-path:inset(0 0 100% 0);transform:translateY(40px) rotate(-2deg)}to{clip-path:inset(0)}}
.paper>*{animation:ln .5s both;animation-delay:calc(var(--k,0)*60ms + .45s)}
@keyframes ln{from{opacity:0;transform:translateX(-24px)}}
.paper h1{font-size:clamp(40px,7vw,70px)}.paper h1 span{all:unset}
.paper h4{font:700 26px var(--hand);color:var(--pk);margin:18px 0 2px}
.paper p,.paper li{font-size:12.5px;margin:4px 0}.paper ul{margin:4px 0;padding-left:18px}.paper .sub{color:#6b6458}
.paper .x{position:sticky;top:0;float:right;background:var(--ink);color:#fff;border:0;border-radius:6px;font:700 12px var(--mono);padding:6px 12px;cursor:pointer;z-index:2}
@media (max-width:640px){.nd{width:24px;height:24px}#bub{max-width:160px;font-size:18px}}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style></head><body>
<canvas id="bg"></canvas>
<div class="hud" id="hud" role="navigation" aria-label="Journey map"></div><div class="nm" id="nm">LEVEL 1 · START</div>
<div class="xp" hidden>JOURNEY XP<div><b id="xpb"></b></div></div>

<div class="stage" id="stage">
 <section class="st" data-n="START">
  <div class="in"><span class="tag">hi, i'm</span>
   <h1 aria-label="Anirudh Upadhyay"><span class="a">Anirudh</span><span class="b">Upadhyay</span></h1>
   <p class="lead">I build React interfaces, voice AI and Android screens. I like it best when the thing I made is live and someone actually uses it.</p>
   <div class="chips"><span class="chip">React</span><span class="chip">TypeScript</span><span class="chip">GSAP</span><span class="chip">Jetpack Compose</span><span class="chip">Groq</span></div>
   <p class="lead">CS student at Vardhaman College, Hyderabad. Looking for a remote frontend internship in 2027.</p>
   <a class="btn" href="#" data-go="1">Start journey ↓</a> <a class="btn c" href="mailto:anirudhu543@gmail.com">Hire me</a>
  </div></section>
 <section class="st" data-n="PROJECTS">
  <div class="in"><span class="tag">02 — the good stuff</span><h2>Stuff I've made</h2>
   <div class="grid">
    <div class="card" style="--c:var(--ye)"><h3>Adhya</h3><p>You talk, it answers, and it actually understands Indian accents. Suggests insurance plans, remembers chats. I fixed the ugly production bugs myself.</p><small>React · GSAP · Flask · Firebase · Groq</small><div class="l"><a class="btn" href="https://adhya-ai.vercel.app/" target="_blank" rel="noopener">Live</a><a class="btn c" href="https://github.com/anirudhu-ui/Adhya" target="_blank" rel="noopener">Source</a></div></div>
    <div class="card" style="--c:var(--pk)"><h3>TrustLens</h3><p>Warns older people when a call sounds like a cloned voice. I built the Android screens. Smart India Hackathon, team of five.</p><small>Kotlin · Compose · React · Convex</small><div class="l"><a class="btn" href="https://trustlens-vmeg.vercel.app/" target="_blank" rel="noopener">Live</a><a class="btn c" href="https://github.com/AmathulLubna/trust-lens" target="_blank" rel="noopener">Source</a></div></div>
    <div class="card" style="--c:var(--cy)"><h3>RecruitFlowAI</h3><p>Twelve AI agents screen 20 resumes at once. A human still approves every email, on purpose.</p><small>Flask · LangGraph · Groq · SQLite</small><div class="l"><a class="btn" href="https://github.com/anirudhu-ui/sttp_recRecruitment_Chatbot" target="_blank" rel="noopener">Source</a></div></div>
    <div class="card" style="--c:var(--pk)"><h3>FinShield</h3><p>Spots card fraud and instantly issues a locked one-time card. I led the design; we built it in 24 hours.</p><small>Agentforce · Flows · HTTP Callouts</small><div class="l"><a class="btn" href="https://github.com/anirudhu-ui" target="_blank" rel="noopener">GitHub</a></div></div>
    <div class="card" style="--c:var(--ye)"><h3>Captioning SaaS</h3><p>In progress, AMD hackathon. React/GSAP front end over faster-whisper + Fireworks AI.</p><small>Vite · React · Flask</small><div class="l"><a class="btn" href="https://github.com/anirudhu-ui" target="_blank" rel="noopener">GitHub</a></div></div>
   </div></div></section>
 <section class="st" data-n="SKILLS">
  <div class="in"><span class="tag">03 — my toolbox</span><h2>What I work with</h2>
   <div class="sk"><h3>FRONTEND</h3><div class="chips"><span class="chip">React</span><span class="chip">JavaScript ES6+</span><span class="chip">TypeScript</span><span class="chip">HTML5/CSS3</span><span class="chip">GSAP</span><span class="chip">Vite</span></div></div>
   <div class="sk"><h3>DESIGN + MOBILE</h3><div class="chips"><span class="chip">Figma</span><span class="chip">Material 3</span><span class="chip">Android</span><span class="chip">Jetpack Compose</span></div></div>
   <div class="sk"><h3>BACKEND + TOOLS</h3><div class="chips"><span class="chip">Firebase</span><span class="chip">Flask</span><span class="chip">REST APIs</span><span class="chip">Git</span><span class="chip">Vercel</span><span class="chip">Railway</span><span class="chip">Docker</span><span class="chip">Playwright</span></div></div>
   <div class="sk"><h3>ALSO</h3><div class="chips"><span class="chip">Python</span><span class="chip">Java</span><span class="chip">C</span><span class="chip">C++</span></div></div>
   <div class="stats"><div class="stat"><b data-c="9.5">0</b>CGPA</div><div class="stat"><b data-c="12">0</b>agents in one pipeline</div><div class="stat"><b data-c="24">0</b>hr build, FinShield</div><div class="stat"><b data-c="1200">0</b>students led</div></div>
  </div></section>
 <section class="st" data-n="QUESTS">
  <div class="in"><span class="tag">04 — proud moments</span><h2>Wins so far</h2>
   <div class="quest">
    <div class="q" style="--c:var(--pk)"><b>Winner · IEEE YESIST12 2026 Prelims</b>With team ZenOra. Advancing to Grand Finale in Indonesia.</div>
    <div class="q" style="--c:var(--ye)"><b>1st place · 12-hour ML hackathon</b>Recruitment chatbot, built with teammates at VCE.</div>
    <div class="q" style="--c:var(--cy)"><b>Runner-up · SOLVEX</b>DSA hackathon by the CSE department.</div>
    <div class="q" style="--c:var(--pk)"><b>Open source · GSSoC'26</b>AI &amp; Agents and Web Development tracks.</div>
    <div class="q" style="--c:var(--ye)"><b>Vice President · VCE Gaming Club</b>Leads club activities and creative branding.</div>
    <div class="q" style="--c:var(--cy)"><b>School Captain · 1,200+ students</b>Plus 2 years as Cultural Club Lead, St. George's Grammar School.</div>
   </div></div></section>
 <section class="st" data-n="BOSS">
  <div class="in"><span class="tag">05 — your move</span><h2>Let's talk.</h2>
   <a class="mail" href="mailto:anirudhu543@gmail.com">anirudhu543@gmail.com</a>
   <p class="lead">Short on time? The little guy at the bottom is carrying my resume. Click him.</p>
   <a class="btn" href="https://github.com/anirudhu-ui" target="_blank" rel="noopener">GitHub</a> <a class="btn c" href="https://www.linkedin.com/in/anirudh-upadhyay-5916953a6/" target="_blank" rel="noopener">LinkedIn</a> <a class="btn" href="tel:+918106808684">+91 81068 08684</a>
  </div></section>
</div>

<div id="me"><div id="bub" role="button" tabindex="0">📄 resume here!<br>click me →</div>
 <button id="ch" class="idle" aria-label="Open resume"><svg id="chs" viewBox="0 0 130 210" aria-hidden="true" style="overflow:visible">
<g stroke="#1d1a16" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round">
<ellipse cx="64" cy="199" rx="30" ry="4" fill="rgba(29,26,22,.2)" stroke="none"/>
<g class="bod">
<g class="legB"><rect x="55" y="138" width="14" height="50" rx="6" fill="#1f3b4d"/><path d="M52 186h22q7 0 7 7v3H50v-3q0-7 2-7z" fill="#cfd8d3"/></g>
<g class="armB"><rect x="55" y="94" width="11" height="40" rx="5" fill="#d96f60"/><circle cx="60.5" cy="138" r="6" fill="#d79a6c"/></g>
<rect x="28" y="90" width="24" height="46" rx="9" fill="#2f5d50"/>
<g class="legF"><rect x="55" y="138" width="14" height="50" rx="6" fill="#2a4d63"/><path d="M52 186h22q7 0 7 7v3H50v-3q0-7 2-7z" fill="#fffaf0"/></g>
<rect x="42" y="88" width="42" height="56" rx="10" fill="#f08a7a"/>
<rect x="56" y="92" width="16" height="48" fill="#1d2a35" stroke="none"/><path d="M60 112l4-7 4 7z" fill="#e9b44c" stroke="none"/>
<path d="M48 86q14 18 28 0" fill="none" stroke="#1d2a35" stroke-width="4"/><ellipse cx="48" cy="92" rx="6" ry="8" fill="#1d2a35"/><ellipse cx="76" cy="92" rx="6" ry="8" fill="#1d2a35"/><circle cx="48" cy="92" r="2" fill="#e9b44c" stroke="none"/><circle cx="76" cy="92" r="2" fill="#e9b44c" stroke="none"/>
<rect x="56" y="78" width="12" height="12" fill="#d79a6c"/>
<g class="hd"><path d="M44 36q-4 22 0 26" fill="none"/><rect x="42" y="36" width="40" height="44" rx="16" fill="#d79a6c"/><circle cx="44" cy="62" r="5" fill="#d79a6c"/>
<path d="M40 54C36 30 54 24 64 30C76 24 92 36 82 56L80 44L72 40L64 45L56 40L48 47Z" fill="#1d1a16"/>
<rect x="54" y="54" width="12" height="10" rx="3" fill="rgba(255,250,240,.55)" stroke-width="2"/><rect x="68" y="54" width="12" height="10" rx="3" fill="rgba(255,250,240,.55)" stroke-width="2"/><path d="M66 58h2M54 58l-10 -2" fill="none" stroke-width="2"/>
<g class="eyes" stroke="none" fill="#1d1a16"><circle cx="61" cy="59" r="2"/><circle cx="75" cy="59" r="2"/></g>
<path d="M56 50l8 -2M70 48l9 2" fill="none" stroke-width="2"/><path d="M82 60l3 5-3 1" fill="none" stroke-width="2"/>
<path class="mouth" d="M62 72q5 3 11 0" fill="none" stroke-width="2"/><ellipse class="mo" cx="68" cy="72" rx="4" ry="3.5" fill="#7a2a1a" stroke-width="2"/></g>
<g class="armF"><rect x="55" y="94" width="12" height="40" rx="5" fill="#f08a7a"/><rect x="54" y="118" width="14" height="6" fill="#fffaf0" stroke-width="2"/><circle cx="61" cy="139" r="6.5" fill="#d79a6c"/></g>
</g>
<g class="pp"><g transform="translate(86 24) rotate(8)"><rect width="34" height="44" fill="#fffaf0"/><path d="M6 9h22M6 16h16M6 23h22M6 30h12" stroke-width="2" fill="none" stroke="#e4572e"/></g></g>
<g class="sp" stroke="none"><rect x="14" y="40" width="7" height="7" fill="#e4572e"/><rect x="104" y="16" width="6" height="6" fill="#e9b44c"/><rect x="22" y="12" width="5" height="5" fill="#2b4a7a"/><rect x="116" y="78" width="6" height="6" fill="#e4572e"/></g>
</g></svg></button></div>

<div class="res" id="res" role="dialog" aria-label="Resume"><div class="paper" id="paper">
 <button class="x" id="cl">CLOSE ✕</button>
 <h1 style="--k:0">Anirudh Upadhyay</h1>
 <p class="sub" style="--k:1">Frontend Developer Intern · React, JavaScript, UI/UX<br>Hyderabad, India · +91 81068 08684 · anirudhu543@gmail.com<br>https://www.linkedin.com/in/anirudh-upadhyay-5916953a6/· github.com/anirudhu-ui</p>
 <h4 style="--k:2">Summary</h4><p style="--k:3">First-year CS student at Vardhaman College of Engineering (9.5 CGPA) who builds and ships responsive, animated React interfaces end to end, from Figma to live deployment. Built a voice-AI web app on Vercel, an Android UI in Jetpack Compose, and a React/GSAP video-captioning front end. Winner at IEEE YESIST12 2026 Prelims with team ZenOra; led large student teams under tight hackathon deadlines.</p>
 <h4 style="--k:4">Skills</h4><p style="--k:5"><b>Frontend:</b> React, JavaScript (ES6+), TypeScript, HTML5, CSS3, GSAP, Vite, responsive design<br><b>Design:</b> Figma, Material 3, AI-assisted UI design and debugging<br><b>Mobile UI:</b> Android, Jetpack Compose (Kotlin)<br><b>Backend/tools:</b> Firebase/Firestore, Flask, REST APIs, Git/GitHub, Vercel, Railway, Docker, Playwright<br><b>Also:</b> Python, Java, C, C++</p>
 <h4 style="--k:6">Projects</h4>
 <ul style="--k:7"><li><b>Adhya</b> — voice AI insurance advisor (React, GSAP, Flask, Firebase, Groq Llama 3.1). Real-time STT/TTS tuned for Indian accents; deployed on Vercel + Railway; fixed production CORS/env/timeout issues; hardened after security audit.</li>
 <li><b>Video Transcription &amp; Captioning Pipeline</b> (AMD Developer Hackathon, in progress) — React/GSAP front end with faster-whisper + Fireworks AI.</li>
 <li><b>TrustLens</b> (Smart India Hackathon 2026) — Android UI in Compose/Material 3: onboarding, permissions, call-warning banner, trusted-circle alerts, call history; fixed web AudioWorklet/VAD bugs. Team of 5.</li>
 <li><b>RecruitFlowAI</b> — Flask UI with deduplicated resume library, batch of 20 resumes; 12-agent LangGraph pipeline with human-in-the-loop email approval.</li>
 <li><b>FinShield Crisis Manager</b> (Lead Architect, Agentforce 2026) — AI agent detecting card fraud and issuing a locked single-use virtual card; schema, Flow, HTTP Callout in 24 hours.</li>
 <li><b>Other:</b> email-triage-env (RL environment on OpenEnv), Coding Agent (Playwright + Groq).</li></ul>
 <h4 style="--k:8">Education</h4><p style="--k:9">Vardhaman College of Engineering, Hyderabad — B.Tech CSE, Aug 2025 – Apr 2029 (expected), 9.5 CGPA till Sem 2</p>
 <h4 style="--k:10">Achievements &amp; Leadership</h4>
 <ul style="--k:11"><li>Winner, IEEE YESIST12 2026 Prelims (VCEH), team ZenOra — Grand Finale in Indonesia</li><li>Open-source contributor, GSSoC'26 (AI &amp; Agents, Web Dev)</li><li>Vice President, VCE Gaming Club</li><li>School Captain (1,200+ students) and Cultural Club Lead (2 yrs), St. George's Grammar School</li></ul>
</div></div>

<script>

const $=s=>document.querySelector(s),st=[...document.querySelectorAll('.st')],N=st.length,RM=matchMedia('(prefers-reduced-motion:reduce)').matches;
const max=()=>Math.max(1,document.documentElement.scrollHeight-innerHeight);
const goto=i=>scrollTo({top:i/(N-1)*max(),behavior:'smooth'});
const hud=$('#hud');
st.forEach((s,i)=>{if(i){const l=document.createElement('i');hud.appendChild(l)}const b=document.createElement('button');b.className='nd';b.innerHTML='<span>'+(i+1)+'</span>';b.setAttribute('aria-label','Go to '+s.dataset.n);b.onclick=()=>goto(i);hud.appendChild(b)});
const nds=[...hud.querySelectorAll('.nd')],bars=[...hud.querySelectorAll('i')];
document.querySelector('[data-go]').onclick=e=>{e.preventDefault();goto(1)};
/* three.js */
let R,S,C,objs=[];
if(window.THREE){
 R=new THREE.WebGLRenderer({canvas:$('#bg'),antialias:true});R.setPixelRatio(Math.min(devicePixelRatio,2));
 S=new THREE.Scene();S.background=new THREE.Color(0xf3ede1);S.fog=new THREE.Fog(0xf3ede1,10,120);
 C=new THREE.PerspectiveCamera(65,1,.1,300);
 const cols=[0xe4572e,0xe9b44c,0x2b4a7a],L=N*34;
 const geos=[new THREE.IcosahedronGeometry(2,0),new THREE.OctahedronGeometry(2.2),new THREE.BoxGeometry(3,3,3),new THREE.TorusGeometry(2,.5,8,16)];
 for(let i=0;i<22;i++){const m=new THREE.Mesh(geos[i%4],new THREE.MeshBasicMaterial({color:cols[i%3],wireframe:true}));
  const a=Math.random()*6.28,r=9+Math.random()*16;m.position.set(Math.cos(a)*r,Math.sin(a)*r*.6,-Math.random()*L);m.userData.s=(Math.random()-.5)*.02;objs.push(m);S.add(m)}
 const pg=new THREE.BufferGeometry(),pa=[];for(let i=0;i<450;i++)pa.push((Math.random()-.5)*90,(Math.random()-.5)*60,-Math.random()*L-20);
 pg.setAttribute('position',new THREE.Float32BufferAttribute(pa,3));S.add(new THREE.Points(pg,new THREE.PointsMaterial({color:0x1d1a16,size:.18})));
 const g=new THREE.GridHelper(300,60,0xe4572e,0xd9cfba);g.position.y=-9;g.scale.z=1;S.add(g);
 const rs=()=>{R.setSize(innerWidth,innerHeight,false);C.aspect=innerWidth/innerHeight;C.updateProjectionMatrix()};addEventListener('resize',rs);rs();
}
/* scroll loop */
let p=0,tp=0,mx=0,my=0,lastY=scrollY,dist=0,lastMove=0,dir=1;
addEventListener('mousemove',e=>{mx=e.clientX/innerWidth-.5;my=e.clientY/innerHeight-.5});
addEventListener('scroll',()=>{const y=scrollY;tp=y/max();dist+=Math.abs(y-lastY);if(y!==lastY)dir=y>lastY?1:-1;lastY=y;lastMove=performance.now()});
const ch=$('#ch'),me=$('#me'),bub=$('#bub');let state='idle',counted=false,nm=$('#nm');
function tick(t){
 p+=(tp-p)*.08;const pos=p*(N-1);
 st.forEach((s,i)=>{const d=pos-i,a=Math.abs(d),o=Math.max(0,1-a*1.6);s.style.opacity=o;
  s.style.transform=RM?'none':`translate3d(${-d*9+mx*-20}px,${my*-12}px,${d*650}px) rotateY(${d*-22+mx*4}deg) rotateX(${my*-3}deg)`;
  s.classList.toggle('on',a<.35);s.style.visibility=o<.01?'hidden':'visible'});
 const cur=Math.round(pos);nds.forEach((n,i)=>{n.classList.toggle('on',i===cur);n.classList.toggle('done',i<cur)});
 bars.forEach((b,i)=>b.style.setProperty('--f',Math.min(1,Math.max(0,pos-i))));
 nm.textContent='LEVEL '+(cur+1)+' · '+st[cur].dataset.n;$('#xpb').parentNode.style.setProperty('--p',(p*100)+'%');$('#xpb').style.width=(p*100)+'%';
 if(!counted&&pos>1.7&&pos<2.4){counted=true;document.querySelectorAll('[data-c]').forEach(e=>{const v=+e.dataset.c,t0=performance.now();(function f(n){const k=Math.min(1,(n-t0)/1200);e.textContent=(v%1?(v*k).toFixed(1):Math.round(v*k)).toLocaleString()+(v==1200?'+':'');if(k<1)requestAnimationFrame(f)})(t0)})}
 if(C){C.position.z=-pos*34+4;C.position.x=mx*3;C.position.y=my*-2;C.rotation.z=mx*-.03;objs.forEach(m=>{m.rotation.x+=.004+m.userData.s;m.rotation.y+=.006});R.render(S,C)}
 /* character */
 if(state!=='act'){const mv=t-lastMove<140;ch.className=(mv?'walk':'idle')+(dir<0?' flip':'')}
 me.style.setProperty('--x',`calc(${4+p*92}% - ${p*110}px)`);me.classList.toggle('r',p>.55);
 requestAnimationFrame(tick)}
requestAnimationFrame(tick);
/* bubble */
setTimeout(()=>bub.classList.add('show'),1400);
/* resume */
const res=$('#res');
function openRes(){if(state==='act')return;state='act';ch.className='act';bub.innerHTML='TA-DA! ⚡<br>unlocking resume…';bub.classList.add('show');
 setTimeout(()=>{res.classList.add('open');$('#cl').focus()},RM?0:900)}
function closeRes(){res.classList.remove('open');state='idle';bub.innerHTML='📄 resume here!<br>click me →';ch.className='idle'}
ch.onclick=openRes;bub.onclick=openRes;bub.onkeydown=e=>{if(e.key==='Enter')openRes()};
$('#cl').onclick=closeRes;res.onclick=e=>{if(e.target===res)closeRes()};addEventListener('keydown',e=>{if(e.key==='Escape')closeRes()});
</script></body></html>
