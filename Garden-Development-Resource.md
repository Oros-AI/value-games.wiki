# Garden Development Resource

## Abstract

[Garden](https://github.com/kriskowal/garden) can serve this project as an elastic research, design, implementation, and review team. The Oros Governance roadmap calls for turning stories into tested slices across contribution attribution, bounty escrow, delegated authority, trust, and meta-governance. Garden can take a bounded issue from that backlog, study the relevant repositories and prior art, open a design PR, implement an approved design on a bot fork, run tests and adversarial review, fix the findings, and present the result for human approval. This makes it particularly useful while the project is converting its [milestones](value-stakeholders-milestones) and architecture into estimable stories and working code.

Garden should be treated as a supervised project resource, not as the project owner. It can supply sustained engineering effort and unusually broad review, but people must still set priorities, define acceptance criteria, correct mistaken assumptions, decide governance and monetary policy, authorize access to private systems or real funds, and decide what is carried upstream.

## How it fits this project

The project already has the right units of work for Garden: a story states the stakeholder-visible outcome and acceptance test; linked design issues explain how; implementation tasks produce the code. Garden's separate design and build workflow maps directly onto that structure.

The most useful assignments are:

- **Backlog and design:** turn a milestone slice into a reviewable design with explicit scope, dependencies, authority boundaries, persistence choices, and tests. Immediate candidates include Sprint 0's idempotent CONTRIB attribution, the flat-file-to-pet-daemon persistence path, and M1's ERTP escrow.
- **Implementation:** build an approved slice in a bot fork of [`dckc/vattr97`](https://github.com/dckc/vattr97) or the relevant Endo/Agoric repository, without granting the bot direct upstream push authority.
- **Verification:** author missing tests, run the code-review gauntlet, fix must-fix findings, and distinguish a tested result from an authored-but-unrun proposal.
- **Research and spikes:** investigate uncertain dependencies—Endo capability patterns, ERTP ledger façades, Horton audit, OpenCollective integration, GitHub connectors, or deployment options—and turn conclusions into designs or small executable probes.
- **Project maintenance:** rebase and shepherd PRs, respond to review comments, preserve operational lessons, and report blockers rather than silently abandoning work.

Garden is especially well matched to the project's object-capability discipline. Its own operating model separates bot and maintainer identities, works through forks, gates external actions, and reserves the permissioned *ferry* operation for carrying approved work upstream under a human identity. Those controls do not prove that generated application code follows [the governance architecture](gov-arch-w-ocaps), but they provide a compatible environment in which authority boundaries can be made explicit and reviewed.

## A practical engagement loop

1. File a bounded issue on [`kriskowal/garden`](https://github.com/kriskowal/garden/issues) identifying the target repository, roadmap story or design issue, acceptance tests, compatibility constraints, and exclusions.
2. Ask for a **design** when authority, persistence, value flow, or cross-package API is unsettled. Review and correct the design before approving a build.
3. Ask Garden to **build** the approved design. Routine work occurs as `kriscendobot` on a fork; no bot credential needs direct authority over the project repository.
4. Require the **gauntlet** for implementation PRs: tests and cleanup, a multi-role panel, fixer rounds for must-fix findings, and a final explicit account of what was and was not verified.
5. Review the resulting PR as a project maintainer. Request changes where necessary. Ferry or otherwise upstream it only after the human acceptance criterion is met.
6. Feed lessons back into the next story or design. Garden's value compounds when corrections become durable rules, tests, or scripts rather than one-off conversation.

This loop produces planning evidence as well as code: design records, PR history, test results, elapsed work, and concrete blockers can inform the time-and-cost estimates needed for the development budget. Garden's own cost and reputation accounting is still evolving, so its output should not yet be mistaken for a reliable project estimate without human calibration.

## Evidence from work already requested

The existing issue history shows that Garden is already functioning as a resource for this project and its dependencies:

- [OpenCollective–ERTP integration](https://github.com/kriskowal/garden/issues/26) began with an unsuitable blockchain framing. Maintainer corrections redirected it toward this project's actual goal: OpenCollective as the authoritative real-money ledger, exposed through an off-chain ERTP-shaped capability façade and escrow design. Garden consolidated the discussion into a reviewable [`vattr97` design PR](https://github.com/kriscendobot/vattr97/pull/1). It is a design, not an implementation.
- [x402 escrow exchange](https://github.com/kriskowal/garden/issues/37) produced an ocap-shaped Endo connector around deferred EIP-3009 payment authorizations. The related [PR #699](https://github.com/endojs/endo-but-for-bots/pull/699) was approved and merged into the bot-oriented Endo fork. This demonstrates implementation capacity for the value-transfer layer, though x402 is an alternative rail rather than the current OpenCollective plan.
- [Portfolio-contract interface guards](https://github.com/kriskowal/garden/issues/31) produced compatibility-conscious guards and an [open PR](https://github.com/kriscendobot/agoric-sdk/pull/15) that passed a 16-seat panel without must-fix findings. [One-signature portfolio delegation](https://github.com/kriskowal/garden/issues/42) produced a prototype whose panel caught an overstated atomicity claim and a missing failure-path test; a fixer addressed both and the re-review passed. Its [PR](https://github.com/kriscendobot/agoric-sdk/pull/16) is closed without merge. Together they show the design–build–review–fix loop, including its ability to find faults in its own work.
- The DarkWow studies ([#38](https://github.com/kriskowal/garden/issues/38), [#39](https://github.com/kriskowal/garden/issues/39), [#40](https://github.com/kriskowal/garden/issues/40), [#41](https://github.com/kriskowal/garden/issues/41)) show useful technical due diligence: Garden separated ordinary Rust type hygiene from formal verification, reproduced a misleading Lean build that compiled none of the claimed proof modules, found a deterministic node-startup failure, and distinguished plausible economics from proved security or solvency. This is the kind of scrutiny needed before importing novel governance or cryptographic claims.
- [Turnkey Garden host](https://github.com/kriskowal/garden/issues/44) progressed from design to a privately baked and smoke-tested ARM64 EC2 image. [YMax demonstration automation](https://github.com/kriskowal/garden/issues/57) progressed from research to guarded harness code and a PinchTab smoke workflow, while stopping before an unsupervised real-money transaction. These show that Garden can build supporting infrastructure while respecting credential and money boundaries.

## Limits and project responsibilities

Garden's [README](https://github.com/kriskowal/garden/blob/main2/README.md) describes a mature fleet workflow, while its [design index](https://github.com/kriskowal/garden/blob/main2/designs/README.md) mixes implemented mechanisms with accepted or proposed ones. Claims about future bidding markets, reputation-based routing, transcript durability, and some cost accounting are roadmap items, not resources this project should budget as already available.

Access also matters. Garden runs on hosts, subscriptions, bot credentials, and repository permissions controlled by their respective operators. A job may stop at an authored design, a fork branch, or a locally verified prototype when credentials, hardware, private source, upstream permission, or real-money authorization are absent. Each deliverable therefore needs an explicit status: designed, built, locally tested, CI-tested, reviewed, merged to a fork, or accepted upstream.

Used with those boundaries, Garden can reduce the amount of engineering capacity this project must staff continuously. The project supplies intent, acceptance, authority, and governance judgment; Garden supplies persistent research, implementation, testing, review, and follow-through.
