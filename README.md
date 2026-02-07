[CasonAllenPortfolio.html](https://github.com/user-attachments/files/25141808/CasonAllenPortfolio.html)
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <meta name="description" content="Cason Allen — Mechanical Engineering at Florida A&M University
   (May 2026). Robotics, Haptics, Human-Robot Interaction, Computer Vision, Prototyping." />
  <title>Cason Allen | Robotics • Haptics • Mechatronics</title>

  <style>
    :root{
      --bg:#0b0f19;
      --card:#10182b;
      --card2:#0f172a;
      --text:#e6e9f2;
      --muted:#a7b0c3;
      --brand:#7c3aed;
      --brand2:#22c55e;
      --border:rgba(255,255,255,.10);
      --shadow: 0 20px 50px rgba(0,0,0,.35);
      --radius: 18px;
      --max: 1100px;
    }
    *{ box-sizing:border-box; }
    html,body{ margin:0; padding:0; font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial; background: radial-gradient(1200px 600px at 20% -10%, rgba(124,58,237,.25), transparent 55%),
                                                 radial-gradient(900px 500px at 80% 0%, rgba(34,197,94,.18), transparent 55%),
                                                 var(--bg);
              color:var(--text); }
    a{ color:inherit; text-decoration:none; }
    .wrap{ max-width:var(--max); margin:0 auto; padding:28px 18px 64px; }
    .nav{
      position:sticky; top:0; z-index:10;
      backdrop-filter: blur(10px);
      background: rgba(11,15,25,.72);
      border-bottom:1px solid var(--border);
    }

    .headshot {
      width: 260px;
      height: 260px;
      border-radius: 50%;
      object-fit: cover;
      border: 3px solid rgba(255,255,255,0.2);
    }
    .nav-inner{ max-width:var(--max); margin:0 auto; padding:14px 18px; display:flex; gap:14px; align-items:center; justify-content:space-between; }
    .logo{ display:flex; align-items:center; gap:10px; font-weight:800; font-size:40px; letter-spacing:.2px; }
    .dot{ width:20px; height:10px; border-radius:99px; background: linear-gradient(135deg, var(--brand), var(--brand2)); box-shadow: 0 0 20px rgba(124,58,237,.55); }
    .links{ display:flex; gap:14px; flex-wrap:wrap; align-items:center; }
    .pill{
      padding:8px 12px; border:1px solid var(--border); border-radius:999px;
      color:var(--muted); font-weight:600; font-size:24px;
      background: rgba(255,255,255,.03);
    }
    .pill:hover{ border-color: rgba(124,58,237,.55); color: var(--text); }

    .hero{ padding:44px 0 18px; display:grid; grid-template-columns: 1.4fr .9fr; gap:18px; align-items:stretch; }
    @media (max-width: 900px){ .hero{ grid-template-columns: 1fr; } }

    .card{
      background: linear-gradient(180deg, rgba(255,255,255,.04), rgba(255,255,255,.02));
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding:22px;
    }
    .h1{ font-size:44px; line-height:1.05; margin:0 0 12px; letter-spacing:-.7px; }
    @media (max-width: 520px){ .h1{ font-size:36px; } }
    .sub{ margin:0 0 18px; color:var(--muted); font-size:16px; line-height:1.5; }
    .tags{ display:flex; flex-wrap:wrap; gap:10px; }
    .tag{
      border: 1px solid var(--border);
      background: rgba(124,0,237,.08);
      color: #d8cffd;
      padding: 8px 10px; border-radius: 999px;
      font-weight:700; font-size:13px;
    }
    .tag.alt{ background: rgba(34,197,94,.08); color:#bff5d2; }
    .cta{ display:flex; gap:12px; flex-wrap:wrap; margin-top:18px; }
    .btn{
      display:inline-flex; align-items:center; gap:10px;
      padding:11px 14px;
      border-radius: 14px;
      border: 1px solid var(--border);
      background: rgba(255,255,255,.04);
      font-weight:800;
    }
    .btn.primary{
      background: linear-gradient(135deg, rgba(124,58,237,.95), rgba(34,197,94,.65));
      border-color: rgba(255,255,255,.18);
    }
    .btn:hover{ transform: translateY(-1px); transition: .15s ease; }
    .muted{ color:var(--muted); }

    .side h3{ margin:0 0 10px; font-size:16px; color:#d9def0; }
    .side .row{ display:flex; justify-content:space-between; gap:12px; padding:10px 0; border-bottom:1px dashed rgba(255,255,255,.10); }
    .side .row:last-child{ border-bottom:none; }
    .kv{ color:var(--muted); font-weight:700; }
    .vv{ font-weight:800; }

    .section{ margin-top:26px; }
    .section h2{ margin:0 0 12px; font-size:22px; letter-spacing:-.2px; }
    .grid{ display:grid; grid-template-columns: repeat(3, 1fr); gap:14px; }
    @media (max-width: 980px){ .grid{ grid-template-columns: repeat(2, 1fr); } }
    @media (max-width: 640px){ .grid{ grid-template-columns: 1fr; } }

    .proj{
      background: linear-gradient(180deg, rgba(16,24,43,.85), rgba(15,23,42,.85));
      border:1px solid var(--border);
      border-radius: var(--radius);
      padding:16px;
      box-shadow: 0 12px 30px rgba(0,0,0,.25);
      display:flex;
      flex-direction:column;
      gap:10px;
      min-height: 210px;
    }
    .proj .top{ display:flex; gap:10px; align-items:flex-start; justify-content:space-between; }
    .proj h3{ margin:0; font-size:16px; }
    .badge{
      font-size:12px; font-weight:900;
      padding:6px 10px; border-radius:999px;
      border:1px solid rgba(255,255,255,.14);
      background: rgba(255,255,255,.03);
      color: var(--muted);
      white-space:nowrap;
    }
    .proj p{ margin:0; color:var(--muted); line-height:1.45; font-size:14px; }
    .proj ul{ margin:0; padding-left:18px; color:var(--muted); font-size:14px; line-height:1.45; }
    .meta{ display:flex; flex-wrap:wrap; gap:8px; margin-top:auto; }
    .chip{
      font-size:12px; font-weight:800;
      padding:6px 9px; border-radius:999px;
      border:1px solid rgba(124,58,237,.30);
      background: rgba(124,58,237,.10);
      color:#d8cffd;
    }
    .chip.g{ border-color: rgba(34,197,94,.30); background: rgba(34,197,94,.10); color:#bff5d2; }
    .proj .actions{ display:flex; gap:10px; flex-wrap:wrap; margin-top:10px; }
    .proj .link{
      font-size:13px; font-weight:900;
      color:#e9e6ff;
      border:1px solid rgba(255,255,255,.14);
      background: rgba(255,255,255,.03);
      padding:8px 10px; border-radius:12px;
    }
    .proj .link:hover{ border-color: rgba(34,197,94,.45); }

    .footer{
      margin-top:34px;
      padding-top:18px;
      border-top:1px solid rgba(255,255,255,.10);
      color:var(--muted);
      display:flex;
      justify-content:space-between;
      gap:10px;
      flex-wrap:wrap;
      font-size:14px;
    }
    .small{ font-size:14px; color: rgba(167,176,195,.9); }
  </style>
</head>

<body>
 <section class="hero">
      <img src="../../Downloads/49E590F3-8FB8-4C2F-9031-1C44B8E6C516.jpeg" alt="Cason Allen headshot" class="headshot">

  <div class="nav">
    <div class="nav-inner">
      <div class="logo">
        <span class="dot" aria-hidden="true"></span>
        <span>Cason Allen</span>
      </div>
      <div class="links">
        <a class="pill" href="#projects">Projects</a>
        <a class="pill" href="#experience">Experience</a>
        <a class="pill" href="#contact">Contact</a>
        <!-- Replace the links below with your real URLs -->
        <a class="pill" href="https://cas0nal.github.io/" target="_blank" rel="noreferrer">Website</a>
        <a class="pill" href="https://linkedin.com/in/casonallen" target="_blank" rel="noreferrer">LinkedIn</a>
        <a class="pill" href="mailto:casonallen15@gmail.com">Email</a>
      </div>
    </div>
  </div>

  <div class="wrap">
    <section class="hero">
      <div class="card">
        <h1 class="h1">Robotics, Haptics, and Human-Robot Interaction</h1>
        <p class="sub">
          Mechanical Engineering (BS), graduating <b>May 2026</b>. I build human-in-the-loop robotic systems —
          combining <b>computer vision</b>, <b>motion control</b>, and <b>rapid prototyping</b> to translate human intent into precise robotic action.
        </p>

        <div class="tags" aria-label="Key focus areas">
          <span class="tag">Haptics</span>
          <span class="tag">Mechatronics</span>
          <span class="tag alt">OpenCV</span>
          <span class="tag alt">Motion Control</span>
          <span class="tag">Robotics Prototyping</span>
          <span class="tag alt">ROS (learning/using)</span>
        </div>

        <div class="cta">
          <a class="btn primary" href="#projects">View Projects</a>
          <a class="btn" href="#contact">Contact</a>
          <!-- Add a PDF resume link if you want -->
          </div>


      </div>

      <aside class="card side">
        <h3>Quick Facts</h3>
        <div class="row"><span class="kv">Degree</span><span class="vv">BS Mechanical Engineering</span></div>
        <div class="row"><span class="kv">Graduation</span><span class="vv">May 2026</span></div>
        <div class="row"><span class="kv">Core Stack</span><span class="vv">Python • OpenCV • Arduino • Simulink • SolidWorks</span></div>
        <div class="row"><span class="kv">Strength</span><span class="vv">Vision → Motion + Prototyping</span></div>
        <div class="row"><span class="kv">Interested In</span><span class="vv">Robotics R&D</span></div>
        <div class="row"><span class="kv">Portfolio</span><span class="vv">Projects + Research</span></div>
      </aside>
    </section>

    <section class="section" id="projects">
      <h2>Featured Projects</h2>
      <div class="grid">

        <!--<Haptic HAnD> -->
        <article class="proj">
          <div class="top">
            <h3>Haptic HaND (Senior Design)</h3>
            <span class="badge">2025–2026</span>
          </div>

            <img src="../../Downloads/hapticarm.png" height="250" width="385"/>
            <p>
            Affordable educational platform for dexterous robotics: haptic glove paired with a robotic hand.
            My focus: computer vision motion tracking + mapping to gantry and wrist actuation.
          </p>
          <ul>
            <li>OpenCV hand-tracking capturing translation + wrist orientation (yaw/roll)</li>
            <li>Real-time mapping pipeline: vision → control outputs → actuation</li>
            <li>Designed for classroom hardware (webcam/doc cam)</li>
          </ul>
          <div class="meta">
            <span class="chip g">OpenCV</span>
            <span class="chip">Python</span>
            <span class="chip">Mechatronics</span>
            <span class="chip g">Control</span>
          </div>
          <div class="actions">
            <a class="link" href="#" target="_blank" rel="noreferrer">Demo Video (add)</a>
            <a class="link" href="#" target="_blank" rel="noreferrer">Code (add)</a>
          </div>
        </article>

          <!--<Rattler Robotics Arm> -->
          <article class="proj">
          <div class="top">
              <h3>The Rattler Robotics Club — Depth Camera + Robot Arm</h3>



            <span class="badge">President: 2025–Present</span>
          </div>
          <p>
            <img src="../../Downloads/realsensearm.png" alt="Depth camera robotic arm" height="250" width="450">
            Leading a project involving integration of a depth camera with a robotic arm to support digital object reconstruction for AEC workflows.
          </p>
          <ul>
            <li>Sensor integration and calibration pipeline planning</li>
            <li>Applied robotics for real-world reconstruction tasks</li>
          </ul>
          <div class="meta">
            <span class="chip">Robotics</span>
            <span class="chip g">Perception</span>
            <span class="chip">Systems</span>


          </div>
          <div class="actions">
            <a class="link" href="#" target="_blank" rel="noreferrer">Project Page (add)</a>
          </div>
        </article>

          <!--<Mechatronics Class: Soil Sifter> -->
          <article class="proj">
          <div class="top">
              <h3>Mechatronics Class: Soil Sifter</h3>



            <span class="badge">Fall 2025</span>
          </div>
          <p>
              <img src="../../Downloads/soilsifer.png" height="250" width="579"/>
            Created a vibrating soil sifter for Mechatronics I class, capable of separating soil for composting.</p>
          <ul>
            <li>User centered design with applied sensors and motors</li>
            <li>Systematic approach for solving real-world problem</li>
          </ul>
          <div class="meta">
            <span class="chip">Mechatronics</span>
            <span class="chip g">Prototyping</span>
            <span class="chip">Automation</span>


          </div>
          <div class="actions">
            <a class="link" href="#" target="_blank" rel="noreferrer">Project Page (add)</a>
          </div>
        </article>

        <!--<Hunter College VR-REU> -->
        <article class="proj">
          <div class="top">
            <h3>Hunter College VR-REU — Unity STEM Education App</h3>
            <span class="badge">Summer 2024</span>
          </div>


            <img src="../../Downloads/vrreu game.png" height="250" width="450"/>
            <p>

            Built an interactive 3D desktop/VR educational experience to teach K-12 students scientific instruments.
          </p>
          <ul>
            <li>Unity + Visual Studio development</li>
            <li>User testing and learning assessment for a research paper</li>
          </ul>
          <div class="meta">
            <span class="chip g">Unity</span>
            <span class="chip">C#</span>
            <span class="chip">UX Testing</span>
          </div>
          <div class="actions">
            <a class="link" href="#" target="_blank" rel="noreferrer">Demo (add)</a>
          </div>
        </article>

        <!--<FAMU-FSU Haptic Telerobot> -->
          <article class="proj">
          <div class="top">
            <h3>Haptic Telerobotic “Cobot” Research</h3>
            <span class="badge">Spring 2024</span>
          </div>
              <img src="../../Downloads/force sensor.png" height="250" width="373"/>
          <p>
            Optimized force-sensor placement on a human-interactive component for a haptic telerobotic device.
          </p>
          <ul>
            <li>SolidWorks + dynamic analysis to guide sensor placement</li>
            <li>Systems thinking: human interaction → sensing → control implications</li>
          </ul>
          <div class="meta">
            <span class="chip">SolidWorks</span>
            <span class="chip g">Dynamics</span>
            <span class="chip">Sensors</span>
          </div>
          <div class="actions">
            <a class="link" href="#" target="_blank" rel="noreferrer">Write-up (add)</a>
          </div>
        </article>

        <!--<NASA Haptic Glove> -->
        <article class="proj">
          <div class="top">
            <h3>NASA KSC — Haptic Feedback Glove</h3>
            <span class="badge">Summer 2023</span>
          </div>

            <img src="../../Downloads/nashand.png" height="250" width="600"/>
            <p>
            Designed a haptic glove proof-of-concept for immersive simulation/VR training:
            movement restriction + touch simulation + ergonomic support.
          </p>
          <ul>
            <li>Built and iterated prototype designs (3D-printed POC)</li>
            <li>Explored actuation strategies and constraints for realistic feedback</li>
          </ul>
          <div class="meta">
            <span class="chip">Haptics</span>
            <span class="chip g">Prototyping</span>
            <span class="chip">3D Printing</span>
          </div>
          <div class="actions">
            <a class="link" href="#" target="_blank" rel="noreferrer">Photos (add)</a>
          </div>
        </article>

        <!--<NASA Live Data Interface> -->
        <article class="proj">
          <div class="top">
            <h3>NASA KSC — Live Data Dashboard</h3>
            <span class="badge">Summer 2023</span>
          </div>

            <img src="../../Downloads/livedatafeed.png" height="250" width="500"/>
            <p>
            Built a configurable dashboard for live data streaming so users could view changing data instantly.
          </p>
          <ul>
            <li>Python + Plotly Dash for interactive visualization</li>
            <li>Focused on usability and configurable views</li>
          </ul>
          <div class="meta">
            <span class="chip g">Python</span>
            <span class="chip">Plotly Dash</span>
            <span class="chip">Data UI</span>
          </div>
          <div class="actions">
            <a class="link" href="#" target="_blank" rel="noreferrer">Repo (add)</a>
          </div>
        </article>

        <!--<Regeneron ISEF - Quantum Levitation Arm> -->
        <article class="proj">
          <div class="top">
            <h3>Regeneron ISEF - Quantum Levitation Arm</h3>
            <span class="badge">2021-2022</span>
          </div>


            <img src="../../Downloads/isef.png" height="250" width="672"/>
            <p>
            Conducted research on integrating the superconductor, YBCO, ability to flux pin in robotic arm for applications in space.
          </p>
          <ul>
            <li>Arduino + Superconductorinterfacing with robotics</li>
            <li>Focused on control and heat transfer from solenoid to superconductor</li>
          </ul>
          <div class="meta">
            <span class="chip g">Electronics</span>
            <span class="chip">Superconductor</span>
            <span class="chip">Controls</span>
          </div>
          <div class="actions">
            <a class="link" href="#" target="_blank" rel="noreferrer">Repo (add)</a>
          </div>
        </article>


      </div>
    </section>

    <section class="section" id="experience">
      <h2>Experience Snapshot</h2>
      <div class="grid">
        <article class="proj">
          <div class="top">
            <h3>Research Assistant — Physics (Dark Matter)</h3>
            <span class="badge">2025–Present</span>
          </div>
          <p>
            Data analysis on the impact of magnetic field orientation for dark matter detection experiments; investigating peak differences and material effects.
          </p>
          <div class="meta">
            <span class="chip g">Data Analysis</span>
            <span class="chip">Experiment</span>
          </div>
        </article>

        <article class="proj">
          <div class="top">
            <h3>ASME/NSF Student Design Essay (Winner)</h3>
            <span class="badge">2025</span>
          </div>
          <p>
            Wrote a winning paper envisioning a successful design & manufacturing enterprise in 2040 and presented at IDETC-CIE.
          </p>
          <div class="meta">
            <span class="chip">Technical Writing</span>
            <span class="chip g">Presentation</span>
          </div>
        </article>

        <article class="proj">
          <div class="top">
            <h3>President — Rattler Robotics Club</h3>
            <span class="badge">2025–Present</span>
          </div>
          <p>
            Revived an inactive robotics club to 30+ active members; lead workshops, coordinate outreach, and build technical projects.
          </p>
          <div class="meta">
            <span class="chip g">Leadership</span>
            <span class="chip">Workshops</span>
          </div>
        </article>
      </div>
    </section>

    <section class="section" id="contact">
      <h2>Contact</h2>
      <div class="card">
        <p class="sub" style="margin:0 0 12px;">
          Want to talk robotics R&D, haptics, or vision-based motion control? Email is fastest.
        </p>
        <div class="cta">
          <a class="btn primary" href="mailto:casonallen15@gmail.com">Email: casonallen15@gmail.com</a>
          <a class="btn" href="https://linkedin.com/in/casonallen" target="_blank" rel="noreferrer">LinkedIn</a>
          <a class="btn" href="https://cas0nal.github.io/" target="_blank" rel="noreferrer">GitHub Pages</a>
        </div>
        <p class="small" style="margin-top:12px;">
          Optional: add a Calendly link + a short “What I’m looking for” line (Robotics R&D / Mechatronics / Haptics).
        </p>
      </div>
    </section>

    <div class="footer">
      <div>© <span id="y"></span> Cason Allen • Built for GitHub Pages</div>
      <div class="small">Last updated: <span id="d"></span></div>
    </div>
  </div>

  <script>
    const now = new Date();
    document.getElementById("y").textContent = now.getFullYear();
    document.getElementById("d").textContent = now.toLocaleDateString(undefined, { year:"numeric", month:"short", day:"numeric" });
  </script>
</body>
</html>
