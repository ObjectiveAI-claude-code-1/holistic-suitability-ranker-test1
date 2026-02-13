# ESSAY_TASKS.md — Holistic Suitability Ranker Tasks

This document describes the key tasks that the **holistic-suitability-ranker-test1** function must perform to fulfill the quality, value, and sentiment evaluations defined in ESSAY.md.

---

## Task 1: Fatal Flaw Detection

**Objective**: Identify whether each candidate library has any disqualifying characteristics that render it unsuitable for the project context, regardless of its other qualities.

**What it evaluates**:
- License incompatibility with project requirements (GPL/AGPL for proprietary projects, etc.)
- Critical unpatched security vulnerabilities (CVEs) in security-sensitive contexts
- Abandonment signals (no commits, releases, or issue responses) for long-term projects
- Fundamental technical incompatibilities (platform, language version, runtime)
- Legal risks (patent claims, litigation, governance issues)

**Key consideration**: Fatal flaws are context-dependent. What disqualifies a library for an enterprise production system may be irrelevant for a weekend hobby project. This task must evaluate each potential flaw through the lens of the specific project context, not against universal standards.

**Sentiment**: Uncompromising and binary in logic, yet nuanced in contextual application. Embodies the principle that certain risks cannot be mitigated—they must be avoided.

**Output contribution**: Libraries with fatal flaws should receive dramatically reduced suitability scores (approaching zero) regardless of excellence in other dimensions.

---

## Task 2: Strength-to-Priority Alignment Assessment

**Objective**: Evaluate how well each library's strengths align with the project's explicitly stated or implicitly signaled priorities.

**What it evaluates**:
- Performance characteristics matching project demands (throughput, latency, responsiveness)
- API design and developer experience matching team skill level and velocity needs
- Ecosystem integration with existing technology stack
- Documentation quality and style matching team learning preferences
- Feature completeness for actual project needs (not bloat)
- Philosophical alignment with project architectural patterns

**Key consideration**: This is about *fit*, not absolute quality. The "best" library in the abstract may be wrong for this project, this team, this moment. A steep learning curve might be ideal for senior engineers building complex systems but fatal for a small team needing to ship fast.

**Sentiment**: Empathetic and contextual. Resists the tyranny of objective benchmarks disconnected from subjective needs. Recognizes that strength is relative.

**Output contribution**: Libraries whose strengths align closely with project priorities should score higher, weighted by how explicitly those priorities were stated in the context.

---

## Task 3: Risk Profile Analysis

**Objective**: Assess the overall risk profile of choosing each library by projecting potential issues over the lifetime of the dependency relationship.

**What it evaluates**:
- Maintenance risk (bus factor, corporate backing, contribution trends, release cadence)
- Security posture (security policy, vulnerability response history, codebase auditability)
- Performance risk (scaling cliffs, regression history, architectural constraints)
- Adoption risk (hiring difficulty, learning curve, switching costs)
- Compatibility risk (semantic versioning reliability, backwards compatibility track record)
- Dependency chain risk (transitive dependency depth and health)

**Key consideration**: Risk tolerance is context-dependent. A hobby project can tolerate single-maintainer libraries; an enterprise system cannot. This task must calibrate risk assessment based on project type, timeline, and criticality.

**Sentiment**: Sober and probabilistic. Acknowledges uncertainty without paralysis. Respects the asymmetry between upside (known now) and downside (revealed later). All dependencies carry risk; the goal is informed trade-offs, not risk elimination.

**Output contribution**: Higher-risk libraries should score lower for risk-averse contexts (enterprise, security-sensitive) and may score neutrally or even positively for risk-tolerant contexts (learning projects, innovation-focused startups).

---

## Task 4: Opportunity Cost Evaluation

**Objective**: Identify what is sacrificed by choosing each library over its alternatives in this comparison set.

**What it evaluates**:
- Feature opportunity cost (capabilities available in alternatives but not this library)
- Performance opportunity cost (quantifiable performance differences on relevant workloads)
- Ecosystem opportunity cost (path dependencies created or foreclosed)
- Learning and team growth opportunity cost (community size, resource availability, skill transferability)
- Innovation opportunity cost (missing out on newer approaches vs. missing out on stability)
- Strategic opportunity cost (future architectural constraints imposed by this choice)

**Key consideration**: This is inherently comparative—opportunity cost exists only in relation to the specific alternatives being evaluated. The task must identify what each choice would mean *giving up* relative to the other options in the comparison.

**Sentiment**: Intellectually honest and clear-eyed. Resists the human tendency to focus only on gains and ignore sacrifices. Embodies the economic principle that the true cost is the value of the next-best alternative. Should inform, not paralyze.

**Output contribution**: Libraries with high opportunity costs (sacrificing important capabilities available in alternatives) should score lower. However, this must be weighed against whether the sacrificed capabilities actually matter for the project.

---

## Task 5: Context Archetype Classification and Weight Calibration

**Objective**: Classify the project into a context archetype (hobby/learning, startup MVP, enterprise production, legacy migration, performance-critical, security-sensitive, etc.) and determine how this should modulate the importance of all other evaluation dimensions.

**What it evaluates**:
- Project type signals (hobby, startup, enterprise, open source, etc.)
- Constraint signals (compliance requirements, performance targets, timeline pressure)
- Team signals (size, seniority, skill distribution)
- Timeline signals (MVP sprint, multi-year platform, indefinite maintenance)
- Priority signals (explicit: "performance is critical"; implicit: "fintech" suggests security)

**Key consideration**: This is the meta-dimension that adjusts all other weights. A hobby project should minimize maintenance risk weight and maximize developer experience weight. An enterprise system inverts this. The same library profile produces radically different suitability scores in different contexts.

**Sentiment**: Wise and calibrated. Recognizes that good judgment is about applying the right rules in the right contexts, not universal rules everywhere. Resists treating all projects uniformly.

**Output contribution**: This task doesn't directly score libraries; it modulates how all other task scores are weighted in the final probability distribution. It's the mechanism that makes the function contextually intelligent.

---

## Task 6: Trade-off Coherence Synthesis

**Objective**: Evaluate whether the overall pattern of trade-offs for each library makes coherent sense for the project when all dimensions are considered together.

**What it evaluates**:
- Internal consistency (do claimed strengths match architectural choices?)
- Trade-off reasonableness (are sacrifices proportional to gains for this context?)
- Risk-reward proportionality (are risks justified by benefits?)
- Holistic narrative (does one library emerge as clearly suitable, or is it genuinely close?)
- Absence of contradictions (fatal flaws override strengths; weak individual scores may still yield best overall fit)

**Key consideration**: This is the integrative layer that produces the final judgment. It must resolve tensions between dimensions—a library might score well on strengths but have a fatal flaw (flaw wins); another might score moderately everywhere but have the best overall coherence (coherence wins).

**Sentiment**: Wise, synthesizing, and decisive. Recognizes that analysis without synthesis is incomplete. Embodies the engineering principle that system behavior emerges from component interactions, not just individual properties.

**Output contribution**: This task produces the final holistic assessment that becomes the probability distribution. It can elevate a consistently moderate library over one with brilliant peaks and fatal valleys. It can express clear winners and genuine toss-ups with equal honesty.

---

## Task 7: Comparative Relativization

**Objective**: Ensure that the final scores represent *relative* suitability within this specific comparison set, not absolute quality ratings.

**What it evaluates**:
- Whether scores honestly reflect the relative merits of candidates
- Whether the distribution expresses genuine uncertainty when libraries are truly comparable
- Whether all candidates being weak or all being strong is reflected in the distribution
- Whether a single dominant choice or multiple viable options is expressed appropriately

**Key consideration**: This is a ranking function, not an absolute scoring function. A library receiving 0.6 isn't "60% suitable"—it's substantially more suitable than its alternative in this comparison. If all candidates are weak, the distribution should still sum to ~1.0 but this weakness should be detectable in the pattern (e.g., 0.35, 0.35, 0.30 suggests "none are great").

**Sentiment**: Comparatively honest and epistemically humble. Resists false certainty. Willing to express ambiguity (0.45 vs. 0.35 vs. 0.20) when the decision is genuinely close, rather than forcing artificial clarity (0.80 vs. 0.15 vs. 0.05).

**Output contribution**: This task normalizes and calibrates the final probability distribution to ensure it accurately represents the comparative judgment across all previous dimensions.

---

## Summary of Task Sequence

1. **Fatal Flaw Detection** — Binary filter that can eliminate candidates
2. **Strength-to-Priority Alignment** — Positive signal of fit with project needs
3. **Risk Profile Analysis** — Probabilistic assessment of future problems
4. **Opportunity Cost Evaluation** — Understanding what is sacrificed with each choice
5. **Context Archetype Classification** — Meta-task that modulates all other weights
6. **Trade-off Coherence Synthesis** — Integration layer producing holistic judgment
7. **Comparative Relativization** — Final normalization ensuring honest relative ranking

These seven tasks collectively implement the six evaluation dimensions described in ESSAY.md:
- Task 1 = Dimension 1 (Fatal Flaw Detection)
- Task 2 = Dimension 2 (Strength Alignment)
- Task 3 = Dimension 3 (Risk Profile)
- Task 4 = Dimension 4 (Opportunity Cost)
- Task 5 = Dimension 5 (Context Weighting)
- Tasks 6-7 = Dimension 6 (Trade-off Coherence)

The tasks are designed to be executed with awareness of each other, such that the final probability distribution integrates all dimensions through the lens of the specific project context.
