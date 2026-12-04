---
title: BCEHS DROWNING CARDIAC ARREST DECISION SUPPORT
policy_id: 
version: 1.0
status: Active
effective_date: 2026-12-01
last_reviewed: 2026-12-01
next_review: 2028-12-01
owner: Clinical Practice
category: Clinical

tags:
  - Clinical
  - Safety
  - DST

keywords:
  - drowning
  - submersion
  - immersion
  - hypothermic
---

# BCEHS Drowning Cardiac Arrest Decision Support Tool (DST)

!!! warning "CALL CLINICALL / EPOS EARLY"
    Water-related cardiac arrest should trigger **early CliniCall / EPOS notification** when:
    
    * **Hypothermic arrest is possible**
    * **Circumstances are unusual**

    <strong>DO NOT WAIT UNTIL 30-40 MINUTES</strong>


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

  /* Hypothermic Arrest Prognostication Card */
  .dst-prog-card {
    background: #ffffff;
    border: 1.5px solid #0b2545;
    border-radius: 8px;
    overflow: hidden;
    margin: 12px 0;
  }
  .dst-prog-header {
    background: #0b2545;
    color: #ffffff;
    text-align: center;
    font-weight: 700;
    font-size: 15px;
    padding: 10px 14px;
    letter-spacing: 0.3px;
    text-transform: uppercase;
  }
  .dst-prog-body {
    padding: 14px 16px;
  }
  .dst-prog-item {
    margin-bottom: 14px;
  }
  .dst-prog-item:last-child {
    margin-bottom: 0;
  }
  .dst-prog-title {
    color: #003e7e;
    font-weight: 700;
    font-size: 16px;
    line-height: 1.25;
  }
  .dst-prog-sub {
    color: #1b2330;
    font-size: 13.5px;
    margin-top: 2px;
  }

  /* Submersion vs Immersion Section */
  .sub-imm-section {
    margin: 24px 0;
    font-family: "Segoe UI", Roboto, Arial, sans-serif;
  }
  .sub-imm-banner {
    background: #003377;
    color: #ffffff;
    text-align: center;
    font-weight: 600;
    font-size: 16px;
    padding: 10px 16px;
    border-radius: 6px;
    margin-bottom: 14px;
    letter-spacing: 0.4px;
  }
  .sub-imm-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 14px;
  }
  .sub-imm-card {
    background: #ffffff;
    border: 1.5px solid #003377;
    border-radius: 6px;
    padding: 14px 16px;
    color: #1b2330;
    font-size: 14.5px;
    line-height: 1.45;
  }
  .sub-imm-title {
    text-align: center;
    font-weight: 700;
    font-size: 16px;
    text-decoration: underline;
    margin-bottom: 12px;
    text-transform: uppercase;
  }
  .sub-imm-title.submersion {
    color: #e60000;
  }
  .sub-imm-title.immersion {
    color: #1e90ff;
  }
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
      <div style="margin-bottom: 10px;">
        <div><strong>Reliable signs of death:</strong> rigor mortis, significant decomposition, or major trauma not compatible with life.</div></li>
        <div style="margin: 6px 0;"><strong>OR</strong></div>
        <div><strong>History of hypoxic brain death:</strong> reliably witnessed <strong>submersion</strong> (not immersion) time &gt; 90 mins WITHOUT any access to air.</div>
        <div style="margin: 6px 0;"><strong>OR</strong></div>
        <div><strong>If obvious or prolonged, call CliniCall / EPOS early.</strong></div>
      </div>
      <div class="dst-btn-group">
        <button type="button" class="dst-btn red" onclick="chooseStep1('yes')">YES — Criteria Present</button>
        <button type="button" class="dst-btn green" onclick="chooseStep1('no')">NO / UNCERTAIN</button>
      </div>
      <div id="step1Outcome"></div>
    </div>

    <!-- STEP 2 -->
    <div class="dst-step hidden" id="step2">
      <span class="dst-step-num">Step 2</span>
      <h4>Start CPR</h4>
      <ul>
        <li><strong>High-quality BLS / ALS CPR x 3 rounds</strong></li>
        <li><strong>Prioritize oxygenation / ventilation</strong></li>
        <li><strong>Suction vomit — DO NOT suction foam</strong></li>
        <li><strong>Early CliniCall / EPOS Support</strong></li>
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
      <div class="dst-prog-card">
        <div class="dst-prog-header">HYPOTHERMIC ARREST PROGNOSTICATION</div>
        <div class="dst-prog-body">
          <div class="dst-prog-item">
            <div class="dst-prog-title">Core Temperature</div>
            <div class="dst-prog-sub">&lt; 28C (i.e. rectal, esophageal, bladder)</div>
          </div>
          <div class="dst-prog-item">
            <div class="dst-prog-title">History of asphyxia</div>
          </div>
          <div class="dst-prog-item">
            <div class="dst-prog-title">Serum potassium measurment</div>
          </div>
          <div class="dst-prog-item">
            <div class="dst-prog-title">Duration of CPR</div>
          </div>
          <div class="dst-prog-item">
            <div class="dst-prog-title">Calculate HOPE or ICE Score</div>
          </div>
          <div class="dst-prog-item">
            <div class="dst-prog-title">History</div>
            <div class="dst-prog-sub">Submerssion vs. Immersion, timings of events, water temperature</div>
          </div>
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
          <li><strong>Mandatory CliniCall / EPOS Consultation</strong></li>
          <li><strong>Transfer to ECLS Centre (ideally)</strong> or local centre for risk stratification (ECLS vs. local rewarming vs. ToR)</li>
        </ul>
      </div>
      <div class="dst-btn-group">
        <button type="button" class="dst-btn green" onclick="chooseStep4('rosc')">ROSC Achieved</button>
      </div>
      <div id="step4Outcome"></div>
    </div>

  </div>
</div>

<div class="sub-imm-section">
  <div class="sub-imm-banner">SUBMERSION vs. IMMERSION</div>
  <div class="sub-imm-grid">
    <div class="sub-imm-card">
      <div class="sub-imm-title submersion">SUBMERSION</div>
      <ul style="margin: 0; padding-left: 1.25rem;">
        <li>Mouth &amp; nose below water.</li>
        <li>Submersion &gt;&gt; hypoxia &gt;&gt; arrest.</li>
        <li>Usually a primary hypoxic arrest. Hypothermia is protective only if cooling was very rapid (e.g. flash freeze, small child).</li>
      </ul>
    </div>
    <div class="sub-imm-card">
      <div class="sub-imm-title immersion">IMMERSION</div>
      <ul style="margin: 0; padding-left: 1.25rem;">
        <li>Body in the water, head / airway above the surface (life jacket, boat, swimming).</li>
        <li>Immersion &gt;&gt; cooling &gt;&gt; arrest.</li>
        <li>Primary hypothermic arrest – may benefit from prolonged resuscitation and ECLS.</li>
      </ul>
    </div>
  </div>
</div>

<div style="margin: 16px 0;">
  <a href="../../assets/BCEHS-Drowning-Cardiac-Arrest-DST.pdf" target="_blank" class="md-button md-button--primary">
    📄 View Official DST Flowchart (PDF – Nov 2026)
  </a>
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
        Call CliniCall / EPOS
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
        In consultation with CliniCall / EPOS and in accordance with the BCEHS TOR Framework.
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

## Review Schedule

| Adopted | Next Review Scheduled | Owner | Reviewer| 
| :--- | :--- | :--- | :--- | 
| JUL 2026 | JUL 2027 | Clinical Hub Manager | BCEHS OHS Team |