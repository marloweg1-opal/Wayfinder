# Professional case study: Wayfinder

**Marlowe Fitzgerald Gilmore Jr. (Junior) · Architectural direction and AI-assisted implementation**

## The opportunity

An organization adopting unfamiliar technology may invest heavily in instruction while overlooking whether its own processes, expectations and tools are intelligible to the people expected to use them. Training completion alone does not establish that somebody can confidently navigate an unexpected situation; the availability of an expert does not establish independent organizational capacity.

Wayfinder explores reciprocal onboarding: an organization learns how to receive its participants while helping them become increasingly capable of directing their work. The framework applies to employee onboarding, customer implementation, AI adoption, organizational change and professional development.

## Why I approached it this way

My experience in retail management, dance education and human services informs the way I approach technology adoption.

- At Old Navy, I coached employees in the use of handheld checkout and Order in Store while they were serving customers. Instruction needed to remain useful in the context of actual work.
- At High Impact Dance Studio, I designed recurring instruction and choreography, adapting difficulty to age and experience. Dancer and family feedback, competition judges and contextual comparison of results informed improvements.
- At Washington State DSHS, I helped staff understand documentation, client rights and procedures, so that they could exercise informed judgment rather than merely follow instructions.

What I have loved most about teaching is helping people become more excited about the person they might be on the other side of a difficult challenge than they are afraid of the challenge itself. People often already possess the capacity to navigate the unfamiliar. Assistance should help them recognize and exercise that capacity, not make the assistant indispensable.

## From professional practice to architecture

I conceived and directed the Wayfinder architecture in collaboration with AI systems that contributed to research synthesis, implementation and evaluation. My responsibilities included establishing the problem, defining the six faculties, clarifying governance, recovering requirements, and reviewing what the implementation actually demonstrated.

Consider an organization introducing an AI-assisted customer service workflow. The following is an **illustrative scenario**, not a claim about a commercial deployment.

| Situation | Wayfinder's intended response |
| --- | --- |
| Employees have different prior experience, access needs and concerns. | Touchpoint establishes a reciprocal understanding with consent; Compass identifies existing capability and organizational readiness. |
| Instructions are unclear or conflict with actual policy. | Amoury supplies current, authorized organizational context; Lantern distinguishes required procedures from recommended approaches and adapts training. |
| A colleague demonstrates an understanding that could help others. | Compass recognizes potential; a development opportunity is offered, not imposed. Amoury and Lantern support a chosen pathway. |
| A learner completes a course but still struggles in a live workflow. | Monocle examines evidence, evaluates the process as well as the learner and identifies what needs correction. |
| Work is interrupted or a policy changes. | Reception restores the relevant authorized context and lets the participant decide what to resume. |

The long-term goal is for the organization to cultivate its own educators, specialists, advocates and leaders. A successful implementation should reduce avoidable reliance on repeated support while preserving access to help whenever it is needed.

## What was delivered, and what we learned

The initial development effort delivered six individually packaged faculties, an executable Python reference implementation and coordinated synthetic workflows. All 53 automated tests were independently rerun and passed, and six individual contract demonstrations were executed.

A later reconciliation revealed a consequential requirements-level issue: several original developmental responsibilities, particularly Compass's recognition of emerging capabilities and Amoury's contextual organizational enablement, were missing or narrowed. The test suite had passed without detecting those gaps.

I treated this as a fidelity issue rather than declaring the product complete or adding unrelated features. The reconciliation enumerated 118 architectural responsibilities, distinguished degrees of preservation and identified a bounded corrective direction. The findings were accepted at the architecture review level; the underlying evidence still requires independent sampling and practical acceptance.

This is a useful lesson in AI-assisted delivery: a successful test suite does not establish that a product embodies the intentions it was built to serve. Requirements traceability and meaningful acceptance must accompany technical verification.

## How success should be measured

Future practical evaluation should examine whether people can independently perform the intended workflow, explain relevant decisions, recover from interruptions and request help when appropriate. It should also evaluate whether the organization's explanations, policies and environment are adequate, whether knowledge remains accurate and permissioned, and whether assistance returns attention to participants.

These are proposed evaluation criteria, not measured business outcomes. Wayfinder is a research and development project; the public repository is documentation-only while independent review and separate implementation authorization remain outstanding.

For the architectural details and evidence boundary, see [architecture](ARCHITECTURE.md), [governance](GOVERNANCE.md) and [development status](STATUS.md). Related implementation and stewardship work: [Journey](https://github.com/marloweg1-opal/Journey).
