# Prompts used to generate the 10 EGF games (record/proof)

> Roman Urdu note: In prompts ke andar **koi user change** nahi hai. Bas inko ChatGPT 5.2 Extended Thinking me copy/paste karke run karna hota hai.

---

## Prompt 1 — Home Prevention
**Suggested filename:** `malaria_prevention_home_fr.egf`

```text
Read this specification carefully: https://www.egf-format.org/specifications/1.1/
Create an EGF 1.1 game in French about "Prévention du paludisme à la maison".
Audience: general public in Francophone regions.
Requirements:
- Provide a complete valid EGF 1.1 file.
- Include: title, short intro, instructions, 8–12 steps (nodes/scenes), choices, feedback, and scoring.
- Include at least 2 branching paths and at least 1 “bad choice” with corrective feedback.
- End with a recap screen summarizing best practices.
- Use realistic scenarios: cleaning surroundings, covering water containers, window screens, evening habits.
- Output ONLY the .egf file content (no explanation, no markdown).
Suggested filename: malaria_prevention_home_fr.egf
```

## Prompt 2 — Bed Net Usage
**Suggested filename:** `mosquito_net_usage_fr.egf`

```text
Read this specification carefully: https://www.egf-format.org/specifications/1.1/
Create an EGF 1.1 game in French about "Bien utiliser une moustiquaire imprégnée".
Requirements:
- Valid EGF 1.1 structure only.
- 7–10 steps with choices.
- Include scoring: reward correct installation, nightly use, safe washing/drying, repair holes.
- Include at least 2 common mistakes and show corrective guidance.
- Add a short quiz near the end (3 questions) with immediate feedback.
- Output ONLY the .egf file content.
Suggested filename: mosquito_net_usage_fr.egf
```

## Prompt 3 — Stagnant Water Cleanup
**Suggested filename:** `eliminate_stagnant_water_fr.egf`

```text
Read this specification carefully: https://www.egf-format.org/specifications/1.1/
Create an EGF 1.1 game in French about "Éliminer les eaux stagnantes pour réduire les moustiques".
Requirements:
- 8–12 steps, branching choices.
- Scenarios: yard inspection, gutters, tires, buckets, plant trays, water storage.
- Score + feedback: identify breeding sites, pick correct actions, set weekly routine.
- Include one timed/urgent situation (e.g., after rain) and user must choose priorities.
- Output ONLY the .egf file content.
Suggested filename: eliminate_stagnant_water_fr.egf
```

## Prompt 4 — Symptoms & Quick Action
**Suggested filename:** `malaria_symptoms_action_fr.egf`

```text
Read this specification carefully: https://www.egf-format.org/specifications/1.1/
Create an EGF 1.1 game in French about "Reconnaître les symptômes du paludisme et agir rapidement".
Requirements:
- 8–10 steps with choices.
- Teach warning signs: fever, chills, headache, vomiting, fatigue; emphasize urgent testing/clinic.
- Include wrong choices (self-medicating, delaying) with strong corrective feedback.
- Add a decision tree: mild vs severe symptoms, child vs adult.
- Include a final recap + score interpretation (e.g., 0–5 risky, 6–10 good).
- Output ONLY the .egf file content.
Suggested filename: malaria_symptoms_action_fr.egf
```

## Prompt 5 — Pregnancy & Children Protection
**Suggested filename:** `pregnancy_children_protection_fr.egf`

```text
Read this specification carefully: https://www.egf-format.org/specifications/1.1/
Create an EGF 1.1 game in French about "Protection des femmes enceintes et des enfants contre le paludisme".
Requirements:
- 9–12 steps, branching.
- Cover: prenatal visits, preventive treatment advice (general, non-prescriptive), net use, prompt care-seeking.
- Include “myth vs fact” mini-section with 4 statements.
- Scoring and gentle tone, but clear safety warnings.
- Output ONLY the .egf file content.
Suggested filename: pregnancy_children_protection_fr.egf
```

## Prompt 6 — Travel to Risk Area
**Suggested filename:** `travel_malaria_prevention_fr.egf`

```text
Read this specification carefully: https://www.egf-format.org/specifications/1.1/
Create an EGF 1.1 game in French about "Voyager en zone à risque: prévention du paludisme".
Requirements:
- 8–11 steps with choices.
- Before/during/after travel: packing repellents, nets, clothing, clinic advice, testing after return.
- Include at least 2 branching paths (prepared traveler vs unprepared).
- Add a checklist-style recap at the end.
- Output ONLY the .egf file content.
Suggested filename: travel_malaria_prevention_fr.egf
```

## Prompt 7 — Myths vs Facts
**Suggested filename:** `malaria_myths_facts_fr.egf`

```text
Read this specification carefully: https://www.egf-format.org/specifications/1.1/
Create an EGF 1.1 quiz-style game in French: "Mythes et réalités sur le paludisme".
Requirements:
- 10–12 short steps (mostly questions).
- Each question has 2–3 choices; provide immediate feedback and brief explanation.
- Track score and show final “knowledge level” message based on score.
- Ensure at least 8 myths/facts items.
- Output ONLY the .egf file content.
Suggested filename: malaria_myths_facts_fr.egf
```

## Prompt 8 — Repellents & Clothing
**Suggested filename:** `repellents_clothing_fr.egf`

```text
Read this specification carefully: https://www.egf-format.org/specifications/1.1/
Create an EGF 1.1 game in French about "Répulsifs, vêtements et comportements: se protéger des piqûres".
Requirements:
- 8–10 steps with choices.
- Scenarios: evening outdoor time, selecting long sleeves, using repellent correctly, avoiding peak mosquito hours.
- Include 2 common misuses (wrong timing, skipping reapplication) with corrective feedback.
- Scoring + final recap.
- Output ONLY the .egf file content.
Suggested filename: repellents_clothing_fr.egf
```

## Prompt 9 — Treatment Mistakes to Avoid
**Suggested filename:** `treatment_mistakes_fr.egf`

```text
Read this specification carefully: https://www.egf-format.org/specifications/1.1/
Create an EGF 1.1 game in French about "Traitement du paludisme: erreurs à éviter".
Requirements:
- 8–11 steps, branching.
- Focus on safe, general guidance: confirm diagnosis, follow healthcare advice, complete course, avoid sharing meds.
- Include “danger choices” (stopping early, random antibiotics) with firm safety feedback.
- End with “when to seek urgent care” reminders.
- Output ONLY the .egf file content.
Suggested filename: treatment_mistakes_fr.egf
```

## Prompt 10 — Community Awareness Plan
**Suggested filename:** `community_campaign_fr.egf`

```text
Read this specification carefully: https://www.egf-format.org/specifications/1.1/
Create an EGF 1.1 game in French about "Sensibilisation communautaire: plan d’action contre le paludisme".
Requirements:
- 9–12 steps with choices.
- Player acts as a community volunteer planning actions: clean-up day, net distribution education, school talk, rumor control.
- Include resource constraints (limited time/budget) and decisions affect score.
- Final output: action plan recap + score feedback.
- Output ONLY the .egf file content.
Suggested filename: community_campaign_fr.egf
```
