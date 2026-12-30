# Structured Extraction Schema Design Skill for ChatGPT/Codex

![MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

![Animated demo](demo.gif)


A structured extraction schema design skill for ChatGPT/Codex that designs extraction schemas with grounding, validation, and ambiguity handling for LLM pipelines.

This structured extraction schema design is for creators and builders who use ChatGPT/Codex and need a repeatable workflow instead of a one-off prompt. It solves this problem: You need a repeatable structured extraction schema design workflow instead of improvising each time.

**Platform:** for ChatGPT/Codex  
**Tier:** Advanced (Tinggi)

> Independent project for ChatGPT/Codex. Not official and not endorsed by ChatGPT/Codex.

## What it produces

A complete structured extraction schema design deliverable: field inventory with types and enums; grounding requirement per field; validation rules and error taxonomy; ambiguity/missing-value policy; golden set for regression testing.

## Install

To install this structured extraction schema design: place `AGENTS.md` in your project root for Codex-style agents, or paste it as custom instructions for ChatGPT, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (documents/text types; downstream use of data; accuracy/cost tradeoff; languages involved), then ask it to run the structured extraction schema design workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Invoice extraction schema.

Output (shortened):

> Fields, validation, golden set.

See `examples.md` for three worked examples.

## Guardrails

- Schema forbids invented values; null beats guess.
- Version schemas; migrations explicit.

## FAQ

**Is this structured extraction schema design official?** No. It is an independent, MIT-licensed skill for ChatGPT/Codex, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Sprite Atlas Packing Spec Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-sprite-atlas-packing-spec)
- [Video Motion Reference Breakdown Skill for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-video-motion-reference-breakdown)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
