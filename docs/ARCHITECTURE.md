# Architecture

This is a public summary of the current Wayfinder architectural baseline, including responsibilities whose implementation remains incomplete. It is not the private specification or an implementation contract.

## Reciprocal legibility

The participant and organization each need to become intelligible to the other. Wayfinder treats readiness as reciprocal: an unsuitable environment, inaccessible instruction or missing resource can obstruct participation even when the participant is capable.

| Faculty | Inputs and purpose | Intended outcome |
| --- | --- | --- |
| Touchpoint | Participant intentions, experience, accessibility and communication preferences | A consent-governed, correctable understanding of the person and organization |
| Compass | Current situation, goals, constraints, resources and existing capabilities | Meaningful choices, orientation and recognition of potential; no automatic obligation |
| Lantern | Participant-selected direction and authorized procedural knowledge | Accessible instruction, distinction between mandatory and optional steps, confidence and transferable judgment |
| Monocle | Observed outcomes, sources, evaluation criteria and operating context | Evidence-based evaluation of both assistance and environment, contextual benchmarking and correction |
| Reception | Authorized continuity records and changed circumstances | A clear account of completed, pending and blocked work, and the choice to resume, defer or stop |
| Amoury | Authorized organizational terminology, procedures, relationships and resources | Relevant, contextual understanding that equips both faculties and people, with provenance and correction |

## Selective composition

Each faculty has an independent purpose. A participant may choose one, several, or none. In a coordinated workflow, handoffs convey only the context permitted for their purpose. Shared governance governs authorization, correction and withdrawal, and does not depend on audible or visible narration.

A possible customer implementation sequence illustrates the intended composition:

1. Touchpoint establishes the client's needs and communication preferences.
2. Compass evaluates the client's and organization's readiness, including transferable capabilities and resource constraints.
3. Amoury supplies authorized, current organizational knowledge to the appropriate faculty.
4. Lantern provides contextual instruction, adapting depth and pace while preserving required steps.
5. Monocle evaluates demonstrated competence and barriers in the environment, rather than treating completion as mastery.
6. Reception preserves authorized continuity and offers a meaningful choice upon return.

This is an illustrative design scenario, not a verified end-to-end live deployment.

## Architecture-wide requirements

- **Standalone and composable:** avoid dependencies on the entire HEXSEED ecosystem.
- **Deterministic baseline:** useful reference behavior should not depend on external AI services.
- **Expressive equivalence:** different presentations must preserve functional meaning.
- **Elective depth:** participants choose the depth of engagement and explanation; governance stays operative.
- **Interpretive continuity:** recover established understanding, distinguish source evidence from interpretation, and make correction consequential.
- **Sustainable enablement:** recognize and cultivate human capacity without converting recognition into a duty.

See [governance](GOVERNANCE.md) and [status](STATUS.md) for boundaries and evidence.
