<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>CashFlow Immo</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0f1117;
    --surface: #1a1d27;
    --surface2: #222533;
    --border: #2e3347;
    --gold: #c9a84c;
    --gold-light: #e8c96d;
    --gold-dim: rgba(201,168,76,0.12);
    --green: #4ade80;
    --green-dim: rgba(74,222,128,0.1);
    --red: #f87171;
    --red-dim: rgba(248,113,113,0.1);
    --text: #f0ede8;
    --text-muted: #8a8fa8;
    --text-dim: #555b72;
    --radius: 16px;
    --radius-sm: 10px;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    max-width: 430px;
    margin: 0 auto;
    padding-bottom: 100px;
  }

  /* HEADER */
  .app-header {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(15,17,23,0.92);
    backdrop-filter: blur(20px);
    padding: 18px 20px 14px;
    border-bottom: 1px solid var(--border);
  }
  .app-title {
    font-family: 'DM Serif Display', serif;
    font-size: 22px;
    color: var(--gold);
    letter-spacing: -0.3px;
  }
  .app-subtitle {
    font-size: 11px;
    color: var(--text-dim);
    margin-top: 2px;
    text-transform: uppercase;
    letter-spacing: 1.5px;
  }

  /* NAV TABS */
  .tab-bar {
    display: flex;
    background: var(--surface);
    border-bottom: 1px solid var(--border);
    overflow-x: auto;
    scrollbar-width: none;
    gap: 0;
  }
  .tab-bar::-webkit-scrollbar { display: none; }
  .tab {
    flex: 1;
    min-width: fit-content;
    padding: 12px 14px;
    font-size: 11px;
    font-weight: 500;
    color: var(--text-dim);
    background: none;
    border: none;
    cursor: pointer;
    white-space: nowrap;
    border-bottom: 2px solid transparent;
    transition: all 0.2s;
    text-transform: uppercase;
    letter-spacing: 0.8px;
  }
  .tab.active {
    color: var(--gold);
    border-bottom-color: var(--gold);
  }

  /* SECTIONS */
  .section { display: none; padding: 20px; }
  .section.active { display: block; }

  /* SECTION TITLE */
  .section-label {
    font-size: 10px;
    font-weight: 600;
    color: var(--gold);
    text-transform: uppercase;
    letter-spacing: 2px;
    margin-bottom: 14px;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .section-label::after {
    content: '';
    flex: 1;
    height: 1px;
    background: var(--border);
  }

  /* INPUT GROUP */
  .input-group {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    overflow: hidden;
    margin-bottom: 16px;
  }
  .input-row {
    display: flex;
    align-items: center;
    padding: 14px 16px;
    border-bottom: 1px solid var(--border);
    gap: 12px;
    position: relative;
  }
  .input-row:last-child { border-bottom: none; }
  .input-icon {
    font-size: 18px;
    width: 24px;
    text-align: center;
    flex-shrink: 0;
  }
  .input-label-wrap { flex: 1; min-width: 0; }
  .input-label {
    font-size: 13px;
    color: var(--text);
    font-weight: 500;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  .input-hint {
    font-size: 10px;
    color: var(--text-dim);
    margin-top: 1px;
  }
  .input-field-wrap {
    display: flex;
    align-items: center;
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: var(--radius-sm);
    padding: 6px 10px;
    gap: 4px;
    flex-shrink: 0;
    min-width: 100px;
  }
  .input-field-wrap:focus-within {
    border-color: var(--gold);
    box-shadow: 0 0 0 2px var(--gold-dim);
  }
  .input-field {
    background: none;
    border: none;
    outline: none;
    color: var(--gold-light);
    font-family: 'DM Sans', sans-serif;
    font-size: 15px;
    font-weight: 600;
    width: 70px;
    text-align: right;
  }
  .input-unit {
    font-size: 12px;
    color: var(--text-muted);
    font-weight: 400;
  }

  /* RESULT CARD */
  .cashflow-card {
    background: linear-gradient(135deg, #1a2410 0%, #0f1a0a 100%);
    border: 1px solid rgba(74,222,128,0.25);
    border-radius: 20px;
    padding: 24px 20px;
    margin-bottom: 20px;
    text-align: center;
    position: relative;
    overflow: hidden;
  }
  .cashflow-card.negative {
    background: linear-gradient(135deg, #1e1010 0%, #150a0a 100%);
    border-color: rgba(248,113,113,0.25);
  }
  .cashflow-card::before {
    content: '';
    position: absolute;
    top: -40px; right: -40px;
    width: 120px; height: 120px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(74,222,128,0.08) 0%, transparent 70%);
  }
  .cashflow-card.negative::before {
    background: radial-gradient(circle, rgba(248,113,113,0.08) 0%, transparent 70%);
  }
  .cf-label {
    font-size: 10px;
    text-transform: uppercase;
    letter-spacing: 2px;
    color: var(--text-muted);
    margin-bottom: 8px;
  }
  .cf-amount {
    font-family: 'DM Serif Display', serif;
    font-size: 48px;
    line-height: 1;
    color: var(--green);
    margin-bottom: 4px;
    transition: all 0.3s;
  }
  .cf-amount.negative { color: var(--red); }
  .cf-period {
    font-size: 12px;
    color: var(--text-dim);
    margin-bottom: 16px;
  }
  .cf-annual {
    display: inline-block;
    background: rgba(74,222,128,0.1);
    border: 1px solid rgba(74,222,128,0.2);
    border-radius: 20px;
    padding: 6px 16px;
    font-size: 13px;
    color: var(--green);
    font-weight: 500;
  }
  .cf-annual.negative {
    background: rgba(248,113,113,0.1);
    border-color: rgba(248,113,113,0.2);
    color: var(--red);
  }

  /* METRICS GRID */
  .metrics-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin-bottom: 20px;
  }
  .metric-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 16px 14px;
  }
  .metric-icon { font-size: 20px; margin-bottom: 6px; }
  .metric-label {
    font-size: 10px;
    color: var(--text-dim);
    text-transform: uppercase;
    letter-spacing: 1px;
    margin-bottom: 4px;
  }
  .metric-value {
    font-size: 18px;
    font-weight: 600;
    color: var(--text);
  }
  .metric-sub {
    font-size: 10px;
    color: var(--text-dim);
    margin-top: 2px;
  }

  /* BREAKDOWN */
  .breakdown {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    overflow: hidden;
    margin-bottom: 16px;
  }
  .breakdown-title {
    font-size: 11px;
    font-weight: 600;
    color: var(--text-muted);
    text-transform: uppercase;
    letter-spacing: 1.5px;
    padding: 14px 16px 10px;
    border-bottom: 1px solid var(--border);
  }
  .breakdown-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 11px 16px;
    border-bottom: 1px solid rgba(46,51,71,0.5);
  }
  .breakdown-row:last-child { border-bottom: none; }
  .breakdown-row-label {
    font-size: 13px;
    color: var(--text-muted);
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .breakdown-row-val {
    font-size: 13px;
    font-weight: 600;
  }
  .val-green { color: var(--green); }
  .val-red { color: var(--red); }
  .val-neutral { color: var(--text); }

  .breakdown-total {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 14px 16px;
    background: var(--surface2);
    border-top: 1px solid var(--border);
  }
  .breakdown-total-label {
    font-size: 14px;
    font-weight: 600;
    color: var(--text);
  }
  .breakdown-total-val {
    font-family: 'DM Serif Display', serif;
    font-size: 20px;
  }

  /* PROGRESS BAR */
  .effort-bar-wrap {
    margin-top: 6px;
    background: var(--surface2);
    border-radius: 4px;
    height: 4px;
    overflow: hidden;
  }
  .effort-bar {
    height: 100%;
    border-radius: 4px;
    background: var(--gold);
    transition: width 0.5s ease;
  }

  /* FLOATING RESET */
  .fab {
    position: fixed;
    bottom: 24px;
    right: 20px;
    width: 52px;
    height: 52px;
    border-radius: 50%;
    background: var(--gold);
    color: #000;
    font-size: 22px;
    border: none;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 4px 20px rgba(201,168,76,0.4);
    transition: transform 0.2s, box-shadow 0.2s;
  }
  .fab:active { transform: scale(0.94); }

  /* ANIMATE IN */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(12px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .section.active > * {
    animation: fadeUp 0.3s ease both;
  }
  .section.active > *:nth-child(2) { animation-delay: 0.05s; }
  .section.active > *:nth-child(3) { animation-delay: 0.1s; }
  .section.active > *:nth-child(4) { animation-delay: 0.15s; }
</style>
</head>
<body>

<header class="app-header">
  <div class="app-title">🏠 CashFlow Immo</div>
  <div class="app-subtitle">Calculateur de rentabilité</div>
</header>

<div class="tab-bar">
  <button class="tab active" onclick="showTab('pret', this)">Prêt</button>
  <button class="tab" onclick="showTab('revenus', this)">Revenus</button>
  <button class="tab" onclick="showTab('charges', this)">Charges</button>
  <button class="tab" onclick="showTab('bilan', this)">Bilan</button>
</div>

<!-- TAB 1: PRÊT -->
<div class="section active" id="tab-pret">
  <div class="section-label">Paramètres du Prêt</div>
  <div class="input-group">
    <div class="input-row">
      <span class="input-icon">🏦</span>
      <div class="input-label-wrap">
        <div class="input-label">Montant du prêt</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="montantPret" type="number" value="200000" oninput="calc()">
        <span class="input-unit">€</span>
      </div>
    </div>
    <div class="input-row">
      <span class="input-icon">📊</span>
      <div class="input-label-wrap">
        <div class="input-label">Taux d'intérêt</div>
        <div class="input-hint">Taux annuel</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="tauxInteret" type="number" value="3.5" step="0.1" oninput="calc()">
        <span class="input-unit">%</span>
      </div>
    </div>
    <div class="input-row">
      <span class="input-icon">📅</span>
      <div class="input-label-wrap">
        <div class="input-label">Durée du prêt</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="duree" type="number" value="20" oninput="calc()">
        <span class="input-unit">ans</span>
      </div>
    </div>
    <div class="input-row">
      <span class="input-icon">🛡️</span>
      <div class="input-label-wrap">
        <div class="input-label">Assurance emprunteur</div>
        <div class="input-hint">Taux annuel sur capital</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="tauxAssurance" type="number" value="0.30" step="0.01" oninput="calc()">
        <span class="input-unit">%</span>
      </div>
    </div>
  </div>

  <div class="section-label">Prix d'achat</div>
  <div class="input-group">
    <div class="input-row">
      <span class="input-icon">🏷️</span>
      <div class="input-label-wrap">
        <div class="input-label">Prix du bien</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="prixBien" type="number" value="180000" oninput="calc()">
        <span class="input-unit">€</span>
      </div>
    </div>
    <div class="input-row">
      <span class="input-icon">📋</span>
      <div class="input-label-wrap">
        <div class="input-label">Frais de notaire</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="fraisNotaire" type="number" value="14000" oninput="calc()">
        <span class="input-unit">€</span>
      </div>
    </div>
  </div>

  <div class="breakdown">
    <div class="breakdown-title">Mensualités estimées</div>
    <div class="breakdown-row">
      <span class="breakdown-row-label">🏦 Capital + Intérêts</span>
      <span class="breakdown-row-val val-neutral" id="r-mensualite-pret">—</span>
    </div>
    <div class="breakdown-row">
      <span class="breakdown-row-label">🛡️ Assurance emprunteur</span>
      <span class="breakdown-row-val val-neutral" id="r-mensualite-assurance">—</span>
    </div>
    <div class="breakdown-total">
      <span class="breakdown-total-label">Mensualité totale</span>
      <span class="breakdown-total-val val-red" id="r-mensualite-totale">—</span>
    </div>
  </div>
</div>

<!-- TAB 2: REVENUS -->
<div class="section" id="tab-revenus">
  <div class="section-label">Revenus locatifs</div>
  <div class="input-group">
    <div class="input-row">
      <span class="input-icon">🏠</span>
      <div class="input-label-wrap">
        <div class="input-label">Loyer mensuel brut</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="loyer" type="number" value="1200" oninput="calc()">
        <span class="input-unit">€</span>
      </div>
    </div>
    <div class="input-row">
      <span class="input-icon">🚗</span>
      <div class="input-label-wrap">
        <div class="input-label">Loyer parking</div>
        <div class="input-hint">Si applicable</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="parking" type="number" value="0" oninput="calc()">
        <span class="input-unit">€</span>
      </div>
    </div>
    <div class="input-row">
      <span class="input-icon">🔑</span>
      <div class="input-label-wrap">
        <div class="input-label">Vacance locative</div>
        <div class="input-hint">Mois sans locataire / an</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="vacance" type="number" value="1" min="0" max="12" oninput="calc()">
        <span class="input-unit">mois</span>
      </div>
    </div>
  </div>

  <div class="breakdown">
    <div class="breakdown-title">Revenus estimés</div>
    <div class="breakdown-row">
      <span class="breakdown-row-label">📆 Loyer brut annuel</span>
      <span class="breakdown-row-val val-green" id="r-loyer-brut-annuel">—</span>
    </div>
    <div class="breakdown-row">
      <span class="breakdown-row-label">⏳ Perte vacance locative</span>
      <span class="breakdown-row-val val-red" id="r-perte-vacance">—</span>
    </div>
    <div class="breakdown-total">
      <span class="breakdown-total-label">Loyer effectif / mois</span>
      <span class="breakdown-total-val val-green" id="r-loyer-effectif">—</span>
    </div>
  </div>
</div>

<!-- TAB 3: CHARGES -->
<div class="section" id="tab-charges">
  <div class="section-label">Charges mensuelles</div>
  <div class="input-group">
    <div class="input-row">
      <span class="input-icon">🔧</span>
      <div class="input-label-wrap">
        <div class="input-label">Charges copropriété</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="copro" type="number" value="150" oninput="calc()">
        <span class="input-unit">€</span>
      </div>
    </div>
    <div class="input-row">
      <span class="input-icon">💡</span>
      <div class="input-label-wrap">
        <div class="input-label">Charges non récup.</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="chargesNR" type="number" value="30" oninput="calc()">
        <span class="input-unit">€</span>
      </div>
    </div>
    <div class="input-row">
      <span class="input-icon">🏢</span>
      <div class="input-label-wrap">
        <div class="input-label">Frais de gestion</div>
        <div class="input-hint">% du loyer (si agence)</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="gestion" type="number" value="8" step="0.5" oninput="calc()">
        <span class="input-unit">%</span>
      </div>
    </div>
    <div class="input-row">
      <span class="input-icon">🔨</span>
      <div class="input-label-wrap">
        <div class="input-label">Provision travaux</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="travaux" type="number" value="50" oninput="calc()">
        <span class="input-unit">€</span>
      </div>
    </div>
    <div class="input-row">
      <span class="input-icon">📄</span>
      <div class="input-label-wrap">
        <div class="input-label">Assurance PNO</div>
        <div class="input-hint">Propriétaire non occupant</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="pno" type="number" value="20" oninput="calc()">
        <span class="input-unit">€</span>
      </div>
    </div>
    <div class="input-row">
      <span class="input-icon">📊</span>
      <div class="input-label-wrap">
        <div class="input-label">Frais divers</div>
        <div class="input-hint">Comptable, etc.</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="divers" type="number" value="10" oninput="calc()">
        <span class="input-unit">€</span>
      </div>
    </div>
  </div>

  <div class="section-label">Charges annuelles</div>
  <div class="input-group">
    <div class="input-row">
      <span class="input-icon">🏛️</span>
      <div class="input-label-wrap">
        <div class="input-label">Taxe foncière</div>
        <div class="input-hint">Montant annuel</div>
      </div>
      <div class="input-field-wrap">
        <input class="input-field" id="taxeFonciere" type="number" value="1200" oninput="calc()">
        <span class="input-unit">€</span>
      </div>
    </div>
  </div>

  <div class="breakdown">
    <div class="breakdown-title">Total charges / mois</div>
    <div class="breakdown-row">
      <span class="breakdown-row-label">🔧 Copropriété + Non récup.</span>
      <span class="breakdown-row-val val-red" id="r-ch-copro">—</span>
    </div>
    <div class="breakdown-row">
      <span class="breakdown-row-label">🏢 Frais de gestion</span>
      <span class="breakdown-row-val val-red" id="r-ch-gestion">—</span>
    </div>
    <div class="breakdown-row">
      <span class="breakdown-row-label">🔨 Travaux + PNO + Divers</span>
      <span class="breakdown-row-val val-red" id="r-ch-autres">—</span>
    </div>
    <div class="breakdown-row">
      <span class="breakdown-row-label">🏛️ Taxe foncière (/ 12)</span>
      <span class="breakdown-row-val val-red" id="r-ch-taxe">—</span>
    </div>
    <div class="breakdown-total">
      <span class="breakdown-total-label">Total charges / mois</span>
      <span class="breakdown-total-val val-red" id="r-total-charges">—</span>
    </div>
  </div>
</div>

<!-- TAB 4: BILAN -->
<div class="section" id="tab-bilan">
  <div class="cashflow-card" id="cf-card">
    <div class="cf-label">Cash Flow Net Mensuel</div>
    <div class="cf-amount" id="cf-montant">+0 €</div>
    <div class="cf-period">par mois</div>
    <div class="cf-annual" id="cf-annuel">soit 0 € / an</div>
  </div>

  <div class="metrics-grid">
    <div class="metric-card">
      <div class="metric-icon">📊</div>
      <div class="metric-label">Rendement brut</div>
      <div class="metric-value" id="m-rendement-brut">—</div>
      <div class="metric-sub">Loyer / coût total</div>
    </div>
    <div class="metric-card">
      <div class="metric-icon">💹</div>
      <div class="metric-label">Rendement net</div>
      <div class="metric-value" id="m-rendement-net">—</div>
      <div class="metric-sub">Après charges</div>
    </div>
    <div class="metric-card">
      <div class="metric-icon">💵</div>
      <div class="metric-label">Cash on Cash</div>
      <div class="metric-value" id="m-coc">—</div>
      <div class="metric-sub">CF annuel / prêt</div>
    </div>
    <div class="metric-card">
      <div class="metric-icon">⚖️</div>
      <div class="metric-label">Taux d'effort</div>
      <div class="metric-value" id="m-effort">—</div>
      <div class="metric-sub">Mensualité / loyer</div>
      <div class="effort-bar-wrap">
        <div class="effort-bar" id="effort-bar" style="width:0%"></div>
      </div>
    </div>
  </div>

  <div class="breakdown">
    <div class="breakdown-title">Détail mensuel</div>
    <div class="breakdown-row">
      <span class="breakdown-row-label">🏠 Loyer effectif</span>
      <span class="breakdown-row-val val-green" id="b-loyer">—</span>
    </div>
    <div class="breakdown-row">
      <span class="breakdown-row-label">🏦 Mensualité prêt</span>
      <span class="breakdown-row-val val-red" id="b-pret">—</span>
    </div>
    <div class="breakdown-row">
      <span class="breakdown-row-label">🛡️ Assurance emprunteur</span>
      <span class="breakdown-row-val val-red" id="b-assurance">—</span>
    </div>
    <div class="breakdown-row">
      <span class="breakdown-row-label">📦 Total charges</span>
      <span class="breakdown-row-val val-red" id="b-charges">—</span>
    </div>
    <div class="breakdown-total">
      <span class="breakdown-total-label">Cash Flow Net</span>
      <span class="breakdown-total-val" id="b-cf">—</span>
    </div>
  </div>
</div>

<button class="fab" onclick="resetAll()" title="Réinitialiser">↺</button>

<script>
  function fmt(val, showSign = false) {
    const rounded = Math.round(val);
    const abs = Math.abs(rounded).toLocaleString('fr-FR');
    if (showSign) return (rounded >= 0 ? '+' : '-') + ' ' + abs + ' €';
    return (rounded < 0 ? '-' : '') + abs + ' €';
  }
  function pct(val) { return val.toFixed(1) + ' %'; }

  function pmt(rate, nper, pv) {
    if (rate === 0) return pv / nper;
    return pv * rate / (1 - Math.pow(1 + rate, -nper));
  }

  function calc() {
    // Inputs
    const montantPret = +document.getElementById('montantPret').value || 0;
    const tauxInteret = (+document.getElementById('tauxInteret').value || 0) / 100;
    const duree = +document.getElementById('duree').value || 0;
    const tauxAssurance = (+document.getElementById('tauxAssurance').value || 0) / 100;
    const prixBien = +document.getElementById('prixBien').value || 0;
    const fraisNotaire = +document.getElementById('fraisNotaire').value || 0;
    const loyer = +document.getElementById('loyer').value || 0;
    const parking = +document.getElementById('parking').value || 0;
    const vacance = +document.getElementById('vacance').value || 0;
    const copro = +document.getElementById('copro').value || 0;
    const chargesNR = +document.getElementById('chargesNR').value || 0;
    const gestion = (+document.getElementById('gestion').value || 0) / 100;
    const travaux = +document.getElementById('travaux').value || 0;
    const taxeFonciere = +document.getElementById('taxeFonciere').value || 0;
    const pno = +document.getElementById('pno').value || 0;
    const divers = +document.getElementById('divers').value || 0;

    // Calculs prêt
    const mensualitePret = pmt(tauxInteret / 12, duree * 12, montantPret);
    const mensualiteAssurance = montantPret * tauxAssurance / 12;
    const mensualiteTotale = mensualitePret + mensualiteAssurance;

    // Calculs revenus
    const loyerBrutMensuel = loyer + parking;
    const loyerEffectif = loyerBrutMensuel * (12 - vacance) / 12;
    const perteVacance = loyerBrutMensuel * vacance;

    // Calculs charges
    const fraisGestionMensuel = loyerEffectif * gestion;
    const chAutres = travaux + pno + divers;
    const taxeMensuelle = taxeFonciere / 12;
    const totalCharges = copro + chargesNR + fraisGestionMensuel + chAutres + taxeMensuelle;

    // Cash flow
    const cashFlow = loyerEffectif - mensualitePret - mensualiteAssurance - totalCharges;
    const cashFlowAnnuel = cashFlow * 12;

    // Indicateurs
    const coutTotal = prixBien + fraisNotaire;
    const rendementBrut = coutTotal > 0 ? (loyerBrutMensuel * 12 / coutTotal) * 100 : 0;
    const rendementNet = coutTotal > 0 ? ((loyerEffectif - totalCharges) * 12 / coutTotal) * 100 : 0;
    const coc = montantPret > 0 ? (cashFlowAnnuel / montantPret) * 100 : 0;
    const tauxEffort = loyerEffectif > 0 ? (mensualiteTotale / loyerEffectif) * 100 : 0;

    // Update TAB PRÊT
    document.getElementById('r-mensualite-pret').textContent = fmt(mensualitePret);
    document.getElementById('r-mensualite-assurance').textContent = fmt(mensualiteAssurance);
    document.getElementById('r-mensualite-totale').textContent = fmt(mensualiteTotale);

    // Update TAB REVENUS
    document.getElementById('r-loyer-brut-annuel').textContent = fmt(loyerBrutMensuel * 12);
    document.getElementById('r-perte-vacance').textContent = '- ' + fmt(perteVacance);
    document.getElementById('r-loyer-effectif').textContent = fmt(loyerEffectif);

    // Update TAB CHARGES
    document.getElementById('r-ch-copro').textContent = fmt(copro + chargesNR);
    document.getElementById('r-ch-gestion').textContent = fmt(fraisGestionMensuel);
    document.getElementById('r-ch-autres').textContent = fmt(chAutres);
    document.getElementById('r-ch-taxe').textContent = fmt(taxeMensuelle);
    document.getElementById('r-total-charges').textContent = fmt(totalCharges);

    // Update BILAN
    const isNeg = cashFlow < 0;
    const card = document.getElementById('cf-card');
    const cfEl = document.getElementById('cf-montant');
    const annuelEl = document.getElementById('cf-annual');

    card.className = 'cashflow-card' + (isNeg ? ' negative' : '');
    cfEl.className = 'cf-amount' + (isNeg ? ' negative' : '');
    cfEl.textContent = fmt(cashFlow, true);

    annuelEl.className = 'cf-annual' + (isNeg ? ' negative' : '');
    annuelEl.textContent = 'soit ' + fmt(cashFlowAnnuel, true) + ' / an';

    document.getElementById('m-rendement-brut').textContent = pct(rendementBrut);
    document.getElementById('m-rendement-net').textContent = pct(rendementNet);
    document.getElementById('m-coc').textContent = pct(coc);
    document.getElementById('m-effort').textContent = pct(tauxEffort);
    document.getElementById('effort-bar').style.width = Math.min(tauxEffort, 100) + '%';
    document.getElementById('effort-bar').style.background = tauxEffort > 90 ? 'var(--red)' : tauxEffort > 70 ? 'var(--gold)' : 'var(--green)';

    document.getElementById('b-loyer').textContent = fmt(loyerEffectif);
    document.getElementById('b-pret').textContent = '- ' + fmt(mensualitePret);
    document.getElementById('b-assurance').textContent = '- ' + fmt(mensualiteAssurance);
    document.getElementById('b-charges').textContent = '- ' + fmt(totalCharges);
    const bCf = document.getElementById('b-cf');
    bCf.textContent = fmt(cashFlow, true);
    bCf.className = 'breakdown-total-val ' + (isNeg ? 'val-red' : 'val-green');
  }

  function showTab(id, btn) {
    document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
    document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
    document.getElementById('tab-' + id).classList.add('active');
    btn.classList.add('active');
  }

  function resetAll() {
    if (!confirm('Réinitialiser tous les champs ?')) return;
    const defaults = {
      montantPret: 200000, tauxInteret: 3.5, duree: 20, tauxAssurance: 0.30,
      prixBien: 180000, fraisNotaire: 14000, loyer: 1200, parking: 0, vacance: 1,
      copro: 150, chargesNR: 30, gestion: 8, travaux: 50,
      taxeFonciere: 1200, pno: 20, divers: 10
    };
    for (const [id, val] of Object.entries(defaults)) {
      document.getElementById(id).value = val;
    }
    calc();
  }

  // Init
  calc();
</script>
</body>
</html>
