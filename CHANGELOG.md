# Changelog

## Digest, version 2, and lecture slides — 2026-12-29

- Published version 2 of the digest, a 61-page PDF. It starts more sections with
  an example, shows in each chapter which part of the Bellman equation changes,
  and adds a short summary to each chapter. Equations, check problems, and
  textbook numbers are those of the first version.
- Digest sections that moved: the map of methods is now 3.5 (before 3.1), and
  the slalom is now 3.6 (before 3.5).
- Published the slides of *Learning-Based Control in Seven Hours* as seven PDFs.
  Their section numbers are those of the digest, version 2.
- The first version of the digest and all other PDFs and their URLs remain
  unchanged.

## 0.15.0-draft — 2026-12-29

- Published Chapters 1–6, one appendix, and a page on planned chapters in one
  300-page PDF. This is the first release of all six chapters together.
- Changed the subtitle to *Approximate Dynamic Programming, Reinforcement
  Learning, and Online Planning*. Lookahead is the main form of online planning
  in the book.
- Revised all six chapters. Notation and terms now agree across chapters, and
  the text is about 9% shorter.
- Added a slalom case shared by Chapters 4 and 6, with approximate PI, online
  planning, PPO, TD3, and SAC.
- Redrew many figures. Some figure and table numbers differ from the units
  released earlier.
- Rewrote the preface and How to Read This Book.
- Section numbers cited from Bertsekas (2019) follow the draft of February 13,
  2019, as the bibliography states.
- All earlier PDFs and their URLs remain unchanged.

## Digest — 2026-12-29

- Published *Digest: selected parts for a first study*, a 47-page PDF with
  selected parts of Chapters 1–6 and check problems.
- The digest uses the numbers of a newer working copy of the textbook. They can
  differ from those in the chapter PDFs released up to 0.14.0-draft.
- All chapter PDFs and their URLs remain unchanged.

## 0.14.0-draft — 2026-11-26

- Published Chapter 6, Part II, *Approximation in Policy Space*, covering
  Sections 6.5–6.11 in a separate 29-page PDF including its cited references.
- Connected PPO, DDPG, TD3, and SAC to approximate policy evaluation and
  improvement, distinguishing surrogate updates, delayed target networks,
  modified evaluation targets, and entropy-regularized objectives.
- Included the algorithm comparison, actor/critic-assisted online lookahead,
  common-budget learning study, and planning-to-policy distillation example.
- Continued the original section, equation, figure, table, and algorithm
  numbering. Part I is a prerequisite; references to omitted material retain
  their numbers without links to unavailable local destinations.
- Added the Chapter 6 Part II download card and updated collection metadata.
  Chapter 6 Part I and all earlier PDFs and their URLs remain unchanged.
- Distribution contains only the compiled PDF and public metadata; source,
  guides, experiments, and the full working manuscript remain private.

## 0.13.0-draft — 2026-11-19

- Published Chapter 6, Part I, *Approximation in Policy Space*, covering
  Sections 6.1–6.4 in a separate 32-page PDF including its cited references.
  Section 6.5 onward remains outside this release.
- Included policy fitting, derivative-free policy search, stochastic and
  deterministic policy gradients, performance difference, and actor–critic
  learning through GAE and off-policy evaluation.
- Retained chapter-wide learning objectives, the roadmap, and numbered
  previews of later sections. Cross-references outside this PDF retain
  their numbers without links to unavailable destinations.
- Added a separate Chapter 6 Part I download card and updated collection
  citation metadata. Earlier chapter PDFs and their URLs are unchanged.
- Distribution contains only the compiled PDF and public metadata; the
  complete manuscript, LaTeX, experiments, and editorial notes remain private.

## 0.12.0-draft — 2026-11-07

- Published Chapter 5, *LQR and MPC Through the DP Lens*, as a separate
  43-page PDF including its cited references. Earlier chapter PDFs and
  their versioned download URLs are unchanged.
- Connected backward DP, VI, and PI to Riccati updates and Lyapunov policy
  evaluation, distinguishing terminal cost-to-go from achieved policy cost.
- Developed the geometry of policy improvement, multistep lookahead, and
  truncated rollout, with exact finite-state and scalar LQR examples.
- Included the vehicle-control comparison of terminal approximations and
  constrained MPC, with explicit modeling and terminal-condition assumptions.
- Rechecked the chapter's mathematical identities, numerical examples,
  diagrams, and public PDF references. Added the Chapter 5 download card and
  updated collection citation metadata; source and experiment files remain
  outside this public distribution.

## 0.11.0-draft — 2026-10-08

- Published Chapter 4, *Approximation in Value Space*, as a separate PDF;
  retained all earlier chapter PDFs and their versioned download URLs.
- Connected fitted VI, Q-learning and DQN variants, approximate PI, and
  MC/TD, LSTD/LSPE, and SARSA through their evaluation and improvement roles.
- Expanded online lookahead, pure and truncated rollout, and the
  linear-programming view of value approximation.
- Included a common lane-keeping study comparing approximation accuracy,
  policy cost, sampling budgets, and online improvement with frozen
  offline evaluators. Sampled methods use 30 seeds and 250 length-100
  sampling episodes per evaluation or training round.
- Updated landing-page and citation metadata. This release distributes the
  compiled chapter and metadata only, not the LaTeX or experiment source.

## 0.10.0-draft — 2026-09-21

- Published Chapter 3, covering fixed-feature and neural parametric
  approximation, training and validation, regularization, and structured
  representations.
- Included the reproducible car-following cost-surrogate study with separate
  prediction, action-agreement, and one-step decision-regret metrics.
- Clarified the standard ridge objective used by the fixed-feature models and
  aligned the learning objectives and summary with the reviewed chapter.

## 0.9.0-draft — 2026-09-12

- Published Chapter 2, Part II, covering Sections 2.6–2.11: stationary
  infinite-horizon problems, exact and approximate VI/PI, the finite-to-
  infinite-horizon reformulation, and the slalom-tracking study.
- Retained the versioned Chapter 2, Part I PDF and URL for students who already
  downloaded Sections 2.1–2.5.
- Rechecked the exact-DP statements and the slalom numerical audit, and refined
  figure, table, and summary placement in the released pages.

## 0.8.0-draft — 2026-09-07

- Changed the course-release layout from one cumulative PDF to separately
  downloadable reviewed teaching units.
- Preserved the existing Chapter 1 PDF and its stable URL.
- Published Chapter 2, Part I, covering Sections 2.1–2.5: finite-horizon exact
  and approximate DP and the HEV energy-management case study.
- Added independent Chapter 1 and Chapter 2 cards to the landing page.

## 0.7.0-draft — 2026-08-31

- Began cumulative chapter-by-chapter publication for the Fall 2026 course.
- Published Chapter 1, *From Mobility Systems to Learning-Based Control*.
- Withheld Chapters 2–11 from the public PDF until their corresponding course
  units are taught and reviewed.

## 0.6.2-draft — 2026-07-16

- Rewrote the preface around the book's central progression from exact and
  approximate DP to offline approximation and online policy improvement.
- Reworked ``How to Read This Book'' with a five-question reading lens,
  terminology and evidence conventions, an updated chapter map, and routes for
  readers entering from control, AI/RL, or a mobility project.
- Prepared the syllabus-facing public distribution with aligned citation,
  rights, version, and landing-page metadata.

## 0.6.1-draft — 2026-07-15

- Selected the public subtitle, *Approximate Dynamic Programming,
  Reinforcement Learning, and Online Lookahead*, and aligned the PDF and
  citation metadata.
- Moved finite-action policy classification from the linear Q-feature
  subsection to the general policy-approximation architecture discussion.
- Clarified that the three Chapter 6 online-improvement mechanisms generate
  five execution patterns once the direct-actor baseline, safety-filter
  wrapper, and alternative actor-centered implementations are separated.
- Added rollout, MPC, and predictive-safety-filter provenance to the execution
  comparison table.
- Hid editorial chapter-status boxes in the public-facing build while retaining
  a source toggle for internal review.

## 0.6.0-draft — 2026-07-15

- Replaced the Chapter 6 placeholder with a substantive policy-space chapter
  covering supervised and rollout policy fitting, stochastic and deterministic
  policy gradients, actor--critic API, PPO, DDPG/TD3, SAC, and CEM.
- Made actor-as-base-policy/warm-start/local-search-center and
  critic-as-terminal-value the chapter's organizing link to online lookahead.
- Added a reproducible continuous-control experiment with CEM actor search,
  Monte Carlo critic fitting, model-shift audit, and one-/three-step online
  improvement.
- Added chapter-roadmap diagrams to Chapters 2, 3, and 5 and concept diagrams
  for DQN, PPO, TD3, and SAC to the extended-topics appendix.
- Reworked the Chapter 4 MC/TD experiment to show that its high one-step API
  cost matches exact PI's first intermediate policy and that repeated API
  approaches or reaches the optimum.

## 0.5.1-draft — 2026-07-15

- Reorganized Chapter 4 around an explicit optimality branch and an
  evaluation--improvement branch, and expanded approximate PI with uniform
  evaluation/improvement errors, asymptotic and converged-policy bounds, and a
  Chapter 5 geometric bridge.
- Expanded MC, TD($\lambda$), TD/LSTD/LSPE, Q-learning, Double DQN, dueling
  advantages, truncated rollout, and approximate LP with explicit equations,
  model-use classifications, and source provenance.
- Extended the lane-keeping experiment with exact PI and one-step MC/TD-based
  approximate PI; added a third generated figure and machine-readable API
  metrics.
- Added a self-contained DQN/PPO/TD3/SAC appendix bridge and a living homework
  and project-candidate file covering DQN, slalom, and multi-agent coordination.

## 0.5.0-draft — 2026-07-14

- Replaced the Chapter 4 placeholder with a substantive value-space chapter
  connecting fitted VI, MC/TD/LSTD evaluation, approximate PI, Q-learning,
  SARSA, DQN variants, rollout/lookahead, and approximate linear programming.
- Added a reproducible lane-keeping experiment that separates representation
  approximation from sampled Bellman approximation and audits learned policies
  against the declared finite model.
- Added explicit update equations for all five Chapter 3 optimizer families
  and positioned CNN, RNN, graph, and attention networks as alternative
  approximation architectures rather than separate DP algorithms.

## 0.4.1-draft — 2026-07-14

- Expanded Chapter 3 with an architecture map, explicit feature equations,
  feature-shape and MLP diagrams, target-error lineage, and optimization
  updates through minibatch Adam.
- Distinguished literature-derived claims from authorial validation guidance,
  defined one-step decision regret, and connected the constant-offset versus
  error-slope observation to Bertsekas (2019).
- Unified the car-following architecture names and redesigned its generated
  value-comparison figure to include all four models and the declared data
  split; repaired explicit LaTeX interpretation for colorbar labels.

## 0.4.0-draft — 2026-07-14

- Replaced the Chapter 3 placeholder with a substantive treatment of
  parametric approximation for values, Q-factors, policies, and models.
- Added an original, reproducible car-following experiment comparing
  quadratic, safety-aware, RBF, and shallow-neural value surrogates using both
  prediction and control-decision metrics.
- Added `EDITORIAL_CONTEXT.md` as the persistent record of author feedback to
  be enforced across subsequent chapters.

## 0.1.1-draft — 2026-07-14

- Increased the body size to 12pt and adopted Times-compatible text and math fonts.
- Fixed theorem-style and semantic cross-reference errors.
- Strengthened the finite-horizon bridge, LQR policy-loss proof, nominal-MPC
  shift theorem, and lateral-error-model derivation with explicit sources.
- Reordered Chapter 5 from unconstrained LQR examples to constrained MPC.
- Enlarged all generated-figure labels and added numerical regression checks.
- Established the cross-chapter notation policy and DRL integration map.
- Replaced “What Can Fail?” with “Design Conditions and Limitations.”

## 0.1.0-draft — 2026-07-01

- Created the KOMA-Script/LuaLaTeX textbook skeleton.
- Added the style guide, notation policy, design decisions, rights policy, and figure ledger.
- Added structural placeholders for the planned chapters and appendices.
- Added the pilot chapter, “LQR and MPC Through the DP Lens.”
- Added reproducible scalar Riccati and lateral-control figures.
