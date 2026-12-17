<!doctype html>
<html lang="hy">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#eeeae3">
<title>Միլենա & Գևորգ — 10.01.2027</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;500;600&family=Noto+Serif+Armenian:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root{
 --paper:#f3f0ea;--paper2:#e7e3dc;--ink:#292725;--muted:#716c65;
 --charcoal:#454442;--line:#c9c3ba;--accent:#a49a8d;
 --serif:"Noto Serif Armenian",Georgia,serif;--display:"Cormorant Garamond",Georgia,serif;
 --max:780px;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--paper);color:var(--ink);font-family:var(--serif);font-weight:300}
button,input,select,textarea{font:inherit}
a{color:inherit}
.page{max-width:var(--max);margin:auto;background:var(--paper);overflow:hidden;box-shadow:0 0 70px #29272512}

.envelope-intro{
 display:none;
 position:fixed;
 inset:0;
 z-index:999;
 width:100%;
 height:100%;
 background:#eee8da;
 color:var(--ink);
 text-align:center;
 overflow:hidden;
 opacity:1;
 transition:opacity .35s ease;
}
.envelope-intro.is-open{display:block}
.envelope-intro.is-done{display:none}
.envelope-open{
 position:relative;
 width:100%;
 height:100%;
 padding:0;
 border:0;
 background:#eee8da;
 color:inherit;
 cursor:pointer;
 overflow:hidden;
}
.envelope-open:focus-visible{outline:2px solid #373f2c;outline-offset:-6px}
.envelope-art{
 --image:url("envelope.webp");
 --ratio:0.56825;
 --art-height:max(100vh,calc(100vw / var(--ratio)));
 position:absolute;
 left:50%;
 top:50%;
 width:max(100vw,calc(100vh * var(--ratio)));
 height:var(--art-height);
 transform:translate(-50%,-50%);
 background:#eee8da var(--image) center / contain no-repeat;
}
@media(min-aspect-ratio:1/1){
 .envelope-art{
  --image:url("envelope_lap.webp");
  --ratio:1.6;
 }
}
.envelope-panel{position:absolute;inset:0;opacity:0;pointer-events:none}
.envelope-panel::before{content:"";position:absolute;inset:0;background:#eee8da var(--image) center / contain no-repeat}
.envelope-pocket::before{clip-path:polygon(0 50%,100% 50%,100% 100%,0 100%)}
.envelope-flap{transform-origin:50% 50%}
.envelope-flap::before{clip-path:polygon(0 0,100% 0,100% 50%,0 50%)}
.envelope-missing{
 position:absolute;
 left:50%;
 top:42%;
 transform:translate(-50%,-50%);
 max-width:min(90vw,460px);
 padding:12px 16px;
 border:1px solid #b8b09e;
 background:#fcfaf2;
 color:#454442;
 font-size:13px;
 line-height:1.6;
}
.envelope-intro.is-opening .envelope-art{background:none}
.envelope-intro.is-opening .envelope-panel{opacity:1}
.envelope-intro.is-opening .envelope-flap{animation:flap-lift .85s cubic-bezier(.45,0,.22,1) forwards}
.envelope-intro.is-opening .envelope-pocket{animation:pocket-drop .85s cubic-bezier(.45,0,.28,1) .15s forwards}
.envelope-intro.is-closing{opacity:0}
@keyframes flap-lift{
 0%{transform:translateY(0);opacity:1}
 100%{transform:translateY(-45%);opacity:0}
}
@keyframes pocket-drop{
 0%{transform:translateY(0);opacity:1}
 100%{transform:translateY(55%);opacity:0}
}

.topbar{position:absolute;z-index:2;top:18px;left:0;right:0;display:flex;justify-content:flex-end;padding:0 22px}
.sound{width:44px;height:44px;flex:none;border:1px solid #ffffff9c;border-radius:50%;background:#f3f0eaad;color:#292725;cursor:pointer;font-size:18px}
.sound:focus-visible{outline:2px solid #292725;outline-offset:3px}
.sound-status{align-self:center;margin-inline-end:10px;padding:6px 10px;background:var(--paper);color:var(--ink);font-size:14px}
.hero{min-height:690px;position:relative;display:flex;align-items:flex-start;justify-content:center;text-align:center;padding:62px 24px 0;background:#bdbab5;isolation:isolate}
.hero:before{content:"";position:absolute;inset:0;z-index:-2;background-image:linear-gradient(180deg,#e8e5df40 0%,#77736d22 50%,#24232165 100%),url("958205839_1521678319840051_1328511862618916729_n.jpg");background-size:cover;background-position:center top;filter:grayscale(1)}
.hero:after{content:"";position:absolute;inset:0;z-index:-1;background:linear-gradient(180deg,#f3f0ea8c 0%,transparent 34%,transparent 72%,#25242270 100%)}
.hero-title{font:italic 400 clamp(42px,8vw,72px)/.9 var(--display);letter-spacing:.015em;color:#282624;text-shadow:0 1px 10px #f4f1eb88}
.hero-title span{display:block;font-size:.72em;margin-top:10px}
.hero-date{margin-top:22px;font:500 14px var(--display);letter-spacing:.35em;color:#2c2a27}
.hero-bottom{position:absolute;bottom:32px;left:0;right:0;color:#fff;text-shadow:0 1px 8px #111}
.hero-bottom p{font:italic 23px var(--display);margin:0 0 10px}
.scroll-cue{display:inline-block;border:solid #fff;border-width:0 1px 1px 0;padding:9px;transform:rotate(45deg);animation:float 1.8s ease-in-out infinite}
@keyframes float{0%,100%{transform:translateY(0) rotate(45deg)}50%{transform:translateY(7px) rotate(45deg)}}
section{padding:66px clamp(22px,7vw,66px);text-align:center}
.kicker{font:500 12px var(--display);letter-spacing:.22em;text-transform:uppercase;color:var(--accent)}
h2{font:400 clamp(27px,5vw,39px)/1.3 var(--serif);margin:12px 0 20px}
.copy{max-width:550px;margin:0 auto;color:#625d56;font-size:14px;line-height:2}
.ornament{display:flex;align-items:center;justify-content:center;gap:14px;margin:25px auto 0;color:#a69c8f;font:20px var(--display)}
.ornament:before,.ornament:after{content:"";width:45px;height:1px;background:var(--line)}
.countdown{background:var(--charcoal);color:#f4f0e9;padding:44px 20px}
.countdown h2{font:italic 400 27px var(--display);margin:0 0 25px}
.count-grid{display:flex;justify-content:center;gap:clamp(18px,7vw,60px)}
.count-grid strong{display:block;font:400 clamp(30px,6vw,42px) var(--display)}
.count-grid span{font-size:11px;color:#d0cbc3;letter-spacing:.12em}
.schedule{background:#f8f6f1}
.events{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:34px}
.event{padding:18px 8px;border-top:1px solid var(--line)}
.event .symbol{font:28px var(--display);color:#8f867b}
.event time{display:block;font:500 24px var(--display);margin:8px 0}
.event p{font-size:12px;line-height:1.7;color:var(--muted);margin:0}
.location{display:grid;grid-template-columns:1.05fr .95fr;text-align:left;padding:0;background:var(--paper2)}
.map-wrap{min-height:280px;position:relative;overflow:hidden;background:var(--paper2)}
.map-wrap iframe{position:absolute;inset:0;width:100%;height:100%;border:0;filter:grayscale(100%) contrast(1.03)}.location-info{padding:38px 28px;align-self:center}
.location-info h2{font-size:25px}
.location-info p{font-size:13px;line-height:1.8;color:var(--muted)}
.outline-btn{display:inline-flex;align-items:center;justify-content:center;min-height:46px;padding:0 22px;border:1px solid #777168;text-decoration:none;font-size:12px;margin-top:10px;transition:.2s}
.outline-btn:hover{background:var(--charcoal);color:white}
.gallery{background:var(--charcoal);color:var(--paper)}
.gallery .kicker{color:#c9c0b4}
.gallery-grid{display:grid;grid-template-columns:1fr 1.2fr 1fr;gap:10px;margin-top:28px}
.gallery-tile{min-height:190px;position:relative;background:#595550}
.gallery-tile img{position:absolute;inset:0;display:block;width:100%;height:100%;object-fit:cover;object-position:center 27%;filter:grayscale(1)}
.gallery-tile:nth-child(2){min-height:220px;margin-top:-14px}
.faq{max-width:600px;margin:30px auto 0;text-align:left}
details{border-bottom:1px solid var(--line);padding:17px 2px}
summary{cursor:pointer;list-style:none;font-size:13px;display:flex;justify-content:space-between;gap:12px}
summary:after{content:"＋";font-family:var(--display);font-size:18px;color:#837b70}
details[open] summary:after{content:"−"}
details p{font-size:12px;line-height:1.8;color:var(--muted);padding:8px 0 0}
.rsvp{background:linear-gradient(120deg,#e6e2dc,#f3f0ea);position:relative}
.form{max-width:460px;margin:28px auto 0;text-align:left;position:relative}
label{display:block;font-size:12px;margin:15px 0 7px}
input,select,textarea{width:100%;min-height:48px;padding:12px 14px;border:1px solid #a9a298;background:#ffffffa8;color:var(--ink);border-radius:0;outline:none;font-size:13px}
input:focus,select:focus,textarea:focus{border-color:#454442;box-shadow:0 0 0 2px #45444220}
textarea{min-height:90px;resize:vertical}
.submit{width:100%;min-height:50px;margin-top:22px;border:1px solid var(--charcoal);background:var(--charcoal);color:#fff;letter-spacing:.12em;font-size:12px;cursor:pointer;transition:background .2s}
.submit:hover{background:#252422}
.notice{min-height:25px;text-align:center;font-size:12px;color:#565149;margin-top:14px}
.footer{background:var(--charcoal);color:var(--paper);padding:55px 20px;text-align:center}
.footer .signature{font:italic 400 clamp(40px,8vw,60px)/1 var(--display)}
.footer .date{font:13px var(--display);letter-spacing:.3em;margin-top:18px;color:#d0c8bd}
.footer p{font-size:12px;color:#d0c8bd;margin-top:28px}
.fade{opacity:0;transform:translateY(18px);transition:opacity .7s ease,transform .7s ease}
.fade.in{opacity:1;transform:none}
@media(max-width:620px){
 .hero{min-height:620px;padding-top:56px}
 .events{grid-template-columns:1fr;gap:0}
 .event{display:grid;grid-template-columns:42px 72px 1fr;align-items:center;text-align:left;gap:10px;padding:15px 0}
 .event time{margin:0}
 .location{grid-template-columns:1fr}
 .map-wrap{min-height:220px}
 .location-info{padding:34px 26px;text-align:center}
 .gallery-grid{grid-template-columns:1fr 1fr}
 .gallery-tile{min-height:145px}
 .gallery-tile:nth-child(2){min-height:145px;margin:0}
 .gallery-tile:nth-child(3){grid-column:1/-1}
 section{padding-top:55px;padding-bottom:55px}
}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}*,*:before,*:after{animation:none!important;transition:none!important}.fade{opacity:1;transform:none}}
</style>
</head>
<body>
<div class="envelope-intro is-open" id="envelopeIntro" role="dialog" aria-modal="true" aria-label="Նշանադրության հրավեր՝ սեղմեք բացելու համար">
 <button class="envelope-open" id="openEnvelope" type="button" autofocus aria-label="Բացել հրավերը">
  <span class="envelope-art" id="envelopeArt" aria-hidden="true">
   <span class="envelope-panel envelope-pocket"></span>
   <span class="envelope-panel envelope-flap"></span>
  </span>
  <span class="envelope-missing" id="envelopeMissing" hidden></span>
 </button>
</div>
<div class="page">
 <header class="hero" id="top" tabindex="-1">
  <div class="topbar"><span class="sound-status" id="soundStatus" role="status" hidden></span><button type="button" class="sound" id="sound" aria-label="Երաժշտություն" aria-pressed="false" title="Երաժշտություն">♫</button></div>
  <div><div class="hero-title">Միլենա <span>&amp; Գևորգ</span></div><div class="hero-date">10 · 01 · 2027</div></div>
  <div class="hero-bottom"><p>Սիրով հրավիրում ենք ձեզ</p><a class="scroll-cue" href="#welcome" aria-label="Իջնել ներքև"></a></div>
 </header>

 <section id="welcome" class="fade">
  <div class="kicker">Սիրելի՛ հյուրեր</div>
  <h2>Սիրով սպասում ենք ձեզ</h2>
  <p class="copy">Մեր կյանքի ամենակարևոր օրը ցանկանում ենք կիսել ձեզ հետ։ Սրտանց հրավիրում ենք միանալու մեզ՝ նշելու մեր սիրո և նոր ընտանիքի սկիզբը։ Ձեր ներկայությունը մեզ համար ամենաթանկ նվերն է։</p>
  <div class="ornament">❀</div>
 </section>

 <section class="countdown fade">
  <h2>Մնացել է մինչև մեր օրը</h2>
  <div class="count-grid">
   <div><strong id="days">—</strong><span>ՕՐ</span></div>
   <div><strong id="hours">—</strong><span>ԺԱՄ</span></div>
   <div><strong id="minutes">—</strong><span>ՐՈՊԵ</span></div>
   <div><strong id="seconds">—</strong><span>ՎԱՅՐԿՅԱՆ</span></div>
  </div>
 </section>

 <section class="schedule fade">
  <div class="kicker">Միասին անցկացնենք այս օրը</div><h2>Օրվա ծրագիրը</h2>
  <div class="events">
   <div class="event"><div class="symbol">♡</div><time>14:00</time><p>Հյուրերի դիմավորում<br>Sun Garden ռեստորան</p></div>
   <div class="event"><div class="symbol">♧</div><time>16:00</time><p>Հարսանեկան արարողություն<br>Sun Garden ռեստորան</p></div>
   <div class="event"><div class="symbol">✧</div><time>18:00</time><p>Տոնական երեկո<br>Sun Garden ռեստորան</p></div>
  </div>
 </section>

 <section class="location fade" id="location">
  <div class="map-wrap">
   <iframe
    title="Sun Garden restaurant on Google Maps"
    src="https://www.google.com/maps?q=Sun+Garden+restaurant&output=embed"
    loading="lazy"
    referrerpolicy="no-referrer-when-downgrade"
    allowfullscreen></iframe>
  </div>
  <div class="location-info">
   <div class="kicker">Որտե՞ղ ենք հանդիպելու</div>
   <h2>Sun Garden ռեստորան</h2>
   <p>Սպասում ենք ձեզ Sun Garden ռեստորանում՝ միասին նշելու մեր տոնը։</p>
   <a class="outline-btn" href="https://www.google.com/maps/search/?api=1&query=Sun+Garden+restaurant" target="_blank" rel="noopener noreferrer">Բացել Google Maps-ում</a>
  </div>
 </section>

 <section class="gallery fade">
  <div class="kicker">Մեր սիրո պատմությունը</div><h2>Հիշողություններ</h2>
  <div class="gallery-grid">
   <div class="gallery-tile"><img src="958205839_1521678319840051_1328511862618916729_n.jpg" alt="Միլենան և Գևորգը" loading="lazy"></div>
   <div class="gallery-tile" aria-hidden="true"><img src="958205839_1521678319840051_1328511862618916729_n.jpg" alt="" loading="lazy"></div>
   <div class="gallery-tile" aria-hidden="true"><img src="958205839_1521678319840051_1328511862618916729_n.jpg" alt="" loading="lazy"></div>
  </div>
 </section>

 <section class="fade">
  <div class="kicker">Օգտակար տեղեկություն</div><h2>Հաճախ տրվող հարցեր</h2>
  <div class="faq">
   <details><summary>Ի՞նչ հագուստ ընտրել։</summary><p>Հագուստի վերաբերյալ դրես-կոդը կհրապարակվի ավելի ուշ։</p></details>
   <details><summary>Կարո՞ղ եմ գալ ուղեկցի հետ։</summary><p>Խնդրում ենք RSVP ձևում նշել հյուրերի ընդհանուր քանակը։</p></details>
   <details><summary>Մինչև ե՞րբ հաստատել մասնակցությունը։</summary><p>Խնդրում ենք պատասխանել մինչև 20.12.2026։</p></details>
  </div>
 </section>

 <section class="rsvp fade" id="rsvp">
  <div class="kicker">Խնդրում ենք պատասխանել</div><h2 style="font:400 40px var(--display);letter-spacing:.22em">RSVP</h2>
  <p class="copy">Խնդրում ենք հաստատել ձեր մասնակցությունը մինչև 20.12.2026։</p>
  <form class="form" id="rsvpForm" action="https://formsubmit.co/momente.digital@gmail.com" method="POST">
   <input type="hidden" name="_subject" value="Միլենա և Գևորգ — Նոր RSVP պատասխան">
   <input type="hidden" name="_captcha" value="false">
   <input type="hidden" name="_template" value="table">
   <label for="guest">Անուն և ազգանուն *</label><input id="guest" name="Անուն և ազգանուն" autocomplete="name" required placeholder="Ձեր անունը և ազգանունը">
   <label for="attend">Մասնակցություն *</label><select id="attend" name="Մասնակցություն" required><option value="">Ընտրեք պատասխանը</option><option>Այո, սիրով կմասնակցեմ</option><option>Ցավոք, չեմ կարողանա</option></select>
   <label for="party">Հյուրերի քանակը</label><select id="party" name="Հյուրերի քանակ"><option>1</option><option>2</option><option>3</option><option>4</option></select>
   <label for="message">Մեկնաբանություն (ըստ ցանկության)</label><textarea id="message" name="Մեկնաբանություն" placeholder="Ձեր հաղորդագրությունը"></textarea>
   <button class="submit" type="submit">ՀԱՍՏԱՏԵԼ ՄԱՍՆԱԿՑՈՒԹՅՈՒՆԸ</button>
   <div class="notice" id="notice" aria-live="polite"></div>
  </form>
 </section>

 <footer class="footer"><div class="signature">Միլենա &amp; Գևորգ</div><div class="date">10 · 01 · 2027</div><div class="ornament">❀</div><p>Շնորհակալ ենք, որ մեզ հետ եք։</p></footer>
</div>
<audio id="audio" src="Shape Of My Heart - Sting.m4a" preload="none" loop></audio>
<script>
const envelopeIntro = document.getElementById('envelopeIntro');
const openEnvelope = document.getElementById('openEnvelope');
const envelopeMissing = document.getElementById('envelopeMissing');
let fadeTimer;
let finishTimer;

function getEnvelopeSrc() {
 return window.matchMedia('(min-aspect-ratio: 1/1)').matches
  ? 'envelope_lap.webp'
  : 'envelope.webp';
}

function checkEnvelopeImage() {
 if (!envelopeMissing) return;
 const src = getEnvelopeSrc();
 const probe = new Image();
 probe.onload = () => {
  envelopeMissing.hidden = true;
 };
 probe.onerror = () => {
  envelopeMissing.hidden = false;
  envelopeMissing.textContent = `Չգտնվեց «${src}» նկարը HTML ֆայլի պանակում։ Սեղմեք էկրանին՝ հրավերը բացելու համար։`;
 };
 probe.src = src;
}

function finishEnvelope() {
 clearTimeout(fadeTimer);
 clearTimeout(finishTimer);
 document.documentElement.style.overflow = '';
 envelopeIntro.classList.remove('is-open', 'is-opening', 'is-closing');
 envelopeIntro.classList.add('is-done');
 document.getElementById('top')?.focus({ preventScroll: true });
}

openEnvelope?.addEventListener('click', () => {
 if (!envelopeIntro || envelopeIntro.classList.contains('is-opening')) return;

 if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
  finishEnvelope();
  return;
 }

 envelopeIntro.classList.add('is-opening');
 openEnvelope.disabled = true;
 fadeTimer = setTimeout(() => {
  envelopeIntro.classList.add('is-closing');
 }, 950);
 finishTimer = setTimeout(finishEnvelope, 1320);
});

window.addEventListener('resize', checkEnvelopeImage);

if (envelopeIntro) {
 document.documentElement.style.overflow = 'hidden';
 envelopeIntro.classList.add('is-open');
 checkEnvelopeImage();
}

const wedding = new Date('2027-01-10T14:00:00');
function updateCountdown(){
 const ms=Math.max(0,wedding-Date.now()), day=86400000;
 const values={days:Math.floor(ms/day),hours:Math.floor(ms%day/3600000),minutes:Math.floor(ms%3600000/60000),seconds:Math.floor(ms%60000/1000)};
 Object.entries(values).forEach(([id,n])=>document.getElementById(id).textContent=String(n).padStart(2,'0'));
}
updateCountdown();setInterval(updateCountdown,1000);
const observer=new IntersectionObserver(entries=>entries.forEach(e=>{if(e.isIntersecting){e.target.classList.add('in');observer.unobserve(e.target)}}),{threshold:.12});
document.querySelectorAll('.fade').forEach(el=>observer.observe(el));
const audio=document.getElementById('audio'),sound=document.getElementById('sound'),soundStatus=document.getElementById('soundStatus');
function setSoundPlaying(playing){
 sound.setAttribute('aria-pressed',String(playing));sound.textContent=playing?'Ⅱ':'♫';
}
function reportSoundError(){
 setSoundPlaying(false);soundStatus.hidden=false;soundStatus.textContent='Չհաջողվեց միացնել երաժշտությունը։';
}
audio.addEventListener('playing',()=>{setSoundPlaying(true);soundStatus.hidden=true;});
audio.addEventListener('pause',()=>setSoundPlaying(false));
audio.addEventListener('error',reportSoundError);
sound.addEventListener('click',async()=>{
 if(!audio.paused){audio.pause();return;}
 soundStatus.hidden=true;
 try{await audio.play();}catch(error){if(error.name!=='AbortError')reportSoundError();}
});
document.getElementById('rsvpForm').addEventListener('submit',async (e)=>{
 e.preventDefault();
 const form = e.currentTarget;
 const notice = document.getElementById('notice');
 const btn = form.querySelector('.submit');

 if (location.protocol === 'file:') {
  notice.textContent = 'Տեղային (file://) բացման դեպքում AJAX ուղարկումը կարող է չաշխատել։ Ուղարկվում է…';
  form.submit();
  return;
 }

 btn.disabled = true;
 notice.textContent = 'Ուղարկվում է…';

 const controller = new AbortController();
 const timeout = setTimeout(() => controller.abort(), 10000);

 try {
  const response = await fetch('https://formsubmit.co/ajax/momente.digital@gmail.com', {
   method: 'POST',
   headers: { 'Accept': 'application/json' },
   body: new FormData(form),
   signal: controller.signal
  });

  const data = await response.json().catch(() => ({}));

  if (response.ok) {
   notice.textContent = 'Շնորհակալություն։ Ձեր պատասխանը հաջողությամբ ուղարկվեց։';
   form.reset();
  } else {
   notice.textContent = data.message || 'Չհաջողվեց ուղարկել։ Խնդրում ենք կրկին փորձել։';
  }
 } catch (err) {
  notice.textContent = err.name === 'AbortError'
   ? 'Սերվերը չի պատասխանում։ Փորձեք կրկին կամ բացեք կայքը սերվերի միջոցով։'
   : 'Կապի սխալ։ Ստուգեք ինտերնետը և կրկին փորձեք։';
 } finally {
  clearTimeout(timeout);
  btn.disabled = false;
 }
});
</script>
</body>
</html>
