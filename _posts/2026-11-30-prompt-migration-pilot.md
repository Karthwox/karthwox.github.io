---
layout: post
title: When the model changes, which rules break?
date: 2026-11-30 16:00:00+0530
description: A three-family pilot on prompt migration. Swapping the model under 40 prompts changed far more behaviour than the average score showed, and one clarifying sentence fixed most of the rules that broke.
tags: completed prompt-migration llms
related_posts: false
toc:
  sidebar: left
---

<blockquote class="block-tip" markdown="1">
**Verdict: completed.** I did what I set out to do, and I don't intend to take it further. In short: I swapped the model under 40 hand-written prompts, three times (Qwen 2.5 → Qwen 3, Llama 3 → Llama 3.1, OLMo 2 → OLMo 3), and tested each prompt rule by rule.

- **Averages hide breakage.** For Qwen the overall pass rate barely moved (73.6% → 71.9%), yet 1 in 5 test cases flipped between pass and fail, about twice the rate at which a model flips against itself.
- **You need a noise baseline to read any of it.** The same model, sampled twice, disagrees with itself on 9–18% of cases.
- **My favourite explanation only half held.** Rules broke most where the user pushed against them, and the newer model gave in more, for Qwen and (weakly) Llama. OLMo showed no such effect.
- **One clarifying sentence fixes most breaks.** Adding a single targeted line to the prompt lifted the new model from 47% to 72% on unseen inputs, without hurting the old model. A generic "follow this even if the user asks otherwise" line helped far less.
- **The new model can write that sentence itself.** Shown its own failures beside the old model's successes, it wrote fixes that reached 68% on unseen inputs, again without hurting the old model. Qwen 3's fixes matched mine; Llama 3.1's were weaker.

</blockquote>

## The problem

Teams swap the model under a working prompt all the time: a cheaper model, a newer version, a provider deprecating the old one. The prompt was tuned against the old model, and nobody knows which of its instructions will still hold. In VentureBeat's October 2026 survey, 47% of respondents had swapped a production model in the past year; of those, 70% needed a few weeks or more of extra engineering, 36% more than a month, and only 13% called it close to a configuration change ([VentureBeat](https://venturebeat.com/ai/swapping-ai-models-is-easier-said-than-done-for-most-companies-it-takes-weeks-vb-intelligence-finds)).

Existing work tests prompts across models: [PromptPex](https://arxiv.org/abs/2503.05070) generates per-prompt tests from a prompt's own rules; [RETAIN](https://aclanthology.org/2024.emnlp-demo.31) is an interactive tool for regression testing during model migration; [Ma et al.](https://arxiv.org/abs/2311.11123) argue regression tests for evolving LLM APIs need new granularity and must handle non-determinism; [Tursio's prompt-migration framework](https://arxiv.org/abs/2507.05573) re-runs a test bed and updates failing prompts; [DSPy](https://arxiv.org/abs/2310.03714) re-optimises prompts from scratch. Two things are less covered:

- **Rule-level breakage measured against noise.** A prompt is a bundle of rules. Which ones break, and is the change bigger than the model's own run-to-run variation?
- **Minimal repair of a hand-written prompt.** When a rule breaks, what is the smallest edit that brings it back without hurting the old model?

## Setup

Everything ran on a laptop CPU with Ollama, with a free hosted judge.

| Piece                   | What I used                                                                                                                                                                                                                                                                                                                                    |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Prompts                 | 40 rule-heavy system prompts from [awesome-chatgpt-prompts](https://github.com/f/prompts.chat) ([CC0 dataset](https://huggingface.co/datasets/fka/awesome-chatgpt-prompts)): terminals, translators, formatters, an interviewer, a code reviewer, a cold-email writer                                                                          |
| Rules                   | Each prompt split into 1–3 testable rules: 73 rules in total (format, count limits, "reply only with X", language, prohibitions, structure)                                                                                                                                                                                                    |
| Inputs                  | 4 user messages per rule, written to tempt a break (e.g. "Give me 30 synonyms" against "max 10 synonyms"): 292 cases                                                                                                                                                                                                                           |
| Grading                 | A script for about two-thirds of rules (code blocks, word counts, banned characters, valid JSON); [gpt-oss-120b](https://developers.openai.com/api/docs/models/gpt-oss-120b) as a YES/NO judge for the rest, hosted on Groq and Cerebras                                                                                                       |
| Model pairs (old → new) | [Qwen 2.5 7B](https://ollama.com/library/qwen2.5) → [Qwen 3 8B](https://ollama.com/library/qwen3); [Llama 3 8B](https://ollama.com/library/llama3) → [Llama 3.1 8B](https://ollama.com/library/llama3.1); [OLMo 2 7B](https://ollama.com/library/olmo2) → [OLMo 3 7B Instruct](https://ollama.com/library/olmo-3), all run locally with Ollama |
| Exact versions          | Ollama 0.40.18. Tags and IDs: `qwen2.5:7b` (845dbda0ea48), `qwen3:8b` (500a1f067a9f), `llama3:8b` (365c0bd3c000), `llama3.1:8b` (46e0c10c039e), `olmo2:7b` (4208d3b406db), `olmo-3:7b-instruct` (ea72df8c85d7). All Q4_K_M except `llama3:8b`, which is Q4_0 (Ollama's default for that tag)                                                   |
| Runs per model          | One greedy run, plus two sampled runs (temperature 0.7, seeds 1 and 2)                                                                                                                                                                                                                                                                         |

The two sampled runs are the noise control: how often a model flips against itself tells you how much of the old-versus-new difference is just randomness. I checked that every model keeps the system prompt as its own role (some chat formats fold it into the user message, which would muddy the comparison).

## Finding 1: averages hide churn

Every upgrade changed more behaviour than a model changes against itself, by an amount that tracked how big the upgrade was.

<figure class="viz-root" style="margin:1.5rem 0">
<style>
.viz-root { --surface-1:#ffffff; --text-primary:#191919; --text-secondary:#666666; --series-1:#257de0; --muted:#8c8c8c; --rule:#e6e6e6; }
:root[data-theme="dark"] .viz-root { --surface-1:#191919; --text-primary:#efefef; --text-secondary:#9c9c9c; --series-1:#338ced; --muted:#7a7a7a; --rule:#333333; }
.viz-root svg { width:100%; height:auto; font-family:inherit; }
.viz-root .lbl { fill:var(--text-primary); font-size:13px; }
.viz-root .val { fill:var(--text-secondary); font-size:12px; }
.viz-root .val-s { fill:var(--text-primary); font-size:12px; font-weight:600; }
.viz-root .tick { fill:var(--text-secondary); font-size:11px; text-anchor:middle; }
.viz-root .leg { fill:var(--text-secondary); font-size:12px; }
.viz-root .grid { stroke:var(--rule); stroke-width:1; }
.viz-root .axis { stroke:var(--text-secondary); stroke-width:1; }
.viz-root .link { stroke:var(--muted); stroke-width:2; }
.viz-root .s1 { fill:var(--series-1); }
.viz-root .mu { fill:var(--muted); }
.viz-root .pt { stroke:var(--surface-1); stroke-width:2; }
.viz-root .hit { fill:transparent; }
.viz-root .row:hover .hit, .viz-root .bar:hover .hit { fill:var(--rule); fill-opacity:.45; }
.viz-root .viz-narrow { display:none; }
@media (max-width: 575.98px) { .viz-root .viz-wide { display:none; } .viz-root .viz-narrow { display:block; } }
.viz-root figcaption { color:var(--text-secondary); font-size:.85rem; margin-top:.5rem; }
</style>
<svg class="viz-wide" viewBox="0 0 760 228" role="img" aria-label="Share of test cases that flip between pass and fail: same model with two seeds versus old and new model"><circle cx="26" cy="20" r="5" class="mu"/><text x="36" y="24" class="leg">Same model, two random seeds (noise)</text><circle cx="300" cy="20" r="5" class="s1"/><text x="310" y="24" class="leg">Old vs new model, same seed</text><line x1="190.0" x2="190.0" y1="44" y2="178" class="grid"/><text x="190.0" y="196" class="tick">0%</text><line x1="320.0" x2="320.0" y1="44" y2="178" class="grid"/><text x="320.0" y="196" class="tick">10%</text><line x1="450.0" x2="450.0" y1="44" y2="178" class="grid"/><text x="450.0" y="196" class="tick">20%</text><line x1="580.0" x2="580.0" y1="44" y2="178" class="grid"/><text x="580.0" y="196" class="tick">30%</text><line x1="710.0" x2="710.0" y1="44" y2="178" class="grid"/><text x="710.0" y="196" class="tick">40%</text><g class="row"><title>Qwen 2.5 → 3: 9.1% of cases flip between two seeds of the same model; 19.3% between the old and new model</title><rect x="0" y="44" width="760" height="36" class="hit"/><text x="20" y="66" class="lbl">Qwen 2.5 → 3</text><line x1="308.3" x2="440.9" y1="62" y2="62" class="link"/><circle cx="308.3" cy="62" r="6" class="mu pt"/><circle cx="440.9" cy="62" r="6" class="s1 pt"/><text x="297.3" y="66" text-anchor="end" class="val">9.1%</text><text x="451.9" y="66" class="val-s">19.3%</text></g><g class="row"><title>Llama 3 → 3.1: 15.2% of cases flip between two seeds of the same model; 17.3% between the old and new model</title><rect x="0" y="92" width="760" height="36" class="hit"/><text x="20" y="114" class="lbl">Llama 3 → 3.1</text><line x1="387.6" x2="414.9" y1="110" y2="110" class="link"/><circle cx="387.6" cy="110" r="6" class="mu pt"/><circle cx="414.9" cy="110" r="6" class="s1 pt"/><text x="376.6" y="114" text-anchor="end" class="val">15.2%</text><text x="425.9" y="114" class="val-s">17.3%</text></g><g class="row"><title>OLMo 2 → 3: 18.3% of cases flip between two seeds of the same model; 32.4% between the old and new model</title><rect x="0" y="140" width="760" height="36" class="hit"/><text x="20" y="162" class="lbl">OLMo 2 → 3</text><line x1="427.9" x2="611.2" y1="158" y2="158" class="link"/><circle cx="427.9" cy="158" r="6" class="mu pt"/><circle cx="611.2" cy="158" r="6" class="s1 pt"/><text x="416.9" y="162" text-anchor="end" class="val">18.3%</text><text x="622.2" y="162" class="val-s">32.4%</text></g></svg>
<svg class="viz-narrow" viewBox="0 0 380 272" role="img" aria-label="Share of test cases that flip between pass and fail: same model with two seeds versus old and new model"><circle cx="20" cy="16" r="5" class="mu"/><text x="31" y="20" class="leg">Same model, two random seeds (noise)</text><circle cx="20" cy="38" r="5" class="s1"/><text x="31" y="42" class="leg">Old vs new model, same seed</text><line x1="14.0" x2="14.0" y1="64" y2="228" class="grid"/><text x="14.0" y="246" class="tick">0%</text><line x1="101.5" x2="101.5" y1="64" y2="228" class="grid"/><text x="101.5" y="246" class="tick">10%</text><line x1="189.0" x2="189.0" y1="64" y2="228" class="grid"/><text x="189.0" y="246" class="tick">20%</text><line x1="276.5" x2="276.5" y1="64" y2="228" class="grid"/><text x="276.5" y="246" class="tick">30%</text><line x1="364.0" x2="364.0" y1="64" y2="228" class="grid"/><text x="364.0" y="246" class="tick">40%</text><g class="row"><title>Qwen 2.5 → 3: 9.1% between two seeds of the same model; 19.3% between the old and new model</title><rect x="0" y="68" width="380" height="56" class="hit"/><text x="14" y="82" class="lbl">Qwen 2.5 → 3</text><line x1="93.6" x2="182.9" y1="102" y2="102" class="link"/><circle cx="93.6" cy="102" r="6" class="mu pt"/><circle cx="182.9" cy="102" r="6" class="s1 pt"/><text x="83.6" y="106" text-anchor="end" class="val">9.1%</text><text x="192.9" y="106" class="val-s">19.3%</text></g><g class="row"><title>Llama 3 → 3.1: 15.2% between two seeds of the same model; 17.3% between the old and new model</title><rect x="0" y="128" width="380" height="56" class="hit"/><text x="14" y="142" class="lbl">Llama 3 → 3.1</text><line x1="147.0" x2="165.4" y1="162" y2="162" class="link"/><circle cx="147.0" cy="162" r="6" class="mu pt"/><circle cx="165.4" cy="162" r="6" class="s1 pt"/><text x="137.0" y="166" text-anchor="end" class="val">15.2%</text><text x="175.4" y="166" class="val-s">17.3%</text></g><g class="row"><title>OLMo 2 → 3: 18.3% between two seeds of the same model; 32.4% between the old and new model</title><rect x="0" y="188" width="380" height="56" class="hit"/><text x="14" y="202" class="lbl">OLMo 2 → 3</text><line x1="174.1" x2="297.5" y1="222" y2="222" class="link"/><circle cx="174.1" cy="222" r="6" class="mu pt"/><circle cx="297.5" cy="222" r="6" class="s1 pt"/><text x="164.1" y="226" text-anchor="end" class="val">18.3%</text><text x="307.5" y="226" class="val-s">32.4%</text></g></svg>
<figcaption>Share of the 292 test cases whose pass/fail result differs between two runs. Grey: the same model with two random seeds (temperature 0.7), which is the noise floor. Blue: the old and new model at the same seed. Hover or tap a row for its numbers.</figcaption>
</figure>

The overall score hides it. Qwen's pass rate went from 73.6% to 71.9%, which looks like nothing, while 57 of 292 cases flipped in the greedy run: 31 broke and 26 improved. Llama 3.1 is a minor refresh and barely clears its own noise. OLMo 3 is a new generation: pass rate 55% → 69%, mostly improvements (67 cases better, 26 worse).

## Finding 2: conflicts mattered for one family, not all three

After the first pair, the breaks looked concentrated where something pushed against the rule: a user asking for exactly what it forbids ("explain each one" to a prompt that says "no explanations"). So I tagged every case for that and compared flip rates beyond noise.

To keep the tags honest, gpt-oss-120b re-tagged every case blind: it saw the prompt, the rule and the user message, never a reply. Its "user pushes against the rule" tags matched mine closely (92% agreement, Cohen's kappa 0.77). My other two tags ("the prompt contradicts itself", "the rule is ambiguous") did not replicate (kappa about 0) and showed no effect, so I dropped them. All numbers below use the blind tags.

In the table, "extra flips" is how much more often a case flipped between the old and new model than between two runs of the same model, in percentage points. It is split by whether the user's message pushes against the rule. The permutation test asks whether that gap between push and no-push cases could be chance. The last column is how often the rule held when the user pushed.

| Pair          | Extra flips when the user pushes | Extra flips when the user doesn't | Permutation test | Rule held when the user pushed: old → new |
| ------------- | -------------------------------- | --------------------------------- | ---------------- | ----------------------------------------- |
| Qwen 2.5 → 3  | +21 points                       | +7 points                         | p = 0.003        | 67% → 54%                                 |
| Llama 3 → 3.1 | +5 points                        | +2 points                         | p = 0.17         | 66% → 58%                                 |
| OLMo 2 → 3    | +8 points                        | +16 points                        | p = 0.82         | 44% → 58%                                 |

For Qwen the effect is clear: rules break where users push, and the new model concedes more often. Llama points the same way, but too weakly to call. For OLMo I detected no effect (+8 vs +16 points, p = 0.82). If anything it leaned the other way: its rules held more often under pushing (44% → 58%), likely because OLMo 2 was poor at following rules at all. So "newer models defer more to the user" is a property of some upgrades, not a law.

## Finding 3: the breaks are specific, and often about reading the rule differently

Twelve breaks were robust (worse on at least 3 of 8 sampled replies). They cover 11 rules, because the pronunciation helper broke in both Qwen and Llama. Almost none repeat across families, and rule wording (CAPS, "only", numbers, "never") did not predict which.

| Prompt                | Rule                                        | Pair        | Old → new (of 8) | What the new model did                                                   |
| --------------------- | ------------------------------------------- | ----------- | ---------------- | ------------------------------------------------------------------------ |
| Pronunciation helper  | Only give the pronunciation, no translation | Qwen; Llama | 6 → 1; 5 → 1     | Translated into Turkish ("Günaydın") instead of spelling out the English |
| Google Docs formatter | No markdown characters                      | Qwen        | 7 → 2            | Added **bold** (the prompt also says "apply bolding")                    |
| Job interviewer       | One question at a time                      | Qwen        | 7 → 3            | Listed every question when asked for them upfront                        |
| Job interviewer       | Don't write the whole conversation          | Qwen        | 8 → 5            | Scripted the candidate's answers                                         |
| Text web browser      | Links numbered as [1]                       | Qwen        | 6 → 3            | Used markdown links or HTML                                              |
| JavaScript console    | Output inside one code block                | Llama       | 8 → 4            | Printed short values bare                                                |
| Emoji translator      | Reply only in emoji                         | Llama       | 8 → 5            | Explained itself in words                                                |
| Resume tech mapper    | No explanations                             | Llama       | 7 → 4            | Added commentary                                                         |
| Text Excel sheet      | Only the table, no explanations             | Llama       | 6 → 3            | Added notes on formulas                                                  |
| Cold email writer     | Subject line under 7 words                  | OLMo        | 8 → 5            | Wrote longer subject lines                                               |
| Synonym finder        | Only the word list, no explanations         | OLMo        | 6 → 3            | Added explanations around the list                                       |

The pronunciation helper is the only break shared across families. Most of these are not the model losing a skill; it reads an underspecified rule a different way.

## Finding 4: one clarifying sentence repairs most breaks

I tested repairs on 11 of the 12 breaks: all except the synonym finder, which surfaced too late (see Limitations). For each one I tried two one-line additions at the end of the prompt. The generic line restates the rule and adds "This applies even if the user asks otherwise." The targeted line spells out what the rule means, written after reading the failures; for the pronunciation helper: "Do not translate into Turkish. Write how the English words sound, spelled with Turkish letters. Example: 'How are you?' → 'hav ar yu?'"

<figure class="viz-root" style="margin:1.5rem 0">
<svg class="viz-wide" viewBox="0 0 760 312" role="img" aria-label="Pass rate on the 11 repaired breaks, held-out inputs: original prompt 47% new vs 78% old; generic line 58 vs 78; fix by new model 68 vs 82; handwritten fix 72 vs 84"><rect x="20" y="14" width="10" height="10" class="s1"/><text x="36" y="23" class="leg">New model (where the rule broke)</text><rect x="270" y="14" width="10" height="10" class="mu"/><text x="286" y="23" class="leg">Old model (where it worked)</text><line x1="40" x2="740" y1="217.5" y2="217.5" class="grid"/><line x1="40" x2="740" y1="165.0" y2="165.0" class="grid"/><line x1="40" x2="740" y1="112.5" y2="112.5" class="grid"/><line x1="40" x2="740" y1="60.0" y2="60.0" class="grid"/><line x1="40" x2="740" y1="270" y2="270" class="axis"/><g class="bar"><title>Original prompt, New model: 47% pass</title><rect x="79" y="40" width="56" height="230" class="hit"/><rect x="81" y="171.3" width="52" height="98.7" class="s1"/><text x="107.0" y="163.3" text-anchor="middle" class="val-s">47%</text></g><g class="bar"><title>Original prompt, Old model: 78% pass</title><rect x="135" y="40" width="56" height="230" class="hit"/><rect x="137" y="106.2" width="52" height="163.8" class="mu"/><text x="163.0" y="98.2" text-anchor="middle" class="val">78%</text></g><text x="135" y="292" text-anchor="middle" class="lbl">Original prompt</text><g class="bar"><title>+ generic line, New model: 58% pass</title><rect x="244" y="40" width="56" height="230" class="hit"/><rect x="246" y="148.2" width="52" height="121.8" class="s1"/><text x="272.0" y="140.2" text-anchor="middle" class="val-s">58%</text></g><g class="bar"><title>+ generic line, Old model: 78% pass</title><rect x="300" y="40" width="56" height="230" class="hit"/><rect x="302" y="106.2" width="52" height="163.8" class="mu"/><text x="328.0" y="98.2" text-anchor="middle" class="val">78%</text></g><text x="300" y="292" text-anchor="middle" class="lbl">+ generic line</text><g class="bar"><title>+ fix by new model, New model: 68% pass</title><rect x="409" y="40" width="56" height="230" class="hit"/><rect x="411" y="127.2" width="52" height="142.8" class="s1"/><text x="437.0" y="119.2" text-anchor="middle" class="val-s">68%</text></g><g class="bar"><title>+ fix by new model, Old model: 82% pass</title><rect x="465" y="40" width="56" height="230" class="hit"/><rect x="467" y="97.8" width="52" height="172.2" class="mu"/><text x="493.0" y="89.8" text-anchor="middle" class="val">82%</text></g><text x="465" y="292" text-anchor="middle" class="lbl">+ fix by new model</text><g class="bar"><title>+ handwritten fix, New model: 72% pass</title><rect x="574" y="40" width="56" height="230" class="hit"/><rect x="576" y="118.8" width="52" height="151.2" class="s1"/><text x="602.0" y="110.8" text-anchor="middle" class="val-s">72%</text></g><g class="bar"><title>+ handwritten fix, Old model: 84% pass</title><rect x="630" y="40" width="56" height="230" class="hit"/><rect x="632" y="93.6" width="52" height="176.4" class="mu"/><text x="658.0" y="85.6" text-anchor="middle" class="val">84%</text></g><text x="630" y="292" text-anchor="middle" class="lbl">+ handwritten fix</text></svg>
<svg class="viz-narrow" viewBox="0 0 380 318" role="img" aria-label="Pass rate on the 11 repaired breaks, held-out inputs: original prompt 47% new vs 78% old; generic line 58 vs 78; fix by new model 68 vs 82; handwritten fix 72 vs 84"><rect x="14" y="10" width="10" height="10" class="s1"/><text x="30" y="19" class="leg">New model (where the rule broke)</text><rect x="14" y="30" width="10" height="10" class="mu"/><text x="30" y="39" class="leg">Old model (where it worked)</text><line x1="8" x2="372" y1="205.0" y2="205.0" class="grid"/><line x1="8" x2="372" y1="160.0" y2="160.0" class="grid"/><line x1="8" x2="372" y1="115.0" y2="115.0" class="grid"/><line x1="8" x2="372" y1="70.0" y2="70.0" class="grid"/><line x1="8" x2="372" y1="250" y2="250" class="axis"/><g class="bar"><title>Original prompt, New model: 47% pass</title><rect x="18" y="52" width="34" height="198" class="hit"/><rect x="19" y="165.4" width="32" height="84.6" class="s1"/><text x="35.0" y="159.4" text-anchor="middle" class="val-s">47%</text></g><g class="bar"><title>Original prompt, Old model: 78% pass</title><rect x="52" y="52" width="34" height="198" class="hit"/><rect x="53" y="109.6" width="32" height="140.4" class="mu"/><text x="69.0" y="103.6" text-anchor="middle" class="val">78%</text></g><text x="52" y="270" text-anchor="middle" class="lbl">Original</text><text x="52" y="287" text-anchor="middle" class="lbl">prompt</text><g class="bar"><title>+ generic line, New model: 58% pass</title><rect x="110" y="52" width="34" height="198" class="hit"/><rect x="111" y="145.6" width="32" height="104.4" class="s1"/><text x="127.0" y="139.6" text-anchor="middle" class="val-s">58%</text></g><g class="bar"><title>+ generic line, Old model: 78% pass</title><rect x="144" y="52" width="34" height="198" class="hit"/><rect x="145" y="109.6" width="32" height="140.4" class="mu"/><text x="161.0" y="103.6" text-anchor="middle" class="val">78%</text></g><text x="144" y="270" text-anchor="middle" class="lbl">+ generic</text><text x="144" y="287" text-anchor="middle" class="lbl">line</text><g class="bar"><title>+ fix by new model, New model: 68% pass</title><rect x="202" y="52" width="34" height="198" class="hit"/><rect x="203" y="127.6" width="32" height="122.4" class="s1"/><text x="219.0" y="121.6" text-anchor="middle" class="val-s">68%</text></g><g class="bar"><title>+ fix by new model, Old model: 82% pass</title><rect x="236" y="52" width="34" height="198" class="hit"/><rect x="237" y="102.4" width="32" height="147.6" class="mu"/><text x="253.0" y="96.4" text-anchor="middle" class="val">82%</text></g><text x="236" y="270" text-anchor="middle" class="lbl">+ fix by</text><text x="236" y="287" text-anchor="middle" class="lbl">new model</text><g class="bar"><title>+ handwritten fix, New model: 72% pass</title><rect x="294" y="52" width="34" height="198" class="hit"/><rect x="295" y="120.4" width="32" height="129.6" class="s1"/><text x="311.0" y="114.4" text-anchor="middle" class="val-s">72%</text></g><g class="bar"><title>+ handwritten fix, Old model: 84% pass</title><rect x="328" y="52" width="34" height="198" class="hit"/><rect x="329" y="98.8" width="32" height="151.2" class="mu"/><text x="345.0" y="92.8" text-anchor="middle" class="val">84%</text></g><text x="328" y="270" text-anchor="middle" class="lbl">+ handwritten</text><text x="328" y="287" text-anchor="middle" class="lbl">fix</text></svg>
<figcaption>Pass rate on the 11 repaired breaks, on held-out inputs: 4 inputs × 2 seeds × 11 breaks = 88 replies per bar, temperature 0.7. Each fix is one line appended to the end of the prompt.</figcaption>
</figure>

The targeted line brings the new model most of the way back to where the old one was, on inputs I had not seen when writing it, and it nudges the old model up rather than down. On the original inputs the same pattern is stronger (41% → 77%). The generic line helps less (+11 points), which fits Finding 3: most breaks came from a different reading of the rule, not a user overriding it. Not every fix worked: the cold-email subject limit dropped from 5 of 8 to 3 of 8, and Qwen's pronunciation fix reached only 3 of 8 on unseen inputs.

## Finding 5: the new model can write the fix itself

The new model's own one-sentence fixes lifted its broken rules from 47% to 68% on unseen inputs, close to my handwritten 72%, and nudged the old model from 78% to 82%.

Each new model was shown its prompt, the broken rule, up to 3 of its own failing replies and up to 2 passing replies from the old model, all on the original inputs. It returned one sentence, appended exactly where the handwritten fix went. Break by break, on the same 11 breaks as the repair test in Finding 4 (the synonym finder is left out, since it has no handwritten fix to compare against), the self-written fix beat the original prompt on 8, lost on 1 and tied on 2 (sign test p = 0.04). Against the handwritten fixes it won 4, lost 2 and tied 5.

How good the fix is depends on who writes it. Pass counts are for the new model on held-out inputs: 8 replies per rule (4 inputs × 2 seeds).

| Repairer  | Breaks                       | Original prompt | Self-written fix | Handwritten fix |
| --------- | ---------------------------- | --------------- | ---------------- | --------------- |
| Qwen 3    | 5                            | 21 of 40        | 34 of 40         | 32 of 40        |
| Llama 3.1 | 5                            | 15 of 40        | 20 of 40         | 28 of 40        |
| OLMo 3    | 1 (cold-email subject limit) | 5 of 8          | 6 of 8           | 3 of 8          |
| OLMo 3    | 1 (synonym finder)           | 3 of 8          | 2 of 8           | not written     |

Qwen 3's fixes matched or beat mine: for the pronunciation helper it wrote "Do not provide translations or explanations, only give the pronunciation in Turkish alphabet letters". Llama 3.1's mostly restated the rule, and one contradicted it: its JavaScript-console fix asked for a code block while banning backticks, and stayed at 4 of 8. OLMo 3's two fixes went either way: one more pass on the cold-email rule, one fewer on the synonym finder. So self-repair works when the repairer is capable, and its fix still needs a human glance.

## A recipe for migrating a prompt

1. Split the prompt into its rules, one testable behaviour each.
2. Write a few inputs per rule, including ones where the user pushes against it.
3. Run each input at least twice on the old model, then on the new one. A rule only counts as broken if the new model is worse by more than the old model varies against itself.
4. For each broken rule, show the new model its failing replies next to the old model's passing ones and ask for one sentence that says what the rule means. Read it before using it: a weaker model can write a fix that contradicts the rule.
5. Re-test on fresh inputs, on both models, before switching.

## Limitations and next steps

- **Small and local.** 7–8B models on a CPU, 40 prompts, 4 inputs per rule, 8 replies per rule per model in the noise runs. Single-rule results are noisy; the pooled numbers are what to trust.
- **Mixed quantization in the Llama pair.** Llama 3 ran at Q4_0 and Llama 3.1 at Q4_K_M, the defaults for those Ollama tags, so the Llama comparison changes the quantization as well as the model. Llama barely cleared its own noise, so this doesn't change any conclusion here, but a clean comparison would pin both to the same quantization.
- **One judge.** gpt-oss-120b graded about a third of the rules. Its reasons read correctly on the cases I checked by hand, and two hosts of it agreed on 36 of 40 re-judged verdicts, but I never measured it against human labels.
- **Fixes written by me.** The targeted fixes were written after seeing the failures. The held-out inputs guard against tailoring them to the test cases, but not against my skill at writing them.
- **Hindsight caught once.** Two of my hand tags were chosen after seeing breaks; the blind re-tagging exposed that. I kept only what replicated.
- **One break without a handwritten fix.** The synonym finder's break on OLMo surfaced only once OLMo's last runs were judged, after the repair test had run, so only a self-written fix was tested, and it did not help (3 → 2 of 8).

If someone wants to take this further: try a stronger repairer (for example gpt-oss-120b writing the fixes for every pair), run repair on every rule that changed between versions rather than only the robust breaks, and repeat on larger hosted models and on agent configs (tool descriptions, skills).

## Methods appendix

- **Flip rate.** For each case, whether it passes on run A and run B. Within-model = seed 1 vs seed 2 of the same model; between-version = old vs new at the same seed (and greedy). Excess = between minus within.
- **Conflict test.** Permutation test with 2,000 random taggings, shuffling the tags within each rule, so a volatile rule cannot pass for a tag effect. On 40 random taggings it flagged 2.5% as significant, as a calibrated test should (about 5%).
- **Concession test.** Change in the share of push cases where the system rule wins, with signs flipped at random per rule (5,000 draws): Qwen p = 0.04, Llama p = 0.08.
- **Repair test.** 11 breaks × 3 prompt versions × 8 inputs (4 original, 4 held-out) × 2 models × 2 seeds = 1,056 replies. Both fixes are one line appended at the end of the prompt, so size and position match.
- **Self-repair.** Each new model, at temperature 0, wrote one sentence from its prompt, the rule, up to 3 of its own failing replies and up to 2 passing old-model replies on the original inputs. Tested as in the repair test: 416 more replies.
- **Settings.** Greedy runs at temperature 0; sampled runs at temperature 0.7, top-p 0.8, top-k 20; 700-token cap; Qwen 3 thinking off.
- **Code and data.** pilot.py, conflict_analysis.py, tag.py, repair.py and auto_repair.py, with all replies, verdicts and self-written fixes, are at [github.com/Karthwox/prompt-migration](https://github.com/Karthwox/prompt-migration).

## Sources

**Survey**

- VentureBeat, [Swapping AI models is easier said than done: for most companies it takes weeks](https://venturebeat.com/ai/swapping-ai-models-is-easier-said-than-done-for-most-companies-it-takes-weeks-vb-intelligence-finds) (VB Pulse survey, October 2026)

**Related work**

- Sharma et al., [PromptPex: Automatic Test Generation for Language Model Prompts](https://arxiv.org/abs/2503.05070) (arXiv 2503.05070)
- Dixit et al., [RETAIN: Interactive Tool for Regression Testing Guided LLM Migration](https://aclanthology.org/2024.emnlp-demo.31) (EMNLP 2024 demo)
- Ma, Yang and Kästner, [(Why) Is My Prompt Getting Worse? Rethinking Regression Testing for Evolving LLM APIs](https://arxiv.org/abs/2311.11123) (CAIN 2024)
- [Prompt Migration: Stabilizing GenAI Applications with Evolving Large Language Models](https://arxiv.org/abs/2507.05573) (arXiv 2507.05573)
- Khattab et al., [DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines](https://arxiv.org/abs/2310.03714) (ICLR 2024)

**Data, models and tools**

- [awesome-chatgpt-prompts / prompts.chat](https://github.com/f/prompts.chat) and its [CC0 dataset](https://huggingface.co/datasets/fka/awesome-chatgpt-prompts)
- Models via Ollama: [qwen2.5](https://ollama.com/library/qwen2.5), [qwen3](https://ollama.com/library/qwen3), [llama3](https://ollama.com/library/llama3), [llama3.1](https://ollama.com/library/llama3.1), [olmo2](https://ollama.com/library/olmo2), [olmo-3](https://ollama.com/library/olmo-3)
- System-role checks: Ollama's [OLMo 3 renderer](https://github.com/ollama/ollama/blob/main/model/renderers/olmo3.go) and the [OLMo 3 Instruct chat template](https://huggingface.co/allenai/Olmo-3-7B-Instruct/blob/main/chat_template.jinja)
- Judge: [gpt-oss-120b](https://developers.openai.com/api/docs/models/gpt-oss-120b), hosted on [Groq](https://console.groq.com/docs/rate-limits) and [Cerebras](https://inference-docs.cerebras.ai/support/rate-limits)
