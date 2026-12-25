---
layout: page
permalink: /resume/
title: Resume
description: Education, research, projects and activities. The PDF has the same content on one page.
nav: true
nav_order: 4
---

<!-- Keep this page and assets/pdf/Karthik_Annadurai_CV.pdf in sync when either changes. -->

<p class="kp-cv-download"><a href="{{ '/assets/pdf/Karthik_Annadurai_CV.pdf' | relative_url }}" download="Karthik_Annadurai_Resume.pdf">Download PDF</a><span>Updated December 2026</span></p>

<p class="kp-cv-summary">Computer science student who builds AI coding tools and tests them rigorously: sole author of a pre-registered study under review at an ICSE workshop, open-source contributor to Cognizant AI Lab, and builder of full-stack and LLM apps hardened against attack tests.</p>

<section class="kp-cv-section">
<h2>Education</h2>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3>Integrated MTech in Computer Science &amp; Engineering, IIIT Bangalore</h3><span class="kp-cv-date">Aug 2025 – present</span></div>
<p class="kp-cv-meta">CGPA 3.1 / 4.0 · Coursework: DSA, OS, Computer Architecture, Networks, Optimization, Python, C, C++, Java (OOP)</p>
</div>
</section>

<section class="kp-cv-section">
<h2>Research</h2>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3>Research paper: Does a Security Skill Beat a One-Line Reminder? A Blinded, Pre-Registered Test of Agent Skill Files for Safer AI-Generated Code</h3><span class="kp-cv-date">Nov 2026</span></div>
<p class="kp-cv-meta">Sole author · Under review, AGENT 2027 (ICSE workshop) · Preprint: <a href="https://doi.org/10.5281/zenodo.24042353">Zenodo</a> · <a href="https://github.com/Karthwox/agent-skill-security-study">code</a> · <a href="https://doi.org/10.5281/zenodo.23498723">replication data</a></p>
<ul>
<li>Pre-registered, blind-graded five-condition study of coding agents building web apps, including a placebo prompt.</li>
<li>Security content, not length, drove the gains: the reminder and skills (mine and a public skill) cut critical failures, the placebo did not, and the skills showed no detectable edge over the reminder at higher token cost.</li>
</ul>
</div>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3>Research pilot: When the model changes, which prompt rules break?</h3><span class="kp-cv-date">Nov 2026</span></div>
<p class="kp-cv-meta"><a href="{{ '/blog/2026/prompt-migration-pilot/' | relative_url }}">Write-up</a></p>
<ul>
<li>Tested 73 prompt rules across three open-model upgrades (Qwen, Llama, OLMo) against same-model noise: stable averages hid large churn (57 of 292 Qwen cases flipped).</li>
<li>A one-sentence targeted fix written by me lifted the new model from 47% to 72% on held-out inputs without hurting the old model.</li>
</ul>
</div>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3>Research pilot: Does reviewer load make code review shallower?</h3><span class="kp-cv-date">Nov 2026</span></div>
<p class="kp-cv-meta"><a href="{{ '/blog/2026/review-load-pilot/' | relative_url }}">Write-up</a></p>
<ul>
<li>Analyzed 45,399 first reviews by 1,946 reviewers (AIDev) with reviewer fixed effects and SZZ tracing: fuller queues gave approximately 2 percentage points more bare approvals but no rise in reverts or bug fixes.</li>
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
<li>ML case study predicting term-deposit sign-ups from 45,000 bank records; earned a letter of recommendation.</li>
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
<li>Student and staff portals with a live queue and server-side billing, planned for an IIIT-B pilot; hardening with my skill took it from 10 of 28 attack tests passed to 28 of 28.</li>
</ul>
</div>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3><a href="{{ '/projects/6_medical_pdf_extraction/' | relative_url }}">Medical PDF Extraction</a></h3><span class="kp-cv-date">2026</span></div>
<p class="kp-cv-meta">Python, PyMuPDF, pdfplumber, Ollama, Pydantic · <a href="https://github.com/Karthwox/medical-pdf-extraction">GitHub</a></p>
<ul>
<li>Fully local pipeline turning lab reports and prescriptions into schema-validated fields, with human review of every value; a security audit with my skill took it from 1 of 6 attack checks passed to 6 of 6.</li>
</ul>
</div>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3><a href="{{ '/projects/5_medical_summary_generator/' | relative_url }}">Medical Summary Generator</a></h3><span class="kp-cv-date">2025</span></div>
<p class="kp-cv-meta">React, Vite, Tailwind, Groq, pdf.js · <a href="https://github.com/Karthwox/medical-summary-generator">GitHub</a></p>
<ul>
<li>Web app that explains a patient's medical records in plain language.</li>
</ul>
</div>
<div class="kp-cv-entry">
<div class="kp-cv-head"><h3><a href="{{ '/projects/4_sih_2026_scholarship_portal/' | relative_url }}">Scholarship Portal for Scheduled Tribes · Smart India Hackathon 2026</a></h3><span class="kp-cv-date">2026</span></div>
<p class="kp-cv-meta">React, Node.js, MongoDB, FastAPI · <a href="https://github.com/MohitCRM/SIH-2026">GitHub</a></p>
<ul>
<li>Team of 6 · application-to-disbursement portal for a Ministry of Tribal Affairs problem: student, officer and ministry views.</li>
</ul>
</div>
</section>

<section class="kp-cv-section">
<h2>Technical skills</h2>
<dl class="kp-cv-skills">
<dt>Languages</dt><dd>Python, Java, C, C++</dd>
<dt>Web</dt><dd>React, Node.js/Express, FastAPI, MongoDB</dd>
<dt>Data &amp; ML</dt><dd>scikit-learn, Pandas, NumPy</dd>
<dt>AI &amp; agents</dt><dd>LLM APIs, Ollama, Claude Code, Codex, Antigravity</dd>
</dl>
</section>

<section class="kp-cv-section">
<h2>Leadership &amp; activities</h2>
<ul>
<li><strong>Elected member, Student Affairs Council:</strong> mediate between students and admin; organize college fests like Infin8.</li>
<li><strong>Core member, Symphony (music club);</strong> bassist in a six-piece cover band (2nd place, BMSCL Battle of the Bands).</li>
</ul>
</section>
