<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="A free, login-free visual planner that helps students organise subjects, topics and revision time before exams.">
<title>Smart Examination Preparation Planner</title>
<style>
  :root{
    --navy:#1a237e; --blue:#1565c0; --teal:#00897b; --amber:#f9a825;
    --bg:#f4f6fb; --text:#1f2937; --muted:#6b7280; --card:#ffffff;
    --border:#e5e7eb; --danger:#c62828; --ok:#2e7d32; --radius:14px;
    --shadow:0 4px 14px rgba(26,35,126,.08);
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html{scroll-behavior:smooth}
  body{font-family:"Segoe UI",system-ui,-apple-system,Roboto,Arial,sans-serif;background:var(--bg);color:var(--text);line-height:1.6}
  a{color:var(--blue)}
  .container{width:100%;max-width:1120px;margin:0 auto;padding:0 20px}
  section{padding:72px 0;scroll-margin-top:64px}
  .skip{position:absolute;left:-999px;top:0;background:#fff;padding:8px 14px;z-index:200}
  .skip:focus{left:10px;top:10px}
  :focus-visible{outline:3px solid var(--amber);outline-offset:2px}

  /* Header */
  .site-header{position:sticky;top:0;z-index:100;background:rgba(255,255,255,.95);backdrop-filter:blur(8px);border-bottom:1px solid var(--border)}
  .nav{display:flex;align-items:center;justify-content:space-between;height:64px;position:relative}
  .brand{display:flex;align-items:center;gap:10px;text-decoration:none;color:var(--navy);font-weight:700;font-size:1.05rem}
  .brand svg{width:30px;height:30px}
  .nav-links{display:flex;align-items:center;gap:6px;list-style:none}
  .nav-links a{display:block;padding:8px 14px;border-radius:8px;text-decoration:none;color:var(--text);font-size:.95rem;font-weight:500}
  .nav-links a:hover,.nav-links a.active{background:#e8eaf6;color:var(--navy)}
  .nav-links a.nav-cta{background:var(--navy);color:#fff}
  .nav-links a.nav-cta:hover{background:var(--blue)}
  .menu-btn{display:none;background:none;border:1px solid var(--border);border-radius:8px;padding:6px 10px;font-size:1.3rem;cursor:pointer;color:var(--navy)}

  /* Buttons */
  .btn{display:inline-block;padding:12px 24px;border-radius:10px;border:2px solid transparent;font-size:1rem;font-weight:600;cursor:pointer;text-decoration:none;transition:.2s;font-family:inherit}
  .btn-primary{background:var(--amber);color:#1a1a1a}
  .btn-primary:hover{background:#ffb938;transform:translateY(-1px)}
  .btn-outline{border-color:#fff;color:#fff;background:transparent}
  .btn-outline:hover{background:rgba(255,255,255,.15)}
  .btn-navy{background:var(--navy);color:#fff}
  .btn-navy:hover{background:var(--blue)}
  .btn-ghost{background:#fff;border-color:var(--border);color:var(--text)}
  .btn-ghost:hover{border-color:var(--navy);color:var(--navy)}
  .btn-danger{background:#fff;border-color:#f3c0c0;color:var(--danger)}
  .btn-danger:hover{background:#fdecec}
  .btn-small{padding:8px 14px;font-size:.9rem;border-radius:8px}

  /* Hero */
  .hero{background:linear-gradient(135deg,var(--navy),var(--blue));color:#fff;padding:80px 0 90px}
  .hero-grid{display:grid;grid-template-columns:1.15fr .85fr;gap:48px;align-items:center}
  .hero h1{font-size:2.6rem;line-height:1.2;margin-bottom:16px}
  .hero p.lead{font-size:1.15rem;opacity:.92;margin-bottom:28px;max-width:560px}
  .hero-actions{display:flex;gap:14px;flex-wrap:wrap;margin-bottom:28px}
  .chips{display:flex;gap:10px;flex-wrap:wrap}
  .chip{background:rgba(255,255,255,.14);border:1px solid rgba(255,255,255,.3);padding:5px 14px;border-radius:999px;font-size:.85rem}
  .preview{background:#fff;color:var(--text);border-radius:var(--radius);padding:22px;box-shadow:0 20px 40px rgba(0,0,0,.25)}
  .preview h3{color:var(--navy);font-size:1rem;margin-bottom:4px}
  .preview small{color:var(--muted)}
  .prow{display:flex;justify-content:space-between;gap:10px;padding:10px 12px;margin-top:10px;border-radius:8px;border-left:4px solid var(--c);background:var(--cbg);font-size:.92rem}
  .prow span:last-child{font-weight:600;white-space:nowrap}

  /* Section headings */
  .sec-head{text-align:center;max-width:680px;margin:0 auto 40px}
  .kicker{display:inline-block;color:var(--teal);font-weight:700;font-size:.8rem;letter-spacing:.12em;text-transform:uppercase;margin-bottom:6px}
  .sec-head h2{font-size:2rem;color:var(--navy);line-height:1.25;margin-bottom:8px}
  .sec-head p{color:var(--muted)}
  .alt{background:#fff}

  /* Cards & forms */
  .card{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);padding:24px;box-shadow:var(--shadow)}
  .card h3{color:var(--navy);margin-bottom:14px;font-size:1.15rem}
  label.lbl{display:block;font-weight:600;font-size:.9rem;margin:14px 0 6px}
  input[type=text],input[type=date],input[type=number],select{width:100%;padding:11px 12px;border:1px solid #cfd4dc;border-radius:8px;font-size:1rem;font-family:inherit;background:#fff;color:var(--text)}
  input:focus,select:focus{border-color:var(--blue);outline:none;box-shadow:0 0 0 3px rgba(21,101,192,.18)}
  .help{font-size:.82rem;color:var(--muted);margin-top:4px}
  .form-actions{margin-top:18px;display:flex;gap:10px;flex-wrap:wrap}
  .divider{height:1px;background:var(--border);margin:22px 0 6px}

  /* Planner layout */
  .planner-grid{display:grid;grid-template-columns:360px 1fr;gap:28px;align-items:start}
  .list-head{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:14px;flex-wrap:wrap}
  .list-head h3{margin:0}
  .empty{text-align:center;padding:36px 20px;color:var(--muted);border:2px dashed var(--border);border-radius:var(--radius);background:#fff}
  .empty strong{display:block;color:var(--navy);margin-bottom:4px}
  .subject{background:#fff;border:1px solid var(--border);border-left:6px solid var(--c);border-radius:var(--radius);padding:18px;margin-bottom:16px;box-shadow:var(--shadow)}
  .s-top{display:flex;justify-content:space-between;gap:10px;align-items:flex-start}
  .s-top h4{font-size:1.1rem;color:var(--navy)}
  .meta{display:flex;flex-wrap:wrap;gap:8px;margin-top:6px;font-size:.82rem}
  .badge{padding:2px 10px;border-radius:999px;font-weight:600;background:#eef1f6;color:#374151}
  .b-high{background:#fdecea;color:#b71c1c}.b-medium{background:#fff4e0;color:#b26a00}.b-low{background:#e6f4ea;color:#1b5e20}
  .b-soon{background:#fdecea;color:#b71c1c}.b-done{background:#e6f4ea;color:#1b5e20}
  .icon-btn{background:none;border:none;color:#9ca3af;font-size:1.3rem;line-height:1;cursor:pointer;padding:2px 8px;border-radius:6px}
  .icon-btn:hover{color:var(--danger);background:#fdecec}
  .mini-bar{height:8px;background:#e5e7eb;border-radius:99px;overflow:hidden;margin:14px 0 4px}
  .mini-bar i{display:block;height:100%;background:var(--c);border-radius:99px;transition:width .5s}
  .mini-txt{font-size:.8rem;color:var(--muted)}
  .topics{list-style:none;margin:10px 0}
  .topic{display:flex;align-items:center;gap:10px;padding:8px 0;border-bottom:1px solid #f0f1f4}
  .topic label{flex:1;display:flex;align-items:center;gap:10px;cursor:pointer}
  .topic input{width:18px;height:18px;accent-color:var(--teal)}
  .topic.done span.t-name{text-decoration:line-through;color:var(--muted)}
  .hrs{font-size:.82rem;color:var(--muted);white-space:nowrap}
  .topic-form{display:grid;grid-template-columns:1fr 84px auto;gap:8px;margin-top:10px}
  .no-topic{font-size:.88rem;color:var(--muted);padding:6px 0}

  /* Schedule */
  .tiles{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:16px;margin-bottom:20px}
  .tile{background:#fff;border:1px solid var(--border);border-radius:var(--radius);padding:16px 18px;box-shadow:var(--shadow)}
  .tile b{display:block;font-size:1.7rem;color:var(--navy);line-height:1.2}
  .tile span{font-size:.85rem;color:var(--muted)}
  .alert{background:#fff4e0;border:1px solid #f5c26b;color:#7a4b00;padding:14px 18px;border-radius:10px;margin-bottom:20px;font-size:.95rem}
  .focus{background:linear-gradient(135deg,#e8eaf6,#e0f2f1);border:1px solid #c5cae9;border-radius:var(--radius);padding:22px;margin-bottom:26px}
  .focus h3{color:var(--navy);margin-bottom:10px}
  .f-item{display:flex;align-items:center;justify-content:space-between;gap:12px;background:#fff;border-left:5px solid var(--c);border-radius:8px;padding:10px 14px;margin-top:8px;flex-wrap:wrap}
  .f-item small{color:var(--muted);display:block}
  .days{display:grid;grid-template-columns:repeat(auto-fill,minmax(235px,1fr));gap:16px}
  .day{background:#fff;border:1px solid var(--border);border-radius:var(--radius);padding:16px;box-shadow:var(--shadow)}
  .day.is-today{border:2px solid var(--teal)}
  .day h4{display:flex;justify-content:space-between;align-items:center;font-size:.95rem;color:var(--navy);margin-bottom:10px}
  .tag{font-size:.7rem;background:var(--teal);color:#fff;padding:2px 8px;border-radius:99px}
  .block{border-left:4px solid var(--c);background:var(--cbg);padding:8px 10px;border-radius:6px;margin-top:8px;font-size:.88rem}
  .block strong{display:block}
  .block em{font-style:normal;color:var(--muted);font-size:.8rem}
  .exam{border-left:4px solid var(--danger);background:#fdecea;color:#7f1d1d;padding:8px 10px;border-radius:6px;margin-top:8px;font-size:.88rem;font-weight:600}
  .free{color:var(--muted);font-size:.88rem;padding-top:4px}
  .sched-actions{display:flex;justify-content:flex-end;margin-bottom:16px}

  /* Progress */
  .prog-grid{display:grid;grid-template-columns:300px 1fr;gap:28px;align-items:start}
  .donut-wrap{text-align:center}
  .donut{width:170px;height:170px;border-radius:50%;margin:0 auto 14px;background:conic-gradient(var(--teal) calc(var(--p)*1%),#e5e7eb 0);display:grid;place-items:center}
  .donut div{width:126px;height:126px;border-radius:50%;background:#fff;display:grid;place-items:center;font-size:2rem;font-weight:700;color:var(--navy)}
  .bar-row{margin-bottom:18px}
  .bar-row .top{display:flex;justify-content:space-between;font-size:.92rem;margin-bottom:6px;gap:10px}
  .bar{height:12px;background:#e5e7eb;border-radius:99px;overflow:hidden}
  .bar i{display:block;height:100%;background:var(--c);width:0;border-radius:99px;transition:width .6s}

  /* About */
  .grid3{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:22px}
  .step-num{width:38px;height:38px;border-radius:50%;background:var(--navy);color:#fff;display:grid;place-items:center;font-weight:700;margin-bottom:12px}
  .card p{color:#4b5563;font-size:.97rem}
  .roadmap{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:22px;margin-top:40px}
  .road{border-top:5px solid var(--c);background:#fff;border-radius:var(--radius);padding:20px;box-shadow:var(--shadow)}
  .road h4{color:var(--navy);margin-bottom:8px}
  .road ul{padding-left:18px;color:#4b5563;font-size:.95rem}
  .sdg{margin-top:40px;display:flex;gap:18px;align-items:center;background:#fff;border:1px solid var(--border);border-left:6px solid #c5192d;border-radius:var(--radius);padding:20px;box-shadow:var(--shadow)}
  .sdg b{background:#c5192d;color:#fff;border-radius:10px;padding:10px 16px;font-size:1.1rem;white-space:nowrap}

  /* Feedback */
  .feedback{background:linear-gradient(135deg,var(--navy),var(--blue));color:#fff;text-align:center}
  .feedback h2{font-size:2rem;margin-bottom:10px}
  .feedback p{max-width:620px;margin:0 auto 26px;opacity:.92}
  .fb-points{display:flex;justify-content:center;gap:12px;flex-wrap:wrap;margin-bottom:28px}

  footer{background:#0f1647;color:#c9cdea;padding:34px 0;text-align:center;font-size:.9rem}
  footer strong{color:#fff}

  #toast{position:fixed;left:50%;bottom:26px;transform:translate(-50%,40px);background:#111827;color:#fff;padding:12px 22px;border-radius:10px;opacity:0;pointer-events:none;transition:.3s;z-index:300;max-width:90%;text-align:center}
  #toast.show{opacity:1;transform:translate(-50%,0)}

  /* Responsive */
  @media(max-width:900px){
    .hero-grid,.planner-grid,.prog-grid{grid-template-columns:1fr}
    .hero h1{font-size:2.1rem}
  }
  @media(max-width:860px){
    .menu-btn{display:block}
    .nav-links{display:none;position:absolute;top:64px;left:-20px;right:-20px;flex-direction:column;align-items:stretch;background:#fff;padding:12px 20px;border-bottom:1px solid var(--border);box-shadow:0 10px 20px rgba(0,0,0,.08)}
    .nav-links.open{display:flex}
  }
  @media(max-width:480px){
    section{padding:52px 0}
    .topic-form{grid-template-columns:1fr 70px}
    .topic-form button{grid-column:1 / -1}
    .sdg{flex-direction:column;align-items:flex-start}
  }
  @media(prefers-reduced-motion:reduce){*{transition:none!important;scroll-behavior:auto!important}}

  /* Print: only the revision schedule */
  @media print{
    .site-header,.hero,#planner,#progress,#about,#feedback,footer,.sched-actions,#toast,.skip,.f-item button{display:none!important}
    body{background:#fff}
    section{padding:10px 0}
    .day,.focus,.tile{box-shadow:none;break-inside:avoid}
    *{-webkit-print-color-adjust:exact;print-color-adjust:exact}
  }
</style>
</head>
<body>
<a class="skip" href="#planner">Skip to planner</a>

<!-- ============ HEADER ============ -->
<header class="site-header">
  <div class="container nav">
    <a href="#home" class="brand" aria-label="Smart Examination Preparation Planner home">
      <svg viewBox="0 0 32 32" aria-hidden="true"><rect x="3" y="5" width="26" height="24" rx="5" fill="#1a237e"/><rect x="3" y="5" width="26" height="8" rx="5" fill="#1565c0"/><path d="M10 20l4 4 8-8" stroke="#f9a825" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round"/></svg>
      <span>Smart Exam Planner</span>
    </a>
    <button class="menu-btn" id="menuBtn" aria-label="Toggle menu" aria-expanded="false" aria-controls="navLinks">&#9776;</button>
    <ul class="nav-links" id="navLinks">
      <li><a href="#home">Home</a></li>
      <li><a href="#planner">Planner</a></li>
      <li><a href="#schedule">Schedule</a></li>
      <li><a href="#progress">Progress</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#feedback" class="nav-cta">Feedback</a></li>
    </ul>
  </div>
</header>

<main>
<!-- ============ HOME ============ -->
<section class="hero" id="home">
  <div class="container hero-grid">
    <div>
      <h1>Plan your exam revision in minutes, not hours.</h1>
      <p class="lead">Add your subjects, exam dates and topics. The planner builds a clear day-by-day revision schedule, so you always know what to study today.</p>
      <div class="hero-actions">
        <a href="#planner" class="btn btn-primary">Start Planning</a>
        <a href="#about" class="btn btn-outline">How it works</a>
      </div>
      <div class="chips">
        <span class="chip">No login</span>
        <span class="chip">Free forever</span>
        <span class="chip">Saved on your device</span>
        <span class="chip">Mobile friendly</span>
        <span class="chip">Print ready</span>
      </div>
    </div>
    <div class="preview" aria-hidden="true">
      <h3>Today's Focus</h3><small>Sample preview</small>
      <div class="prow" style="--c:#1565C0;--cbg:#1565C01a"><span>Mathematics: Integration</span><span>2 h</span></div>
      <div class="prow" style="--c:#2E7D32;--cbg:#2E7D321a"><span>Physics: Optics</span><span>1.5 h</span></div>
      <div class="prow" style="--c:#EF6C00;--cbg:#EF6C001a"><span>Programming: Arrays</span><span>1.5 h</span></div>
    </div>
  </div>
</section>

<!-- ============ PLANNER ============ -->
<section id="planner">
  <div class="container">
    <div class="sec-head">
      <span class="kicker">Step 1</span>
      <h2>Build Your Revision Plan</h2>
      <p>Add each exam, then list the topics you need to cover. Tick topics off as you finish them.</p>
    </div>

    <div class="planner-grid">
      <div class="card">
        <h3>Add a Subject</h3>
        <form id="subjectForm">
          <label class="lbl" for="subjectName" style="margin-top:0">Subject name</label>
          <input type="text" id="subjectName" maxlength="50" placeholder="e.g. Engineering Mathematics" required>

          <label class="lbl" for="examDate">Exam date</label>
          <input type="date" id="examDate" required>

          <label class="lbl" for="priority">Priority</label>
          <select id="priority">
            <option value="High">High (difficult or heavily weighted)</option>
            <option value="Medium" selected>Medium</option>
            <option value="Low">Low (confident)</option>
          </select>
          <div class="form-actions"><button type="submit" class="btn btn-navy">Add Subject</button></div>
        </form>

        <div class="divider"></div>
        <label class="lbl" for="dailyHours">Hours you can study per day</label>
        <input type="number" id="dailyHours" min="0.5" max="16" step="0.5" value="4">
        <p class="help">The schedule uses this to spread your topics across the days left.</p>
      </div>

      <div>
        <div class="list-head">
          <h3 style="color:var(--navy)">Your Subjects</h3>
          <div style="display:flex;gap:8px;flex-wrap:wrap">
            <button class="btn btn-ghost btn-small" id="sampleBtn" type="button">Load sample</button>
            <button class="btn btn-danger btn-small" id="clearBtn" type="button">Clear all</button>
          </div>
        </div>
        <div id="subjectList"></div>
      </div>
    </div>
  </div>
</section>

<!-- ============ SCHEDULE ============ -->
<section id="schedule" class="alt">
  <div class="container">
    <div class="sec-head">
      <span class="kicker">Step 2</span>
      <h2>Your Revision Schedule</h2>
      <p>Topics are ordered by exam date and priority, so the earliest exams are prepared first.</p>
    </div>
    <div class="sched-actions"><button class="btn btn-navy btn-small" id="printBtn" type="button">Print / Save as PDF</button></div>
    <div id="scheduleSummary"></div>
    <div id="todayFocus"></div>
    <div class="days" id="scheduleOutput"></div>
  </div>
</section>

<!-- ============ PROGRESS ============ -->
<section id="progress">
  <div class="container">
    <div class="sec-head">
      <span class="kicker">Step 3</span>
      <h2>Track Your Progress</h2>
      <p>See how much you have completed and how many days remain for each exam.</p>
    </div>
    <div id="progressOutput"></div>
  </div>
</section>

<!-- ============ ABOUT ============ -->
<section id="about" class="alt">
  <div class="container">
    <div class="sec-head">
      <span class="kicker">About the project</span>
      <h2>Why this planner exists</h2>
      <p>Compact examination schedules, such as several papers within a few days during mid-semester assessments at NIET, call for careful planning. Many existing tools are complex or need logins.</p>
    </div>

    <div class="grid3">
      <div class="card"><div class="step-num">1</div><h3>Add subjects</h3><p>Enter each exam with its date and priority. Add the topics you need to revise and the hours each will take.</p></div>
      <div class="card"><div class="step-num">2</div><h3>Get your schedule</h3><p>The planner spreads your topics across the days before each exam and warns you if the hours do not fit.</p></div>
      <div class="card"><div class="step-num">3</div><h3>Revise and track</h3><p>Tick topics as you finish them. Your progress and countdowns update instantly.</p></div>
    </div>

    <div class="roadmap">
      <div class="road" style="--c:#2E7D32"><h4>Available now</h4><ul><li>Subject and topic planner</li><li>Automatic day-by-day schedule</li><li>Progress tracking</li><li>Printable plan</li></ul></div>
      <div class="road" style="--c:#EF6C00"><h4>Coming next</h4><ul><li>AI-based personalised scheduling</li><li>Study reminders</li><li>Weak-topic recommendations</li></ul></div>
      <div class="road" style="--c:#6A1B9A"><h4>Future vision</h4><ul><li>Premium printable planners</li><li>Institutional licensing for colleges</li></ul></div>
    </div>

    <div class="sdg">
      <b>SDG 4</b>
      <p><strong>Quality Education.</strong> By helping students manage revision time, the planner supports better learning outcomes and lower exam stress.</p>
    </div>

    <p class="help" style="text-align:center;margin-top:24px"><strong>Privacy:</strong> your plan is stored only in your own browser. Nothing is sent to any server, and no account is needed.</p>
  </div>
</section>

<!-- ============ FEEDBACK ============ -->
<section id="feedback" class="feedback">
  <div class="container">
    <h2>Help us improve the planner</h2>
    <p>Tried the planner? Tell us what worked, what confused you and what you would like to see next. It takes under two minutes.</p>
    <div class="fb-points">
      <span class="chip">Ease of use</span>
      <span class="chip">Design</span>
      <span class="chip">Usefulness</span>
      <span class="chip">Suggestions</span>
    </div>
    <a class="btn btn-primary js-feedback" href="#feedback">Open Feedback Form</a>
  </div>
</section>
</main>

<footer>
  <div class="container">
    <p><strong>Smart Examination Preparation Planner</strong></p>
    <p>Developed by [Your Team Name], NIET, Greater Noida &middot; Supports UN SDG 4: Quality Education</p>
    <p>&copy; <span id="year"></span> All rights reserved. <a class="js-feedback" href="#feedback" style="color:#fff">Send feedback</a></p>
  </div>
</footer>

<div id="toast" role="status" aria-live="polite"></div>

<script>
(function(){
  'use strict';

  /* ======= CONFIGURATION: Google Form link for feedback ======= */
  var FEEDBACK_FORM_URL = 'https://forms.gle/7Jb3aRczBDvDb1rv5';
  /* ============================================================ */

  var STORAGE_KEY = 'smartExamPlanner.v1';
  var COLORS = ['#1565C0','#2E7D32','#EF6C00','#6A1B9A','#C62828','#00838F','#AD1457','#5D4037'];
  var DAY_MS = 86400000;

  /* ---------- helpers ---------- */
  function $(s){ return document.querySelector(s); }
  function esc(str){
    return String(str).replace(/[&<>"']/g, function(c){
      return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];
    });
  }
  function uid(){ return Date.now().toString(36) + Math.random().toString(36).slice(2,7); }
  function today(){ var d = new Date(); return new Date(d.getFullYear(), d.getMonth(), d.getDate()); }
  function parseDate(s){ var p = s.split('-'); return new Date(+p[0], +p[1]-1, +p[2]); }
  function toISO(d){
    var m = String(d.getMonth()+1).padStart(2,'0'), day = String(d.getDate()).padStart(2,'0');
    return d.getFullYear() + '-' + m + '-' + day;
  }
  function daysBetween(a,b){ return Math.round((b-a)/DAY_MS); }
  function addDays(d,n){ return new Date(d.getFullYear(), d.getMonth(), d.getDate()+n); }
  function fmtDay(d){ return d.toLocaleDateString('en-IN',{weekday:'short',day:'numeric',month:'short'}); }
  function fmtFull(s){ return parseDate(s).toLocaleDateString('en-IN',{day:'numeric',month:'short',year:'numeric'}); }
  function hrs(h){ return (Math.round(h*2)/2) + ' h'; }
  function roundHalf(v){ return Math.max(0.5, Math.round(v*2)/2); }
  function colorOf(s){ return /^#[0-9a-f]{6}$/i.test(s.color) ? s.color : COLORS[0]; }
  function prioRank(p){ return p === 'High' ? 3 : p === 'Medium' ? 2 : 1; }
  function countdown(left){
    if (left < 0) return {text:'Exam over', cls:'b-done'};
    if (left === 0) return {text:'Exam today', cls:'b-soon'};
    if (left === 1) return {text:'Tomorrow', cls:'b-soon'};
    return {text: left + ' days left', cls: left <= 3 ? 'b-soon' : ''};
  }
  function topicsHours(s){ return s.topics.reduce(function(a,t){ return a + Number(t.hours||0); },0); }
  function doneHours(s){ return s.topics.reduce(function(a,t){ return a + (t.done ? Number(t.hours||0) : 0); },0); }

  var toastTimer;
  function toast(msg){
    var t = $('#toast'); t.textContent = msg; t.classList.add('show');
    clearTimeout(toastTimer); toastTimer = setTimeout(function(){ t.classList.remove('show'); }, 3200);
  }

  /* ---------- state ---------- */
  function defaultState(){ return {subjects:[], dailyHours:4, colorIdx:0}; }
  function load(){
    try{
      var raw = localStorage.getItem(STORAGE_KEY);
      if (raw){
        var p = JSON.parse(raw);
        if (p && Array.isArray(p.subjects)) return Object.assign(defaultState(), p);
      }
    }catch(e){}
    return defaultState();
  }
  function save(){ try{ localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); }catch(e){} }
  var state = load();
  function commit(){ save(); renderAll(); }
  function getSubject(id){ return state.subjects.filter(function(s){ return s.id === id; })[0]; }

  /* ---------- schedule builder (rule based: earliest exam first, then priority) ---------- */
  function buildSchedule(){
    var t0 = today();
    var upcoming = state.subjects.filter(function(s){ return daysBetween(t0, parseDate(s.date)) >= 0; });
    if (!upcoming.length) return null;

    var lastDay = 0;
    upcoming.forEach(function(s){ lastDay = Math.max(lastDay, daysBetween(t0, parseDate(s.date))); });

    var tasks = [];
    upcoming.slice().sort(function(a,b){
      return a.date.localeCompare(b.date) || prioRank(b.priority) - prioRank(a.priority);
    }).forEach(function(s){
      var deadline = daysBetween(t0, parseDate(s.date));
      s.topics.forEach(function(t){
        if (!t.done) tasks.push({s:s, t:t, left:Number(t.hours)||0, deadline:deadline});
      });
    });

    var capacity = Number(state.dailyHours) || 4;
    var days = [];
    for (var d = 0; d <= lastDay; d++){
      var day = {date:addDays(t0,d), blocks:[], exams:[], index:d};
      var avail = capacity;
      for (var i = 0; i < tasks.length && avail > 0; i++){
        var k = tasks[i];
        if (k.left > 0 && k.deadline > d){
          var alloc = Math.min(avail, k.left);
          day.blocks.push({s:k.s, t:k.t, h:alloc});
          k.left -= alloc; avail -= alloc;
        }
      }
      upcoming.forEach(function(s){ if (daysBetween(t0, parseDate(s.date)) === d) day.exams.push(s); });
      days.push(day);
    }

    var unscheduled = 0, names = {};
    tasks.forEach(function(k){ if (k.left > 0){ unscheduled += k.left; names[k.s.name] = true; } });
    var pending = tasks.reduce(function(a,k){ return a + (Number(k.t.hours)||0); },0);
    return {days:days, unscheduled:unscheduled, subjects:Object.keys(names), pending:pending, capacity:capacity};
  }

  /* ---------- renderers ---------- */
  function renderSubjects(){
    var box = $('#subjectList');
    if (!state.subjects.length){
      box.innerHTML = '<div class="empty"><strong>No subjects yet</strong>Add your first subject using the form, or click "Load sample" to see how the planner works.</div>';
      return;
    }
    var t0 = today();
    var sorted = state.subjects.slice().sort(function(a,b){ return a.date.localeCompare(b.date); });
    box.innerHTML = sorted.map(function(s){
      var c = colorOf(s), left = daysBetween(t0, parseDate(s.date)), cd = countdown(left);
      var tot = topicsHours(s), dn = doneHours(s), pct = tot ? Math.round(dn/tot*100) : 0;
      var topicHtml = s.topics.length ? '<ul class="topics">' + s.topics.map(function(t){
        return '<li class="topic ' + (t.done?'done':'') + '"><label>' +
          '<input type="checkbox" data-action="toggle-topic" data-sid="' + s.id + '" data-tid="' + t.id + '"' + (t.done?' checked':'') + '>' +
          '<span class="t-name">' + esc(t.name) + '</span></label>' +
          '<span class="hrs">' + hrs(Number(t.hours)) + '</span>' +
          '<button class="icon-btn" type="button" data-action="delete-topic" data-sid="' + s.id + '" data-tid="' + t.id + '" aria-label="Delete topic ' + esc(t.name) + '">&times;</button></li>';
      }).join('') + '</ul>' : '<p class="no-topic">No topics yet. Add the first one below.</p>';

      return '<article class="subject" style="--c:' + c + '">' +
        '<div class="s-top"><div><h4>' + esc(s.name) + '</h4>' +
        '<div class="meta"><span class="badge">' + fmtFull(s.date) + '</span>' +
        '<span class="badge ' + cd.cls + '">' + cd.text + '</span>' +
        '<span class="badge b-' + s.priority.toLowerCase() + '">' + esc(s.priority) + ' priority</span></div></div>' +
        '<button class="icon-btn" type="button" data-action="delete-subject" data-sid="' + s.id + '" aria-label="Delete subject ' + esc(s.name) + '">&times;</button></div>' +
        '<div class="mini-bar"><i style="width:' + pct + '%"></i></div>' +
        '<div class="mini-txt">' + pct + '% complete &middot; ' + hrs(dn) + ' of ' + hrs(tot) + '</div>' +
        topicHtml +
        '<form class="topic-form" data-form="topic" data-sid="' + s.id + '">' +
        '<input type="text" name="topic" maxlength="60" placeholder="Add a topic" aria-label="Topic name" required>' +
        '<input type="number" name="hours" min="0.5" max="12" step="0.5" value="1" aria-label="Hours needed">' +
        '<button class="btn btn-navy btn-small" type="submit">Add</button></form></article>';
    }).join('');
  }

  function renderSchedule(){
    var out = $('#scheduleOutput'), sum = $('#scheduleSummary'), focus = $('#todayFocus');
    var plan = buildSchedule();
    if (!plan){
      sum.innerHTML = ''; focus.innerHTML = '';
      out.innerHTML = '<div class="empty" style="grid-column:1/-1"><strong>No upcoming exams</strong>Add a subject with a future exam date in the Planner section and your schedule will appear here.</div>';
      return;
    }
    var studyDays = plan.days.filter(function(d){ return d.blocks.length; }).length;
    var html = '<div class="tiles">' +
      '<div class="tile"><b>' + hrs(plan.pending) + '</b><span>Study hours remaining</span></div>' +
      '<div class="tile"><b>' + studyDays + '</b><span>Study days planned</span></div>' +
      '<div class="tile"><b>' + hrs(plan.capacity) + '</b><span>Daily study limit</span></div></div>';
    if (plan.unscheduled > 0){
      html += '<div class="alert"><strong>Heads up:</strong> about ' + hrs(plan.unscheduled) + ' of study time cannot fit before the exams (' +
        plan.subjects.map(esc).join(', ') + '). Increase your daily study hours or shorten some topics.</div>';
    }
    sum.innerHTML = html;

    var d0 = plan.days[0], fh = '<div class="focus"><h3>Today\'s Focus &middot; ' + fmtDay(d0.date) + '</h3>';
    if (d0.exams.length) fh += d0.exams.map(function(s){ return '<div class="exam">Exam today: ' + esc(s.name) + '. Good luck!</div>'; }).join('');
    if (d0.blocks.length){
      fh += d0.blocks.map(function(b){
        return '<div class="f-item" style="--c:' + colorOf(b.s) + '"><div><strong>' + esc(b.s.name) + '</strong><small>' + esc(b.t.name) + ' &middot; ' + hrs(b.h) + '</small></div>' +
          '<button class="btn btn-ghost btn-small" type="button" data-action="done-topic" data-sid="' + b.s.id + '" data-tid="' + b.t.id + '">Mark topic done</button></div>';
      }).join('');
    } else if (!d0.exams.length){
      fh += '<p class="free">No study sessions scheduled for today.</p>';
    }
    focus.innerHTML = fh + '</div>';

    out.innerHTML = plan.days.map(function(d){
      var inner = '';
      d.exams.forEach(function(s){ inner += '<div class="exam">Exam: ' + esc(s.name) + '</div>'; });
      d.blocks.forEach(function(b){
        var c = colorOf(b.s);
        inner += '<div class="block" style="--c:' + c + ';--cbg:' + c + '1a"><strong>' + esc(b.s.name) + '</strong>' + esc(b.t.name) + ' <em>&middot; ' + hrs(b.h) + '</em></div>';
      });
      if (!inner) inner = '<p class="free">Free day. Revise weak areas or rest.</p>';
      return '<div class="day ' + (d.index===0?'is-today':'') + '"><h4><span>' + fmtDay(d.date) + '</span>' + (d.index===0?'<span class="tag">Today</span>':'') + '</h4>' + inner + '</div>';
    }).join('');
  }

  function renderProgress(){
    var box = $('#progressOutput');
    if (!state.subjects.length){
      box.innerHTML = '<div class="empty"><strong>Nothing to track yet</strong>Add subjects and topics to see your progress here.</div>';
      return;
    }
    var t0 = today(), tot = 0, dn = 0, topicCount = 0, topicDone = 0, next = null;
    state.subjects.forEach(function(s){
      tot += topicsHours(s); dn += doneHours(s);
      topicCount += s.topics.length;
      topicDone += s.topics.filter(function(t){ return t.done; }).length;
      var left = daysBetween(t0, parseDate(s.date));
      if (left >= 0 && (!next || left < next.left)) next = {s:s,left:left};
    });
    var pct = tot ? Math.round(dn/tot*100) : 0;
    var sorted = state.subjects.slice().sort(function(a,b){ return a.date.localeCompare(b.date); });

    box.innerHTML = '<div class="prog-grid">' +
      '<div class="card donut-wrap"><div class="donut" style="--p:' + pct + '"><div>' + pct + '%</div></div>' +
      '<strong style="color:var(--navy)">Overall completion</strong>' +
      '<p class="help">' + hrs(dn) + ' of ' + hrs(tot) + ' completed</p></div>' +
      '<div><div class="tiles">' +
      '<div class="tile"><b>' + state.subjects.length + '</b><span>Subjects</span></div>' +
      '<div class="tile"><b>' + topicDone + '/' + topicCount + '</b><span>Topics completed</span></div>' +
      '<div class="tile"><b>' + (next ? (next.left===0 ? 'Today' : next.left + ' d') : '-') + '</b><span>' + (next ? 'Next: ' + esc(next.s.name) : 'No upcoming exam') + '</span></div></div>' +
      '<div class="card"><h3>Progress by subject</h3>' + sorted.map(function(s){
        var st = topicsHours(s), sd = doneHours(s), p = st ? Math.round(sd/st*100) : 0, cd = countdown(daysBetween(t0, parseDate(s.date)));
        return '<div class="bar-row" style="--c:' + colorOf(s) + '"><div class="top"><span><strong>' + esc(s.name) + '</strong> <span class="badge ' + cd.cls + '">' + cd.text + '</span></span><span>' + p + '%</span></div>' +
          '<div class="bar"><i data-w="' + p + '"></i></div></div>';
      }).join('') + '</div></div></div>';

    setTimeout(function(){
      document.querySelectorAll('.bar i').forEach(function(i){ i.style.width = i.getAttribute('data-w') + '%'; });
    }, 30);
  }

  function renderAll(){ renderSubjects(); renderSchedule(); renderProgress(); }

  /* ---------- actions ---------- */
  function addTopicFocus(sid){
    var f = document.querySelector('form[data-sid="' + sid + '"] input[name="topic"]');
    if (f) f.focus();
  }

  function handleAction(el){
    var a = el.getAttribute('data-action'), sid = el.getAttribute('data-sid'), tid = el.getAttribute('data-tid');
    var s = sid ? getSubject(sid) : null;
    if (!s) return;
    if (a === 'delete-subject'){
      if (confirm('Delete "' + s.name + '" and all its topics?')){ state.subjects = state.subjects.filter(function(x){ return x.id !== sid; }); commit(); toast('Subject deleted.'); }
    } else if (a === 'delete-topic'){
      s.topics = s.topics.filter(function(t){ return t.id !== tid; }); commit();
    } else if (a === 'toggle-topic'){
      var t = s.topics.filter(function(x){ return x.id === tid; })[0];
      if (t){ t.done = !t.done; commit(); }
    } else if (a === 'done-topic'){
      var t2 = s.topics.filter(function(x){ return x.id === tid; })[0];
      if (t2){ t2.done = true; commit(); toast('Great work! Topic marked as done.'); }
    }
  }

  document.addEventListener('click', function(e){
    var el = e.target.closest('[data-action]');
    if (!el || el.matches('input[type="checkbox"]')) return;
    handleAction(el);
  });
  document.addEventListener('change', function(e){
    if (e.target.matches('input[type="checkbox"][data-action]')) handleAction(e.target);
  });

  document.addEventListener('submit', function(e){
    var form = e.target;
    if (form.id === 'subjectForm'){
      e.preventDefault();
      var name = $('#subjectName').value.trim(), date = $('#examDate').value, pr = $('#priority').value;
      if (!name || !date) return;
      if (daysBetween(today(), parseDate(date)) < 0){ toast('Please choose today or a future date.'); return; }
      state.subjects.push({id:uid(), name:name, date:date, priority:pr, color:COLORS[state.colorIdx % COLORS.length], topics:[]});
      state.colorIdx++;
      form.reset(); commit();
      toast('Subject added. Now add its topics.');
    } else if (form.getAttribute('data-form') === 'topic'){
      e.preventDefault();
      var sid = form.getAttribute('data-sid'), s = getSubject(sid);
      var tn = form.elements['topic'].value.trim(), th = roundHalf(parseFloat(form.elements['hours'].value) || 1);
      if (!s || !tn) return;
      s.topics.push({id:uid(), name:tn, hours:th, done:false});
      commit(); addTopicFocus(sid);
    }
  });

  $('#dailyHours').addEventListener('change', function(){
    var v = parseFloat(this.value);
    if (isNaN(v)) v = 4;
    v = Math.min(16, roundHalf(v));
    this.value = v; state.dailyHours = v; commit();
    toast('Daily study limit updated.');
  });

  $('#clearBtn').addEventListener('click', function(){
    if (!state.subjects.length){ toast('There is nothing to clear.'); return; }
    if (confirm('This will delete all subjects and topics. Continue?')){
      state = defaultState(); $('#dailyHours').value = state.dailyHours; commit(); toast('All data cleared.');
    }
  });

  $('#sampleBtn').addEventListener('click', function(){
    if (state.subjects.length && !confirm('Loading the sample will replace your current plan. Continue?')) return;
    var t0 = today();
    var data = [
      ['Mathematics', 3, 'High', [['Calculus',1.5],['Matrices',1.5],['Differential Equations',1]]],
      ['Physics', 3, 'Medium', [['Optics',1],['Waves',1.5],['Modern Physics',1]]],
      ['Programming', 4, 'High', [['Arrays and Strings',1.5],['Functions',1],['Pointers',1.5]]],
      ['Electronics', 4, 'Medium', [['Diodes',1],['Transistors',1.5],['Op-Amps',1]]],
      ['Communication Skills', 5, 'Low', [['Grammar',1],['Report Writing',1],['Presentation Skills',1]]],
      ['Environmental Science', 5, 'Low', [['Ecosystems',1],['Pollution',1],['Sustainability',1]]]
    ];
    state = defaultState(); state.dailyHours = 6;
    data.forEach(function(r){
      state.subjects.push({
        id:uid(), name:r[0], date:toISO(addDays(t0,r[1])), priority:r[2],
        color:COLORS[state.colorIdx++ % COLORS.length],
        topics:r[3].map(function(t){ return {id:uid(), name:t[0], hours:t[1], done:false}; })
      });
    });
    $('#dailyHours').value = state.dailyHours;
    commit(); toast('Sample plan loaded. Scroll down to see your schedule.');
  });

  $('#printBtn').addEventListener('click', function(){
    if (!state.subjects.length){ toast('Add a subject first to print a schedule.'); return; }
    window.print();
  });

  /* ---------- feedback (Google Form) ---------- */
  document.querySelectorAll('.js-feedback').forEach(function(a){
    a.href = FEEDBACK_FORM_URL; a.target = '_blank'; a.rel = 'noopener noreferrer';
  });

  /* ---------- navigation ---------- */
  var menuBtn = $('#menuBtn'), navLinks = $('#navLinks');
  menuBtn.addEventListener('click', function(){
    var open = navLinks.classList.toggle('open');
    menuBtn.setAttribute('aria-expanded', open);
  });
  navLinks.addEventListener('click', function(e){
    if (e.target.tagName === 'A'){ navLinks.classList.remove('open'); menuBtn.setAttribute('aria-expanded', 'false'); }
  });
  if ('IntersectionObserver' in window){
    var links = {};
    navLinks.querySelectorAll('a').forEach(function(a){ links[a.getAttribute('href').slice(1)] = a; });
    var io = new IntersectionObserver(function(entries){
      entries.forEach(function(en){
        if (en.isIntersecting && links[en.target.id]){
          Object.keys(links).forEach(function(k){ links[k].classList.remove('active'); });
          if (!links[en.target.id].classList.contains('nav-cta')) links[en.target.id].classList.add('active');
        }
      });
    }, {rootMargin:'-45% 0px -50% 0px'});
    document.querySelectorAll('main section[id]').forEach(function(sec){ io.observe(sec); });
  }

  /* ---------- init ---------- */
  var minD = today();
  $('#examDate').min = toISO(minD);
  $('#examDate').max = toISO(addDays(minD, 365));
  $('#dailyHours').value = state.dailyHours;
  $('#year').textContent = new Date().getFullYear();
  renderAll();
})();
</script>
</body>
</html>
