---
layout: page
permalink: /cv/
title: CV
description: Education, research, projects and activities. The PDF has the same content on one page.
nav: true
nav_order: 4
---

<!-- Keep this page and assets/pdf/Karthik_Annadurai_CV.pdf in sync when either changes. -->

<p class="kp-cv-download"><a href="{{ '/assets/pdf/Karthik_Annadurai_CV.pdf' | relative_url }}" download>Download PDF</a><span>Updated November 2026</span></p>

<section class="kp-cv-section">
<h2>Education</h2>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3>IMtech in Computer Science &amp; Engineering, IIIT Bangalore</h3><span class="kp-cv-date">Aug 2025 – present</span></div>
<p class="kp-cv-meta">CGPA 3.1 / 4.0 · Coursework: DSA, OS, Computer Architecture, Networks, Optimization, Python, C, C++, Java (OOP)</p>
</div>
</section>

<section class="kp-cv-section">
<h2>Research</h2>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3>Does a Security Skill Beat a One-Line Reminder? A Blinded, Pre-Registered Test of Agent Skill Files for Safer AI-Generated Code</h3><span class="kp-cv-date">Nov 2026</span></div>
<p class="kp-cv-meta">Sole author · Under review, AGENT 2027 (ICSE workshop) · Preprint: <a href="https://doi.org/10.5281/zenodo.24042353">Zenodo</a> · <a href="https://github.com/Karthwox/agent-skill-security-study">code</a> · <a href="https://doi.org/10.5281/zenodo.23498723">replication data</a></p>
<ul>
<li>Pre-registered a five-condition study of coding agents building web apps (no guidance, one-line reminder, public skill, length-matched placebo, my skill), graded by blinded code review.</li>
<li>Security content, not length, drove the gains: the reminder and both skills cut critical failures, the placebo did not, and my skill showed no detectable edge over the reminder at higher token cost.</li>
</ul>
</div>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3>Research pilot: Does reviewer load make code review shallower?</h3><span class="kp-cv-date">Nov 2026</span></div>
<p class="kp-cv-meta"><a href="{{ '/blog/2026/review-load-pilot/' | relative_url }}">Write-up</a></p>
<ul>
<li>Analysed 45,399 first reviews by 1,946 reviewers (AIDev dataset, GitHub API) with reviewer fixed effects, SZZ bug-fix tracing and bootstrap CIs.</li>
<li>Fuller queues: ~2 percentage points more bare approvals, no rise in reverts or bug fixes; published the negative result.</li>
</ul>
</div>
</section>

<section class="kp-cv-section">
<h2>Experience &amp; open source</h2>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3>Open-source contributor, neuro-san-studio (Cognizant AI Lab)</h3><span class="kp-cv-date">Nov 2026</span></div>
<p class="kp-cv-meta"><a href="https://github.com/cognizant-ai-lab/neuro-san-studio/pull/1575">PR #1575</a> · multi-agent framework</p>
<ul>
<li>Built an end-of-turn checker that flags when an agent network hasn't completed the requested task (issue #1574).</li>
</ul>
</div>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3>Data science intern, Finlatics (remote)</h3><span class="kp-cv-date">Oct 2025</span></div>
<ul>
<li>End-to-end ML case study on 45,000 banking records predicting term-deposit sign-ups: scikit-learn preprocessing, then Random Forest vs Logistic Regression vs SVM. Received a letter of recommendation.</li>
</ul>
</div>
</section>

<section class="kp-cv-section">
<h2>Projects</h2>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3><a href="{{ '/projects/2_security_skill/' | relative_url }}">Agent Security Skill</a></h3><span class="kp-cv-date">2026</span></div>
<p class="kp-cv-meta">Claude Code, Codex, Antigravity · <a href="https://github.com/Karthwox/agent-security-skill">GitHub</a></p>
<ul>
<li>Drop-in skill that makes coding agents build security in as they write web apps: seven reference files, a SECURITY.md decision record, a pre-deployment exposure gate and an audit mode.</li>
</ul>
</div>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3><a href="{{ '/projects/3_washflow/' | relative_url }}">WashFlow: campus laundry management</a></h3><span class="kp-cv-date">2026</span></div>
<p class="kp-cv-meta">React, Vite, Node.js · <a href="https://github.com/Karthwox/washflow">GitHub</a></p>
<ul>
<li>Student and staff portals with a live queue and server-side billing, planned for a pilot at IIIT-B; hardening with my skill (real auth, rate limits, a fix for a free-wash race condition) took it from 10 of 28 attack tests passed to 28 of 28.</li>
</ul>
</div>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3><a href="{{ '/projects/6_medical_pdf_extraction/' | relative_url }}">Medical PDF Extraction</a></h3><span class="kp-cv-date">2026</span></div>
<p class="kp-cv-meta">Python, PyMuPDF, pdfplumber, Ollama, Pydantic · <a href="https://github.com/Karthwox/medical-pdf-extraction">GitHub</a></p>
<ul>
<li>Fully local pipeline turning lab reports and prescriptions into schema-validated fields, with human review of every value; a security audit took it from 1 of 6 attack checks passed to 6 of 6.</li>
</ul>
</div>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3><a href="{{ '/projects/5_medical_summary_generator/' | relative_url }}">Medical Summary Generator</a></h3><span class="kp-cv-date">2025</span></div>
<p class="kp-cv-meta">React, Vite, Tailwind, Groq, pdf.js · <a href="https://github.com/Karthwox/medical-summary-generator">GitHub</a></p>
<ul>
<li>Web app that explains a patient's own medical records in plain language, including what each test value means.</li>
</ul>
</div>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3><a href="{{ '/projects/4_sih_2026_scholarship_portal/' | relative_url }}">Scholarship Portal for Scheduled Tribes · Smart India Hackathon 2026</a></h3><span class="kp-cv-date">2026</span></div>
<p class="kp-cv-meta">Team of 6 · React, Node.js, MongoDB, FastAPI · <a href="https://github.com/MohitCRM/SIH-2026">GitHub</a></p>
<ul>
<li>Application-to-disbursement portal (Ministry of Tribal Affairs problem) with student, officer and ministry views, English/Hindi, and Python services for document extraction and eligibility checks.</li>
</ul>
</div>
</section>

<section class="kp-cv-section">
<h2>Technical skills</h2>
<dl class="kp-cv-skills">
<dt>Languages</dt><dd>Python, Java, C, C++</dd>
<dt>Web &amp; data</dt><dd>React, Node.js/Express, FastAPI, MongoDB, scikit-learn, Pandas, NumPy</dd>
<dt>AI &amp; agents</dt><dd>LLM APIs, Ollama, Pydantic, Claude Code, Codex, Antigravity, agent skills</dd>
</dl>
</section>

<section class="kp-cv-section">
<h2>Leadership &amp; activities</h2>
<ul>
<li><strong>Elected member, Student Affairs Council:</strong> mediate between students and admin; organise events and fests like Infin8.</li>
<li><strong>Core team, Symphony (music club):</strong> organise events, inductions and open mics; help with club administration.</li>
<li><strong>Bassist, six-piece cover band:</strong> 2nd place, BMSCL inter-college Battle of the Bands.</li>
</ul>
</section>
