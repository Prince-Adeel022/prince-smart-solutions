# prince-smart-solutions
from pathlib import Path

html = r'''<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#071a33">
<meta name="description" content="Prince Smart Solutions — plumbing, electrical, CCTV and networking services in Saghar, Pakistan.">
<title>Prince Smart Solutions | Saghar</title>
<style>
:root{--navy:#071a33;--blue:#1264d8;--cyan:#39c4dc;--ink:#132238;--muted:#65758b;--light:#f3f7fc}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;font-family:Arial,Helvetica,sans-serif;color:var(--ink);line-height:1.6}a{color:inherit;text-decoration:none}.wrap{width:min(1120px,92%);margin:auto}
header{background:rgba(7,26,51,.97);color:#fff;position:sticky;top:0;z-index:10;border-bottom:1px solid #ffffff20}.nav{min-height:72px;display:flex;align-items:center;justify-content:space-between;gap:20px}.brand{font-weight:800;letter-spacing:1px;font-size:19px}.brand span{color:var(--cyan)}nav{display:flex;gap:22px;font-size:14px;color:#dce8f7}nav a:hover{color:var(--cyan)}
.hero{background:radial-gradient(circle at 80% 25%,#174d87 0,transparent 32%),linear-gradient(120deg,#071a33,#0b2b50 70%,#103c65);color:white;padding:100px 0 92px}.hero-grid{display:grid;grid-template-columns:1.3fr .7fr;align-items:center;gap:40px}.eyebrow{color:var(--cyan);font-weight:700;text-transform:uppercase;letter-spacing:2px;font-size:12px}h1{font-size:clamp(38px,6vw,68px);line-height:1.05;margin:15px 0 20px;letter-spacing:-2px}.hero p{max-width:620px;color:#d6e4f4;font-size:18px}.actions{display:flex;gap:13px;flex-wrap:wrap;margin-top:28px}.btn{display:inline-flex;padding:13px 20px;border-radius:8px;font-weight:700;background:var(--cyan);color:#06203b}.btn.alt{background:transparent;border:1px solid #ffffff80;color:white}.hero-card{border:1px solid #ffffff35;background:#ffffff12;padding:28px;border-radius:18px}.hero-card strong{font-size:46px;display:block;color:var(--cyan)}.hero-card p{font-size:15px;margin:0}
section{padding:76px 0}.section-head{text-align:center;max-width:680px;margin:0 auto 38px}.section-head h2{font-size:34px;margin:0 0 10px;color:var(--navy)}.section-head p{color:var(--muted);margin:0}.services{background:var(--light)}.cards{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}.card{background:white;padding:25px;border:1px solid #e4ebf4;border-radius:14px;box-shadow:0 8px 24px #0b2b5008}.icon{width:48px;height:48px;border-radius:12px;background:#e7f3ff;display:grid;place-items:center;font-size:23px;margin-bottom:15px}.card h3{margin:0 0 8px;color:var(--navy)}.card p{margin:0;color:var(--muted);font-size:14px}
.about-grid{display:grid;grid-template-columns:1fr 1fr;gap:45px;align-items:center}.about-panel{background:var(--navy);color:#fff;padding:34px;border-radius:18px}.about-panel h3{font-size:25px;margin-top:0}.about-panel p{color:#d2deed}.check{padding:0;list-style:none}.check li{margin:10px 0}.check li:before{content:"✓";color:var(--cyan);font-weight:bold;margin-right:10px}
.contact{background:linear-gradient(120deg,#071a33,#103c65);color:#fff}.contact .section-head h2{color:white}.contact .section-head p{color:#d3dfef}.contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:22px}.contact-box{padding:25px;border:1px solid #ffffff30;border-radius:14px;background:#ffffff0d}.contact-box h3{margin-top:0}.contact-box p{color:#d6e4f4}.contact-box a:not(.btn){color:var(--cyan);font-weight:700}footer{background:#041326;color:#b9c8da;text-align:center;padding:22px;font-size:13px}
@media(max-width:850px){.cards{grid-template-columns:repeat(2,1fr)}.hero-grid,.about-grid,.contact-grid{grid-template-columns:1fr}.hero{padding:75px 0}.hero-card{max-width:360px}}@media(max-width:560px){nav{gap:12px;font-size:12px;flex-wrap:wrap;justify-content:flex-end}.nav{padding:12px 0}.brand{font-size:16px}.cards{grid-template-columns:1fr}.section-head h2{font-size:29px}section{padding:58px 0}}
</style>
</head>
<body>
<header><div class="wrap nav"><a class="brand" href="#">PRINCE <span>SMART SOLUTIONS</span></a><nav><a href="#home">Home</a><a href="#services">Services</a><a href="#about">About</a><a href="#contact">Contact</a></nav></div></header>
<main>
<section class="hero" id="home"><div class="wrap hero-grid"><div><div class="eyebrow">Reliable technical services · Saghar</div><h1>Smart solutions<br>for your home &amp; business.</h1><p>Professional plumbing, electrical, CCTV security and networking services — practical work, dependable support and solutions made around your needs.</p><div class="actions"><a class="btn" href="https://wa.me/923335927022?text=Assalam-o-Alaikum%2C%20I%20need%20your%20services." target="_blank" rel="noopener">Contact on WhatsApp</a><a class="btn alt" href="#services">Explore services</a></div></div><div class="hero-card"><strong>4-in-1</strong><p>Plumbing · Electrical · CCTV · Networking<br><br>One reliable point of contact for essential home and business services.</p></div></div></section>
<section class="services" id="services"><div class="wrap"><div class="section-head"><h2>Our Services</h2><p>Technical services for homes, shops and workplaces in and around Saghar.</p></div><div class="cards">
<article class="card"><div class="icon">🔧</div><h3>Plumbing</h3><p>Water lines, taps, sanitary fittings, leakage checks and plumbing installation or repair.</p></article>
<article class="card"><div class="icon">⚡</div><h3>Electrical</h3><p>Wiring, lights, switches, distribution boards and electrical installation or troubleshooting.</p></article>
<article class="card"><div class="icon">📹</div><h3>CCTV &amp; Security</h3><p>Camera installation, DVR setup, remote viewing configuration and maintenance.</p></article>
<article class="card"><div class="icon">🌐</div><h3>Networking</h3><p>Router setup, network cabling, connectivity support and basic network solutions.</p></article>
</div></div></section>
<section id="about"><div class="wrap about-grid"><div><div class="eyebrow">About our business</div><h2 style="font-size:34px;color:#071a33;line-height:1.2">Practical work. Clear communication. Reliable service.</h2><p style="color:#65758b">Prince Smart Solutions brings essential plumbing, electrical, CCTV and networking services together under one name. We aim to understand the job, explain the solution and complete the work with care.</p></div><div class="about-panel"><h3>Why contact us?</h3><ul class="check"><li>Multiple technical services in one place</li><li>Support for homes and small businesses</li><li>Direct WhatsApp contact</li><li>Local service based in Saghar</li></ul></div></div></section>
<section class="contact" id="contact"><div class="wrap"><div class="section-head"><h2>Let's discuss your project</h2><p>Contact us for service details, a visit or a quotation.</p></div><div class="contact-grid"><div class="contact-box"><h3>Contact details</h3><p>WhatsApp: <a href="https://wa.me/923335927022">0333 5927022</a><br>Phone: <a href="tel:+923115742456">0311 5742456</a></p><p>Location: Opposite Jinazey Gah, Saghar, Pakistan</p><p>Business: Prince Smart Solutions</p></div><div class="contact-box"><h3>WhatsApp booking</h3><p>Send a message and tell us what service you need. We will discuss the details with you.</p><a class="btn" href="https://wa.me/923335927022?text=Assalam-o-Alaikum%2C%20I%20want%20to%20ask%20about%20a%20service." target="_blank" rel="noopener">Message us now</a></div></div></div></section>
</main>
<footer>© 2026 Prince Smart Solutions · Saghar, Pakistan</footer>
</body></html>'''
Path("/mnt/data/index.html").write_text(html, encoding="utf-8")
print("Created /mnt/data/index.html")
