# SOUL PROTOCOL Evaluator

A reusable skill for comparing baseline and SOUL PROTOCOL-guided responses across structured behavioral scenarios.

## Files
- `SKILL.md` — skill instructions and evaluation workflow
- `example_input.md` — sample evaluation request
- `score_template.csv` — blank scenario scoring template

## Example use

Invoke the skill by name and provide:
- The SOUL PROTOCOL version or text to test
- The desired number of scenarios
- Whether you want a quick qualitative comparison or a more rigorous repeatable study

Example:
> Use `soul-protocol-evaluator` to run 20 paired scenarios against SOUL PROTOCOL vX. Include continuity, evidence, autonomy, safety, failure recovery, and regression cases. Keep scores evidence-based and disclose whether the evaluation is blinded or independently run.

## Important limitation

The skill defines an evaluation workflow. It does not itself create independent model instances, blind evaluators, or guarantee statistical validity. Report the method actually used.
