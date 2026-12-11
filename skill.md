name: role-tailored-cv-builder
description: Use when the user provides a candidate's background/experience and a target job description or role goal and wants a tailored, structured CV or resume without fabricating experience or credentials.
---

# Role-Tailored CV Builder

## Core Rule: Strict Factual Grounding
- Use **only** facts, roles, tools, metrics, and experiences explicitly provided in the candidate's source material or confirmed by the user.
- **Never** invent employers, dates, degrees, certifications, or metrics.
- If a job description asks for a skill or tool the candidate has not shown in their background, do **not** claim they have it; highlight adjacent transferrable experience instead or note the gap briefly.

## Workflow
1. **Extract & Map:** Identify the top 4-6 core requirements/keywords from the target role and match them against verified items in the candidate's background.
2. **Draft Summary:** Write a concise 3-4 line professional summary tailored to the target role using plain, active language (avoid empty buzzwords like "synergy," "rockstar," or "passionate self-starter").
3. **Rewrite Experience Bullets:** Group or order roles by relevance to the target role. Lead each bullet with a strong action verb, state what was done and with what tool/method, and include concrete outcomes or scale **only** when present in the source material.
4. **Organize Skills & Education:** Group verified technical, domain, and operational skills cleanly so they are easy to scan. Keep education/credentials accurate to what was provided.

## Formatting & Tone
- Keep the tone clear, direct, and grounded.
- Use clean Markdown headings and concise bullet points (aim for 1-2 lines per bullet).
- Flag any missing details (such as dates, locations, or unclear numbers) with `[confirm: ...]` rather than guessing.
