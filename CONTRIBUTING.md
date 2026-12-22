<!-- Role: Explains how to propose, edit, validate, and review Tepeka code and practice content. -->

# Contributing to Tepeka

Tepeka welcomes improvements to the platform and to its two practice formats: Project TPs
and Exercise Sets. Start with an issue for substantial changes, then submit a pull request
with a focused description and any relevant screenshots or sample outputs.

## Choose a contribution

- **Project TP:** a realistic work handoff with one deliverable file, constraints, checks,
  hints, and (at Verified tier) a full reference solution.
- **Exercise Set:** a practical worksheet with ordered, focused questions. Each question
  has a stable id, objective, prompt, and answer/output contract when checkable. Answers
  may be checked in the browser, reviewed with a checklist, or revealed as reference
  answers. The website never executes a learner's query or code.
- **Platform code:** site, build scripts, validation, documentation tooling, or accessibility
  and security improvements.

Use the matching template in `templates/`. Keep metadata consistent with
`schemas/tp-frontmatter.schema.json` and the requirements in `docs/TECHNICAL_SPEC.md`.

## Content quality

- Write for a learner who has the listed prerequisites. Make the task practical and
  observable without prescribing the learner's project structure or implementation.
- Project TPs have exactly one declared deliverable file at launch. Exercise Sets may have
  multiple independent question outputs, each described by its question contract.
- Exercise Set prompts can be numbered and ordered. Project TPs must not become
  step-by-step recipes.
- Write hints as questions. Do not include starter solution code.
- Prefer synthetic datasets. Declare every data file's license, source, and author in the
  `datasets` front-matter list. Do not submit personal data or material you lack permission
  to redistribute.
- Use only reviewed data formats. Do not put executables, notebooks, scripts, or archives in
  learner data packs. Setup commands can be included as clearly labeled text; the platform
  never runs them.
- Add checks and sample fixtures where available. Explain self-review criteria for qualities
  an automated check cannot assess.
- Give reference answers only in the solution area, with a rationale where useful. Separate
  MIT-licensed code from CC BY-SA-licensed explanatory content.

## Pull requests and review

1. Fork the repository or create a branch and make a focused change.
2. Run the relevant validation and build commands from the repository README.
3. Fill out the pull request template, including the rights confirmation, affected practice
   format, check results, and dataset license changes.
4. Link any issue or request that the pull request closes.
5. Wait for required automated checks and an independent review. Do not approve your own
   pull request.

Draft items can begin with a valid README and front matter. Community and Verified
requirements are defined in sections 4.8 and 4.9 of the technical specification. Changes to
reference solution code require reviewer or maintainer approval before the isolated CI
execution job can run. Reviewers inspect the changed code first.

## Licensing and rights

By submitting a contribution, you confirm that you created it or have permission to submit
it under the project's stated license. Contributors retain copyright. Unless a file has a
clear alternate notice, platform code and reference solution code use MIT, while practice
text, non-code assets, check configuration, and written rationale use CC BY-SA 4.0. Dataset
files retain their individually declared license. Do not copy prompts, datasets, diagrams, or
answers from course material unless redistribution and relicensing are permitted.

## Be respectful

Participation is subject to `CODE_OF_CONDUCT.md`. Report security problems through
`SECURITY.md`, not a public issue.
