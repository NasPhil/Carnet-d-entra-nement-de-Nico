# Carnet-d-entra-nement-de-Nico
Carnet d’entraînement et suivie de progression 
<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#090a0f">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Hypertrophy">
<link rel="manifest" href="manifest.webmanifest">
<link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Crect width='180' height='180' rx='42' fill='%230c0e14'/%3E%3Ccircle cx='90' cy='90' r='64' fill='none' stroke='%23ff3b47' stroke-width='8' opacity='.35'/%3E%3Ctext x='90' y='114' text-anchor='middle' font-family='Inter,Arial,sans-serif' font-weight='900' font-size='78' fill='%23ff3b47'%3EH%3C/text%3E%3Ccircle cx='138' cy='44' r='10' fill='%23ffc65c'/%3E%3C/svg%3E">
<title>Hypertrophy Tracker V3</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
<style>
:root{
  color-scheme:dark;
  --bg:#090a0f;
  --panel:#131620;
  --panel2:#191d2b;
  --line:#272d3f;
  --line-strong:#3b445e;
  --txt:#f7f8fc;
  --muted:#9aa3b8;
  --red:#ff3b47;
  --red2:#b51c27;
  --red-glow:rgba(255,59,71,.24);
  --gold:#ffc65c;
  --gold2:#c68718;
  --blue:#4ea8de;
  --green:#3ddc97;
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;padding:0;background:var(--bg);color:var(--txt);font-family:'Inter',-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif;font-size:15px;-webkit-text-size-adjust:100%;font-feature-settings:"cv02","cv03","cv04","cv11"}
body{
  background:
    radial-gradient(ellipse 95% 42% at 50% -12%, rgba(255,59,71,.22) 0%, rgba(56,18,34,.12) 50%, transparent 80%),
    radial-gradient(circle at 88% 8%, rgba(255,198,92,.07) 0%, transparent 38%),
    var(--bg);
  background-attachment:fixed;
  min-height:100vh;
  padding-bottom:calc(108px + env(safe-area-inset-bottom));
}
header{
  position:sticky;top:0;z-index:25;
  padding:calc(12px + env(safe-area-inset-top)) 16px 12px;
  background:rgba(9,10,15,.9);
  backdrop-filter:blur(20px);
  -webkit-backdrop-filter:blur(20px);
  border-bottom:1px solid var(--line);
  display:flex;justify-content:space-between;align-items:center;gap:10px;
}
.brand{font-weight:900;letter-spacing:.7px;font-size:17px;display:flex;align-items:center;gap:6px}
.brand span{color:var(--red)}
.sub{font-size:9.5px;color:var(--gold);letter-spacing:1.3px;margin-top:2px;font-weight:750}
.pill-status{font-size:11px;font-weight:750;padding:6px 11px;border-radius:999px;background:var(--panel2);border:1px solid var(--line);color:var(--muted);white-space:nowrap}
main{padding:14px 14px;max-width:780px;margin:auto}
.view{display:none}.view.active{display:block;animation:fadeSlide .2s ease}
@keyframes fadeSlide{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:none}}
h1{font-size:26px;margin:6px 2px 14px;font-weight:900;letter-spacing:-.55px}
h2{font-size:15.5px;margin:0 0 10px;font-weight:850;letter-spacing:-.2px;display:flex;align-items:center;justify-content:space-between;gap:8px;flex-wrap:wrap}
p{line-height:1.5;margin:0 0 8px}
.muted,.tiny{color:var(--muted)}.tiny{font-size:12px;line-height:1.42}
.red{color:var(--red)}.gold{color:var(--gold)}.green{color:var(--green)}.blue{color:var(--blue)}
.card{
  position:relative;overflow:hidden;
  background:linear-gradient(180deg,#161a26 0%,#11141d 100%);
  border:1px solid var(--line);
  border-radius:22px;
  padding:16px;
  margin:12px 0;
  box-shadow:0 12px 30px rgba(0,0,0,.4);
}
.card.interruption-active{border-color:rgba(78,168,222,.5);background:linear-gradient(160deg,#16293e 0%,#11141d 100%)}
.card.recovery-active{border-color:rgba(61,220,151,.46);background:linear-gradient(160deg,#132c23 0%,#11141d 100%)}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:11px}
.stat{
  background:linear-gradient(180deg,#191e2c 0%,#12151f 100%);
  border:1px solid var(--line);
  border-radius:20px;
  padding:15px;
  box-shadow:inset 0 1px 0 rgba(255,255,255,.04);
}
.stat .tiny{font-size:10.5px;font-weight:750;letter-spacing:.45px;text-transform:uppercase}
.stat b{display:block;font-size:23px;margin-top:7px;letter-spacing:-.5px;font-weight:900;font-variant-numeric:tabular-nums}
button{
  border:0;border-radius:15px;
  background:linear-gradient(135deg,#ff4c58 0%,#cc202e 100%);
  color:#fff;font-weight:800;padding:12px 15px;font-size:14px;
  cursor:pointer;transition:transform .1s ease,filter .15s ease;
  min-height:44px;touch-action:manipulation;
  box-shadow:0 6px 18px var(--red-glow);
}
button:hover{filter:brightness(1.06)}
button:active{transform:scale(.97)}
button.secondary{background:var(--panel2);color:var(--txt);border:1px solid var(--line);box-shadow:none}
button.gold-btn{background:linear-gradient(135deg,#ffd37c,#d49222);color:#141008;box-shadow:none}
button.green-btn{background:linear-gradient(135deg,#4ee8a6,#1c8d5e);color:#061710;box-shadow:none}
button.blue-btn{background:linear-gradient(135deg,#66bdf0,#2872a3);color:#061522;box-shadow:none}
button.danger{background:rgba(255,59,71,.14);color:#ff9ba2;border:1px solid rgba(255,59,71,.34);box-shadow:none}
button.ghost{background:transparent;color:var(--muted);border:1px solid var(--line);box-shadow:none}
button.small-btn{padding:7px 11px;font-size:12px;min-height:34px;border-radius:11px}
.buttonrow{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}
.buttonrow>button{flex:1 1 auto}
nav{
  position:fixed;
  bottom:calc(8px + env(safe-area-inset-bottom));
  left:10px;right:10px;
  max-width:740px;margin:0 auto;
  z-index:25;
  background:rgba(16,19,28,.95);
  backdrop-filter:blur(22px);
  -webkit-backdrop-filter:blur(22px);
  border:1px solid var(--line-strong);
  border-radius:21px;
  display:grid;grid-template-columns:repeat(6,1fr);
  gap:2px;padding:6px 4px;
  box-shadow:0 14px 34px rgba(0,0,0,.62);
}
nav button{
  background:transparent;color:var(--muted);padding:6px 2px;font-size:9.5px;font-weight:750;
  border-radius:13px;display:flex;flex-direction:column;align-items:center;gap:2px;
  min-height:44px;box-shadow:none;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;
}
nav button.active{color:var(--red);background:rgba(255,59,71,.16);box-shadow:inset 0 0 0 1px rgba(255,59,71,.28)}
.nav-ico{font-size:16px;line-height:1}
label{display:block;font-size:11.5px;font-weight:700;color:var(--muted);margin:10px 0 4px}
input,select,textarea{width:100%;border:1px solid var(--line);border-radius:13px;background:#0c0e15;color:var(--txt);padding:10px 12px;font-size:16px;font-family:inherit}
input:focus,select:focus,textarea:focus{outline:none;border-color:var(--red)}
.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.exercise{border:1px solid var(--line);border-radius:18px;padding:14px;margin:12px 0;background:#131620}
.exhead{display:flex;justify-content:space-between;align-items:center;gap:8px;margin-bottom:6px}
.exnum{font-size:11px;font-weight:900;color:var(--red);text-transform:uppercase;letter-spacing:.9px}
.ex-visual-row{display:flex;align-items:center;gap:12px;margin:8px 0;background:#0e1018;border:1px solid var(--line);border-radius:13px;padding:9px 11px}
.ex-icon{width:54px;height:54px;flex-shrink:0;border-radius:12px;background:#191d2b;display:flex;align-items:center;justify-content:center;border:1px solid var(--line)}
.ex-icon svg{width:46px;height:46px}
.sets{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;margin-top:8px}
.sets label{font-size:10px;margin:0 0 3px;text-align:center}
.sets input,.sets select{padding:8px 3px;text-align:center;font-size:14px;font-variant-numeric:tabular-nums}
.session-item{padding:11px 2px;border-bottom:1px solid var(--line)}
.session-item:last-child{border:0}
.session-top{display:flex;justify-content:space-between;align-items:flex-start;gap:10px;flex-wrap:wrap}
.session-actions{display:flex;gap:6px}
.session-actions button{padding:7px 10px;font-size:12px;border-radius:10px;min-height:34px}
.edit-banner{background:rgba(255,59,71,.12);border:1px solid rgba(255,59,71,.5);border-radius:15px;padding:12px;margin-bottom:12px;display:none;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap}
.edit-banner.active{display:flex}
.rule-banner{background:rgba(255,198,92,.1);border:1px solid rgba(255,198,92,.36);border-radius:13px;padding:10px 12px;font-size:12px;color:#ffe7b5;margin:8px 0;line-height:1.45}
.info-banner{background:rgba(78,168,222,.11);border:1px solid rgba(78,168,222,.36);border-radius:13px;padding:10px 12px;font-size:12.5px;color:#cceaff;margin:8px 0;line-height:1.45}
.recovery-banner{background:rgba(61,220,151,.11);border:1px solid rgba(61,220,151,.36);border-radius:13px;padding:10px 12px;font-size:12.5px;color:#c9ffea;margin:8px 0;line-height:1.45}
.toast{position:fixed;left:50%;bottom:calc(92px + env(safe-area-inset-bottom));transform:translateX(-50%) translateY(16px);background:#202536;color:#fff;border:1px solid rgba(255,59,71,.55);padding:10px 18px;border-radius:999px;font-size:13px;font-weight:750;opacity:0;pointer-events:none;z-index:60;transition:all .2s ease;white-space:nowrap;max-width:92vw;overflow:hidden;text-overflow:ellipsis}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}
.empty{padding:24px 12px;text-align:center;color:var(--muted)}
.compare{background:rgba(255,59,71,.09);border:1px solid rgba(255,59,71,.3);border-radius:13px;padding:10px 12px;margin-top:8px;font-size:12px;line-height:1.5;font-variant-numeric:tabular-nums}
.compare b{color:var(--red)}
.barline{height:8px;background:#262c3d;border-radius:20px;overflow:hidden;margin:6px 0 12px}
.barline span{display:block;height:100%;background:linear-gradient(90deg,var(--red2),var(--red));border-radius:20px}
.barline.gold span{background:linear-gradient(90deg,var(--gold2),var(--gold))}
.badge{display:inline-flex;align-items:center;background:rgba(255,59,71,.14);color:#ff6b74;border:1px solid rgba(255,59,71,.28);padding:3px 9px;border-radius:999px;font-size:10.5px;font-weight:750;margin:2px 4px 2px 0}
.badge.sec{background:rgba(255,198,92,.14);color:var(--gold);border-color:rgba(255,198,92,.3)}
.badge.prio{background:linear-gradient(135deg,#ff4d58,#c91f2b);color:#fff;border:0}
.badge.recovery{background:rgba(61,220,151,.14);color:var(--green);border:1px solid rgba(61,220,151,.36)}
.badge.pause{background:rgba(78,168,222,.14);color:var(--blue);border:1px solid rgba(78,168,222,.36)}
.anatomy-wrap{display:grid;grid-template-columns:1fr 1fr;gap:10px;background:radial-gradient(circle at 50% 45%,#181d2b 0%,#090b10 100%);border:1px solid var(--line);border-radius:16px;padding:12px 10px;margin-top:8px}
.anatomy-pane{text-align:center}
.anatomy-pane span{display:block;font-size:9.5px;font-weight:800;color:var(--muted);letter-spacing:1.1px;text-transform:uppercase;margin-bottom:5px}
.anatomy-pane svg{width:100%;max-width:176px;height:auto;display:block;margin:auto}
.anatomy-legend{display:flex;justify-content:center;gap:14px;font-size:11px;color:var(--muted);margin-top:8px;flex-wrap:wrap}
.dot{display:inline-block;width:8px;height:8px;border-radius:50%;margin-right:5px;vertical-align:middle}
.dot.p{background:var(--red)}.dot.s{background:var(--gold)}.dot.n{background:#474d5d}
.muscle-chips{display:flex;flex-wrap:wrap;gap:5px;margin-top:6px}
.mchip{padding:6px 10px;border-radius:999px;font-size:11px;font-weight:650;background:#1c2130;color:var(--muted);border:1px solid var(--line);cursor:pointer;user-select:none}
.mchip.primary{background:rgba(255,59,71,.2);color:#ff7a82;border-color:rgba(255,59,71,.6)}
.mchip.secondary{background:rgba(255,198,92,.18);color:var(--gold);border-color:rgba(255,198,92,.55)}
.manual-box{margin-top:8px;padding:10px;background:#0c0e15;border:1px solid var(--line);border-radius:13px;display:none}
.manual-box.open{display:block}
.prio-list{display:flex;gap:6px;flex-wrap:wrap;margin-top:8px}
.week-item{display:flex;justify-content:space-between;align-items:center;padding:10px 2px;border-bottom:1px solid var(--line)}
.week-item:last-child{border:0}
.today-tag{background:linear-gradient(135deg,#ff4d58,#c91f2b);color:#fff;font-size:10px;font-weight:800;padding:3px 9px;border-radius:999px}
.rest-tag{background:var(--panel2);color:var(--muted);font-size:10px;font-weight:700;padding:3px 9px;border-radius:999px;border:1px solid var(--line)}
.chart-wrap{position:relative;background:#0c0e15;border:1px solid var(--line);border-radius:16px;padding:12px;margin-top:10px}
.chart-toggle{display:flex;gap:6px;margin-bottom:10px;background:#151926;padding:3px;border-radius:12px;border:1px solid var(--line)}
.chart-toggle button{flex:1;padding:7px 8px;font-size:12px;min-height:33px;background:transparent;color:var(--muted);box-shadow:none;border-radius:9px}
.chart-toggle button.active{background:linear-gradient(135deg,#ff4d58,#c91f2b);color:#fff}
.chart-tooltip{margin-top:8px;padding:9px 12px;border-radius:12px;background:#151926;border:1px solid var(--line);font-size:12px;display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap;font-variant-numeric:tabular-nums}
.chart-point{cursor:pointer}
.modal-backdrop{position:fixed;inset:0;background:rgba(0,0,0,.74);backdrop-filter:blur(8px);z-index:50;display:none;align-items:center;justify-content:center;padding:16px}
.modal-backdrop.open{display:flex}
.modal-card{background:#131620;border:1px solid var(--line-strong);border-radius:22px;padding:20px;width:100%;max-width:440px;max-height:88vh;overflow-y:auto}
.feeling-grid{display:grid;grid-template-columns:1fr;gap:8px;margin-top:8px}
.range-row{display:flex;align-items:center;gap:10px}
.range-row input[type=range]{padding:0;accent-color:var(--green)}
.range-val{min-width:34px;text-align:center;font-weight:900;color:var(--green);font-size:14px;font-variant-numeric:tabular-nums}
@media(max-width:380px){.anatomy-wrap{gap:4px;padding:8px 6px}.anatomy-pane svg{max-width:142px}nav button{font-size:8.5px}}
</style>
</head>
<body>
<header>
  <div>
    <div class="brand">HYPERTROPHY <span>TRACKER</span></div>
    <div class="sub" id="headerSub">LOW VOLUME • HIGH INTENSITY</div>
  </div>
  <span class="pill-status" id="headerBadge">V3 • SANS CHRONO</span>
</header>

<main>
  <section id="dashboard" class="view active">
    <h1>Tableau de bord</h1>
    <div id="dashStatusBanner"></div>
    <div class="grid">
      <div class="stat"><span class="tiny">Séances habituelles</span><b id="statSessions">0</b></div>
      <div class="stat"><span class="tiny">Dernier tonnage</span><b id="statTonnage" class="red">—</b></div>
    </div>
    <div class="grid" style="margin-top:10px">
      <div class="stat"><span class="tiny">Constance (30j)</span><b id="statConsistency" class="gold">0</b></div>
      <div class="stat"><span class="tiny">Records suivis</span><b id="statPRs" class="green">0</b></div>
    </div>
    <div class="card">
      <h2>Dernière séance</h2>
      <div id="lastSession" class="muted">Aucune séance enregistrée.</div>
      <div class="buttonrow" id="dashSessionButtons">
        <button onclick="startNewSession('normal')">＋ Démarrer une séance</button>
      </div>
    </div>
    <div class="card">
      <h2>Règle de progression <span class="badge">Priorité</span></h2>
      <p class="muted">Ne monte pas la charge avant d'atteindre <b class="red">20 répétitions</b> avec une exécution propre.</p>
      <div class="rule-banner">💡 Si <b>élévations latérales poulie</b> et <b>développé militaire machine</b> sont dans la même séance : toujours les élévations latérales en premier.</div>
      <div class="prio-list">
        <span class="badge prio">1. Bras</span>
        <span class="badge">2. Épaules (3 faisceaux)</span>
        <span class="badge sec">3. Dos (largeur)</span>
      </div>
    </div>
    <div class="card">
      <h2>Programme hebdomadaire</h2>
      <div id="week"></div>
    </div>
  </section>

  <section id="log" class="view">
    <h1 id="logTitle">Nouvelle séance</h1>
    <div id="editBanner" class="edit-banner">
      <div><b class="red">Modification active</b><div class="tiny">Les changements mettront à jour cette séance.</div></div>
      <button class="secondary small-btn" onclick="cancelEdit()">Annuler</button>
    </div>
    <div id="logModeBanner"></div>
    <div id="orderAlertBanner"></div>
    <div class="card">
      <div class="row">
        <div><label>Date</label><input id="sessionDate" type="date"></div>
        <div>
          <label>Type de séance</label>
          <select id="sessionMode" onchange="onSessionModeChange()">
            <option value="normal">Programme habituel</option>
            <option value="recovery">Mode reprise (Full Body)</option>
          </select>
        </div>
      </div>
      <label>Jour d'entraînement / Modèle</label>
      <select id="daySelect"></select>
      <div id="recoveryPresetRow" style="display:none;margin-top:8px">
        <div class="buttonrow">
          <button type="button" class="green-btn small-btn" onclick="loadRecoveryTemplate('A')">Charger FULL BODY A</button>
          <button type="button" class="green-btn small-btn" onclick="loadRecoveryTemplate('B')">Charger FULL BODY B</button>
        </div>
        <div class="tiny" style="margin-top:6px">Reprise progressive : 6 exercices • 1 série par exercice • 8–12 rép. • RIR 4–5 • Aucune série à l'échec.</div>
      </div>
      <label>Ressenti général</label><input id="feeling" placeholder="Énergie, congestion, récupération…">
      <label>Notes de séance</label><textarea id="sessionNotes" rows="2" placeholder="Remarques, sensations…"></textarea>
      <div class="tiny" style="margin-top:8px" id="logRuleHint">Rappel : <b class="red">20 rép. propres</b> avant de monter la charge • Élévations latérales avant développé militaire machine.</div>
    </div>
    <div id="exerciseList"></div>
    <div id="recoveryFeedbackCard" class="card recovery-active" style="display:none">
      <h2>Bilan de sensations (Reprise) <span class="badge recovery">Suivi</span></h2>
      <p class="tiny">Renseigne tes sensations après cette séance pour suivre ton état de récupération sans pression.</p>
      <div class="feeling-grid">
        <div><label>Énergie (1 = très basse, 5 = excellente)</label><div class="range-row"><input id="fbEnergy" type="range" min="1" max="5" value="3" oninput="document.getElementById('valEnergy').textContent=this.value"><span class="range-val" id="valEnergy">3</span></div></div>
        <div><label>Fatigue (1 = aucune, 5 = très élevée)</label><div class="range-row"><input id="fbFatigue" type="range" min="1" max="5" value="2" oninput="document.getElementById('valFatigue').textContent=this.value"><span class="range-val" id="valFatigue">2</span></div></div>
        <div><label>Sensations musculaires (1 = gênes, 5 = très bonnes)</label><div class="range-row"><input id="fbMuscle" type="range" min="1" max="5" value="3" oninput="document.getElementById('valMuscle').textContent=this.value"><span class="range-val" id="valMuscle">3</span></div></div>
        <div><label>Difficulté ressentie (1 = facile, 5 = trop dur)</label><div class="range-row"><input id="fbDifficulty" type="range" min="1" max="5" value="2" oninput="document.getElementById('valDifficulty').textContent=this.value"><span class="range-val" id="valDifficulty">2</span></div></div>
        <div><label>Récupération (1 = mauvaise, 5 = optimale)</label><div class="range-row"><input id="fbRecovery" type="range" min="1" max="5" value="3" oninput="document.getElementById('valRecovery').textContent=this.value"><span class="range-val" id="valRecovery">3</span></div></div>
      </div>
    </div>
    <div class="buttonrow">
      <button class="secondary" onclick="addExercise()">＋ Ajouter un exercice</button>
      <button onclick="saveSession()">Enregistrer la séance</button>
    </div>
  </section>

  <section id="interruptions" class="view">
    <h1>Interruptions & Reprise</h1>
    <div id="interruptionStatusCard"></div>
    <div id="recoveryModeCard"></div>
    <div class="card">
      <h2 id="intFormTitle">Déclarer une interruption</h2>
      <div class="row">
        <div><label>Date de début</label><input id="intStart" type="date"></div>
        <div><label>Motif</label>
          <select id="intReason">
            <option>Maladie</option><option>Blessure ou douleur</option><option>Fatigue importante</option>
            <option>Obligations professionnelles</option><option>Obligations familiales ou personnelles</option>
            <option>Manque de temps</option><option>Salle fermée/inaccessible</option><option>Imprévu</option><option>Autre</option>
          </select>
        </div>
      </div>
      <div class="row">
        <div><label>Reprise estimée (facultatif)</label><input id="intEstEnd" type="date"></div>
        <div><label>Reprise réelle (clôture)</label><input id="intActualEnd" type="date"></div>
      </div>
      <label>Notes / contexte</label><textarea id="intNotes" rows="2" placeholder="Symptômes, contexte, consignes…"></textarea>
      <div class="buttonrow">
        <button class="blue-btn" onclick="saveInterruption()" id="intSaveBtn">Enregistrer l'interruption</button>
        <button class="secondary" onclick="resetInterruptionForm()" id="intCancelBtn" style="display:none">Annuler</button>
      </div>
    </div>
    <div class="card">
      <h2>Historique des interruptions</h2>
      <div class="tiny" style="margin-bottom:8px">Les jours de repos habituels (<b>mercredi</b> et <b>samedi</b>) sont automatiquement exclus du calcul des séances manquées.</div>
      <div id="interruptionHistory"></div>
    </div>
  </section>

  <section id="history" class="view">
    <h1>Historique</h1>
    <div class="card">
      <div class="row">
        <div><label>Filtrer par exercice</label><select id="exerciseFilter" onchange="renderHistory()"><option value="">Tous</option></select></div>
        <div><label>Filtrer par type</label>
          <select id="modeFilter" onchange="renderHistory()">
            <option value="">Tous</option><option value="normal">Programme habituel</option><option value="recovery">Mode reprise</option>
          </select>
        </div>
      </div>
      <label>Filtrer par jour</label><select id="dayFilter" onchange="renderHistory()"><option value="">Tous</option></select>
    </div>
    <div id="historyList" class="card"></div>
  </section>

  <section id="analysis" class="view">
    <h1>Analyse & progression</h1>
    <div class="info-banner">Les séances du <b>mode reprise (Full Body)</b> sont exclues des statistiques de progression et records afin de ne jamais fausser ton suivi habituel.</div>
    <div class="grid">
      <div class="stat"><span class="tiny">Tonnage cumulé</span><b id="allTonnage" class="red">0 kg</b></div>
      <div class="stat"><span class="tiny">Répétitions totales</span><b id="allReps">0</b></div>
      <div class="stat"><span class="tiny">Exercices suivis</span><b id="exerciseCount">0</b></div>
      <div class="stat"><span class="tiny">Meilleure séance</span><b id="bestSession" class="gold">—</b></div>
    </div>
    <div class="card">
      <h2>Volume par groupe musculaire</h2>
      <div class="tiny" style="margin-bottom:8px">Rouge = principal (100 %) • Doré = secondaire (50 %, sans double comptage du tonnage total).</div>
      <div id="muscleVolumeAnalysis"></div>
    </div>
    <div class="card">
      <h2>Progression par exercice</h2>
      <label>Choisir un exercice</label>
      <select id="analysisExercise" onchange="renderAnalysis()"><option value="">Sélectionner</option></select>
      <div id="exerciseAnatomyPreview"></div>
      <div id="exerciseChartSlot"></div>
      <div id="exerciseAnalysis" class="muted" style="margin-top:8px">Enregistre des séances pour voir ta progression.</div>
    </div>
    <div class="card"><h2>Dernières séances (habituelles)</h2><div id="recentAnalysis"></div></div>
    <div class="card"><h2>Volume par séance</h2><div id="tonnageAnalysis"></div></div>
  </section>

  <section id="data" class="view">
    <h1>Données & sauvegarde</h1>
    <div class="card">
      <h2>Sauvegarde locale</h2>
      <p class="muted">Tes séances, interruptions et paramètres de reprise sont stockés sur cet iPhone (clé <b>hypertrophy_tracker_v2</b>, compatible v1). Exporte régulièrement une sauvegarde JSON.</p>
      <div class="buttonrow">
        <button onclick="exportData()">Exporter JSON</button>
        <button class="gold-btn" onclick="exportChat()">Export IA</button>
      </div>
    </div>
    <div class="card">
      <h2>Importer une sauvegarde</h2>
      <p class="tiny">Sélectionne un fichier JSON exporté depuis l'application. Tu pourras choisir de <b>fusionner</b> ou de <b>remplacer</b> tes données actuelles.</p>
      <input type="file" id="importFile" accept=".json,application/json">
      <div class="buttonrow"><button class="secondary" onclick="importData()">Importer le fichier</button></div>
    </div>
    <div class="card"><h2>Programme de référence</h2><div id="programDetails"></div></div>
  </section>
</main>

<div id="appModal" class="modal-backdrop" onclick="if(event.target===this)closeModal()">
  <div class="modal-card">
    <h2 id="modalTitle" style="margin-bottom:8px">Information</h2>
    <div id="modalBody" class="muted" style="font-size:13.5px;line-height:1.5"></div>
    <div id="modalActions" class="buttonrow" style="margin-top:14px"></div>
  </div>
</div>

<div id="toast" class="toast"></div>

<nav>
  <button class="active" data-view="dashboard" onclick="show('dashboard')"><span class="nav-ico">⌂</span>Accueil</button>
  <button data-view="log" onclick="startNewSession(db.recovery?.active?'recovery':'normal')"><span class="nav-ico">＋</span>Séance</button>
  <button data-view="interruptions" onclick="show('interruptions')"><span class="nav-ico">⏸</span>Pauses</button>
  <button data-view="history" onclick="show('history')"><span class="nav-ico">▤</span>Histo</button>
  <button data-view="analysis" onclick="show('analysis')"><span class="nav-ico">▥</span>Analyse</button>
  <button data-view="data" onclick="show('data')"><span class="nav-ico">⚙</span>Données</button>
</nav>

<script>
const KEY='hypertrophy_tracker_v2';
const LEGACY_KEYS=['hypertrophy_tracker_v1'];
const DAYS=[
  ['Lundi','Dos largeur / Pectoraux A'],['Mardi','Épaules / Bras A'],['Mercredi','Repos'],
  ['Jeudi','Jambes A'],['Vendredi','Dos largeur / Épaules / Bras B'],['Samedi','Repos'],['Dimanche','Jambes B / Pectoraux B']
];
const REST_WEEKDAYS=new Set([3,6]);
const RECOVERY_TEMPLATES={
  A:[
    {name:'Presse à cuisses',target:'1 × 8–12 • RIR 4–5 (aucun échec)',muscles:'Droit fémoral, Vaste latéral, Vaste médial, Grand fessier'},
    {name:'Tirage vertical',target:'1 × 8–12 • RIR 4–5 (aucun échec)',muscles:'Grand dorsal, Biceps brachial'},
    {name:'Développé couché machine',target:'1 × 8–12 • RIR 4–5 (aucun échec)',muscles:'Grand pectoral, Deltoïde antérieur, Triceps'},
    {name:'Élévations latérales poulie',target:'1 × 8–12 • RIR 4–5 (aucun échec)',muscles:'Deltoïde moyen, Trapèze supérieur'},
    {name:'Curl incliné',target:'1 × 8–12 • RIR 4–5 (aucun échec)',muscles:'Biceps brachial, Brachial'},
    {name:'Extension triceps poulie',target:'1 × 8–12 • RIR 4–5 (aucun échec)',muscles:'Triceps longue portion, Vaste latéral'}
  ],
  B:[
    {name:'Leg curl',target:'1 × 8–12 • RIR 4–5 (aucun échec)',muscles:'Biceps fémoral, Semi-tendineux'},
    {name:'Rowing assis',target:'1 × 8–12 • RIR 4–5 (aucun échec)',muscles:'Grand dorsal, Rhomboïdes, Trapèze moyen'},
    {name:'Développé incliné machine',target:'1 × 8–12 • RIR 4–5 (aucun échec)',muscles:'Pectoral claviculaire, Grand pectoral'},
    {name:'Oiseau poulie',target:'1 × 8–12 • RIR 4–5 (aucun échec)',muscles:'Deltoïde postérieur, Rhomboïdes'},
    {name:'Curl marteau',target:'1 × 8–12 • RIR 4–5 (aucun échec)',muscles:'Brachial, Brachio-radial'},
    {name:'Mollets machine',target:'1 × 8–12 • RIR 4–5 (aucun échec)',muscles:'Gastrocnémien, Soléaire'}
  ]
};
const MUSCLES={
  pec_clav:{label:'Pectoral claviculaire',group:'Pectoraux'},pec_grand:{label:'Grand pectoral',group:'Pectoraux'},
  dorsal:{label:'Grand dorsal',group:'Dos'},trap_sup:{label:'Trapèze supérieur',group:'Dos'},trap_moy:{label:'Trapèze moyen',group:'Dos'},
  rhomboides:{label:'Rhomboïdes',group:'Dos'},grand_rond:{label:'Grand rond',group:'Dos'},delt_ant:{label:'Deltoïde antérieur',group:'Épaules'},
  delt_moy:{label:'Deltoïde moyen',group:'Épaules'},delt_post:{label:'Deltoïde postérieur',group:'Épaules'},
  biceps:{label:'Biceps brachial',group:'Biceps'},brachial:{label:'Brachial',group:'Biceps'},brachio_radial:{label:'Brachio-radial',group:'Avant-bras'},
  triceps_long:{label:'Triceps longue portion',group:'Triceps'},triceps_lat:{label:'Triceps vaste latéral',group:'Triceps'},triceps_med:{label:'Triceps vaste médial',group:'Triceps'},
  avant_bras:{label:'Avant-bras',group:'Avant-bras'},quad_droit:{label:'Droit fémoral',group:'Jambes'},quad_lat:{label:'Vaste latéral',group:'Jambes'},
  ischio_bic:{label:'Biceps fémoral',group:'Jambes'},fessiers:{label:'Grand fessier',group:'Jambes'},gastro:{label:'Gastrocnémien',group:'Mollets'}
};
function norm(s){return String(s||'').toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'').replace(/[^a-z0-9]+/g,' ').trim()}
const EXERCISE_RULES=[
  {keys:['pull over','pullover'],icon:'cable',p:['dorsal'],s:['grand_rond','pec_grand','triceps_long']},
  {keys:['tirage vertical','lat pulldown','traction'],icon:'machine',p:['dorsal'],s:['biceps','brachial','grand_rond','avant_bras']},
  {keys:['rowing assis','seated row','tirage horizontal','rowing'],icon:'machine',p:['dorsal','rhomboides','trap_moy'],s:['biceps','delt_post']},
  {keys:['elevation laterale','elevations laterales','lateral raise'],icon:'cable',p:['delt_moy'],s:['trap_sup']},
  {keys:['developpe militaire','overhead press','presse epaule'],icon:'machine',p:['delt_ant','delt_moy'],s:['triceps_lat','trap_sup']},
  {keys:['oiseau','rear delt','face pull'],icon:'cable',p:['delt_post'],s:['rhomboides','trap_moy']},
  {keys:['curl incline'],icon:'dumbbell',p:['biceps'],s:['brachial','avant_bras']},
  {keys:['curl marteau'],icon:'dumbbell',p:['brachial','brachio_radial'],s:['biceps','avant_bras']},
  {keys:['curl'],icon:'barbell',p:['biceps'],s:['brachial','brachio_radial']},
  {keys:['extension triceps','pushdown','triceps'],icon:'cable',p:['triceps_long','triceps_lat','triceps_med'],s:[]},
  {keys:['developpe incline'],icon:'bench',p:['pec_clav','pec_grand'],s:['delt_ant','triceps_lat']},
  {keys:['developpe couche','bench press','presse pec'],icon:'bench',p:['pec_grand'],s:['pec_clav','delt_ant','triceps_lat']},
  {keys:['leg curl','ischio'],icon:'machine',p:['ischio_bic'],s:['gastro']},
  {keys:['mollet','calf'],icon:'machine',p:['gastro'],s:[]},
  {keys:['squat','presse a cuisse','leg press'],icon:'machine',p:['quad_droit','quad_lat','fessiers'],s:['ischio_bic']}
];
function detectExercise(name){const n=norm(name);if(!n)return null;for(const r of EXERCISE_RULES){if(r.keys.some(k=>n.includes(k)))return{primary:[...r.p],secondary:[...r.s],icon:r.icon}}return{primary:[],secondary:[],icon:'generic'}}
function getExerciseSVG(type){
  const c='#ff3b47',g='#ffc65c',m='#c9cdd8';
  const icons={
    machine:`<svg viewBox="0 0 64 64" fill="none"><rect x="12" y="10" width="8" height="44" rx="2" fill="#3a3f4d"/><rect x="44" y="18" width="8" height="36" rx="2" fill="#3a3f4d"/><path d="M16 14H48" stroke="${c}" stroke-width="4" stroke-linecap="round"/><path d="M22 44H42" stroke="${g}" stroke-width="4" stroke-linecap="round"/><circle cx="32" cy="24" r="5" fill="${m}"/></svg>`,
    cable:`<svg viewBox="0 0 64 64" fill="none"><rect x="10" y="8" width="8" height="48" rx="2" fill="#3a3f4d"/><circle cx="28" cy="14" r="4" fill="${g}"/><path d="M18 14H28L46 36" stroke="${c}" stroke-width="3.2" stroke-linecap="round"/><path d="M41 36H51" stroke="${m}" stroke-width="4" stroke-linecap="round"/></svg>`,
    dumbbell:`<svg viewBox="0 0 64 64" fill="none"><rect x="8" y="20" width="8" height="24" rx="2" fill="${c}"/><rect x="21" y="29" width="22" height="6" rx="2" fill="${m}"/><rect x="48" y="20" width="8" height="24" rx="2" fill="${c}"/></svg>`,
    barbell:`<svg viewBox="0 0 64 64" fill="none"><rect x="6" y="18" width="6" height="28" rx="2" fill="${c}"/><rect x="18" y="30" width="28" height="4" rx="2" fill="${m}"/><rect x="52" y="18" width="6" height="28" rx="2" fill="${c}"/></svg>`,
    bench:`<svg viewBox="0 0 64 64" fill="none"><path d="M14 42H50" stroke="${c}" stroke-width="5" stroke-linecap="round"/><path d="M22 24H42" stroke="${m}" stroke-width="3" stroke-linecap="round"/><rect x="18" y="19" width="4" height="10" rx="1" fill="${g}"/><rect x="42" y="19" width="4" height="10" rx="1" fill="${g}"/></svg>`,
    generic:`<svg viewBox="0 0 64 64" fill="none"><circle cx="32" cy="32" r="22" stroke="${c}" stroke-width="3" stroke-dasharray="6 4"/><path d="M22 32H42M32 22V42" stroke="${g}" stroke-width="4" stroke-linecap="round"/></svg>`
  };
  return icons[type]||icons.generic;
}
let svgUidCounter=0;
function renderAnatomySVG(primary=[],secondary=[]){
  const uid='an'+(++svgUidCounter)+'_';
  const makeDefs=p=>`<defs><radialGradient id="${p}gradGray" cx="38%" cy="32%" r="72%"><stop offset="0%" stop-color="#5e667b"/><stop offset="100%" stop-color="#1c202a"/></radialGradient><radialGradient id="${p}gradRed" cx="38%" cy="28%" r="76%"><stop offset="0%" stop-color="#ff8e96"/><stop offset="45%" stop-color="#ff3b47"/><stop offset="100%" stop-color="#8c101b"/></radialGradient><radialGradient id="${p}gradGold" cx="38%" cy="28%" r="76%"><stop offset="0%" stop-color="#ffeab0"/><stop offset="50%" stop-color="#ffc65c"/><stop offset="100%" stop-color="#9c620a"/></radialGradient></defs>`;
  const col=(p,id)=>primary.includes(id)?`url(#${p}gradRed)`:secondary.includes(id)?`url(#${p}gradGold)`:`url(#${p}gradGray)`;
  const pf=uid+'f_',pb=uid+'b_';
  const front=`<svg viewBox="0 0 190 350">${makeDefs(pf)}<circle cx="95" cy="24" r="16" fill="#1e222d" stroke="#5b6378"/><path d="M64 60 Q79 56 94 61 L93 95 Q79 101 66 96 Z" fill="${col(pf,'pec_grand')}"/><path d="M126 60 Q111 56 96 61 L97 95 Q111 101 124 96 Z" fill="${col(pf,'pec_grand')}"/><path d="M48 63 C39 69 37 80 41 90 L58 87 Z" fill="${col(pf,'delt_moy')}"/><path d="M142 63 C151 69 153 80 149 90 L132 87 Z" fill="${col(pf,'delt_moy')}"/><path d="M43 88 C52 84 58 95 54 123 L41 113 Z" fill="${col(pf,'biceps')}"/><path d="M147 88 C138 84 132 95 136 123 L149 113 Z" fill="${col(pf,'biceps')}"/><path d="M68 175 L82 175 L78 244 L66 242 Z" fill="${col(pf,'quad_droit')}"/><path d="M122 175 L108 175 L112 244 L124 242 Z" fill="${col(pf,'quad_droit')}"/><path d="M62 263 L79 264 L75 313 L64 313 Z" fill="${col(pf,'gastro')}"/><path d="M128 263 L111 264 L115 313 L126 313 Z" fill="${col(pf,'gastro')}"/></svg>`;
  const back=`<svg viewBox="0 0 190 350">${makeDefs(pb)}<circle cx="95" cy="24" r="16" fill="#1e222d" stroke="#5b6378"/><path d="M58 96 Q76 100 93 96 L93 152 L64 137 Z" fill="${col(pb,'dorsal')}"/><path d="M132 96 Q114 100 97 96 L97 152 L126 137 Z" fill="${col(pb,'dorsal')}"/><path d="M49 85 L58 86 L55 125 L48 124 Z" fill="${col(pb,'triceps_long')}"/><path d="M141 85 L132 86 L135 125 L142 124 Z" fill="${col(pb,'triceps_long')}"/><path d="M58 168 L94 166 L94 198 L57 187 Z" fill="${col(pb,'fessiers')}"/><path d="M132 168 L96 166 L96 198 L133 187 Z" fill="${col(pb,'fessiers')}"/><path d="M58 197 L75 199 L73 252 L60 252 Z" fill="${col(pb,'ischio_bic')}"/><path d="M132 197 L115 199 L117 252 L130 252 Z" fill="${col(pb,'ischio_bic')}"/></svg>`;
  return `<div class="anatomy-wrap"><div class="anatomy-pane"><span>Vue de face</span>${front}</div><div class="anatomy-pane"><span>Vue de dos</span>${back}</div></div><div class="anatomy-legend"><span><i class="dot p"></i>Principal</span><span><i class="dot s"></i>Secondaire</span><span><i class="dot n"></i>Repos</span></div>`;
}
let db=loadDB(),editingId=null,editingIntId=null,chartMetric='weight';
function dateToday(){const n=new Date();return new Date(n.getTime()-n.getTimezoneOffset()*60000).toISOString().slice(0,10)}
function todayDayName(){const d=new Date().getDay();return DAYS[d===0?6:d-1][0]}
function fmt(n){return Number(n||0).toLocaleString('fr-FR',{maximumFractionDigits:2})}
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function fmtDate(d){if(!d)return'—';const x=new Date(d+'T12:00:00');return isNaN(x)?d:x.toLocaleDateString('fr-FR',{day:'2-digit',month:'long',year:'numeric'})}
function fmtDateShort(d){if(!d)return'';const x=new Date(d+'T12:00:00');return isNaN(x)?d:x.toLocaleDateString('fr-FR',{day:'2-digit',month:'2-digit'})}
function isRecoverySession(s){return Boolean(s&&(s.isRecovery||s.mode==='recovery'))}
function normalizeDB(p){
  const sessionsRaw=Array.isArray(p)?p:(p&&Array.isArray(p.sessions)?p.sessions:[]);
  const sessions=sessionsRaw.filter(s=>s&&typeof s==='object').map((s,i)=>{
    const rec=Boolean(s.isRecovery||s.mode==='recovery');
    return{id:String(s.id||'s_'+Date.now()+'_'+i),date:typeof s.date==='string'&&/^\d{4}-\d{2}-\d{2}$/.test(s.date)?s.date:dateToday(),day:typeof s.day==='string'&&s.day?s.day:DAYS[0][0],isRecovery:rec,mode:rec?'recovery':'normal',feeling:String(s.feeling||''),notes:String(s.notes||''),recoveryFeedback:s.recoveryFeedback&&typeof s.recoveryFeedback==='object'?{energy:Number(s.recoveryFeedback.energy)||3,fatigue:Number(s.recoveryFeedback.fatigue)||2,muscle:Number(s.recoveryFeedback.muscle)||3,difficulty:Number(s.recoveryFeedback.difficulty)||2,recovery:Number(s.recoveryFeedback.recovery)||3}:null,exercises:Array.isArray(s.exercises)?s.exercises.filter(e=>e&&typeof e==='object').map(e=>({name:String(e.name||'').trim(),weight:Math.max(0,Number(e.weight)||0),perSide:Boolean(e.perSide),muscles:String(e.muscles||''),primaryMuscles:Array.isArray(e.primaryMuscles)?e.primaryMuscles.map(String):[],secondaryMuscles:Array.isArray(e.secondaryMuscles)?e.secondaryMuscles.map(String):[],manualMuscles:Boolean(e.manualMuscles),target:String(e.target||''),notes:String(e.notes||''),sets:Array.isArray(e.sets)?e.sets.filter(x=>x&&typeof x==='object').map(x=>({reps:Math.max(0,Number(x.reps)||0),rir:(x.rir===null||x.rir===''||x.rir===undefined)?null:Math.max(0,Math.min(10,Number(x.rir))),rest:String(x.rest||''),quality:String(x.quality||'Propre')})):[]})).filter(e=>e.name&&e.sets.length):[]};
  });
  const intsRaw=(p&&!Array.isArray(p)&&Array.isArray(p.interruptions))?p.interruptions:[];
  const interruptions=intsRaw.filter(it=>it&&typeof it==='object').map((it,i)=>({id:String(it.id||'int_'+i),startDate:typeof it.startDate==='string'&&/^\d{4}-\d{2}-\d{2}$/.test(it.startDate)?it.startDate:dateToday(),reason:String(it.reason||'Autre'),estimatedEnd:String(it.estimatedEnd||''),actualEnd:String(it.actualEnd||''),notes:String(it.notes||'')}));
  const recRaw=(p&&!Array.isArray(p)&&p.recovery&&typeof p.recovery==='object')?p.recovery:{};
  return{sessions,interruptions,recovery:{active:Boolean(recRaw.active),recommendedSessions:Math.max(1,Number(recRaw.recommendedSessions)||2),completedSessions:Math.max(0,Number(recRaw.completedSessions)||0),reason:String(recRaw.reason||''),startedAt:String(recRaw.startedAt||'')}};
}
function loadDB(){
  try{
    let raw=localStorage.getItem(KEY);
    if(!raw){for(const k of LEGACY_KEYS){const old=localStorage.getItem(k);if(old){raw=old;localStorage.setItem(KEY,old);break}}}
    if(!raw)return{sessions:[],interruptions:[],recovery:{active:false,recommendedSessions:2,completedSessions:0,reason:'',startedAt:''}};
    return normalizeDB(JSON.parse(raw));
  }catch(e){return{sessions:[],interruptions:[],recovery:{active:false,recommendedSessions:2,completedSessions:0,reason:'',startedAt:''}}}
}
function persist(){try{localStorage.setItem(KEY,JSON.stringify(db))}catch(e){toast('Stockage plein')}}
function toast(m){const e=document.getElementById('toast');e.textContent=m;e.classList.add('show');clearTimeout(toast.t);toast.t=setTimeout(()=>e.classList.remove('show'),2400)}
function openModal(title,bodyHTML,actions=[]){document.getElementById('modalTitle').innerHTML=title;document.getElementById('modalBody').innerHTML=bodyHTML;const act=document.getElementById('modalActions');act.innerHTML='';actions.forEach(a=>{const b=document.createElement('button');b.className=a.cls||'secondary';b.textContent=a.label;b.onclick=()=>{if(a.onClick)a.onClick();if(a.close!==false)closeModal()};act.appendChild(b)});document.getElementById('appModal').classList.add('open')}
function closeModal(){document.getElementById('appModal').classList.remove('open')}
function sortSessionsDesc(list){return[...list].sort((a,b)=>b.date.localeCompare(a.date)||String(b.id).localeCompare(String(a.id)))}
function sortSessionsAsc(list){return[...list].sort((a,b)=>a.date.localeCompare(b.date)||String(a.id).localeCompare(String(a.id)))}
function tonnage(e){const mult=e.perSide?2:1,w=Number(e.weight||0);return(e.sets||[]).reduce((a,s)=>a+w*Number(s.reps||0)*mult,0)}
function total(s){return(s.exercises||[]).reduce((a,e)=>a+tonnage(e),0)}
function repsTotal(s){return(s.exercises||[]).reduce((a,e)=>a+(e.sets||[]).reduce((b,x)=>b+Number(x.reps||0),0),0)}
function calcInterruptionStats(startDate,endDate){const s=new Date(startDate+'T12:00:00'),e=new Date((endDate||dateToday())+'T12:00:00');if(isNaN(s)||isNaN(e)||e<s)return{days:1,missedSessions:REST_WEEKDAYS.has(s.getDay())?0:1};let days=0,missed=0;const cur=new Date(s);while(cur<=e){days++;if(!REST_WEEKDAYS.has(cur.getDay()))missed++;cur.setDate(cur.getDate()+1)}return{days,missedSessions:missed}}
function getActiveInterruption(){return(db.interruptions||[]).find(it=>!it.actualEnd)||null}
function recommendRecoverySessions(days,reason){const sensitive=['Maladie','Blessure ou douleur'].includes(reason);if(days<=4)return sensitive?2:1;if(days<=10)return sensitive?3:2;if(days<=21)return sensitive?4:3;return 4}
function show(id){document.querySelectorAll('.view').forEach(v=>v.classList.toggle('active',v.id===id));document.querySelectorAll('nav button').forEach(b=>b.classList.toggle('active',b.dataset.view===id));if(id==='dashboard')renderDash();if(id==='interruptions')renderInterruptions();if(id==='history')renderHistory();if(id==='data')renderProgram();if(id==='analysis')renderAnalysis();window.scrollTo({top:0,behavior:'instant'})}
function init(){document.getElementById('sessionDate').value=dateToday();document.getElementById('intStart').value=dateToday();document.getElementById('daySelect').innerHTML=DAYS.map(d=>`<option value="${esc(d[0])}">${esc(d[0])} — ${esc(d[1])}</option>`).join('');document.getElementById('daySelect').value=todayDayName();document.getElementById('dayFilter').innerHTML='<option value="">Tous</option>'+DAYS.map(d=>`<option>${esc(d[0])}</option>`).join('')+'<option value="Full Body A">Full Body A</option><option value="Full Body B">Full Body B</option>';refreshFilters();renderDash();renderInterruptions();renderHistory();renderProgram();buildForm([]);updateHeaderSub()}
function updateHeaderSub(){const sub=document.getElementById('headerSub'),badge=document.getElementById('headerBadge'),activeInt=getActiveInterruption();if(activeInt){sub.textContent='PAUSE EN COURS';sub.style.color='var(--blue)';badge.textContent='EN PAUSE'}else if(db.recovery?.active){sub.textContent='MODE REPRISE';sub.style.color='var(--green)';badge.textContent='REPRISE'}else{sub.textContent='LOW VOLUME • HIGH INTENSITY';sub.style.color='var(--gold)';badge.textContent='V3 • SANS CHRONO'}}
function renderDash(){
  updateHeaderSub();
  const normalSessions=db.sessions.filter(s=>!isRecoverySession(s));
  document.getElementById('statSessions').textContent=normalSessions.length;
  const last=sortSessionsDesc(db.sessions)[0];
  document.getElementById('statTonnage').textContent=last?fmt(total(last))+' kg':'—';
  const cutoff=new Date();cutoff.setDate(cutoff.getDate()-30);const cutoffStr=new Date(cutoff.getTime()-cutoff.getTimezoneOffset()*60000).toISOString().slice(0,10);
  document.getElementById('statConsistency').textContent=normalSessions.filter(s=>s.date>=cutoffStr).length+' / 30j';
  const prMap=new Map();normalSessions.forEach(s=>(s.exercises||[]).forEach(e=>{const k=norm(e.name);if(k&&Number(e.weight||0)>(prMap.get(k)||0))prMap.set(k,Number(e.weight||0))}));
  document.getElementById('statPRs').textContent=prMap.size;
  const today=todayDayName();
  document.getElementById('week').innerHTML=DAYS.map(d=>`<div class="week-item"><div><b>${esc(d[0])}</b><div class="muted">${esc(d[1])}</div></div>${d[0]===today?'<span class="today-tag">Aujourd\'hui</span>':(d[1]==='Repos'?'<span class="rest-tag">Repos</span>':'')}</div>`).join('');
  document.getElementById('lastSession').innerHTML=last?`<b>${fmtDate(last.date)} • ${esc(last.day)}</b> ${isRecoverySession(last)?'<span class="badge recovery">Reprise</span>':''}<p class="red" style="margin-top:4px;font-weight:800">${fmt(total(last))} kg au total • ${repsTotal(last)} rép.</p>${last.feeling?`<div class="tiny">Ressenti : ${esc(last.feeling)}</div>`:''}`:'Aucune séance enregistrée.';
  const banner=document.getElementById('dashStatusBanner'),btns=document.getElementById('dashSessionButtons'),activeInt=getActiveInterruption();
  if(activeInt){const st=calcInterruptionStats(activeInt.startDate,'');banner.innerHTML=`<div class="card interruption-active"><h2>⏸ Interruption en cours <span class="badge pause">${esc(activeInt.reason)}</span></h2><p class="tiny">Depuis le <b>${fmtDate(activeInt.startDate)}</b> • <b>${st.days} j</b> • <b>${st.missedSessions} séance(s)</b> manquée(s).</p><div class="buttonrow"><button class="blue-btn small-btn" onclick="show('interruptions')">Gérer la pause</button></div></div>`;btns.innerHTML=`<button class="secondary" onclick="startNewSession('normal')">＋ Démarrer une séance</button>`}
  else if(db.recovery?.active){banner.innerHTML=`<div class="card recovery-active"><h2>↺ Mode reprise actif <span class="badge recovery">${db.recovery.completedSessions||0}/${db.recovery.recommendedSessions||2}</span></h2><div class="buttonrow"><button class="green-btn small-btn" onclick="startNewSession('recovery')">＋ Séance reprise</button><button class="secondary small-btn" onclick="exitRecoveryMode()">Programme normal</button></div></div>`;btns.innerHTML=`<button class="green-btn" onclick="startNewSession('recovery')">＋ Séance Reprise</button><button class="secondary" onclick="startNewSession('normal')">Séance normale</button>`}
  else{banner.innerHTML='';btns.innerHTML=`<button onclick="startNewSession('normal')">＋ Démarrer une séance</button><button class="secondary" onclick="show('interruptions')">⏸ Déclarer une pause</button>`}
}
function refreshFilters(){const map=new Map();db.sessions.flatMap(s=>(s.exercises||[]).map(e=>(e.name||'').trim()).filter(Boolean)).forEach(name=>{const k=norm(name);if(k&&!map.has(k))map.set(k,name)});const names=[...map.values()].sort((a,b)=>a.localeCompare(b,'fr'));for(const id of['exerciseFilter','analysisExercise']){const el=document.getElementById(id),prev=norm(el.value);el.innerHTML=(id==='exerciseFilter'?'<option value="">Tous</option>':'<option value="">Sélectionner</option>')+names.map(n=>`<option value="${esc(n)}">${esc(n)}</option>`).join('');const found=names.find(n=>norm(n)===prev);if(found)el.value=found}}
function onSessionModeChange(){const isRec=document.getElementById('sessionMode').value==='recovery';document.getElementById('recoveryPresetRow').style.display=isRec?'block':'none';document.getElementById('recoveryFeedbackCard').style.display=isRec?'block':'none';document.getElementById('logModeBanner').innerHTML=isRec?`<div class="recovery-banner"><b>Mode reprise Full Body A/B</b> • 1 série • 8–12 rép. • RIR 4–5.</div>`:'';const daySel=document.getElementById('daySelect');if(isRec){daySel.innerHTML=`<option value="Full Body A">Full Body A</option><option value="Full Body B">Full Body B</option>`}else{const cur=daySel.value;daySel.innerHTML=DAYS.map(d=>`<option value="${esc(d[0])}">${esc(d[0])} — ${esc(d[1])}</option>`).join('');daySel.value=DAYS.some(d=>d[0]===cur)?cur:todayDayName()}checkExerciseOrderAlert()}
function checkExerciseOrderAlert(){const names=[...document.querySelectorAll('#exerciseList .ename')].map(i=>norm(i.value));const iLat=names.findIndex(n=>n.includes('elevation laterale')||n.includes('elevations laterales'));const iPress=names.findIndex(n=>n.includes('developpe militaire')||n.includes('presse epaule'));document.getElementById('orderAlertBanner').innerHTML=(iLat>-1&&iPress>-1&&iLat>iPress)?`<div class="rule-banner">⚠️ Place les <b>élévations latérales poulie</b> avant le <b>développé militaire machine</b>.</div>`:''}
function loadRecoveryTemplate(which){const list=RECOVERY_TEMPLATES[which]||RECOVERY_TEMPLATES.A;document.getElementById('daySelect').value=which==='B'?'Full Body B':'Full Body A';buildForm(list.map(it=>({name:it.name,weight:'',perSide:false,muscles:it.muscles,target:it.target,notes:'',sets:[{reps:'',rir:'4',rest:'90s',quality:'Propre'}]})));toast('Full Body '+which+' chargé')}
function startNewSession(mode='normal'){editingId=null;document.getElementById('logTitle').textContent=mode==='recovery'?'Séance de reprise':'Nouvelle séance';document.getElementById('editBanner').classList.remove('active');document.getElementById('sessionDate').value=dateToday();document.getElementById('sessionMode').value=mode==='recovery'?'recovery':'normal';onSessionModeChange();document.getElementById('feeling').value='';document.getElementById('sessionNotes').value='';if(mode==='recovery')loadRecoveryTemplate((db.recovery?.completedSessions||0)%2===0?'A':'B');else{document.getElementById('daySelect').value=todayDayName();buildForm([])}show('log')}
function editSession(id){const s=db.sessions.find(x=>x.id===id);if(!s)return;editingId=s.id;document.getElementById('logTitle').textContent='Modifier la séance';document.getElementById('editBanner').classList.add('active');document.getElementById('sessionDate').value=s.date;document.getElementById('sessionMode').value=isRecoverySession(s)?'recovery':'normal';onSessionModeChange();document.getElementById('daySelect').value=s.day;document.getElementById('feeling').value=s.feeling||'';document.getElementById('sessionNotes').value=s.notes||'';buildForm(s.exercises||[]);show('log')}
function cancelEdit(){startNewSession('normal');show('history')}
function deleteSession(id){openModal('Supprimer la séance ?','<p>Action définitive.</p>',[{label:'Annuler',cls:'secondary'},{label:'Supprimer',cls:'danger',onClick:()=>{db.sessions=db.sessions.filter(s=>s.id!==id);persist();refreshFilters();renderDash();renderHistory();renderAnalysis();toast('Supprimée')}}])}
function buildForm(items){const host=document.getElementById('exerciseList');host.innerHTML='';if(!items||!items.length){addExercise({});return}items.forEach(e=>addExercise(e))}
function refreshExerciseNumbers(){document.querySelectorAll('#exerciseList .exercise').forEach((e,i)=>e.querySelector('.exnum').textContent='Exercice '+(i+1));checkExerciseOrderAlert()}
function previousExercise(name){if(!name)return null;const nName=norm(name);for(const s of sortSessionsDesc(db.sessions.filter(s=>!isRecoverySession(s)))){const hit=(s.exercises||[]).find(e=>norm(e.name)===nName);if(hit)return{date:s.date,day:s.day,exercise:hit}}return null}
function getExerciseElById(id){return document.getElementById('ex_card_'+id)}
function addExercise(e={}){
  const host=document.getElementById('exerciseList'),id='ex_'+Math.random().toString(36).slice(2,9),sets=Array.isArray(e.sets)&&e.sets.length?e.sets:[{reps:'',rir:''},{reps:'',rir:''}];
  const detected=detectExercise(e.name||''),primary=Array.isArray(e.primaryMuscles)&&e.primaryMuscles.length?e.primaryMuscles:(detected?detected.primary:[]),secondary=Array.isArray(e.secondaryMuscles)&&e.secondaryMuscles.length?e.secondaryMuscles:(detected?detected.secondary:[]);
  const div=document.createElement('div');div.className='exercise';div.id='ex_card_'+id;div.dataset.id=id;div.dataset.primary=JSON.stringify(primary);div.dataset.secondary=JSON.stringify(secondary);div.dataset.manual=e.manualMuscles?'1':'0';
  div.innerHTML=`<div class="exhead"><span class="exnum">Exercice</span><button type="button" class="danger small-btn" onclick="this.closest('.exercise').remove();refreshExerciseNumbers()">Retirer</button></div><label>Nom de l'exercice</label><input class="ename" value="${esc(e.name||'')}" placeholder="Ex. Élévations latérales poulie" oninput="onExerciseNameInput(this)"><div class="ex-visual-row"><div class="ex-icon">${getExerciseSVG(detected?detected.icon:'generic')}</div><div style="flex:1;min-width:0"><div class="tiny">Muscles sollicités</div><div class="muscle-badges"></div></div><button type="button" class="secondary small-btn" onclick="toggleManualMuscles('${id}')">Modifier</button></div><div class="anatomy-slot">${renderAnatomySVG(primary,secondary)}</div><div class="manual-box" id="manual_${id}"><div class="muscle-chips"></div></div><div class="previous"></div><div class="row"><div><label>Charge (kg)</label><input class="weight" type="number" step=".25" min="0" value="${e.weight??''}"></div><div><label>Par côté ?</label><select class="perside"><option value="false" ${e.perSide?'':'selected'}>Non</option><option value="true" ${e.perSide?'selected':''}>Oui (×2)</option></select></div></div><div class="sethost">${sets.map(setHTML).join('')}</div><button type="button" class="secondary small-btn" style="margin-top:8px" onclick="addSet('${id}')">＋ Ajouter une série</button><label>Muscles</label><input class="muscles" value="${esc(e.muscles||'')}"><label>Objectif</label><input class="target" value="${esc(e.target||'')}"><label>Notes</label><input class="enotes" value="${esc(e.notes||'')}">`;
  host.appendChild(div);refreshExerciseNumbers();renderExerciseAnatomyUI(div);if(e.name)showPrevious(div.querySelector('.ename'));
}
function onExerciseNameInput(input){showPrevious(input);checkExerciseOrderAlert();const el=input.closest('.exercise'),detected=detectExercise(input.value.trim());el.querySelector('.ex-icon').innerHTML=getExerciseSVG(detected?detected.icon:'generic');if(el.dataset.manual==='1')return;const p=detected?detected.primary:[],s=detected?detected.secondary:[];el.dataset.primary=JSON.stringify(p);el.dataset.secondary=JSON.stringify(s);renderExerciseAnatomyUI(el)}
function renderExerciseAnatomyUI(el){const p=JSON.parse(el.dataset.primary||'[]'),s=JSON.parse(el.dataset.secondary||'[]');el.querySelector('.anatomy-slot').innerHTML=renderAnatomySVG(p,s);el.querySelector('.muscle-badges').innerHTML=(!p.length&&!s.length)?'<span class="tiny">Auto</span>':[...p.map(k=>`<span class="badge">${esc(MUSCLES[k]?.label||k)}</span>`),...s.map(k=>`<span class="badge sec">${esc(MUSCLES[k]?.label||k)}</span>`)].join('');const chips=el.querySelector('.muscle-chips');if(chips)chips.innerHTML=Object.keys(MUSCLES).map(k=>`<span class="mchip ${p.includes(k)?'primary':(s.includes(k)?'secondary':'')}" onclick="cycleMuscle('${el.dataset.id}','${k}')">${esc(MUSCLES[k].label)}</span>`).join('')}
function toggleManualMuscles(id){const box=document.getElementById('manual_'+id);if(box)box.classList.toggle('open')}
function cycleMuscle(exId,muscleKey){const el=getExerciseElById(exId);if(!el)return;el.dataset.manual='1';let p=JSON.parse(el.dataset.primary||'[]'),s=JSON.parse(el.dataset.secondary||'[]');if(p.includes(muscleKey)){p=p.filter(x=>x!==muscleKey);if(!s.includes(muscleKey))s.push(muscleKey)}else if(s.includes(muscleKey)){s=s.filter(x=>x!==muscleKey)}else{p.push(muscleKey)}el.dataset.primary=JSON.stringify(p);el.dataset.secondary=JSON.stringify(s);renderExerciseAnatomyUI(el)}
function showPrevious(input){const box=input.closest('.exercise').querySelector('.previous'),p=previousExercise(input.value.trim());if(!p){box.innerHTML='';return}const e=p.exercise;box.innerHTML=`<div class="compare"><b>Dernière fois • ${fmtDate(p.date)}</b><br>${fmt(e.weight)} kg • ${(e.sets||[]).map(s=>s.reps).join(' / ')} rép.</div>`}
function setHTML(s={}){return`<div class="sets"><div><label>Rép.</label><input class="reps" type="number" min="0" value="${s.reps??''}"></div><div><label>RIR</label><input class="rir" type="number" min="0" max="10" step=".5" value="${s.rir??''}"></div><div><label>Repos</label><input class="rest" value="${esc(s.rest||'')}"></div><div><label>Qualité</label><select class="quality"><option ${!s.quality||s.quality==='Propre'?'selected':''}>Propre</option><option ${s.quality==='Triche'?'selected':''}>Triche</option><option ${s.quality==='Avec aide'?'selected':''}>Avec aide</option></select></div></div>`}
function addSet(id){const el=getExerciseElById(id);if(el)el.querySelector('.sethost').insertAdjacentHTML('beforeend',setHTML({}))}
function collect(){const isRec=document.getElementById('sessionMode').value==='recovery',exercises=[...document.querySelectorAll('#exerciseList .exercise')].map(el=>{const name=el.querySelector('.ename').value.trim(),weight=Math.max(0,Number(el.querySelector('.weight').value||0)),perSide=el.querySelector('.perside').value==='true',sets=[...el.querySelectorAll('.sets')].map(s=>{const rr=s.querySelector('.rir').value;return{reps:Math.max(0,Number(s.querySelector('.reps').value||0)),rir:rr===''?null:Math.max(0,Math.min(10,Number(rr))),rest:s.querySelector('.rest').value.trim(),quality:s.querySelector('.quality').value}}).filter(s=>s.reps>0);return{name,weight,perSide,muscles:el.querySelector('.muscles').value.trim(),primaryMuscles:JSON.parse(el.dataset.primary||'[]'),secondaryMuscles:JSON.parse(el.dataset.secondary||'[]'),manualMuscles:el.dataset.manual==='1',target:el.querySelector('.target').value.trim(),notes:el.querySelector('.enotes').value.trim(),sets}}).filter(e=>e.name&&e.sets.length);const recoveryFeedback=isRec?{energy:Number(document.getElementById('fbEnergy').value),fatigue:Number(document.getElementById('fbFatigue').value),muscle:Number(document.getElementById('fbMuscle').value),difficulty:Number(document.getElementById('fbDifficulty').value),recovery:Number(document.getElementById('fbRecovery').value)}:null;return{id:editingId||'s_'+Date.now()+'_'+Math.random().toString(36).slice(2,6),date:document.getElementById('sessionDate').value||dateToday(),day:document.getElementById('daySelect').value,isRecovery:isRec,mode:isRec?'recovery':'normal',feeling:document.getElementById('feeling').value.trim(),notes:document.getElementById('sessionNotes').value.trim(),recoveryFeedback,exercises}}
function saveSession(){const s=collect();if(!s.exercises.length){openModal('Séance incomplète','<p>Ajoute au moins un exercice avec des répétitions.</p>',[{label:'OK',cls:'secondary'}]);return}const edit=Boolean(editingId);if(edit){const i=db.sessions.findIndex(x=>x.id===editingId);if(i>=0)db.sessions[i]=s;else db.sessions.push(s);editingId=null;document.getElementById('editBanner').classList.remove('active')}else{db.sessions.push(s);if(s.isRecovery&&db.recovery?.active)db.recovery.completedSessions=(db.recovery.completedSessions||0)+1}persist();refreshFilters();renderDash();renderInterruptions();renderHistory();renderAnalysis();show(edit?'history':'dashboard');toast(edit?'Modifiée':'Enregistrée')}
function renderInterruptions(){const statusCard=document.getElementById('interruptionStatusCard'),active=getActiveInterruption();statusCard.innerHTML=active?`<div class="card interruption-active"><h2>⏸ Pause en cours</h2><div class="buttonrow"><button class="green-btn small-btn" onclick="closeInterruption('${esc(active.id)}')">Clôturer</button></div></div>`:'';const recCard=document.getElementById('recoveryModeCard');recCard.innerHTML=db.recovery?.active?`<div class="card recovery-active"><h2>↺ Mode reprise actif</h2><div class="buttonrow"><button class="secondary small-btn" onclick="exitRecoveryMode()">Programme normal</button></div></div>`:`<div class="card"><h2>Mode reprise</h2><div class="buttonrow"><button class="secondary small-btn" onclick="activateRecoveryMode(2,'Manuel')">Activer</button></div></div>`;const hist=document.getElementById('interruptionHistory'),sorted=[...(db.interruptions||[])].sort((a,b)=>b.startDate.localeCompare(a.startDate));hist.innerHTML=sorted.length?sorted.map(it=>`<div class="session-item"><b>${esc(it.reason)}</b> • ${fmtDate(it.startDate)}</div>`).join(''):'<div class="empty">Aucune pause.</div>'}
function saveInterruption(){const startDate=document.getElementById('intStart').value||dateToday(),reason=document.getElementById('intReason').value,estimatedEnd=document.getElementById('intEstEnd').value||'',actualEnd=document.getElementById('intActualEnd').value||'',notes=document.getElementById('intNotes').value.trim();db.interruptions.push({id:'int_'+Date.now(),startDate,reason,estimatedEnd,actualEnd,notes});persist();resetInterruptionForm();renderInterruptions();renderDash();toast('Pause enregistrée')}
function resetInterruptionForm(){editingIntId=null;document.getElementById('intActualEnd').value='';document.getElementById('intNotes').value=''}
function closeInterruption(id){const it=db.interruptions.find(x=>x.id===id);if(!it)return;it.actualEnd=dateToday();persist();renderInterruptions();renderDash();activateRecoveryMode(2,it.reason)}
function activateRecoveryMode(rec,reason){db.recovery={active:true,recommendedSessions:rec||2,completedSessions:0,reason:reason||'Pause',startedAt:dateToday()};persist();renderDash();renderInterruptions()}
function exitRecoveryMode(){db.recovery.active=false;persist();renderDash();renderInterruptions()}
function renderHistory(){const f=norm(document.getElementById('exerciseFilter').value),mode=document.getElementById('modeFilter').value,day=document.getElementById('dayFilter').value;let html='';sortSessionsDesc(db.sessions).forEach(s=>{if(day&&s.day!==day)return;if(mode==='recovery'&&!isRecoverySession(s))return;if(mode==='normal'&&isRecoverySession(s))return;const exs=(s.exercises||[]).filter(e=>!f||norm(e.name)===f);if(!exs.length)return;html+=`<div class="session-item"><div class="session-top"><div><b>${fmtDate(s.date)} • ${esc(s.day)}</b><div class="red">${fmt(total(s))} kg</div></div><div class="session-actions"><button class="secondary" onclick="editSession('${esc(s.id)}')">Modifier</button><button class="danger" onclick="deleteSession('${esc(s.id)}')">×</button></div></div></div>`});document.getElementById('historyList').innerHTML=html||'<div class="empty">Aucune séance.</div>'}
function renderProgram(){document.getElementById('programDetails').innerHTML=DAYS.map(d=>`<div class="session-item"><b>${esc(d[0])}</b><div class="muted">${esc(d[1])}</div></div>`).join('')}
let activeChartRows=[];function setChartMetric(m){chartMetric=m;renderAnalysis()}function selectChartPoint(idx){const r=activeChartRows[idx],tip=document.getElementById('chartTooltip');if(r&&tip)tip.innerHTML=`<span><b>${fmtDate(r.date)}</b></span><span><b class="red">${fmt(r.e.weight)} kg</b> • <b class="gold">${fmt(tonnage(r.e))} kg</b></span>`}
function renderProgressChart(rows){if(!rows?.length)return'';activeChartRows=rows;const W=340,H=172,PL=44,PR=16,PT=20,PB=28,cw=W-PL-PR,ch=H-PT-PB,vals=rows.map(r=>chartMetric==='tonnage'?tonnage(r.e):Number(r.e.weight||0)),maxV=Math.max(...vals,1),minV=Math.min(...vals,0),span=Math.max(maxV-minV,maxV*0.2,1),yMax=maxV+span*0.12,yMin=Math.max(0,minV-span*0.1),xPos=i=>rows.length===1?PL+cw/2:PL+(i/(rows.length-1))*cw,yPos=v=>PT+ch-((v-yMin)/(yMax-yMin||1))*ch,coords=rows.map((r,i)=>({x:xPos(i),y:yPos(vals[i])})),linePts=coords.map(c=>`${c.x.toFixed(1)},${c.y.toFixed(1)}`).join(' '),last=rows[rows.length-1];return`<div class="chart-wrap"><div class="chart-toggle"><button type="button" class="${chartMetric==='weight'?'active':''}" onclick="setChartMetric('weight')">Charge max</button><button type="button" class="${chartMetric==='tonnage'?'active':''}" onclick="setChartMetric('tonnage')">Tonnage</button></div><svg viewBox="0 0 ${W} ${H}" style="width:100%;height:auto">${rows.length>1?`<polyline fill="none" stroke="#ff3b47" stroke-width="2.6" points="${linePts}"/>`:''}${coords.map((c,i)=>`<circle class="chart-point" cx="${c.x}" cy="${c.y}" r="4.5" fill="#ff3b47" onclick="selectChartPoint(${i})"/>`).join('')}</svg><div id="chartTooltip" class="chart-tooltip"><span><b>${fmtDate(last.date)}</b></span><span><b class="red">${fmt(last.e.weight)} kg</b> • <b class="gold">${fmt(tonnage(last.e))} kg</b></span></div></div>`}
function renderAnalysis(){const all=db.sessions.filter(s=>!isRecoverySession(s)),allEx=all.flatMap(s=>s.exercises||[]);document.getElementById('allTonnage').textContent=fmt(all.reduce((a,s)=>a+total(s),0))+' kg';document.getElementById('allReps').textContent=fmt(all.reduce((a,s)=>a+repsTotal(s),0));document.getElementById('exerciseCount').textContent=new Set(allEx.map(e=>norm(e.name))).size;document.getElementById('bestSession').textContent=all.length?fmt(Math.max(...all.map(total)))+' kg':'—';const groups={Pectoraux:0,Dos:0,Épaules:0,Biceps:0,Triceps:0,Jambes:0,Mollets:0};allEx.forEach(e=>{const t=tonnage(e);if(t<=0)return;const det=detectExercise(e.name),p=e.primaryMuscles?.length?e.primaryMuscles:(det?det.primary:[]);new Set(p.map(k=>MUSCLES[k]?.group).filter(Boolean)).forEach(g=>{if(g in groups)groups[g]+=t})});const maxG=Math.max(...Object.values(groups),1);document.getElementById('muscleVolumeAnalysis').innerHTML=Object.entries(groups).map(([g,v])=>`<div class="tiny" style="display:flex;justify-content:space-between"><b>${g}</b><span>${fmt(v)} kg</span></div><div class="barline"><span style="width:${Math.max(v>0?3:0,v/maxG*100)}%"></span></div>`).join('');const chosen=document.getElementById('analysisExercise').value,nChosen=norm(chosen);if(!chosen){document.getElementById('exerciseAnatomyPreview').innerHTML='';document.getElementById('exerciseChartSlot').innerHTML='';document.getElementById('exerciseAnalysis').innerHTML='Choisis un exercice.'}else{const det=detectExercise(chosen);document.getElementById('exerciseAnatomyPreview').innerHTML=det?renderAnatomySVG(det.primary,det.secondary):'';const rows=sortSessionsAsc(all).flatMap(s=>(s.exercises||[]).filter(e=>norm(e.name)===nChosen).map(e=>({date:s.date,e})));document.getElementById('exerciseChartSlot').innerHTML=renderProgressChart(rows);document.getElementById('exerciseAnalysis').innerHTML=rows.length?rows.slice().reverse().map(r=>`<div class="session-item"><b>${fmtDate(r.date)}</b> • ${fmt(r.e.weight)} kg</div>`).join(''):'Aucune donnée.'}document.getElementById('recentAnalysis').innerHTML=sortSessionsDesc(all).slice(0,5).map(s=>`<div class="session-item"><b>${fmtDate(s.date)}</b> • ${fmt(total(s))} kg</div>`).join('');const top=sortSessionsDesc(all).slice(0,7),max=Math.max(...top.map(total),1);document.getElementById('tonnageAnalysis').innerHTML=top.map(s=>`<div class="tiny">${fmtDate(s.date)} • ${fmt(total(s))} kg</div><div class="barline"><span style="width:${Math.max(2,total(s)/max*100)}%"></span></div>`).join('')}
function download(name,data,type){const a=document.createElement('a'),u=URL.createObjectURL(new Blob([data],{type}));a.href=u;a.download=name;document.body.appendChild(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(u),2000)}
function exportData(){download('hypertrophy-backup-'+dateToday()+'.json',JSON.stringify(db,null,2),'application/json');toast('Export JSON prêt')}
function exportChat(){download('seances-ia-'+dateToday()+'.json',JSON.stringify({application:'Hypertrophy Tracker V3',sessions:db.sessions},null,2),'application/json');toast('Export IA prêt')}
function mergeArraysById(existing,incoming){const map=new Map();existing.forEach(item=>map.set(item.id,item));incoming.forEach(item=>{if(!map.has(item.id))map.set(item.id,item)});return[...map.values()]}
function importData(){const f=document.getElementById('importFile').files[0];if(!f)return;const r=new FileReader();r.onload=()=>{try{const p=JSON.parse(r.result),normDB=normalizeDB(p);openModal('Importer',`<p>${normDB.sessions.length} séance(s).</p>`,[{label:'Annuler',cls:'secondary'},{label:'Fusionner',cls:'green-btn',onClick:()=>{db={sessions:mergeArraysById(db.sessions,normDB.sessions),interruptions:mergeArraysById(db.interruptions,normDB.interruptions),recovery:db.recovery?.active?db.recovery:normDB.recovery};persist();refreshFilters();renderDash();renderHistory();renderAnalysis();toast('Fusion OK')}},{label:'Remplacer',cls:'danger',onClick:()=>{db=normDB;persist();refreshFilters();renderDash();renderHistory();renderAnalysis();toast('Remplacé')}}])}catch(e){openModal('Erreur','<p>JSON invalide.</p>',[{label:'OK',cls:'secondary'}])}};r.readAsText(f)}
init();
</script>
</body>
</html>
