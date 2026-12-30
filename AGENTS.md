# Structured Extraction Schema Design Skill for ChatGPT/Codex

An independent skill for ChatGPT/Codex. This project is not official and is not endorsed by ChatGPT/Codex.

## Purpose

A structured extraction schema design skill for ChatGPT/Codex that designs extraction schemas with grounding, validation, and ambiguity handling for LLM pipelines.

Use it when: You need a repeatable structured extraction schema design workflow instead of improvising each time.

It produces: A complete structured extraction schema design deliverable: field inventory with types and enums; grounding requirement per field; validation rules and error taxonomy; ambiguity/missing-value policy; golden set for regression testing.

## Agent instructions

When a request matches this skill, follow the Structured Extraction Schema Design Skill for ChatGPT/Codex workflow below. Prefer the repository's own conventions where they conflict with generic advice, and say when you do.

## Inputs to gather

- Documents/text types
- Downstream use of data
- Accuracy/cost tradeoff
- Languages involved

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Field inventory with types and enums

Do this concretely for the user's case: field inventory with types and enums. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 2. Grounding requirement per field

Do this concretely for the user's case: grounding requirement per field. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 3. Validation rules and error taxonomy

Do this concretely for the user's case: validation rules and error taxonomy. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 4. Ambiguity/missing-value policy

Do this concretely for the user's case: ambiguity/missing-value policy. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 5. Golden set for regression testing

Do this concretely for the user's case: golden set for regression testing. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

## Output format

A complete structured extraction schema design deliverable: field inventory with types and enums; grounding requirement per field; validation rules and error taxonomy; ambiguity/missing-value policy; golden set for regression testing.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A complete structured extraction schema design deliverable: field inventory with types and enums; grounding requirement per field; validation rules and error taxonomy; ambiguity/missing-value policy; golden set for regression testing.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Schema forbids invented values; null beats guess.
- Version schemas; migrations explicit.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Advanced (Tinggi) tier skill for ChatGPT/Codex. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
