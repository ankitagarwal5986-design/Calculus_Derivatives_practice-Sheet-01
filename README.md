<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Brain and Mind Academy | Calculus: Guided Step-by-Step Differentiation Workbook</title>
  <style>
    :root {
      --primary-blue: #1e3a8a;
      --primary-dark: #0f172a;
      --accent-gold: #d97706;
      --accent-gold-light: #fef3c7;
      --correct-green: #059669;
      --correct-green-light: #d1fae5;
      --incorrect-red: #dc2626;
      --incorrect-red-light: #fee2e2;
      --skipped-amber: #f59e0b;
      --skipped-amber-light: #fffbeb;
      --unvisited-gray: #94a3b8;
      --unvisited-light: #f1f5f9;
      --bg-slate: #f8fafc;
      --card-white: #ffffff;
      --text-main: #1e293b;
      --text-muted: #64748b;
      --border-color: #e2e8f0;
      --radius-sm: 6px;
      --radius-md: 10px;
      --radius-lg: 16px;
      --shadow-sm: 0 1px 3px rgba(0,0,0,0.08);
      --shadow-md: 0 4px 6px -1px rgba(0,0,0,0.1), 0 2px 4px -2px rgba(0,0,0,0.06);
      --shadow-lg: 0 10px 15px -3px rgba(0,0,0,0.1), 0 4px 6px -4px rgba(0,0,0,0.05);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Segoe UI', -apple-system, BlinkMacSystemFont, Roboto, sans-serif;
      background-color: var(--bg-slate);
      color: var(--text-main);
      line-height: 1.6;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* Standard Math Formatting */
    .math-frac {
      display: inline-flex;
      flex-direction: column;
      vertical-align: -0.55em;
      text-align: center;
      padding: 0 4px;
      line-height: 1.1;
    }
    .math-frac .num { border-bottom: 1.5px solid currentColor; padding-bottom: 1px; }
    .math-frac .den { padding-top: 1px; }
    .math-var { font-style: italic; font-family: "Cambria Math", "Times New Roman", serif; font-weight: 600; }
    
    header {
      background: linear-gradient(135deg, var(--primary-dark) 0%, var(--primary-blue) 100%);
      color: #ffffff; padding: 1rem 1.5rem; box-shadow: var(--shadow-md); position: sticky; top: 0; z-index: 100;
    }
    .header-container {
      max-width: 1400px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 1rem;
    }
    .brand-group { display: flex; align-items: center; gap: 12px; }
    .brand-logo {
      width: 42px; height: 42px; background: linear-gradient(135deg, #fbbf24, #d97706);
      border-radius: 10px; display: flex; align-items: center; justify-content: center; font-weight: 800; color: #fff; font-size: 1.25rem;
    }
    .brand-title h1 { font-size: 1.15rem; font-weight: 700; }
    .brand-title p { font-size: 0.8rem; color: #93c5fd; }
    .user-actions { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
    .user-badge {
      background: rgba(255, 255, 255, 0.12); border: 1px solid rgba(255, 255, 255, 0.2);
      padding: 6px 12px; border-radius: 20px; font-size: 0.85rem; color: #f1f5f9; display: flex; align-items: center; gap: 6px;
    }
    .btn-icon {
      background: rgba(255, 255, 255, 0.15); border: none; color: #ffffff; padding: 8px 12px; border-radius: var(--radius-sm); cursor: pointer; font-size: 0.85rem; font-weight: 600;
    }
    .btn-icon:hover { background: rgba(255, 255, 255, 0.25); }

    main { max-width: 1400px; width: 100%; margin: 1.5rem auto; padding: 0 1rem; flex: 1; }
    .view-section { display: none; }
    .view-section.active { display: block; animation: fadeIn 0.25s ease-in-out; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }

    /* Login & Gate */
    .card-center { max-width: 540px; margin: 3rem auto; background: var(--card-white); border-radius: var(--radius-lg); padding: 2.5rem; box-shadow: var(--shadow-lg); border: 1px solid var(--border-color); text-align: center; }
    .login-icon { width: 64px; height: 64px; background: #eff6ff; color: var(--primary-blue); border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto 1.25rem auto; font-size: 2rem; }
    .form-group { text-align: left; margin-bottom: 1.25rem; }
    .form-group label { display: block; font-size: 0.85rem; font-weight: 600; margin-bottom: 6px; }
    .form-control { width: 100%; padding: 12px; border: 1.5px solid var(--border-color); border-radius: var(--radius-sm); font-size: 1rem; outline: none; }
    .form-control:focus { border-color: var(--primary-blue); box-shadow: 0 0 0 3px rgba(30, 58, 138, 0.15); }
    .btn-primary { width: 100%; background: linear-gradient(135deg, var(--primary-blue), #2563eb); color: #ffffff; border: none; padding: 13px; font-weight: 700; font-size: 1rem; border-radius: var(--radius-sm); cursor: pointer; box-shadow: 0 4px 6px rgba(37, 99, 235, 0.25); }
    .btn-primary:hover { box-shadow: 0 6px 12px rgba(37, 99, 235, 0.35); transform: translateY(-1px); }

    .video-gate-card { max-width: 880px; margin: 1.5rem auto; background: var(--card-white); border-radius: var(--radius-lg); padding: 2rem; border: 1px solid var(--border-color); box-shadow: var(--shadow-lg); }
    .topic-pill { display: inline-block; padding: 4px 10px; background: var(--accent-gold-light); color: var(--accent-gold); font-weight: 700; font-size: 0.75rem; border-radius: 12px; text-transform: uppercase; margin-bottom: 6px; }
    .video-wrapper { position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; border-radius: var(--radius-md); background: #000; margin: 1.25rem 0; box-shadow: var(--shadow-md); }
    .video-wrapper iframe { position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0; }
    .video-confirm-box { background: #f0fdf4; border: 1.5px solid #86efac; border-radius: var(--radius-md); padding: 1.25rem; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 1rem; }

    /* Learning Workspace Grid */
    .learning-grid-layout { display: grid; grid-template-columns: 1fr 340px; gap: 1.5rem; align-items: start; }
    @media (max-width: 1024px) { .learning-grid-layout { grid-template-columns: 1fr; } }
    
    .problem-card { background: var(--card-white); border-radius: var(--radius-lg); padding: 2rem; box-shadow: var(--shadow-md); border: 1px solid var(--border-color); }
    .problem-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 1.25rem; padding-bottom: 0.75rem; border-bottom: 1px solid var(--border-color); }
    .p-tag { font-size: 1.15rem; font-weight: 800; color: var(--primary-blue); }
    .status-badge { font-size: 0.8rem; font-weight: 700; padding: 4px 10px; border-radius: 12px; text-transform: uppercase; }
    .badge-unvisited { background: var(--unvisited-light); color: var(--unvisited-gray); }
    .badge-progress { background: #dbeafe; color: #1e40af; }
    .badge-complete { background: var(--correct-green-light); color: var(--correct-green); }
    .badge-skipped { background: var(--skipped-amber-light); color: var(--skipped-amber); }

    .problem-context { font-size: 1.1rem; font-weight: 500; margin-bottom: 1.5rem; background: #f8fafc; border-left: 4px solid var(--accent-gold); padding: 14px 18px; border-radius: var(--radius-sm); }

    /* Progressive Multi-Step MCQ Cards */
    .steps-container { display: flex; flex-direction: column; gap: 1.25rem; }
    .step-card { border: 2px solid var(--border-color); border-radius: var(--radius-md); padding: 1.25rem 1.5rem; background: #ffffff; transition: all 0.2s; }
    .step-card.active { border-color: #3b82f6; box-shadow: 0 4px 12px rgba(59, 130, 246, 0.12); }
    .step-card.completed { border-color: var(--correct-green); background: #fcfdfc; }
    .step-card.locked { background: #f8fafc; opacity: 0.5; user-select: none; }
    
    .step-header-bar { display: flex; justify-content: space-between; align-items: center; margin-bottom: 0.75rem; }
    .step-title-text { font-weight: 700; font-size: 1rem; color: var(--primary-dark); }
    .step-status-indicator { font-size: 0.8rem; font-weight: 700; padding: 2px 8px; border-radius: 6px; }
    .step-card.completed .step-status-indicator { background: var(--correct-green-light); color: var(--correct-green); }
    .step-card.active .step-status-indicator { background: #dbeafe; color: #1e40af; }
    .step-card.locked .step-status-indicator { background: #e2e8f0; color: #64748b; }

    .step-prompt { font-size: 1rem; font-weight: 600; margin-bottom: 1rem; color: var(--text-main); }

    /* MCQ Options Layout */
    .mcq-options-grid { display: flex; flex-direction: column; gap: 8px; margin-bottom: 1rem; }
    .mcq-option-item {
      display: flex; align-items: center; padding: 10px 14px; border: 1.5px solid var(--border-color); border-radius: var(--radius-sm);
      cursor: pointer; transition: all 0.15s ease; background: #ffffff; user-select: none;
    }
    .mcq-option-item:hover:not(.disabled) { border-color: #93c5fd; background: #f8faff; }
    .mcq-option-item.selected { border-color: var(--primary-blue); background: #eff6ff; }
    .mcq-option-item.correct-reveal { border-color: var(--correct-green) !important; background: var(--correct-green-light) !important; color: #065f46 !important; font-weight: 700; }
    .mcq-option-item.incorrect-reveal { border-color: var(--incorrect-red) !important; background: var(--incorrect-red-light) !important; color: #991b1b !important; }
    .mcq-letter {
      width: 26px; height: 26px; border-radius: 50%; background: #f1f5f9; border: 1.5px solid var(--border-color);
      display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 0.8rem; margin-right: 12px; flex-shrink: 0;
    }
    .mcq-option-item.selected .mcq-letter { background: var(--primary-blue); color: #fff; border-color: var(--primary-blue); }
    .mcq-option-item.correct-reveal .mcq-letter { background: var(--correct-green); color: #fff; border-color: var(--correct-green); }
    .mcq-option-item.incorrect-reveal .mcq-letter { background: var(--incorrect-red); color: #fff; border-color: var(--incorrect-red); }

    .step-controls { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; margin-top: 0.75rem; padding-top: 0.75rem; border-top: 1px dashed var(--border-color); }
    .step-feedback-msg { font-size: 0.88rem; font-weight: 600; }
    .step-feedback-msg.correct { color: #166534; }
    .step-feedback-msg.incorrect { color: #b91c1c; }

    /* Palette Sidebar */
    .palette-card { background: var(--card-white); border-radius: var(--radius-lg); padding: 1.5rem; border: 1px solid var(--border-color); position: sticky; top: 90px; box-shadow: var(--shadow-md); }
    .palette-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 6px; margin: 1rem 0; max-height: 340px; overflow-y: auto; padding-right: 4px; }
    .palette-btn { aspect-ratio: 1; border-radius: var(--radius-sm); border: 1.5px solid var(--border-color); background: var(--unvisited-light); color: var(--text-muted); font-weight: 700; cursor: pointer; display: flex; align-items: center; justify-content: center; transition: all 0.15s ease; font-size: 0.9rem; }
    .palette-btn.active { border: 2.5px solid #2563eb !important; background: #dbeafe !important; color: var(--primary-blue) !important; }
    .palette-btn.completed { background: var(--correct-green) !important; color: #ffffff !important; border-color: var(--correct-green) !important; }
    .palette-btn.progress { background: #93c5fd !important; border-color: #3b82f6 !important; color: #0f172a !important; }
    .palette-btn.skipped { background: var(--skipped-amber) !important; color: #ffffff !important; border-color: var(--skipped-amber) !important; }
    .palette-legend { border-top: 1px solid var(--border-color); padding-top: 0.75rem; display: grid; grid-template-columns: 1fr 1fr; gap: 6px; font-size: 0.75rem; }
    .legend-item { display: flex; align-items: center; gap: 4px; color: var(--text-muted); }
    .legend-color { width: 10px; height: 10px; border-radius: 2px; }

    .problem-action-bar { display: flex; justify-content: space-between; align-items: center; padding-top: 1.25rem; border-top: 1px solid var(--border-color); margin-top: 1.5rem; flex-wrap: wrap; gap: 10px; }
    .btn { padding: 9px 16px; border-radius: var(--radius-sm); font-weight: 700; font-size: 0.92rem; cursor: pointer; border: none; display: inline-flex; align-items: center; gap: 6px; transition: all 0.2s ease; }
    .btn-step-check { background: var(--primary-blue); color: #ffffff; }
    .btn-step-check:hover:not(:disabled) { background: #1d4ed8; }
    .btn-step-back { background: #f1f5f9; color: var(--text-main); border: 1px solid var(--border-color); }
    .btn-secondary { background: #e2e8f0; color: var(--text-main); }
    .btn-skip { background: #ffffff; color: var(--skipped-amber); border: 1.5px solid var(--skipped-amber); }
    .btn:disabled { opacity: 0.5; cursor: not-allowed; }

    /* Results Review Sheet */
    .score-hero-card { background: linear-gradient(135deg, var(--primary-dark) 0%, var(--primary-blue) 100%); color: #ffffff; border-radius: var(--radius-lg); padding: 2.5rem 2rem; text-align: center; margin-bottom: 2rem; box-shadow: var(--shadow-lg); }
    .score-circle { width: 115px; height: 115px; border-radius: 50%; background: rgba(255,255,255,0.1); border: 4px solid var(--accent-gold); display: flex; flex-direction: column; align-items: center; justify-content: center; margin: 0 auto 1rem auto; }
    .stats-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 1rem; max-width: 600px; margin: 1.5rem auto 0 auto; }
    .stat-pill { background: rgba(255,255,255,0.1); padding: 10px; border-radius: var(--radius-md); }
    .review-card { background: #ffffff; border: 1px solid var(--border-color); border-radius: var(--radius-md); padding: 1.5rem; margin-bottom: 1rem; box-shadow: var(--shadow-sm); }

    .modal-overlay { display: none; position: fixed; inset: 0; background: rgba(15,23,42,0.65); backdrop-filter: blur(3px); z-index: 999; align-items: center; justify-content: center; padding: 1rem; }
    .modal-overlay.active { display: flex; }
    .modal-box { background: #ffffff; max-width: 480px; width: 100%; border-radius: var(--radius-lg); padding: 2rem; text-align: center; }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="header-container">
      <div class="brand-group">
        <div class="brand-logo">d/dx</div>
        <div class="brand-title">
          <h1>Brain and Mind Academy</h1>
          <p>Calculus Differentiation • 25 Multi-Step Guided MCQ Worksheet</p>
        </div>
      </div>
      <div class="user-actions" id="headerActions" style="display: none;">
        <button class="btn-icon" id="revisitVideoBtn">📺 Concept Lesson</button>
        <div class="user-badge"><span id="userEmailSpan">student@academy.com</span></div>
        <button class="btn-icon" id="soundToggleBtn"><span id="soundIcon">🔊</span></button>
        <button class="btn-icon" id="switchUserBtn">Logout</button>
      </div>
    </div>
  </header>

  <main>
    
    <!-- 1. Authentication Portal -->
    <section id="loginView" class="view-section active">
      <div class="card-center">
        <div class="login-icon">📐</div>
        <h2>25-Question Multi-Step MCQ Worksheet</h2>
        <p>Progressively think through outer/inner rules, algebraic substitutions, and final derivative forms across all calculus modules.</p>
        <form id="loginForm">
          <div class="form-group">
            <label for="studentEmail">Student Verification Email ID</label>
            <input type="email" id="studentEmail" class="form-control" placeholder="student@academy.com" required autocomplete="email" />
          </div>
          <button type="submit" class="btn-primary">Launch Guided Practice Sheet →</button>
        </form>
      </div>
    </section>

    <!-- 2. Concept Video Gateway -->
    <section id="videoGateView" class="view-section">
      <div class="video-gate-card">
        <div style="margin-bottom: 1rem;">
          <span class="topic-pill">Required Core Theory</span>
          <h2 style="color: var(--primary-dark); font-size: 1.4rem; margin-top: 4px;">Chain Rule & Implicit Differentiation Masterclass</h2>
          <p style="color: var(--text-muted); font-size: 0.95rem;">Review outer-inner chain decompositions, natural log expansions, and implicit derivatives before solving problems.</p>
        </div>
        <div class="video-wrapper">
          <iframe id="conceptVideoIframe" src="https://www.youtube-nocookie.com/embed/S49A-b7STpU" title="Calculus Chain Rule Masterclass" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
        </div>
        <div class="video-confirm-box">
          <div>
            <strong>Ready to start solving step-by-step?</strong>
            <p style="font-size: 0.88rem; color: #166534; margin-top:2px;">Each of the 25 problems requires progressive thinking across structured multiple-choice checkpoints.</p>
          </div>
          <button class="btn btn-primary" id="confirmVideoWatchedBtn" style="width: auto; padding: 12px 22px;">Yes, I'm Ready to Solve! →</button>
        </div>
      </div>
    </section>

    <!-- 3. Dynamic Guided Learning Workspace -->
    <section id="sheetView" class="view-section">
      <div class="learning-grid-layout">
        
        <!-- Left Side: Active Problem & Step Sequence -->
        <div class="problem-card">
          <div class="problem-header">
            <div class="p-tag" id="pNumberDisplay">Problem 1 of 25</div>
            <div class="status-badge badge-unvisited" id="pStatusBadge">Unvisited</div>
          </div>
          
          <div class="problem-context" id="pContextDisplay"></div>

          <!-- Progressive Step Stack -->
          <div class="steps-container" id="stepsListContainer"></div>

          <!-- Problem Navigation Bar -->
          <div class="problem-action-bar">
            <div style="display: flex; gap: 8px;">
              <button class="btn btn-secondary" id="prevProblemBtn">← Prev Problem</button>
              <button class="btn btn-secondary" id="nextProblemBtn">Next Problem →</button>
            </div>
            <button class="btn btn-skip" id="skipProblemBtn">Skip Problem</button>
          </div>
        </div>

        <!-- Right Side: Sidebar Navigation Palette -->
        <aside class="palette-card">
          <div style="display:flex; justify-content:space-between; align-items:center;">
            <strong style="color:var(--primary-dark); font-size:1.02rem;">Worksheet Index</strong>
            <span style="font-size:0.85rem; color:var(--accent-gold); font-weight:700;" id="completionRateText">0/25 Solved</span>
          </div>
          <div class="palette-grid" id="paletteGridContainer"></div>
          <div class="palette-legend">
            <div class="legend-item"><div class="legend-color" style="background: var(--correct-green);"></div> Completed</div>
            <div class="legend-item"><div class="legend-color" style="background: #93c5fd;"></div> Working</div>
            <div class="legend-item"><div class="legend-color" style="background: var(--skipped-amber);"></div> Skipped</div>
            <div class="legend-item"><div class="legend-color" style="background: var(--unvisited-light); border:1px solid var(--border-color);"></div> Empty</div>
          </div>
          <button class="btn btn-primary" id="finishAssessmentBtn" style="margin-top: 1.25rem; width: 100%;">Finish & View Full Solutions</button>
        </aside>

      </div>
    </section>

    <!-- 4. Final Review & Score Dashboard -->
    <section id="reviewView" class="view-section">
      <div class="score-hero-card">
        <span class="topic-pill" style="background:rgba(255,255,255,0.15); color:#fcd34d;">Assessment Summary</span>
        <h2 style="margin: 0.5rem 0; font-size: 1.7rem;">Calculus Differentiation Mastery Report</h2>
        <div class="score-circle">
          <div id="finalScoreVal" style="font-size:2rem; font-weight:800;">0</div>
          <div style="font-size:0.8rem; color:#93c5fd;">out of 25</div>
        </div>
        <p id="performanceFeedbackDesc" style="color: #cbd5e1; font-size:0.95rem; max-width:520px; margin:0 auto;"></p>
        <div class="stats-row">
          <div class="stat-pill"><div style="font-size:0.75rem; color:#cbd5e1;">Accuracy</div><div id="accuracyStat" style="font-size:1.2rem; font-weight:700;">0%</div></div>
          <div class="stat-pill"><div style="font-size:0.75rem; color:#cbd5e1;">Solved</div><div id="correctCountStat" style="font-size:1.2rem; font-weight:700; color:#4ade80;">0</div></div>
          <div class="stat-pill"><div style="font-size:0.75rem; color:#cbd5e1;">Skipped</div><div id="skippedCountStat" style="font-size:1.2rem; font-weight:700; color:#fbbf24;">0</div></div>
        </div>
        <div style="margin-top: 1.5rem; display:flex; justify-content:center; gap:10px;">
          <button class="btn" style="background: rgba(255,255,255,0.2); color:#fff;" id="retakeQuizBtn">↺ Restart Worksheet</button>
          <button class="btn" style="background:#fff; color:var(--primary-dark);" onclick="window.print()">🖨️ Print Solutions</button>
        </div>
      </div>
      <h3 style="color: var(--primary-dark); margin-bottom:1rem;">Complete Step-by-Step Mathematical Solutions</h3>
      <div id="reviewListContainer"></div>
    </section>

  </main>

  <!-- Submit Modal -->
  <div class="modal-overlay" id="confirmModal">
    <div class="modal-box">
      <h3 style="color:var(--primary-dark); margin-bottom:0.5rem;">Submit Worksheet?</h3>
      <p style="color:var(--text-muted); font-size:0.92rem; margin-bottom:1.25rem;">Are you ready to submit your work and generate the full solutions sheet?</p>
      <div style="display:flex; justify-content:center; gap:10px;">
        <button class="btn btn-secondary" id="cancelModalBtn">Continue Solving</button>
        <button class="btn btn-primary" id="confirmSubmitModalBtn" style="width:auto;">Submit Now</button>
      </div>
    </div>
  </div>

  <script>
    /* ==========================================================================
       COMPLETE 25-QUESTION GUIDED MULTI-STEP MCQ DATASET (RANDOMIZED KEY INDEXES)
       ========================================================================== */
    const PROBLEMS_DATA = [
      // 1-8: General Power & Radical Chain Rule
      {
        id: 1,
        title: "Power Chain Rule [y = (x³ + 3)⁵]",
        context: "Differentiate the composite polynomial function: <span class='math-var'>y = (x³ + 3)⁵</span>.",
        steps: [
          {
            title: "Step 1: Identify Outer & Inner Decompositions",
            prompt: "Let <span class='math-var'>u = x³ + 3</span>. What are the outer derivative <span class='math-var'>dy/du</span> and inner derivative <span class='math-var'>du/dx</span>?",
            options: [
              "dy/du = 5u⁵ and du/dx = x²",
              "dy/du = u⁴ and du/dx = 3x³",
              "dy/du = 5u⁴ and du/dx = 3x²",
              "dy/du = 15u⁴ and du/dx = 3x²"
            ],
            correctIdx: 2,
            explanation: "Let <span class='math-var'>u = x³ + 3</span>, so <span class='math-var'>y = u⁵</span>. <span class='math-var'>dy/du = 5u⁴</span> and <span class='math-var'>du/dx = 3x²</span>."
          },
          {
            title: "Step 2: Combine Derivatives via the Chain Rule",
            prompt: "Multiplying <span class='math-var'>(dy/du) · (du/dx)</span> gives the final derivative <span class='math-var'>dy/dx</span>:",
            options: [
              "5x²(x³ + 3)⁴",
              "15x²(x³ + 3)⁴",
              "15x³(x³ + 3)⁴",
              "3x²(x³ + 3)⁵"
            ],
            correctIdx: 1,
            explanation: "<span class='math-var'>dy/dx = 5(x³ + 3)⁴ · (3x²) = 15x²(x³ + 3)⁴</span>."
          }
        ]
      },
      {
        id: 2,
        title: "Power Chain Rule [y = (-3x⁵ + 1)³]",
        context: "Differentiate: <span class='math-var'>y = (-3x⁵ + 1)³</span>.",
        steps: [
          {
            title: "Step 1: Differentiate Inner Polynomial",
            prompt: "What is the derivative of the inside <span class='math-var'>u = -3x⁵ + 1</span>?",
            options: [
              "-15x⁵",
              "-3x⁴",
              "-12x⁴",
              "-15x⁴"
            ],
            correctIdx: 3,
            explanation: "<span class='math-var'>d/dx(-3x⁵ + 1) = -15x⁴</span>."
          },
          {
            title: "Step 2: Assemble Full Derivative",
            prompt: "Applying <span class='math-var'>3(-3x⁵ + 1)² · (-15x⁴)</span> gives:",
            options: [
              "-45x⁴(-3x⁵ + 1)²",
              "-15x⁴(-3x⁵ + 1)²",
              "45x⁴(-3x⁵ + 1)²",
              "-45x⁵(-3x⁵ + 1)²"
            ],
            correctIdx: 0,
            explanation: "<span class='math-var'>dy/dx = -45x⁴(-3x⁵ + 1)²</span>."
          }
        ]
      },
      {
        id: 3,
        title: "Radical Chain Rule [f(x) = ⁴√(-3x⁴ - 2)]",
        context: "Differentiate: <span class='math-var'>f(x) = (-3x⁴ - 2)¹/⁴</span>.",
        steps: [
          {
            title: "Step 1: Power Rule on Outer Radical",
            prompt: "What is the derivative of <span class='math-var'>u¹/⁴</span> with respect to <span class='math-var'>u</span>?",
            options: [
              "(1/4) u³/⁴",
              "(1/4) u⁻³/⁴",
              "-(1/4) u⁻³/⁴",
              "(4) u⁻³/⁴"
            ],
            correctIdx: 1,
            explanation: "<span class='math-var'>d/du(u¹/⁴) = (1/4)u⁻³/⁴</span>."
          },
          {
            title: "Step 2: Multiply by Inner Derivative and Simplify",
            prompt: "With <span class='math-var'>du/dx = -12x³</span>, the simplified derivative is:",
            options: [
              "-12x³ / (-3x⁴ - 2)³/⁴",
              "3x³ / (-3x⁴ - 2)¹/⁴",
              "-3x⁴ / (-3x⁴ - 2)³/⁴",
              "-3x³ / (-3x⁴ - 2)³/⁴"
            ],
            correctIdx: 3,
            explanation: "<span class='math-var'>f'(x) = (1/4)(-3x⁴ - 2)⁻³/⁴(-12x³) = -3x³ / (-3x⁴ - 2)³/⁴</span>."
          }
        ]
      },
      {
        id: 4,
        title: "Square Root Function [f(x) = √(-2x² + 1)]",
        context: "Differentiate: <span class='math-var'>f(x) = (-2x² + 1)¹/²</span>.",
        steps: [
          {
            title: "Step 1: Compute Outer and Inner Derivatives",
            prompt: "What are the outer derivative <span class='math-var'>(1/2)u⁻¹/²</span> and inner derivative <span class='math-var'>u'</span>?",
            options: [
              "Outer = (1/2)(-2x² + 1)¹/² ; Inner = -4x",
              "Outer = (-2x² + 1)⁻¹/² ; Inner = -2x",
              "Outer = (1/2)(-2x² + 1)⁻¹/² ; Inner = -4x",
              "Outer = (1/2)(-2x² + 1)⁻¹/² ; Inner = 4x"
            ],
            correctIdx: 2,
            explanation: "<span class='math-var'>Outer = (1/2)(-2x² + 1)⁻¹/²</span> and <span class='math-var'>Inner = -4x</span>."
          },
          {
            title: "Step 2: Simplify the Result",
            prompt: "Simplifying <span class='math-var'>f'(x) = (1/2)(-2x² + 1)⁻¹/² (-4x)</span> yields:",
            options: [
              "-2x / √(-2x² + 1)",
              "-4x / √(-2x² + 1)",
              "-2x √(-2x² + 1)",
              "2x / √(-2x² + 1)"
            ],
            correctIdx: 0,
            explanation: "<span class='math-var'>f'(x) = -2x / √(-2x² + 1)</span>."
          }
        ]
      },
      {
        id: 5,
        title: "Negative Exponent Chain [y = (-x⁴ - 3)⁻²]",
        context: "Differentiate: <span class='math-var'>y = (-x⁴ - 3)⁻²</span>.",
        steps: [
          {
            title: "Step 1: Outer Negative Power Rule",
            prompt: "Differentiating the outer power <span class='math-var'>u⁻²</span> gives:",
            options: [
              "-2u⁻¹",
              "2u⁻³",
              "-u⁻³",
              "-2u⁻³"
            ],
            correctIdx: 3,
            explanation: "<span class='math-var'>d/du(u⁻²) = -2u⁻³</span>."
          },
          {
            title: "Step 2: Inner Derivative and Product",
            prompt: "Inner derivative is <span class='math-var'>-4x³</span>. The final derivative is:",
            options: [
              "-8x³ / (-x⁴ - 3)³",
              "8x³ / (-x⁴ - 3)³",
              "8x³ / (-x⁴ - 3)²",
              "4x³ / (-x⁴ - 3)³"
            ],
            correctIdx: 1,
            explanation: "<span class='math-var'>dy/dx = -2(-x⁴ - 3)⁻³(-4x³) = 8x³ / (-x⁴ - 3)³</span>."
          }
        ]
      },
      {
        id: 6,
        title: "Product Rule with Chain Rule [y = (3x³ + 1)(-4x² - 3)⁴]",
        context: "Differentiate: <span class='math-var'>y = (3x³ + 1)(-4x² - 3)⁴</span>.",
        steps: [
          {
            title: "Step 1: Set up the Product Rule Formulation",
            prompt: "Which expression correctly represents <span class='math-var'>u·v' + v·u'</span>?",
            options: [
              "(3x³ + 1) · 4(-4x² - 3)³ + (-4x² - 3)⁴ · (9x²)",
              "(9x²) · 4(-4x² - 3)³(-8x)",
              "(3x³ + 1) · 4(-4x² - 3)³(-8x) + (-4x² - 3)⁴ · (9x²)",
              "(3x³ + 1) · (-4x² - 3)³(-8x) + (-4x² - 3)⁴ · (9x²)"
            ],
            correctIdx: 2,
            explanation: "Apply product rule: <span class='math-var'>u·v' + v·u'</span> where <span class='math-var'>v' = 4(-4x²-3)³(-8x)</span>."
          },
          {
            title: "Step 2: Factor Common Terms",
            prompt: "Factoring out <span class='math-var'>x(-4x² - 3)³</span> leaves:",
            options: [
              "x(-4x² - 3)³(-132x³ - 27x - 32)",
              "x(-4x² - 3)³(-96x³ - 32)",
              "x(-4x² - 3)³(-132x³ + 27x)",
              "x(-4x² - 3)³(-120x³ - 32)"
            ],
            correctIdx: 0,
            explanation: "<span class='math-var'>x(-4x² - 3)³[-32(3x³ + 1) + 9x(-4x² - 3)] = x(-4x² - 3)³(-132x³ - 27x - 32)</span>."
          }
        ]
      },
      {
        id: 7,
        title: "Quotient Rule with Chain Rule",
        context: "Differentiate: <span class='math-var'>y = (x³ + 4)⁵ / (3x⁴ - 2)</span>.",
        steps: [
          {
            title: "Step 1: Differentiate Numerator using Chain Rule",
            prompt: "What is <span class='math-var'>d/dx[(x³ + 4)⁵]</span>?",
            options: [
              "5(x³ + 4)⁴",
              "15x²(x³ + 4)⁴",
              "15x³(x³ + 4)⁴",
              "5x²(x³ + 4)⁴"
            ],
            correctIdx: 1,
            explanation: "<span class='math-var'>5(x³ + 4)⁴ · 3x² = 15x²(x³ + 4)⁴</span>."
          },
          {
            title: "Step 2: Apply Quotient Rule [v·u' - u·v'] / v²",
            prompt: "The fully factored numerator over <span class='math-var'>(3x⁴ - 2)²</span> is:",
            options: [
              "15x²(x³ + 4)⁴(3x⁴ - 2) / (3x⁴ - 2)²",
              "3x²(x³ + 4)⁴(15x⁴ - 10) / (3x⁴ - 2)²",
              "x²(x³ + 4)⁴(11x⁴ - 10) / (3x⁴ - 2)²",
              "3x²(x³ + 4)⁴(11x⁴ - 16x - 10) / (3x⁴ - 2)²"
            ],
            correctIdx: 3,
            explanation: "Factoring yields <span class='math-var'>3x²(x³ + 4)⁴[5(3x⁴ - 2) - 4x(x³ + 4)] = 3x²(x³ + 4)⁴(11x⁴ - 16x - 10)</span>."
          }
        ]
      },
      {
        id: 8,
        title: "Nested Double Chain Rule",
        context: "Differentiate: <span class='math-var'>y = ((x + 5)⁵ - 1)⁴</span>.",
        steps: [
          {
            title: "Step 1: First Chain Application",
            prompt: "Differentiating outer power 4 yields:",
            options: [
              "4((x + 5)⁵ - 1)³ · d/dx((x + 5)⁵ - 1)",
              "4((x + 5)⁵ - 1)⁴ · d/dx((x + 5)⁵)",
              "20((x + 5)⁵ - 1)³",
              "4((x + 5)⁴ - 1)³"
            ],
            correctIdx: 0,
            explanation: "<span class='math-var'>4((x + 5)⁵ - 1)³ · d/dx((x + 5)⁵ - 1)</span>."
          },
          {
            title: "Step 2: Second Chain Application & Final Result",
            prompt: "Since <span class='math-var'>d/dx((x + 5)⁵ - 1) = 5(x + 5)⁴</span>, the total derivative is:",
            options: [
              "4((x + 5)⁵ - 1)³(x + 5)⁴",
              "20((x + 5)⁵ - 1)⁴(x + 5)⁴",
              "20((x + 5)⁵ - 1)³(x + 5)⁴",
              "5((x + 5)⁵ - 1)³(x + 5)⁴"
            ],
            correctIdx: 2,
            explanation: "<span class='math-var'>4 · 5 = 20((x + 5)⁵ - 1)³(x + 5)⁴</span>."
          }
        ]
      },
      // 9-12: General Exponentials & Logarithms (Base a)
      {
        id: 9,
        title: "General Base-a Exponential [y = 4^(4x⁴)]",
        context: "Differentiate: <span class='math-var'>y = 4^(4x⁴)</span>.",
        steps: [
          {
            title: "Step 1: Recall Formula d/dx[aᵘ] = aᵘ ln(a) · u'",
            prompt: "What is the derivative of the exponent <span class='math-var'>u = 4x⁴</span>?",
            options: [
              "16x⁴",
              "16x³",
              "4x³",
              "8x³"
            ],
            correctIdx: 1,
            explanation: "<span class='math-var'>d/dx(4x⁴) = 16x³</span>."
          },
          {
            title: "Step 2: State Full Derivative",
            prompt: "The complete derivative is:",
            options: [
              "16x³ · 4^(4x⁴)",
              "4^(4x⁴) ln 4",
              "4x³ · 4^(4x⁴) ln 4",
              "16x³ · 4^(4x⁴) ln 4"
            ],
            correctIdx: 3,
            explanation: "<span class='math-var'>dy/dx = 4^(4x⁴) ln 4 · 16x³ = 16x³ · 4^(4x⁴) ln 4</span>."
          }
        ]
      },
      {
        id: 10,
        title: "General Base-a Logarithm [y = log₃(3x²)]",
        context: "Differentiate: <span class='math-var'>y = log₃(3x²)</span>.",
        steps: [
          {
            title: "Step 1: Formula d/dx[log_a(u)] = u' / (u ln a)",
            prompt: "With <span class='math-var'>u = 3x²</span> and <span class='math-var'>u' = 6x</span>, the raw derivative is:",
            options: [
              "6x / (3x² ln 3)",
              "6x / 3x²",
              "3x² / (6x ln 3)",
              "1 / (3x² ln 3)"
            ],
            correctIdx: 0,
            explanation: "<span class='math-var'>dy/dx = 6x / (3x² ln 3)</span>."
          },
          {
            title: "Step 2: Simplify Rational Expression",
            prompt: "Simplifying <span class='math-var'>6x / (3x² ln 3)</span> gives:",
            options: [
              "2x / ln 3",
              "1 / (x ln 3)",
              "2 / (x ln 3)",
              "2 / (x² ln 3)"
            ],
            correctIdx: 2,
            explanation: "<span class='math-var'>6x / (3x² ln 3) = 2 / (x ln 3)</span>."
          }
        ]
      },
      {
        id: 11,
        title: "Logarithmic Power Property [y = log₅(-5x³ - 2)³]",
        context: "Differentiate: <span class='math-var'>y = log₅(-5x³ - 2)³</span>.",
        steps: [
          {
            title: "Step 1: Apply Log Exponent Rule",
            prompt: "Rewriting <span class='math-var'>y = log₅(-5x³ - 2)³</span> before differentiation gives:",
            options: [
              "log₅(3(-5x³ - 2))",
              "3 log₅(-5x³ - 2)",
              "(1/3) log₅(-5x³ - 2)",
              "3 log₅(-15x²)"
            ],
            correctIdx: 1,
            explanation: "Using <span class='math-var'>log(u^k) = k log(u)</span> gives <span class='math-var'>3 log₅(-5x³ - 2)</span>."
          },
          {
            title: "Step 2: Differentiate Simplified Log Form",
            prompt: "Differentiating <span class='math-var'>3 · [(-15x²) / ((-5x³ - 2) ln 5)]</span> yields:",
            options: [
              "-45x² / [(-5x³ - 2) ln 5]",
              "-15x² / [(-5x³ - 2) ln 5]",
              "-45x³ / [(-5x³ - 2) ln 5]",
              "45x² / [(-5x³ - 2) ln 5]"
            ],
            correctIdx: 0,
            explanation: "<span class='math-var'>dy/dx = -45x² / [(-5x³ - 2) ln 5]</span>."
          }
        ]
      },
      {
        id: 12,
        title: "Composite Exponential Power [y = (4^(x³) + 2)³]",
        context: "Differentiate: <span class='math-var'>y = (4^(x³) + 2)³</span>.",
        steps: [
          {
            title: "Step 1: Differentiate Inner Term 4^(x³)",
            prompt: "What is <span class='math-var'>d/dx(4^(x³))</span>?",
            options: [
              "x³ · 4^(x³) ln 4",
              "3x² · 4^(x³)",
              "4^(3x²) ln 4",
              "3x² · 4^(x³) ln 4"
            ],
            correctIdx: 3,
            explanation: "<span class='math-var'>d/dx(4^(x³)) = 4^(x³) ln 4 · 3x² = 3x² · 4^(x³) ln 4</span>."
          },
          {
            title: "Step 2: Apply Outer Power Rule",
            prompt: "Multiplying <span class='math-var'>3(4^(x³) + 2)² · [3x² · 4^(x³) ln 4]</span> gives:",
            options: [
              "3x² · 4^(x³) ln 4 · (4^(x³) + 2)²",
              "9x² · 4^(x³) ln 4 · (4^(x³) + 2)²",
              "9x² · (4^(x³) + 2)²",
              "9x³ · 4^(x³) ln 4 · (4^(x³) + 2)²"
            ],
            correctIdx: 1,
            explanation: "<span class='math-var'>dy/dx = 9x² · 4^(x³) ln 4 · (4^(x³) + 2)²</span>."
          }
        ]
      },
      // 13-16: Natural Logs & Natural Exponentials
      {
        id: 13,
        title: "Nested Natural Log [y = ln(ln(2x⁴))]",
        context: "Differentiate: <span class='math-var'>y = ln(ln(2x⁴))</span>.",
        steps: [
          {
            title: "Step 1: Inner Log Derivative",
            prompt: "What is <span class='math-var'>d/dx(ln(2x⁴))</span>?",
            options: [
              "8x³/x⁴",
              "1/(2x⁴)",
              "4/x",
              "4/x²"
            ],
            correctIdx: 2,
            explanation: "<span class='math-var'>8x³ / (2x⁴) = 4/x</span>."
          },
          {
            title: "Step 2: Outer Log Chain Application",
            prompt: "Applying <span class='math-var'>[1 / ln(2x⁴)] · (4/x)</span> yields:",
            options: [
              "4 / [x ln(2x⁴)]",
              "4x / ln(2x⁴)",
              "1 / [x ln(2x⁴)]",
              "4 / [x² ln(2x⁴)]"
            ],
            correctIdx: 0,
            explanation: "<span class='math-var'>dy/dx = 4 / [x ln(2x⁴)]</span>."
          }
        ]
      },
      {
        id: 14,
        title: "Trig with Natural Log Argument [y = cos(ln(4x³))]",
        context: "Differentiate: <span class='math-var'>y = cos(ln(4x³))</span>.",
        steps: [
          {
            title: "Step 1: Inner Derivative d/dx[ln(4x³)]",
            prompt: "What is <span class='math-var'>d/dx(ln(4x³))</span>?",
            options: [
              "12x²",
              "1/(4x³)",
              "3/x²",
              "3/x"
            ],
            correctIdx: 3,
            explanation: "<span class='math-var'>12x² / (4x³) = 3/x</span>."
          },
          {
            title: "Step 2: Outer Cosine Derivative and Product",
            prompt: "Multiplying <span class='math-var'>-sin(ln(4x³)) · (3/x)</span> yields:",
            options: [
              "-sin(ln(4x³)) / x",
              "3 cos(ln(4x³)) / x",
              "-3 sin(ln(4x³)) / x",
              "-3 sin(ln(4x³)) / x²"
            ],
            correctIdx: 2,
            explanation: "<span class='math-var'>dy/dx = -3 sin(ln(4x³)) / x</span>."
          }
        ]
      },
      {
        id: 15,
        title: "Nested Natural Exponential [y = e^(e^(3x²))]",
        context: "Differentiate: <span class='math-var'>y = e^(e^(3x²))</span>.",
        steps: [
          {
            title: "Step 1: Differentiate Exponent e^(3x²)",
            prompt: "What is <span class='math-var'>d/dx(e^(3x²))</span>?",
            options: [
              "6x e^(3x²)",
              "e^(3x²)",
              "6x² e^(3x²)",
              "3x e^(3x²)"
            ],
            correctIdx: 0,
            explanation: "<span class='math-var'>d/dx(e^(3x²)) = e^(3x²) · 6x = 6x e^(3x²)</span>."
          },
          {
            title: "Step 2: Combine Exponentials into Single Base",
            prompt: "Multiplying <span class='math-var'>e^(e^(3x²)) · 6x e^(3x²)</span> gives:",
            options: [
              "6x e^[e^(3x²) · 3x²]",
              "6x e^[e^(3x²) + 3x²]",
              "6x e^(e^(3x²))",
              "e^[e^(3x²) + 3x²]"
            ],
            correctIdx: 1,
            explanation: "<span class='math-var'>dy/dx = 6x e^[e^(3x²) + 3x²]</span>."
          }
        ]
      },
      {
        id: 16,
        title: "Product of Log and Polynomial [y = ln(4x²) · (-x³ - 4)]",
        context: "Differentiate: <span class='math-var'>y = ln(4x²) · (-x³ - 4)</span>.",
        steps: [
          {
            title: "Step 1: Product Rule Decomposition",
            prompt: "Applying <span class='math-var'>u'v + uv'</span> with <span class='math-var'>u = ln(4x²)</span> and <span class='math-var'>v = -x³ - 4</span>:",
            options: [
              "(1/4x²)(-x³ - 4) + ln(4x²)(-3x²)",
              "(2/x)(-3x²)",
              "(8x)(-x³ - 4) + ln(4x²)(-3x²)",
              "(2/x)(-x³ - 4) + ln(4x²)(-3x²)"
            ],
            correctIdx: 3,
            explanation: "<span class='math-var'>d/dx(ln(4x²)) = 8x/(4x²) = 2/x</span>."
          },
          {
            title: "Step 2: Combine and Form Single Rational Form",
            prompt: "The simplified single fraction form is:",
            options: [
              "[-3x² ln(4x²) - 2x³ - 8] / x",
              "[-3x³ ln(4x²) + 2x³ + 8] / x",
              "[-3x³ ln(4x²) - 2x³ - 8] / x",
              "[-3x³ ln(4x²) - 2x - 8] / x"
            ],
            correctIdx: 2,
            explanation: "<span class='math-var'>[-3x³ ln(4x²) - 2x³ - 8] / x</span>."
          }
        ]
      },
      // 17-20: Trigonometric Functions Chain Rule
      {
        id: 17,
        title: "Trigonometric Sine Chain [f(x) = sin(2x³)]",
        context: "Differentiate: <span class='math-var'>f(x) = sin(2x³)</span>.",
        steps: [
          {
            title: "Step 1: Differentiate Inner Argument",
            prompt: "What is <span class='math-var'>d/dx(2x³)</span>?",
            options: [
              "6x³",
              "6x²",
              "2x²",
              "3x²"
            ],
            correctIdx: 1,
            explanation: "<span class='math-var'>d/dx(2x³) = 6x²</span>."
          },
          {
            title: "Step 2: Form Derivative",
            prompt: "Applying <span class='math-var'>cos(2x³) · 6x²</span> gives:",
            options: [
              "6x² cos(2x³)",
              "6x² sin(2x³)",
              "-6x² cos(2x³)",
              "2x³ cos(2x³)"
            ],
            correctIdx: 0,
            explanation: "<span class='math-var'>f'(x) = 6x² cos(2x³)</span>."
          }
        ]
      },
      {
        id: 18,
        title: "Tangent Function Chain [y = tan(5x³)]",
        context: "Differentiate: <span class='math-var'>y = tan(5x³)</span>.",
        steps: [
          {
            title: "Step 1: Outer Tangent Rule",
            prompt: "What is <span class='math-var'>d/du(tan u)</span>?",
            options: [
              "sec(u)tan(u)",
              "-sec²(u)",
              "sec²(u)",
              "csc²(u)"
            ],
            correctIdx: 2,
            explanation: "<span class='math-var'>d/du(tan u) = sec²(u)</span>."
          },
          {
            title: "Step 2: Inner Derivative Product",
            prompt: "With <span class='math-var'>u' = 15x²</span>, the derivative is:",
            options: [
              "5x² sec²(5x³)",
              "15x³ sec²(5x³)",
              "-15x² sec²(5x³)",
              "15x² sec²(5x³)"
            ],
            correctIdx: 3,
            explanation: "<span class='math-var'>dy/dx = 15x² sec²(5x³)</span>."
          }
        ]
      },
      {
        id: 19,
        title: "Triple Trig Power Chain [f(x) = sin³(x⁵)]",
        context: "Differentiate: <span class='math-var'>f(x) = (sin(x⁵))³</span>.",
        steps: [
          {
            title: "Step 1: First and Second Chain Steps",
            prompt: "Differentiating outer power 3 and trig function gives:",
            options: [
              "3 sin²(x⁵) · cos(x⁵) · d/dx(x⁵)",
              "3 sin²(x⁵) · d/dx(x⁵)",
              "sin²(x⁵) · cos(x⁵) · 5x⁴",
              "3 cos²(x⁵) · 5x⁴"
            ],
            correctIdx: 0,
            explanation: "<span class='math-var'>3(sin(x⁵))² · cos(x⁵) · d/dx(x⁵)</span>."
          },
          {
            title: "Step 2: Total Leading Multiplier",
            prompt: "Since <span class='math-var'>d/dx(x⁵) = 5x⁴</span>, the full derivative is:",
            options: [
              "5x⁴ sin²(x⁵) cos(x⁵)",
              "15x⁴ sin²(x⁵) cos(x⁵)",
              "15x⁴ sin³(x⁵)",
              "15x⁵ sin²(x⁵) cos(x⁵)"
            ],
            correctIdx: 1,
            explanation: "<span class='math-var'>f'(x) = 15x⁴ sin²(x⁵) cos(x⁵)</span>."
          }
        ]
      },
      {
        id: 20,
        title: "Secant Function Chain [y = sec(4x⁵)]",
        context: "Differentiate: <span class='math-var'>y = sec(4x⁵)</span>.",
        steps: [
          {
            title: "Step 1: Outer Secant Rule",
            prompt: "What is <span class='math-var'>d/du(sec u)</span>?",
            options: [
              "sec²(u)",
              "-sec(u) tan(u)",
              "csc(u) cot(u)",
              "sec(u) tan(u)"
            ],
            correctIdx: 3,
            explanation: "<span class='math-var'>d/du(sec u) = sec(u) tan(u)</span>."
          },
          {
            title: "Step 2: Complete Derivative",
            prompt: "Multiplying by <span class='math-var'>d/dx(4x⁵) = 20x⁴</span> yields:",
            options: [
              "4x⁴ sec(4x⁵) tan(4x⁵)",
              "20x⁵ sec(4x⁵) tan(4x⁵)",
              "20x⁴ sec(4x⁵) tan(4x⁵)",
              "-20x⁴ sec(4x⁵) tan(4x⁵)"
            ],
            correctIdx: 2,
            explanation: "<span class='math-var'>dy/dx = 20x⁴ sec(4x⁵) tan(4x⁵)</span>."
          }
        ]
      },
      // 21-23: Implicit Differentiation
      {
        id: 21,
        title: "Implicit Differentiation [2x³ = 2y² + 5]",
        context: "Find <span class='math-var'>dy/dx</span> for <span class='math-var'>2x³ = 2y² + 5</span>.",
        steps: [
          {
            title: "Step 1: Differentiate Both Sides with Respect to x",
            prompt: "Differentiating implicitly yields:",
            options: [
              "6x² = 4y",
              "6x² = 4y (dy/dx)",
              "6x² = 2y (dy/dx)",
              "3x² = 4y (dy/dx)"
            ],
            correctIdx: 1,
            explanation: "<span class='math-var'>d/dx(2x³) = 6x²</span> and <span class='math-var'>d/dx(2y² + 5) = 4y(dy/dx)</span>."
          },
          {
            title: "Step 2: Solve for dy/dx",
            prompt: "Isolating <span class='math-var'>dy/dx</span> gives:",
            options: [
              "3x² / (2y)",
              "6x² / (4y²)",
              "3x / (2y)",
              "2y / (3x²)"
            ],
            correctIdx: 0,
            explanation: "<span class='math-var'>dy/dx = 6x² / (4y) = 3x² / (2y)</span>."
          }
        ]
      },
      {
        id: 22,
        title: "Implicit Product Rule [3x²y² = 4x² - 4xy]",
        context: "Find <span class='math-var'>dy/dx</span> for <span class='math-var'>3x²y² = 4x² - 4xy</span>.",
        steps: [
          {
            title: "Step 1: Differentiate Product Terms",
            prompt: "What is <span class='math-var'>d/dx(3x²y²)</span> and <span class='math-var'>d/dx(-4xy)</span>?",
            options: [
              "6xy²(dy/dx) and -4(dy/dx)",
              "6x²y² + 6xy(dy/dx) and -4y",
              "6xy² + 6x²y(dy/dx) and -4y - 4x(dy/dx)",
              "3x²(2y) and -4x(dy/dx)"
            ],
            correctIdx: 2,
            explanation: "Apply product rule to both <span class='math-var'>3x²·y²</span> and <span class='math-var'>-4x·y</span>."
          },
          {
            title: "Step 2: Collect dy/dx Terms and Factor",
            prompt: "Isolating <span class='math-var'>dy/dx</span> gives:",
            options: [
              "(8x - 4y) / (6x²y + 4x)",
              "(4x - 3xy²) / (3x²y + 2x)",
              "(4x + 2y - 3xy²) / (3x²y - 2x)",
              "(4x - 2y - 3xy²) / (3x²y + 2x)"
            ],
            correctIdx: 3,
            explanation: "<span class='math-var'>(6x²y + 4x) dy/dx = 8x - 4y - 6xy² ⇒ dy/dx = (4x - 2y - 3xy²) / (3x²y + 2x)</span>."
          }
        ]
      },
      {
        id: 23,
        title: "Second Derivative Implicit [4y² + 2 = 3x²]",
        context: "Find <span class='math-var'>d²y/dx²</span> for <span class='math-var'>4y² + 2 = 3x²</span>.",
        steps: [
          {
            title: "Step 1: Find First Derivative dy/dx",
            prompt: "What is <span class='math-var'>dy/dx</span>?",
            options: [
              "3x / (4y)",
              "6x / (8y²)",
              "3x² / (4y)",
              "4y / (3x)"
            ],
            correctIdx: 0,
            explanation: "<span class='math-var'>8y(dy/dx) = 6x ⇒ dy/dx = 3x / (4y)</span>."
          },
          {
            title: "Step 2: Differentiate dy/dx and Substitute",
            prompt: "Differentiating via quotient rule and substituting <span class='math-var'>dy/dx = 3x/(4y)</span> gives:",
            options: [
              "(12y - 9x) / (16y²)",
              "(12y² - 9x²) / (16y³)",
              "(12y² + 9x²) / (16y³)",
              "(3y² - 9x²) / (16y³)"
            ],
            correctIdx: 1,
            explanation: "<span class='math-var'>d²y/dx² = [4y(3) - 3x(4·(3x/4y))] / 16y² = (12y² - 9x²) / (16y³)</span>."
          }
        ]
      },
      // 24-25: Derivatives of Inverse Functions
      {
        id: 24,
        title: "AP Calculus AB Inverse Value [g'(10)]",
        context: "Let <span class='math-var'>f(x) = x³ + 7x + 2</span>, with <span class='math-var'>g(x) = f⁻¹(x)</span> and <span class='math-var'>f(1) = 10</span>. Find <span class='math-var'>g'(10)</span>.",
        steps: [
          {
            title: "Step 1: Compute f'(1)",
            prompt: "What is <span class='math-var'>f'(1)</span> for <span class='math-var'>f'(x) = 3x² + 7</span>?",
            options: [
              "7",
              "12",
              "3",
              "10"
            ],
            correctIdx: 3,
            explanation: "<span class='math-var'>f'(1) = 3(1)² + 7 = 10</span>."
          },
          {
            title: "Step 2: Apply Theorem g'(b) = 1 / f'(a)",
            prompt: "Since <span class='math-var'>f(1) = 10</span>, what is <span class='math-var'>g'(10)</span>?",
            options: [
              "10",
              "-1/10",
              "1/10",
              "1/7"
            ],
            correctIdx: 2,
            explanation: "<span class='math-var'>g'(10) = 1 / f'(1) = 1/10 = 0.1</span>."
          }
        ]
      },
      {
        id: 25,
        title: "Inverse Tangent Line Slope [g'(12)]",
        context: "Let <span class='math-var'>f(x) = 2x⁷ + 9x + 1</span> with point <span class='math-var'>(1, 12)</span> on <span class='math-var'>f</span>. If <span class='math-var'>g(x) = f⁻¹(x)</span>, find <span class='math-var'>g'(12)</span>.",
        steps: [
          {
            title: "Step 1: Compute f'(1)",
            prompt: "What is <span class='math-var'>f'(1)</span> for <span class='math-var'>f'(x) = 14x⁶ + 9</span>?",
            options: [
              "14",
              "23",
              "9",
              "25"
            ],
            correctIdx: 1,
            explanation: "<span class='math-var'>f'(1) = 14(1) + 9 = 23</span>."
          },
          {
            title: "Step 2: Compute Inverse Derivative g'(12)",
            prompt: "What is <span class='math-var'>g'(12) = 1 / f'(1)</span>?",
            options: [
              "1/23",
              "23",
              "-1/23",
              "1/14"
            ],
            correctIdx: 0,
            explanation: "<span class='math-var'>g'(12) = 1 / f'(1) = 1/23</span>."
          }
        ]
      }
    ];

    /* ==========================================================================
       SYNTHESIZED AUDIO ENGINE (WEB AUDIO API - ZERO EXTERNAL ASSETS)
       ========================================================================== */
    let audioCtx = null;
    let soundEnabled = true;

    function getAudioContext() {
      if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      if (audioCtx.state === 'suspended') audioCtx.resume();
      return audioCtx;
    }

    function playSound(type) {
      if (!soundEnabled) return;
      try {
        const ctx = getAudioContext();
        const now = ctx.currentTime;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();

        if (type === 'correct') {
          osc.type = 'sine'; osc.frequency.setValueAtTime(880, now); gain.gain.setValueAtTime(0.2, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.4);
        } else if (type === 'incorrect') {
          osc.type = 'sawtooth'; osc.frequency.setValueAtTime(140, now); gain.gain.setValueAtTime(0.25, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.35);
        } else {
          osc.type = 'sine'; osc.frequency.setValueAtTime(440, now); osc.frequency.exponentialRampToValueAtTime(680, now + 0.1); gain.gain.setValueAtTime(0.12, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.12);
        }
        osc.connect(gain); gain.connect(ctx.destination); osc.start(now); osc.stop(now + 0.4);
      } catch (e) {}
    }

    /* ==========================================================================
       STATE & LOCALSTORAGE ENGINE
       ========================================================================== */
    const STORAGE_KEY = "bma_calculus_25_mcq_sheet";

    let state = {
      currentEmail: null,
      videoWatched: false,
      currentProblemIdx: 0,
      isCompleted: false,
      problems: {} // { [pIdx]: { completedSteps: [0, 1], choices: { [sIdx]: optIdx }, isSolved: bool, isSkipped: bool } }
    };

    function saveState() {
      if (!state.currentEmail) return;
      localStorage.setItem(`${STORAGE_KEY}_${state.currentEmail.trim().toLowerCase()}`, JSON.stringify(state));
      localStorage.setItem(`${STORAGE_KEY}_last_active`, state.currentEmail);
    }

    function loadState(email) {
      const data = localStorage.getItem(`${STORAGE_KEY}_${email.trim().toLowerCase()}`);
      if (data) {
        try { state = { ...state, ...JSON.parse(data), currentEmail: email }; } catch(e) {}
      } else {
        state = { currentEmail: email, videoWatched: false, currentProblemIdx: 0, isCompleted: false, problems: {} };
      }
    }

    function getProblemState(idx) {
      if (!state.problems[idx]) {
        state.problems[idx] = { completedSteps: [], choices: {}, isSolved: false, isSkipped: false };
      }
      return state.problems[idx];
    }

    /* ==========================================================================
       ROUTER & WORKSPACE CONTROLS
       ========================================================================== */
    const loginForm = document.getElementById('loginForm');
    const studentEmailInput = document.getElementById('studentEmail');

    loginForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const email = studentEmailInput.value.trim();
      if (!email) return;
      loadState(email);
      if (state.isCompleted) { renderReviewScreen(); showView('review'); }
      else if (!state.videoWatched) showView('videoGate');
      else { renderProblem(state.currentProblemIdx); showView('sheet'); }
    });

    document.getElementById('confirmVideoWatchedBtn').addEventListener('click', () => {
      state.videoWatched = true; saveState(); renderProblem(state.currentProblemIdx); showView('sheet');
    });
    document.getElementById('switchUserBtn').addEventListener('click', () => { saveState(); state.currentEmail = null; showView('login'); });
    document.getElementById('revisitVideoBtn').addEventListener('click', () => showView('videoGate'));
    document.getElementById('soundToggleBtn').addEventListener('click', () => {
      soundEnabled = !soundEnabled;
      document.getElementById('soundIcon').textContent = soundEnabled ? '🔊' : '🔇';
    });

    function showView(v) {
      document.querySelectorAll('.view-section').forEach(el => el.classList.remove('active'));
      document.getElementById(`${v}View`).classList.add('active');
      document.getElementById('headerActions').style.display = state.currentEmail ? 'flex' : 'none';
      if (state.currentEmail) document.getElementById('userEmailSpan').textContent = state.currentEmail;
    }

    function renderProblem(idx) {
      if (idx < 0 || idx >= PROBLEMS_DATA.length) return;
      state.currentProblemIdx = idx;
      const prob = PROBLEMS_DATA[idx];
      const pState = getProblemState(idx);

      document.getElementById('pNumberDisplay').textContent = `Problem ${idx + 1} of ${PROBLEMS_DATA.length}: ${prob.title}`;
      document.getElementById('pContextDisplay').innerHTML = prob.context;

      const badge = document.getElementById('pStatusBadge');
      if (pState.isSolved) { badge.className = 'status-badge badge-complete'; badge.textContent = 'Completed'; }
      else if (pState.isSkipped) { badge.className = 'status-badge badge-skipped'; badge.textContent = 'Skipped'; }
      else if (pState.completedSteps.length > 0) { badge.className = 'status-badge badge-progress'; badge.textContent = 'In Progress'; }
      else { badge.className = 'status-badge badge-unvisited'; badge.textContent = 'Unvisited'; }

      const container = document.getElementById('stepsListContainer');
      container.innerHTML = '';

      prob.steps.forEach((step, sIdx) => {
        const isDone = pState.completedSteps.includes(sIdx);
        const isActive = !isDone && (sIdx === 0 || pState.completedSteps.includes(sIdx - 1));
        const isLocked = !isDone && !isActive;

        const card = document.createElement('div');
        card.id = `step-card-${idx}-${sIdx}`;
        card.className = `step-card ${isDone ? 'completed' : isActive ? 'active' : 'locked'}`;

        let optionsHTML = '';
        step.options.forEach((optText, optIdx) => {
          const letter = String.fromCharCode(65 + optIdx);
          const isSelected = pState.choices[sIdx] === optIdx;
          let optClass = 'mcq-option-item';
          if (isSelected) optClass += ' selected';
          if (isDone) {
            optClass += ' disabled';
            if (optIdx === step.correctIdx) optClass += ' correct-reveal';
            else if (isSelected) optClass += ' incorrect-reveal';
          }
          optionsHTML += `
            <div class="${optClass}" id="opt-${idx}-${sIdx}-${optIdx}" onclick="${!isDone && !isLocked ? `selectMCQOption(${idx}, ${sIdx}, ${optIdx})` : ''}">
              <div class="mcq-letter">${letter}</div>
              <div style="flex:1;">${optText}</div>
            </div>
          `;
        });

        card.innerHTML = `
          <div class="step-header-bar">
            <div class="step-title-text">${step.title}</div>
            <span class="step-status-indicator">${isDone ? '✓ Completed' : isActive ? 'Active Step' : '🔒 Locked'}</span>
          </div>
          <div class="step-prompt">${step.prompt}</div>
          <div class="mcq-options-grid">${optionsHTML}</div>
          <div class="step-controls">
            <div>
              ${sIdx > 0 ? `<button class="btn btn-step-back" onclick="focusStepCard(${idx}, ${sIdx-1})">← Back to Step ${sIdx}</button>` : ''}
            </div>
            <div style="display:flex; align-items:center; gap:8px;">
              <span class="step-feedback-msg" id="step-msg-${idx}-${sIdx}"></span>
              ${!isDone ? `
                <button class="btn btn-step-check" id="btn-verify-${idx}-${sIdx}" ${isLocked || pState.choices[sIdx] === undefined ? 'disabled' : ''} onclick="verifyMCQStep(${idx}, ${sIdx})">
                  ${sIdx === prob.steps.length - 1 ? 'Verify & Finish Problem ✓' : 'Verify & Unlock Next Step →'}
                </button>
              ` : '<span style="color:var(--correct-green); font-weight:700;">✓ Step Verified</span>'}
            </div>
          </div>
        `;
        container.appendChild(card);
      });

      document.getElementById('prevProblemBtn').disabled = idx === 0;
      document.getElementById('nextProblemBtn').disabled = idx === PROBLEMS_DATA.length - 1;
      renderPaletteGrid();
      saveState();
    }

    window.selectMCQOption = function(pIdx, sIdx, optIdx) {
      const pState = getProblemState(pIdx);
      pState.choices[sIdx] = optIdx;

      const card = document.getElementById(`step-card-${pIdx}-${sIdx}`);
      if (card) {
        card.querySelectorAll('.mcq-option-item').forEach((el, idx) => {
          if (idx === optIdx) el.classList.add('selected');
          else el.classList.remove('selected');
        });
        const btn = document.getElementById(`btn-verify-${pIdx}-${sIdx}`);
        if (btn) btn.disabled = false;
      }
      saveState();
    };

    window.verifyMCQStep = function(pIdx, sIdx) {
      const prob = PROBLEMS_DATA[pIdx];
      const step = prob.steps[sIdx];
      const pState = getProblemState(pIdx);
      const chosen = pState.choices[sIdx];
      const msg = document.getElementById(`step-msg-${pIdx}-${sIdx}`);

      if (chosen === step.correctIdx) {
        playSound('correct');
        if (!pState.completedSteps.includes(sIdx)) pState.completedSteps.push(sIdx);
        pState.isSkipped = false;
        msg.className = "step-feedback-msg correct"; msg.textContent = "✓ Correct Selection!";

        if (pState.completedSteps.length === prob.steps.length) {
          pState.isSolved = true; saveState(); setTimeout(() => renderProblem(pIdx), 400);
        } else {
          saveState(); setTimeout(() => { renderProblem(pIdx); focusStepCard(pIdx, sIdx + 1); }, 350);
        }
      } else {
        playSound('incorrect');
        msg.className = "step-feedback-msg incorrect"; msg.textContent = "✗ Incorrect choice. Try another option.";
        const wrongCard = document.getElementById(`opt-${pIdx}-${sIdx}-${chosen}`);
        if (wrongCard) wrongCard.classList.add('incorrect-reveal');
      }
    };

    window.focusStepCard = function(pIdx, sIdx) {
      const target = document.getElementById(`step-card-${pIdx}-${sIdx}`);
      if (target) {
        target.scrollIntoView({ behavior: 'smooth', block: 'center' });
      }
    };

    document.getElementById('skipProblemBtn').addEventListener('click', () => {
      playSound('skip');
      const pState = getProblemState(state.currentProblemIdx);
      pState.isSkipped = true; saveState();
      if (state.currentProblemIdx < PROBLEMS_DATA.length - 1) renderProblem(state.currentProblemIdx + 1);
      else renderProblem(state.currentProblemIdx);
    });
    document.getElementById('prevProblemBtn').addEventListener('click', () => { if (state.currentProblemIdx > 0) renderProblem(state.currentProblemIdx - 1); });
    document.getElementById('nextProblemBtn').addEventListener('click', () => { if (state.currentProblemIdx < PROBLEMS_DATA.length - 1) renderProblem(state.currentProblemIdx + 1); });

    function renderPaletteGrid() {
      const grid = document.getElementById('paletteGridContainer'); grid.innerHTML = ''; let done = 0;
      PROBLEMS_DATA.forEach((p, idx) => {
        const btn = document.createElement('button'); btn.className = 'palette-btn'; btn.textContent = idx + 1;
        const ps = state.problems[idx];
        if (ps) {
          if (ps.isSolved) { btn.classList.add('completed'); done++; }
          else if (ps.isSkipped) btn.classList.add('skipped');
          else if (ps.completedSteps.length > 0) btn.classList.add('progress');
        }
        if (idx === state.currentProblemIdx) btn.classList.add('active');
        btn.addEventListener('click', () => renderProblem(idx));
        grid.appendChild(btn);
      });
      document.getElementById('completionRateText').textContent = `${done}/${PROBLEMS_DATA.length} Solved`;
    }

    const confirmModal = document.getElementById('confirmModal');
    document.getElementById('finishAssessmentBtn').addEventListener('click', () => confirmModal.classList.add('active'));
    document.getElementById('cancelModalBtn').addEventListener('click', () => confirmModal.classList.remove('active'));
    document.getElementById('confirmSubmitModalBtn').addEventListener('click', () => {
      confirmModal.classList.remove('active'); state.isCompleted = true; saveState(); renderReviewScreen(); showView('review');
    });

    function renderReviewScreen() {
      let solved = 0, skipped = 0;
      PROBLEMS_DATA.forEach((p, idx) => {
        const ps = state.problems[idx]; if (ps && ps.isSolved) solved++; else if (ps && ps.isSkipped) skipped++;
      });
      const total = PROBLEMS_DATA.length;
      document.getElementById('finalScoreVal').textContent = solved;
      document.getElementById('accuracyStat').textContent = `${Math.round((solved/total)*100)}%`;
      document.getElementById('correctCountStat').textContent = solved;
      document.getElementById('skippedCountStat').textContent = skipped;

      const desc = document.getElementById('performanceFeedbackDesc');
      desc.textContent = solved === total ? "Flawless work! You solved all 25 differentiation problems across all modules." : "Review the complete step rationales below to polish your differentiation skills.";

      const reviewContainer = document.getElementById('reviewListContainer'); reviewContainer.innerHTML = '';
      PROBLEMS_DATA.forEach((prob, idx) => {
        const card = document.createElement('div'); card.className = 'review-card';
        let stepsHTML = prob.steps.map(st => `
          <div style="margin-top:8px; padding:10px; background:#f8fafc; border-left:3px solid #059669; border-radius:4px;">
            <strong style="color:var(--primary-blue); font-size:0.92rem;">${st.title}</strong>
            <p style="margin-top:2px; font-size:0.9rem; color:#475569;">${st.explanation}</p>
          </div>
        `).join('');
        card.innerHTML = `
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:0.5rem;">
            <strong style="color:var(--primary-dark);">Problem ${idx+1}: ${prob.title}</strong>
            <span class="status-badge ${state.problems[idx]?.isSolved ? 'badge-complete' : 'badge-skipped'}">
              ${state.problems[idx]?.isSolved ? 'Solved' : 'Skipped/Incomplete'}
            </span>
          </div>
          <div style="font-size:0.95rem; margin-bottom:0.5rem;">${prob.context}</div>${stepsHTML}
        `;
        reviewContainer.appendChild(card);
      });
    }

    document.getElementById('retakeQuizBtn').addEventListener('click', () => {
      if (confirm("Reset current worksheet parameters and restart?")) {
        state.problems = {}; state.currentProblemIdx = 0; state.isCompleted = false; saveState(); renderProblem(0); showView('sheet');
      }
    });

    window.addEventListener('DOMContentLoaded', () => {
      const last = localStorage.getItem(`${STORAGE_KEY}_last_active`); if (last) studentEmailInput.value = last;
    });
  </script>
</body>
</html>
