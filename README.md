<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JobShield AI | Safer Job Search</title>
<style>
:root{--bg:#080d18;--panel:#111a2b;--panel2:#162238;--text:#edf4ff;--muted:#9aabc4;--cyan:#35d5e8;--blue:#647bff;--green:#38d99b;--yellow:#ffc65c;--red:#ff6b7d}
*{box-sizing:border-box}body{margin:0;font-family:Inter,Segoe UI,Arial,sans-serif;background:radial-gradient(circle at 80% 0%,#14294b 0,transparent 32%),var(--bg);color:var(--text)}
header{display:flex;justify-content:space-between;align-items:center;padding:22px 7%;border-bottom:1px solid #ffffff12;position:sticky;top:0;background:#080d18eF;backdrop-filter:blur(12px);z-index:5}
.logo{font-size:21px;font-weight:800;letter-spacing:.3px}.logo span{color:var(--cyan)}.shield{display:inline-grid;place-items:center;width:35px;height:35px;border-radius:11px;background:linear-gradient(135deg,var(--cyan),var(--blue));margin-right:9px;color:#071321}
nav a{color:var(--muted);text-decoration:none;margin-left:25px;font-size:14px}nav a:hover{color:var(--cyan)}
.hero{padding:75px 7% 48px;display:grid;grid-template-columns:1.15fr .85fr;gap:45px;align-items:center}
.badge{display:inline-block;border:1px solid #35d5e855;color:var(--cyan);background:#35d5e811;border-radius:30px;padding:8px 13px;font-size:12px;font-weight:700}
h1{font-size:clamp(38px,5vw,64px);line-height:1.05;margin:20px 0}h1 em{font-style:normal;color:var(--cyan)}.lead{color:var(--muted);font-size:17px;line-height:1.7;max-width:590px}
.actions{display:flex;gap:13px;margin-top:27px;flex-wrap:wrap}.btn{border:0;border-radius:11px;padding:13px 20px;font-weight:750;cursor:pointer;text-decoration:none;display:inline-block}.primary{background:linear-gradient(100deg,var(--cyan),#6e8cff);color:#071321}.secondary{border:1px solid #ffffff2b;color:var(--text);background:#ffffff08}
.hero-card{background:linear-gradient(145deg,#172742,#10192a);border:1px solid #ffffff18;border-radius:22px;padding:25px;box-shadow:0 25px 70px
#0006}.card-top{display:flex;justify-content:space-between;color:var(--muted);font-size:13px}.score-ring{width:145px;height:145px;border-radius:50%;margin:25px auto 15px;display:grid;place-items:center;background:conic-gradient(var(--green) 0 76%,#ffffff16 76%);position:relative}.score-ring:before{content:"";position:absolute;inset:10px;background:#142238;border-radius:50%}.score{position:relative;text-align:center;font-size:35px;font-weight:800}.score small{display:block;font-size:11px;color:var(--muted);font-weight:500}.signal{display:flex;justify-content:space-between;border-top:1px solid #ffffff12;padding:13px 0;font-size:13px}.ok{color:var(--green)}
section{padding:45px 7%}.section-title{text-align:center;font-size:30px;margin:0 0 10px}.section-sub{text-align:center;color:var(--muted);margin:0 auto 30px;max-width:620px;line-height:1.6}
.scanner{max-width:900px;margin:auto;background:var(--panel);border:1px solid #ffffff18;border-radius:20px;padding:28px;box-shadow:0 20px 60px #0004}
label{display:block;font-size:14px;font-weight:700;margin:16px 0 8px}input,textarea{width:100%;background:#091222;border:1px solid #ffffff20;border-radius:10px;padding:14px;color:var(--text);font:inherit;outline:none}input:focus,textarea:focus{border-color:var(--cyan)}textarea{min-height:145px;resize:vertical}.scan-btn{width:100%;margin-top:18px;font-size:15px}
.result{display:none;margin-top:22px;background:#091525;border:1px solid #ffffff1b;border-radius:14px;padding:20px}.result h3{margin:0 0 10px}.risk{font-size:22px;font-weight:800;margin:8px 0}.result ul{padding-left:20px;color:var(--muted);line-height:1.8}.note{color:var(--muted);font-size:12px;line-height:1.6;margin-top:14px}
.features{display:grid;grid-template-columns:repeat(3,1fr);gap:17px}.feature{background:var(--panel);border:1px solid #ffffff13;border-radius:16px;padding:22px}.icon{font-size:25px}.feature h3{margin:13px 0 8px}.feature p{color:var(--muted);font-size:14px;line-height:1.6;margin:0}
.steps{display:grid;grid-template-columns:repeat(4,1fr);gap:13px}.step{background:var(--panel2);border-radius:14px;padding:19px}.num{color:var(--cyan);font-weight:900;font-size:22px}.step p{color:var(--muted);font-size:13px;line-height:1.5}
footer{padding:28px 7%;border-top:1px solid #ffffff14;color:var(--muted);font-size:13px;display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap}
@media(max-width:800px){nav{display:none}.hero{grid-template-columns:1fr;padding-top:50px}.features{grid-template-columns:1fr 1fr}.steps{grid-template-columns:1fr 1fr}}
@media(max-width:520px){.features,.steps{grid-template-columns:1fr}.scanner{padding:18px}header{padding:17px 5%}section{padding:35px 5%}.hero{padding:45px 5%}}
</style>
</head>
<body>
<header>
  <div class="logo"><span class="shield">✓</span>JobShield <span>AI</span></div>
  <nav><a href="#features">Features</a><a href="#scanner">Scan a Job</a><a href="#how">How it works</a></nav>
</header>
<main>
<section class="hero">
  <div>
    <span class="badge">✦ SMART JOB SAFETY PLATFORM</span>
    <h1>Find opportunities.<br><em>Avoid job scams.</em></h1>
    <p class="lead">Your AI-powered job safety companion. Check job descriptions for warning signs, understand potential risks, and make more informed decisions before you apply.</p>
    <div class="actions"><a class="btn primary" href="#scanner">Scan a Job Now →</a><a class="btn secondary" href="#features">Explore Features</a></div>
  </div>
  <div class="hero-card">
    <div class="card-top"><b>JOB SAFETY OVERVIEW</b><span>● DEMO</span></div>
    <div class="score-ring"><div class="score">76<small>Sample score</small></div></div>
    <div class="signal"><span>Clear job description</span><b class="ok">✓</b></div>
    <div class="signal"><span>Company details provided</span><b class="ok">✓</b></div>
    <div class="signal"><span>Recruitment fee mentioned</span><b style="color:var(--yellow)">Review</b></div>
    <p class="note">Illustrative dashboard only. A score is not proof that a job is genuine or fraudulent.</p>
  </div>
</section>
<section id="scanner">
  <h2 class="section-title">Check a job opportunity</h2>
  <p class="section-sub">Paste the job details below. JobShield will look for common warning signs and explain what you should verify.</p>
  <div class="scanner">
    <label for="company">Company or recruiter name (optional)</label>
    <input id="company" placeholder="e.g. ABC Technologies">
    <label for="joblink">Job or application link (optional)</label>
    <input id="joblink" type="url" placeholder="https://example.com/careers">
    <label for="description">Job description *</label>
    <textarea id="description" placeholder="Paste the job description here..."></textarea>
    <button class="btn primary scan-btn" onclick="scanJob()">✦ Analyse Job Details</button>
    <div class="result" id="result" aria-live="polite"></div>
  </div>
</section>

<section id="features">
  <h2 class="section-title">Your career safety toolkit</h2>
  <p class="section-sub">Simple tools that help you pause, check, and make a more informed choice.</p>
  <div class="features">
    <article class="feature"><div class="icon">🔎</div><h3>Job Description Scan</h3><p>Highlights suspicious wording, unrealistic promises, and unusual recruitment requests.</p></article>
    <article class="feature"><div class="icon">🏢</div><h3>Company Checks</h3><p>Guides you to verify the employer through official websites and trusted sources.</p></article>
    <article class="feature"><div class="icon">🔗</div><h3>Link Awareness</h3><p>Reminds you to inspect the website address and avoid sharing information on unknown forms.</p></article>
    <article class="feature"><div class="icon">⚠️</div><h3>Risk Indicators</h3><p>Shows warning signs found in the text, with plain-language explanations.</p></article>
    <article class="feature"><div class="icon">📣</div><h3>Community Reports</h3><p>Concept for users to submit suspicious listings for review and community awareness.</p></article>
    <article class="feature"><div class="icon">🛡️</div><h3>Safer Decisions</h3><p>Provides a checklist of steps to take before applying, paying, or sharing personal data.</p></article>
  </div>
</section>
<section id="how">
  <h2 class="section-title">How it works</h2>
  <p class="section-sub">A quick review before you take the next step in your job search.</p>
  <div class="steps">
    <div class="step"><div class="num">01</div><h3>Paste</h3><p>Enter the job description and optional link.</p></div>
    <div class="step"><div class="num">02</div><h3>Analyse</h3><p>Review the text for common scam indicators.</p></div>
    <div class="step"><div class="num">03</div><h3>Understand</h3><p>Read the warning signs and risk guidance.</p></div>
    <div class="step"><div class="num">04</div><h3>Verify</h3><p>Check the employer independently before proceeding.</p></div>
  </div>
</section>
</main>
<footer><span>© 2026 JobShield AI · Protecting Careers, One Job at a Time.</span><span>Prototype demonstration · No data is uploaded or stored.</span></footer>
<script>
function scanJob(){
 const text=document.getElementById('description').value.trim();
 const link=document.getElementById('joblink').value.trim();
 const company=document.getElementById('company').value.trim();
 const box=document.getElementById('result');
 if(!text){box.style.display='block';box.innerHTML='<h3>Job details required</h3><p>Please paste a job description to begin the review.</p>';return;}
 const checks=[
  {re:/registration fee|application fee|processing fee|pay.*(fee|amount)|deposit/i,msg:'The listing appears to request a fee or payment. Genuine employers generally do not require candidates to pay to secure a job.'},
  {re:/guaranteed job|100% placement|earn.*daily|no experience.*high salary|instant income/i,msg:'The wording makes unusually strong income or employment promises. Verify these claims independently.'},
  {re:/whatsapp only|telegram only|personal gmail|contact.*gmail/i,msg:'The contact method may be difficult to verify. Look for an official company email and recruitment page.'},
  {re:/bank details|card number|upi pin|password|otp/i,msg:'The text appears to request highly sensitive information. Never share passwords, OTPs, UPI PINs, or card security details.'},
  {re:/urgent|limited slots|apply immediately|within 1 hour/i,msg:'Pressure or urgency language can be used to discourage careful verification.'}
 ];
 const found=checks.filter(c=>c.re.test(text));
 const points=found.length;
 let label=points===0?'No obvious text warning found':points===1?'Some caution advised':points>=2?'High caution advised':'Review carefully';
 let color=points===0?'var(--green)':points===1?'var(--yellow)':'var(--red)';
 let items=found.length?found.map(x=>'<li>'+x.msg+'</li>').join(''):'<li>No matching warning phrases were detected in the text. This does not prove the job is genuine.</li>';
 let extra='';
 if(!company)extra+='<li>Company name was not supplied. Identify the legal company and check its official website.</li>';
 if(!link)extra+='<li>No application link was supplied. Find the careers page independently rather than relying on an unknown link.</li>';
 box.style.display='block';
 box.innerHTML='<h3>Job review summary</h3><div class="risk" style="color:'+color+'">'+label+'</div><p>Potential warning indicators found: <b>'+points+'</b></p><ul>'+items+extra+'</ul><p class="note"><b>Important:</b> This prototype uses simple keyword checks, not a trained AI model or live company/link verification. Results may miss scams or flag legitimate wording. Verify the employer through independent official sources. Never pay recruitment fees or share OTPs, passwords, or banking PINs.</p>';
 box.scrollIntoView({behavior:'smooth',block:'nearest'});
}
</script>
</body>
</html>
