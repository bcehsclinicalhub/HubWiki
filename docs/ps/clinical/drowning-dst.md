---
title: BCEHS Infectious Disease Care Team (IDCT) Activation Threshold Guidance
policy_id: 
version: 1.0
status: Active
effective_date: 2026-08-01
last_reviewed: 2026-08-01
next_review: 2026-12-31
owner: Clinical Hub
category: Clinical

tags:
  - Clinical
  - Virus
  - Safety
  - DST

keywords:
  - HTP
  - IDCT
  - EVD
  - BVD
---

# Drowning Cardiac Arrest Decision Support Tool (DST)

!!! danger "EARLY HELP IS KEY — DO NOT WAIT UNTIL 30–40 MINUTES"
    Water-related cardiac arrest should trigger **early PS / EPOS notification** when:
    
    * **Hypothermic arrest is possible**
    * **Circumstances are unusual**

<div style="margin-bottom: 16px;">
  <a href="../../assets/BCEHS-Drowning-Cardiac-Arrest-DST.pdf" target="_blank" class="md-button md-button--primary">
    📄 View Official DST Flowchart (PDF – Nov 2026)
  </a>
</div>

<style>
  .dst-app {
    font-family: "Segoe UI", Roboto, Arial, sans-serif;
    border: 1px solid #d5dde6;
    border-radius: 8px;
    background: #ffffff;
    box-shadow: 0 2px 6px rgba(0,0,0,0.06);
    overflow: hidden;
    margin: 16px 0 24px 0;
    color: #1b2330;
  }
  .dst-header {
    background: #0b2545;
    color: #fff;
    padding: 14px 20px;
    border-bottom: 4px solid #c8102e;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;
  }
  .dst-header h3 {
    margin: 0;
    color: #fff;
    font-size: 17px;
  }
  .dst-reset {
    background: #6b7787;
    color: #fff;
    border: none;
    border-radius: 4px;
    padding: 6px 12px;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
  }
  .dst-reset:hover { background: #525d6b; }
  .dst-body { padding: 20px; }
  .dst-step {
    border: 1px solid #d5dde6;
    border-left: 5px solid #13315c;
    border-radius: 6px;
    padding: 16px 18px;
    margin-bottom: 16px;
    background: #f8fafc;
  }
  .dst-step.hidden { display: none; }
  .dst-step-num {
    display: inline-block;
    background: #0b2545;
    color: #fff;
    font-weight: 700;
    font-size: 12px;
    padding: 2px 8px;
    border-radius: 4px;
    margin-bottom: 6px;
    text-transform: uppercase;
  }
  .dst-step h4 {
    margin: 4px 0 10px 0;
    font-size: 16px;
    color: #0b2545;
  }
  .dst-btn-group {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 14px;
  }
  .dst-btn {
    border: none;
    border-radius: 5px;
    padding: 10px 16px;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    color: #fff;
    background: #13315c;
  }
  .dst-btn:hover { opacity: 0.92; }
  .dst-btn.red { background: #c8102e; }
  .dst-btn.green { background: #1d7a46; }
  .dst-btn.amber { background: #b45309; }
  .dst-outcome {
    margin-top: 14px;
    padding: 14px 16px;
    border-radius: 6px;
    font-size: 14.5px;
  }
  .dst-outcome.stop { background: #fde8e8; border: 1px solid #f8b4b4; color: #7f1d1d; }
  .dst-outcome.cpr { background: #e0f2fe; border: 1px solid #bae6fd; color: #0c4a6e; }
  .dst-outcome.ecls { background: #fef3c7; border: 1px solid #fde68a; color: #78350f; }
  .dst-outcome.rosc { background: #dcfce7; border: 1px solid #bbf7d0; color: #14532d; }
  .dst-compare {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 12px;
    margin: 12px 0;
  }
  .dst-box {
    background: #fff;
    border: 1px solid #cbd5e1;
    border-radius: 6px;
    padding: 12px;
    font-size: 14px;
  }
  .dst-box strong { color: #0b2545; display: block; margin-bottom: 4px; }
  .dst-prog {
    background: #fff;
    border: 1px solid #cbd5e1;
    border-radius: 6px;
    padding: 14px;
    margin-top: 12px;
  }
  .dst-prog h5 { margin: 0 0 8px 0; color: #0b2545; font-size: 14px; text-transform: uppercase; }
</style>

<div class="dst-app" id="drowningDstApp">
  <div class="dst-header">
    <h3>Interactive Drowning Cardiac Arrest Pathway</h3>
    <button type="button" class="dst-reset" onclick="resetDst()">↻ Reset Pathway</button>
  </div>
  <div class="dst-body">

    <!-- STEP 1 -->
    <div class="dst-step" id="step1">
      <span class="dst-step-num">Step 1</span>
      <h4>Irreversible Death?</h4>
      <p>Assess for any of the following:</p>
      <ul>
        <li><strong>Reliable signs of death:</strong> rigor mortis, significant decomposition, or major trauma not compatible with life.</li>
        <li><strong>History of hypoxic brain death:</strong> reliably witnessed <strong>submersion</strong> (not immersion) time <strong>&gt; 90 mins WITHOUT any access to air</strong>.</li>
      </ul>
      <div class="dst-btn-group">
        <button type="button" class="dst-btn red" onclick="chooseStep1('yes')">YES — Criteria Present</button>
        <button type="button" class="dst-btn green" onclick="chooseStep1('no')">NO / UNCERTAIN</button>
      </div>
      <div id="step1Outcome"></div>
    </div>

    <!-- STEP 2 -->
    <div class="dst-step hidden" id="step2">
      <span class="dst-step-num">Step 2</span>
      <h4>Start High-Quality Resuscitation</h4>
      <ul>
        <li><strong>High-quality BLS / ALS CPR</strong></li>
        <li><strong>Prioritize oxygenation / ventilation</strong></li>
        <li><strong>Suction vomit — DO NOT suction foam</strong></li>
        <li><strong>Early PS / EPOS Support</strong></li>
      </ul>
      <p><strong>What is the patient's status?</strong></p>
      <div class="dst-btn-group">
        <button type="button" class="dst-btn" onclick="chooseStep2('ongoing')">ONGOING ARREST → Step 3</button>
        <button type="button" class="dst-btn green" onclick="chooseStep2('rosc')">ROSC Achieved</button>
      </div>
      <div id="step2Outcome"></div>
    </div>

    <!-- STEP 3 -->
    <div class="dst-step hidden" id="step3">
      <span class="dst-step-num">Step 3</span>
      <h4>Potential Hypothermic Cardiac Arrest</h4>
      <p>Is the history consistent with hypothermic cardiac arrest?</p>
      <div class="dst-compare">
        <div class="dst-box">
          <strong>SUBMERSION (Mouth &amp; nose below water)</strong>
          Submersion &raquo; hypoxia &raquo; arrest.<br>
          <em>Usually a primary hypoxic arrest.</em> Hypothermia is protective only if cooling was very rapid (e.g., flash freeze, small child).
        </div>
        <div class="dst-box">
          <strong>IMMERSION (Body in water, head / airway above surface)</strong>
          Life jacket, boat, or swimming.<br>
          Immersion &raquo; cooling &raquo; arrest.<br>
          <em>Primary hypothermic arrest</em> — may benefit from prolonged resuscitation and ECLS.
        </div>
      </div>
      <div class="dst-btn-group">
        <button type="button" class="dst-btn amber" onclick="chooseStep3('yes')">YES / UNCERTAIN → Step 4</button>
        <button type="button" class="dst-btn red" onclick="chooseStep3('no')">NO (Primary Hypoxic Arrest)</button>
      </div>
      <div id="step3Outcome"></div>
    </div>

    <!-- STEP 4 -->
    <div class="dst-step hidden" id="step4">
      <span class="dst-step-num">Step 4</span>
      <h4>Probable Hypothermic Cardiac Arrest</h4>
      <div class="dst-outcome ecls">
        <strong>Immediate Actions:</strong>
        <ul>
          <li><strong>Continue high-quality CPR</strong></li>
          <li><strong>Mandatory PS / EPOS Consultation</strong></li>
          <li><strong>Transfer to ECLS Centre (ideally)</strong> or local centre for risk stratification (ECLS vs. local rewarming vs. ToR)</li>
        </ul>
      </div>
      <div class="dst-prog">
        <h5>Hypothermic Arrest Prognostication Checklist</h5>
        <ul>
          <li><strong>Core Temperature:</strong> &lt; 28°C (rectal, esophageal, or bladder)</li>
          <li><strong>History:</strong> Submersion vs. Immersion, timings of events, water temperature</li>
          <li><strong>History of asphyxia</strong></li>
          <li><strong>Duration of CPR</strong></li>
          <li><strong>Serum potassium measurement</strong> (at receiving facility)</li>
          <li><strong>Calculate HOPE or ICE Score</strong></li>
        </ul>
      </div>
      <div class="dst-btn-group">
        <button type="button" class="dst-btn green" onclick="chooseStep4('rosc')">ROSC Achieved</button>
      </div>
      <div id="step4Outcome"></div>
    </div>

  </div>
</div>

<script>
function resetDst() {
  ["step2","step3","step4"].forEach(id => document.getElementById(id).classList.add("hidden"));
  ["step1Outcome","step2Outcome","step3Outcome","step4Outcome"].forEach(id => document.getElementById(id).innerHTML = "");
}
function chooseStep1(ans) {
  resetDst();
  if (ans === "yes") {
    document.getElementById("step1Outcome").innerHTML = `
      <div class="dst-outcome stop">
        <strong>CPR NOT REQUIRED</strong><br>
        Call PS / EPOS. If obvious or prolonged, call PS / EPOS early.
      </div>`;
  } else {
    document.getElementById("step2").classList.remove("hidden");
    document.getElementById("step2").scrollIntoView({ behavior: "smooth", block: "nearest" });
  }
}
function chooseStep2(ans) {
  document.getElementById("step2Outcome").innerHTML = "";
  ["step3","step4"].forEach(id => document.getElementById(id).classList.add("hidden"));
  if (ans === "rosc") {
    document.getElementById("step2Outcome").innerHTML = `
      <div class="dst-outcome rosc">
        <strong>ROSC Achieved:</strong> Continue post-ROSC care and transport to nearest appropriate facility.
      </div>`;
  } else {
    document.getElementById("step3").classList.remove("hidden");
    document.getElementById("step3").scrollIntoView({ behavior: "smooth", block: "nearest" });
  }
}
function chooseStep3(ans) {
  document.getElementById("step3Outcome").innerHTML = "";
  document.getElementById("step4").classList.add("hidden");
  if (ans === "no") {
    document.getElementById("step3Outcome").innerHTML = `
      <div class="dst-outcome stop">
        <strong>Consider Termination of Resuscitation (TOR)</strong><br>
        In consultation with PS / EPOS and in accordance with the <strong>BCEHS TOR Framework</strong>.
      </div>`;
  } else {
    document.getElementById("step4").classList.remove("hidden");
    document.getElementById("step4").scrollIntoView({ behavior: "smooth", block: "nearest" });
  }
}
function chooseStep4(ans) {
  if (ans === "rosc") {
    document.getElementById("step4Outcome").innerHTML = `
      <div class="dst-outcome rosc">
        <strong>ROSC Achieved:</strong> Continue post-ROSC care and transport to nearest appropriate facility (or ECLS centre per PS / EPOS).
      </div>`;
  }
}
</script>

---

## Reference Document
* [BCEHS Drowning Cardiac Arrest Decision Support Tool (PDF – November 2026)](../../assets/BCEHS-Drowning-Cardiac-Arrest-DST.pdf){:target="_blank"}

## Review Schedule

| Adopted | Next Review Scheduled | Owner | Reviewer| 
| :--- | :--- | :--- | :--- | 
| JUL 2026 | JUL 2027 | Clinical Hub Manager | BCEHS OHS Team |