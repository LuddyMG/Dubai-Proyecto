<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dubai Expat Finance Calculator</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;600;700&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --gold: #C9A84C;
    --gold-light: #E8C97A;
    --gold-dim: #8A6B2A;
    --bg: #080A0E;
    --bg2: #0E1118;
    --bg3: #141820;
    --surface: #1A1F2C;
    --surface2: #222839;
    --border: rgba(201,168,76,0.15);
    --border-bright: rgba(201,168,76,0.4);
    --text: #F0EDE6;
    --text-dim: #8B8778;
    --red: #E05555;
    --green: #4CAF82;
    --blue: #5B9BD5;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    font-weight: 300;
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* Background texture */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background: 
      radial-gradient(ellipse 80% 50% at 50% -10%, rgba(201,168,76,0.07) 0%, transparent 60%),
      radial-gradient(ellipse 40% 40% at 90% 80%, rgba(91,155,213,0.04) 0%, transparent 50%);
    pointer-events: none;
    z-index: 0;
  }

  .container {
    position: relative;
    z-index: 1;
    max-width: 860px;
    margin: 0 auto;
    padding: 0 24px 80px;
  }

  /* HEADER */
  header {
    text-align: center;
    padding: 60px 0 48px;
    position: relative;
  }

  .burj-icon {
    width: 42px;
    height: 42px;
    margin: 0 auto 24px;
    opacity: 0.8;
  }

  .eyebrow {
    font-family: 'DM Sans', sans-serif;
    font-size: 10px;
    font-weight: 500;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 16px;
  }

  h1 {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(36px, 6vw, 58px);
    font-weight: 300;
    line-height: 1.1;
    color: var(--text);
    margin-bottom: 16px;
    letter-spacing: -0.5px;
  }

  h1 em {
    font-style: italic;
    color: var(--gold-light);
  }

  .subtitle {
    font-size: 15px;
    color: var(--text-dim);
    max-width: 460px;
    margin: 0 auto;
    line-height: 1.7;
  }

  .divider {
    width: 60px;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
    margin: 32px auto;
  }

  /* STEPS */
  .steps-nav {
    display: flex;
    justify-content: center;
    gap: 0;
    margin-bottom: 40px;
    position: relative;
  }

  .steps-nav::before {
    content: '';
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 60%;
    height: 1px;
    background: var(--border);
    z-index: 0;
  }

  .step-dot {
    position: relative;
    z-index: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    flex: 1;
    max-width: 120px;
    cursor: pointer;
    transition: opacity 0.3s;
  }

  .step-dot.inactive { opacity: 0.35; }

  .dot-circle {
    width: 36px;
    height: 36px;
    border-radius: 50%;
    border: 1px solid var(--border-bright);
    background: var(--bg2);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Cormorant Garamond', serif;
    font-size: 16px;
    font-weight: 600;
    color: var(--gold);
    transition: all 0.3s;
  }

  .step-dot.active .dot-circle {
    background: var(--gold);
    color: var(--bg);
    border-color: var(--gold);
    box-shadow: 0 0 20px rgba(201,168,76,0.3);
  }

  .step-dot.done .dot-circle {
    background: var(--surface2);
    color: var(--gold);
  }

  .dot-label {
    font-size: 10px;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--text-dim);
    white-space: nowrap;
  }

  .step-dot.active .dot-label { color: var(--gold); }

  /* CARD */
  .card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 2px;
    padding: 40px;
    position: relative;
    overflow: hidden;
    animation: fadeIn 0.4s ease;
  }

  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(12px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--gold-dim), transparent);
  }

  .card-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 22px;
    font-weight: 400;
    color: var(--text);
    margin-bottom: 6px;
  }

  .card-desc {
    font-size: 13px;
    color: var(--text-dim);
    margin-bottom: 32px;
    line-height: 1.6;
  }

  /* INPUTS */
  .input-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
  }

  @media (max-width: 600px) {
    .input-grid { grid-template-columns: 1fr; }
    .card { padding: 28px 20px; }
  }

  .input-group {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .input-group.full { grid-column: 1 / -1; }

  label {
    font-size: 10px;
    font-weight: 500;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--gold-dim);
  }

  .input-wrap {
    position: relative;
    display: flex;
    align-items: center;
  }

  .currency-tag {
    position: absolute;
    left: 14px;
    font-size: 12px;
    color: var(--text-dim);
    pointer-events: none;
    font-weight: 400;
  }

  input[type="number"], select {
    width: 100%;
    background: var(--bg2);
    border: 1px solid var(--border);
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    font-size: 15px;
    font-weight: 300;
    padding: 13px 16px 13px 42px;
    border-radius: 2px;
    outline: none;
    transition: border-color 0.2s, background 0.2s;
    -moz-appearance: textfield;
  }

  input[type="number"]::-webkit-outer-spin-button,
  input[type="number"]::-webkit-inner-spin-button { -webkit-appearance: none; }

  input[type="number"]:focus, select:focus {
    border-color: var(--gold-dim);
    background: var(--bg3);
  }

  select {
    padding-left: 16px;
    cursor: pointer;
    appearance: none;
  }

  .select-wrap::after {
    content: '▾';
    position: absolute;
    right: 14px;
    color: var(--gold-dim);
    pointer-events: none;
    font-size: 12px;
  }

  .select-wrap { position: relative; display: flex; align-items: center; }
  .select-wrap select { width: 100%; }

  .hint {
    font-size: 11px;
    color: var(--text-dim);
    opacity: 0.7;
  }

  /* SLIDER */
  .slider-group {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .slider-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .slider-value {
    font-family: 'Cormorant Garamond', serif;
    font-size: 20px;
    color: var(--gold-light);
  }

  input[type="range"] {
    -webkit-appearance: none;
    width: 100%;
    height: 2px;
    background: var(--surface2);
    border-radius: 1px;
    outline: none;
    cursor: pointer;
  }

  input[type="range"]::-webkit-slider-thumb {
    -webkit-appearance: none;
    width: 18px;
    height: 18px;
    border-radius: 50%;
    background: var(--gold);
    border: 2px solid var(--bg);
    box-shadow: 0 0 8px rgba(201,168,76,0.4);
    cursor: pointer;
    transition: box-shadow 0.2s;
  }

  input[type="range"]::-webkit-slider-thumb:hover {
    box-shadow: 0 0 16px rgba(201,168,76,0.6);
  }

  /* BUTTONS */
  .btn-primary {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    background: var(--gold);
    color: var(--bg);
    border: none;
    padding: 15px 32px;
    font-family: 'DM Sans', sans-serif;
    font-size: 12px;
    font-weight: 500;
    letter-spacing: 2px;
    text-transform: uppercase;
    cursor: pointer;
    border-radius: 1px;
    transition: all 0.2s;
    margin-top: 32px;
  }

  .btn-primary:hover {
    background: var(--gold-light);
    box-shadow: 0 4px 24px rgba(201,168,76,0.3);
    transform: translateY(-1px);
  }

  .btn-secondary {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: transparent;
    color: var(--text-dim);
    border: 1px solid var(--border);
    padding: 13px 24px;
    font-family: 'DM Sans', sans-serif;
    font-size: 12px;
    font-weight: 400;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    cursor: pointer;
    border-radius: 1px;
    transition: all 0.2s;
    margin-top: 32px;
    margin-right: 12px;
  }

  .btn-secondary:hover {
    border-color: var(--border-bright);
    color: var(--text);
  }

  /* RESULTS */
  .results-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
    margin-bottom: 28px;
  }

  @media (max-width: 600px) {
    .results-grid { grid-template-columns: 1fr; }
  }

  .result-card {
    background: var(--bg2);
    border: 1px solid var(--border);
    padding: 22px 20px;
    border-radius: 2px;
    position: relative;
    overflow: hidden;
    transition: border-color 0.3s;
  }

  .result-card:hover { border-color: var(--border-bright); }

  .result-card.highlight {
    border-color: var(--gold-dim);
    background: linear-gradient(135deg, rgba(201,168,76,0.06) 0%, var(--bg2) 100%);
  }

  .result-card.danger { border-color: rgba(224,85,85,0.3); }
  .result-card.success { border-color: rgba(76,175,130,0.3); }

  .result-label {
    font-size: 9px;
    font-weight: 500;
    letter-spacing: 2.5px;
    text-transform: uppercase;
    color: var(--text-dim);
    margin-bottom: 10px;
  }

  .result-value {
    font-family: 'Cormorant Garamond', serif;
    font-size: 32px;
    font-weight: 300;
    color: var(--text);
    line-height: 1;
    margin-bottom: 6px;
  }

  .result-value.gold { color: var(--gold-light); }
  .result-value.red { color: var(--red); }
  .result-value.green { color: var(--green); }

  .result-sub {
    font-size: 11px;
    color: var(--text-dim);
    line-height: 1.5;
  }

  /* VERDICT */
  .verdict {
    background: var(--bg2);
    border: 1px solid var(--border);
    border-radius: 2px;
    padding: 28px;
    margin-top: 24px;
    position: relative;
  }

  .verdict::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
  }

  .verdict.good::before { background: linear-gradient(90deg, transparent, var(--green), transparent); }
  .verdict.warning::before { background: linear-gradient(90deg, transparent, var(--gold), transparent); }
  .verdict.bad::before { background: linear-gradient(90deg, transparent, var(--red), transparent); }

  .verdict-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 20px;
    margin-bottom: 10px;
  }

  .verdict-text {
    font-size: 13px;
    color: var(--text-dim);
    line-height: 1.75;
  }

  /* BREAKDOWN BAR */
  .breakdown {
    margin-top: 28px;
  }

  .breakdown-title {
    font-size: 10px;
    font-weight: 500;
    letter-spacing: 2.5px;
    text-transform: uppercase;
    color: var(--text-dim);
    margin-bottom: 16px;
  }

  .bar-row {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 10px;
  }

  .bar-label {
    font-size: 12px;
    color: var(--text-dim);
    width: 140px;
    flex-shrink: 0;
  }

  .bar-track {
    flex: 1;
    height: 4px;
    background: var(--surface2);
    border-radius: 2px;
    overflow: hidden;
  }

  .bar-fill {
    height: 100%;
    border-radius: 2px;
    transition: width 0.8s cubic-bezier(0.4,0,0.2,1);
  }

  .bar-amount {
    font-size: 12px;
    color: var(--text);
    width: 100px;
    text-align: right;
    flex-shrink: 0;
  }

  /* CTA */
  .cta-box {
    margin-top: 36px;
    background: linear-gradient(135deg, rgba(201,168,76,0.08) 0%, rgba(201,168,76,0.03) 100%);
    border: 1px solid var(--gold-dim);
    border-radius: 2px;
    padding: 32px;
    text-align: center;
  }

  .cta-box h3 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 26px;
    font-weight: 400;
    margin-bottom: 10px;
    color: var(--gold-light);
  }

  .cta-box p {
    font-size: 13px;
    color: var(--text-dim);
    margin-bottom: 24px;
    line-height: 1.7;
    max-width: 480px;
    margin-left: auto;
    margin-right: auto;
  }

  .cta-features {
    display: flex;
    justify-content: center;
    gap: 24px;
    flex-wrap: wrap;
    margin-bottom: 28px;
  }

  .cta-feat {
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 12px;
    color: var(--text-dim);
  }

  .cta-feat span.dot {
    width: 5px;
    height: 5px;
    border-radius: 50%;
    background: var(--gold);
    flex-shrink: 0;
  }

  .btn-cta {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    background: var(--gold);
    color: var(--bg);
    border: none;
    padding: 16px 40px;
    font-family: 'DM Sans', sans-serif;
    font-size: 12px;
    font-weight: 500;
    letter-spacing: 2.5px;
    text-transform: uppercase;
    cursor: pointer;
    border-radius: 1px;
    transition: all 0.2s;
  }

  .btn-cta:hover {
    background: var(--gold-light);
    box-shadow: 0 6px 30px rgba(201,168,76,0.35);
    transform: translateY(-2px);
  }

  .price-tag {
    margin-top: 14px;
    font-size: 12px;
    color: var(--text-dim);
  }

  .price-tag strong { color: var(--gold); }

  /* HIDDEN */
  .step-panel { display: none; }
  .step-panel.active { display: block; }

  /* Tooltip */
  .tooltip-wrap { position: relative; display: inline-block; }
  .tooltip-icon {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 14px;
    height: 14px;
    border-radius: 50%;
    border: 1px solid var(--text-dim);
    font-size: 9px;
    color: var(--text-dim);
    cursor: help;
    margin-left: 4px;
  }

  /* Animate numbers */
  @keyframes countUp {
    from { opacity: 0; transform: translateY(4px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .result-value { animation: countUp 0.5s ease forwards; }

  /* Scrollbar */
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--gold-dim); border-radius: 2px; }
</style>
</head>
<body>

<div class="container">
  <header>
    <!-- Burj Khalifa SVG icon -->
    <svg class="burj-icon" viewBox="0 0 42 60" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M21 2 L23 10 L25 10 L26 18 L28 18 L30 30 L32 30 L34 50 L8 50 L10 30 L12 30 L14 18 L16 18 L17 10 L19 10 Z" stroke="#C9A84C" stroke-width="0.8" fill="rgba(201,168,76,0.06)"/>
      <line x1="21" y1="2" x2="21" y2="58" stroke="#C9A84C" stroke-width="0.6" opacity="0.4"/>
      <line x1="8" y1="50" x2="34" y2="50" stroke="#C9A84C" stroke-width="0.8"/>
      <line x1="6" y1="54" x2="36" y2="54" stroke="#C9A84C" stroke-width="0.6" opacity="0.5"/>
      <line x1="4" y1="58" x2="38" y2="58" stroke="#C9A84C" stroke-width="0.8"/>
    </svg>

    <div class="eyebrow">Dubai Expat Finance</div>
    <h1>Can You <em>Actually</em><br>Afford Dubai?</h1>
    <p class="subtitle">A financial clarity calculator for freelancers, founders & expats living or planning to move to Dubai.</p>
    <div class="divider"></div>
  </header>

  <!-- STEP NAV -->
  <div class="steps-nav">
    <div class="step-dot active" id="nav-1">
      <div class="dot-circle">1</div>
      <div class="dot-label">Income</div>
    </div>
    <div class="step-dot inactive" id="nav-2">
      <div class="dot-circle">2</div>
      <div class="dot-label">Lifestyle</div>
    </div>
    <div class="step-dot inactive" id="nav-3">
      <div class="dot-circle">3</div>
      <div class="dot-label">Business</div>
    </div>
    <div class="step-dot inactive" id="nav-4">
      <div class="dot-circle">4</div>
      <div class="dot-label">Results</div>
    </div>
  </div>

  <!-- STEP 1: INCOME -->
  <div class="step-panel active" id="step-1">
    <div class="card">
      <div class="card-title">Your Monthly Income</div>
      <div class="card-desc">Enter your average monthly earnings. Use USD for consistency — we'll convert if needed.</div>

      <div class="input-grid">
        <div class="input-group">
          <label>Monthly Revenue / Income</label>
          <div class="input-wrap">
            <span class="currency-tag">USD</span>
            <input type="number" id="income" value="8000" min="0" max="500000">
          </div>
          <span class="hint">Total before any expenses or taxes</span>
        </div>

        <div class="input-group">
          <label>Income Type</label>
          <div class="select-wrap">
            <select id="income-type">
              <option value="freelance">Freelancer / Contractor</option>
              <option value="business">Business Owner</option>
              <option value="employee">Employee (salary)</option>
              <option value="mixed">Mixed sources</option>
            </select>
          </div>
        </div>

        <div class="input-group">
          <label>Monthly Savings / Reserves (current)</label>
          <div class="input-wrap">
            <span class="currency-tag">USD</span>
            <input type="number" id="savings" value="20000" min="0">
          </div>
          <span class="hint">Total liquid savings available</span>
        </div>

        <div class="input-group">
          <label>Income Currency</label>
          <div class="select-wrap">
            <select id="currency">
              <option value="USD">USD — US Dollar</option>
              <option value="AED">AED — UAE Dirham</option>
              <option value="EUR">EUR — Euro</option>
              <option value="GBP">GBP — British Pound</option>
              <option value="MXN">MXN — Mexican Peso</option>
            </select>
          </div>
        </div>
      </div>

      <button class="btn-primary" onclick="goToStep(2)">
        Continue — Lifestyle <span>→</span>
      </button>
    </div>
  </div>

  <!-- STEP 2: LIFESTYLE -->
  <div class="step-panel" id="step-2">
    <div class="card">
      <div class="card-title">Your Dubai Lifestyle</div>
      <div class="card-desc">Estimate your monthly living costs in Dubai. Be realistic — costs here are higher than most cities.</div>

      <div class="input-grid">
        <div class="input-group">
          <label>Rent (monthly)</label>
          <div class="input-wrap">
            <span class="currency-tag">USD</span>
            <input type="number" id="rent" value="2500" min="0">
          </div>
          <span class="hint">Studio: $1,200 · 1BR: $2,000–3,500 · 2BR: $3,500–6,000</span>
        </div>

        <div class="input-group">
          <label>Food & Dining</label>
          <div class="input-wrap">
            <span class="currency-tag">USD</span>
            <input type="number" id="food" value="800" min="0">
          </div>
          <span class="hint">Groceries + restaurants. Avg expat: $600–1,200/mo</span>
        </div>

        <div class="input-group">
          <label>Transport</label>
          <div class="input-wrap">
            <span class="currency-tag">USD</span>
            <input type="number" id="transport" value="400" min="0">
          </div>
          <span class="hint">Car lease + fuel OR Uber. Metro is cheap (~$80/mo)</span>
        </div>

        <div class="input-group">
          <label>Health Insurance</label>
          <div class="input-wrap">
            <span class="currency-tag">USD</span>
            <input type="number" id="health" value="300" min="0">
          </div>
          <span class="hint">Mandatory in Dubai. Basic: $150 · Full coverage: $400–800</span>
        </div>

        <div class="input-group">
          <label>Entertainment & Lifestyle</label>
          <div class="input-wrap">
            <span class="currency-tag">USD</span>
            <input type="number" id="entertainment" value="600" min="0">
          </div>
          <span class="hint">Gyms, outings, travel, subscriptions</span>
        </div>

        <div class="input-group">
          <label>Other / Miscellaneous</label>
          <div class="input-wrap">
            <span class="currency-tag">USD</span>
            <input type="number" id="misc" value="400" min="0">
          </div>
          <span class="hint">Clothing, personal care, unexpected expenses</span>
        </div>

        <div class="input-group full">
          <div class="slider-group">
            <div class="slider-header">
              <label>Lifestyle Standard</label>
              <span class="slider-value" id="lifestyle-label">Comfortable</span>
            </div>
            <input type="range" id="lifestyle" min="1" max="3" value="2" step="1">
            <div style="display:flex; justify-content:space-between; margin-top: 4px;">
              <span style="font-size:10px; color: var(--text-dim)">Frugal</span>
              <span style="font-size:10px; color: var(--text-dim)">Comfortable</span>
              <span style="font-size:10px; color: var(--text-dim)">Luxury</span>
            </div>
          </div>
        </div>
      </div>

      <div>
        <button class="btn-secondary" onclick="goToStep(1)">← Back</button>
        <button class="btn-primary" onclick="goToStep(3)" style="margin-top:0">Continue — Business →</button>
      </div>
    </div>
  </div>

  <!-- STEP 3: BUSINESS -->
  <div class="step-panel" id="step-3">
    <div class="card">
      <div class="card-title">Business & Tax Planning</div>
      <div class="card-desc">UAE introduced a 9% Corporate Tax in 2023 for businesses earning over AED 375,000/year (~$102K USD). Let's factor this in.</div>

      <div class="input-grid">
        <div class="input-group">
          <label>Business Monthly Expenses</label>
          <div class="input-wrap">
            <span class="currency-tag">USD</span>
            <input type="number" id="biz-expenses" value="1500" min="0">
          </div>
          <span class="hint">Software, contractors, office, tools</span>
        </div>

        <div class="input-group">
          <label>Business Structure</label>
          <div class="select-wrap">
            <select id="biz-type">
              <option value="freezone">Freezone Company</option>
              <option value="mainland">Mainland LLC</option>
              <option value="sole">Sole Proprietorship</option>
              <option value="none">No UAE entity yet</option>
            </select>
          </div>
        </div>

        <div class="input-group">
          <label>Target Monthly Savings Goal</label>
          <div class="input-wrap">
            <span class="currency-tag">USD</span>
            <input type="number" id="savings-goal" value="2000" min="0">
          </div>
          <span class="hint">How much do you want to save each month?</span>
        </div>

        <div class="input-group">
          <label>Years Planning to Stay in Dubai</label>
          <div class="select-wrap">
            <select id="years">
              <option value="1">1 year</option>
              <option value="2" selected>2 years</option>
              <option value="3">3 years</option>
              <option value="5">5+ years</option>
            </select>
          </div>
        </div>
      </div>

      <div>
        <button class="btn-secondary" onclick="goToStep(2)">← Back</button>
        <button class="btn-primary" onclick="calculate()" style="margin-top:0">Calculate My Numbers →</button>
      </div>
    </div>
  </div>

  <!-- STEP 4: RESULTS -->
  <div class="step-panel" id="step-4">
    <div class="card">
      <div class="card-title">Your Dubai Financial Picture</div>
      <div class="card-desc">Based on your inputs — here's your honest financial snapshot.</div>

      <div class="results-grid">
        <div class="result-card highlight">
          <div class="result-label">Monthly Net (after all costs)</div>
          <div class="result-value gold" id="res-net">—</div>
          <div class="result-sub" id="res-net-sub">—</div>
        </div>
        <div class="result-card" id="runway-card">
          <div class="result-label">Financial Runway</div>
          <div class="result-value" id="res-runway">—</div>
          <div class="result-sub">months you can sustain if income stops</div>
        </div>
        <div class="result-card">
          <div class="result-label">Total Monthly Costs</div>
          <div class="result-value" id="res-costs">—</div>
          <div class="result-sub" id="res-costs-sub">—</div>
        </div>
        <div class="result-card" id="tax-card">
          <div class="result-label">Est. Corporate Tax Reserve</div>
          <div class="result-value" id="res-tax">—</div>
          <div class="result-sub" id="res-tax-sub">—</div>
        </div>
        <div class="result-card">
          <div class="result-label">Dividend Capacity</div>
          <div class="result-value" id="res-dividend">—</div>
          <div class="result-sub">safe monthly withdrawal from business</div>
        </div>
        <div class="result-card">
          <div class="result-label">Savings Projection (Annual)</div>
          <div class="result-value" id="res-savings-proj">—</div>
          <div class="result-sub" id="res-savings-sub">—</div>
        </div>
      </div>

      <!-- BREAKDOWN BAR -->
      <div class="breakdown">
        <div class="breakdown-title">Monthly Cost Breakdown</div>
        <div id="bars-container"></div>
      </div>

      <!-- VERDICT -->
      <div class="verdict" id="verdict-box">
        <div class="verdict-title" id="verdict-title">—</div>
        <div class="verdict-text" id="verdict-text">—</div>
      </div>

      <!-- CTA -->
      <div class="cta-box">
        <h3>Want the Full Financial System?</h3>
        <p>This calculator shows you the surface. The complete <strong>Dubai Finance OS</strong> gives you 12-month projections, tax planning scenarios, lifestyle stress-tests, and a full dashboard — all automated.</p>
        <div class="cta-features">
          <div class="cta-feat"><span class="dot"></span>12-month cash flow projection</div>
          <div class="cta-feat"><span class="dot"></span>Corporate Tax planner</div>
          <div class="cta-feat"><span class="dot"></span>Financial stress scenarios</div>
          <div class="cta-feat"><span class="dot"></span>Dividend capacity tracker</div>
          <div class="cta-feat"><span class="dot"></span>Instant dashboard</div>
        </div>
        <button class="btn-cta" onclick="alert('Add your Gumroad link here!')">
          Get Dubai Finance OS — $97
        </button>
        <div class="price-tag">One-time payment · Instant access · <strong>Excel + Google Sheets</strong></div>
      </div>

      <div style="margin-top: 20px;">
        <button class="btn-secondary" onclick="goToStep(1)" style="margin-top:0">← Recalculate</button>
      </div>
    </div>
  </div>

</div>

<script>
  const lifestyleLabels = ['', 'Frugal', 'Comfortable', 'Luxury'];
  document.getElementById('lifestyle').addEventListener('input', function() {
    document.getElementById('lifestyle-label').textContent = lifestyleLabels[this.value];
  });

  function goToStep(n) {
    document.querySelectorAll('.step-panel').forEach(p => p.classList.remove('active'));
    document.querySelectorAll('.step-dot').forEach(d => {
      d.classList.remove('active', 'done', 'inactive');
      d.classList.add('inactive');
    });
    document.getElementById('step-' + n).classList.add('active');
    for (let i = 1; i <= 4; i++) {
      const dot = document.getElementById('nav-' + i);
      if (i < n) dot.classList.replace('inactive', 'done');
      else if (i === n) dot.classList.replace('inactive', 'active');
    }
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  function fmt(n) {
    return '$' + Math.round(n).toLocaleString('en-US');
  }

  function calculate() {
    const income       = parseFloat(document.getElementById('income').value) || 0;
    const savings      = parseFloat(document.getElementById('savings').value) || 0;
    const rent         = parseFloat(document.getElementById('rent').value) || 0;
    const food         = parseFloat(document.getElementById('food').value) || 0;
    const transport    = parseFloat(document.getElementById('transport').value) || 0;
    const health       = parseFloat(document.getElementById('health').value) || 0;
    const entertainment= parseFloat(document.getElementById('entertainment').value) || 0;
    const misc         = parseFloat(document.getElementById('misc').value) || 0;
    const bizExp       = parseFloat(document.getElementById('biz-expenses').value) || 0;
    const savingsGoal  = parseFloat(document.getElementById('savings-goal').value) || 0;
    const years        = parseInt(document.getElementById('years').value) || 2;
    const incomeType   = document.getElementById('income-type').value;

    const livingCosts = rent + food + transport + health + entertainment + misc;
    const totalCosts  = livingCosts + bizExp;

    // Corporate Tax: 9% on annual profit above ~$102K
    const annualProfit = (income - bizExp) * 12;
    const taxThreshold = 102000;
    let annualTax = 0;
    if (annualProfit > taxThreshold && incomeType !== 'employee') {
      annualTax = (annualProfit - taxThreshold) * 0.09;
    }
    const monthlyTaxReserve = annualTax / 12;

    const netMonthly   = income - totalCosts - monthlyTaxReserve;
    const runway       = monthlyTaxReserve > 0
      ? Math.floor(savings / (totalCosts + monthlyTaxReserve))
      : Math.floor(savings / totalCosts);

    // Dividend capacity: net after keeping savings goal
    const dividendCapacity = Math.max(0, netMonthly - savingsGoal);

    // Annual savings
    const annualSavings = netMonthly * 12;
    const totalAfterYears = savings + annualSavings * years;

    // Populate results
    const netEl = document.getElementById('res-net');
    netEl.textContent = fmt(netMonthly);
    netEl.className = 'result-value ' + (netMonthly >= 0 ? 'gold' : 'red');
    document.getElementById('res-net-sub').textContent =
      netMonthly >= 0
        ? `You keep ${fmt(netMonthly)} after all costs & taxes`
        : `You're ${fmt(Math.abs(netMonthly))} short every month`;

    const runwayEl = document.getElementById('res-runway');
    runwayEl.textContent = runway + ' mo';
    runwayEl.className = 'result-value ' + (runway >= 6 ? 'green' : runway >= 3 ? 'gold' : 'red');
    document.getElementById('runway-card').className =
      'result-card ' + (runway >= 6 ? 'success' : runway < 3 ? 'danger' : '');

    document.getElementById('res-costs').textContent = fmt(totalCosts);
    document.getElementById('res-costs-sub').textContent =
      `Living: ${fmt(livingCosts)} · Business: ${fmt(bizExp)}`;

    document.getElementById('res-tax').textContent = fmt(monthlyTaxReserve);
    document.getElementById('res-tax-sub').textContent =
      annualTax > 0
        ? `9% UAE Corporate Tax · ${fmt(annualTax)}/year estimated`
        : 'Below AED 375,000/yr threshold — no corporate tax yet';

    document.getElementById('res-dividend').textContent = fmt(dividendCapacity);
    document.getElementById('res-savings-proj').textContent = fmt(Math.max(0, totalAfterYears));
    document.getElementById('res-savings-sub').textContent =
      `Projected after ${years} year${years > 1 ? 's' : ''} in Dubai`;

    // Bars
    const items = [
      { label: 'Rent', value: rent, color: '#5B9BD5' },
      { label: 'Food & Dining', value: food, color: '#C9A84C' },
      { label: 'Transport', value: transport, color: '#7B68EE' },
      { label: 'Health Insurance', value: health, color: '#4CAF82' },
      { label: 'Entertainment', value: entertainment, color: '#E05555' },
      { label: 'Business Costs', value: bizExp, color: '#E8937A' },
      { label: 'Tax Reserve', value: monthlyTaxReserve, color: '#A0A0A0' },
      { label: 'Miscellaneous', value: misc, color: '#8B8778' },
    ].filter(i => i.value > 0);

    const maxVal = Math.max(...items.map(i => i.value));
    const barsContainer = document.getElementById('bars-container');
    barsContainer.innerHTML = items.map(item => `
      <div class="bar-row">
        <div class="bar-label">${item.label}</div>
        <div class="bar-track">
          <div class="bar-fill" style="width:${(item.value/maxVal*100)}%; background:${item.color}"></div>
        </div>
        <div class="bar-amount">${fmt(item.value)}</div>
      </div>
    `).join('');

    // Verdict
    const vBox = document.getElementById('verdict-box');
    const vTitle = document.getElementById('verdict-title');
    const vText = document.getElementById('verdict-text');

    const costRatio = totalCosts / income;

    if (netMonthly < 0) {
      vBox.className = 'verdict bad';
      vTitle.textContent = '⚠️  Your current setup is not sustainable in Dubai';
      vText.textContent = `Your monthly expenses exceed your income by ${fmt(Math.abs(netMonthly))}. At this rate, you would exhaust your savings in approximately ${runway} months. You need to either increase your income, reduce lifestyle costs, or reconsider your timeline before moving.`;
    } else if (costRatio > 0.85) {
      vBox.className = 'verdict warning';
      vTitle.textContent = '🟡  You can manage Dubai, but the margin is thin';
      vText.textContent = `You're keeping ${fmt(netMonthly)}/month, but ${Math.round(costRatio*100)}% of your income goes to costs. One bad month could put you in a difficult position. A 20-30% income increase or cost reduction would give you real financial stability here.`;
    } else if (netMonthly >= savingsGoal && runway >= 6) {
      vBox.className = 'verdict good';
      vTitle.textContent = '✅  Dubai works for your financial profile';
      vText.textContent = `With ${fmt(netMonthly)}/month in net income and a ${runway}-month runway, you have solid financial stability. You can grow your savings by ${fmt(annualSavings)}/year and safely withdraw ${fmt(dividendCapacity)}/month from your business without compromising your reserves.`;
    } else {
      vBox.className = 'verdict warning';
      vTitle.textContent = '🟡  You can live in Dubai — with some adjustments';
      vText.textContent = `Your finances work on paper, but your savings goal of ${fmt(savingsGoal)}/month may be hard to meet consistently. Consider building your runway to at least 6 months before relocating, and review your business expenses for optimization opportunities.`;
    }

    goToStep(4);
  }
</script>
</body>
</html>
