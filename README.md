# Agent skills

Reusable skills for ChatGPT and Codex. Each folder under [skills](skills/) contains an independent skill with its own instructions and supporting files.

## Available skills

| Skill | Purpose |
| --- | --- |
| [Engineering Career Advisor](skills/build-engineering-career/SKILL.md) | Research opportunities, compare jobs and contracts, tailor application materials and prepare for interviews. |

## Using a skill

Open its SKILL.md and keep the entire directory together so relative references resolve. Provide the current task and candidate information at runtime.

Example request for Engineering Career Advisor

> Compare these two roles against my CV. Identify which requirements I can substantiate, what to clarify and how to rewrite the opening.

## Maintaining the collection

1. Place each skill in its own folder under `skills/<skill-name>/`. Match the folder name to the name in SKILL.md.
2. Keep private profiles, credentials, personal documents and live application data outside this collection.
3. Validate the skill and try it with an unrelated example. Update the index above.
4. Review the diff before publishing. Changes here and changes to installed copies are managed separately.
