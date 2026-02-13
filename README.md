# Holistic Suitability Ranker

A comprehensive library evaluation function that integrates multiple assessment dimensions into a final probability distribution ranking candidate libraries by overall suitability for a specific project context.

## Purpose

Library selection is one of the most consequential yet underexamined decisions in software development. This function provides a capstone evaluation that makes implicit tradeoffs explicit by evaluating each candidate across six key dimensions and integrating them into a holistic judgment.

## Function Type

- **Type**: `vector.function`
- **Input**: Project context (string) + candidate libraries (array of text/composite descriptions)
- **Output**: Probability distribution (array of scores summing to ~1.0) representing relative suitability

## Evaluation Dimensions

The function evaluates each library across eight key assessment areas:

1. **Fatal Flaw Detection** - Identifies disqualifying characteristics (license incompatibility, critical vulnerabilities, abandonment, technical incompatibility, legal risks) that override other considerations

2. **Strength-to-Priority Alignment** - Measures how well the library's core strengths (performance, API design, ecosystem integration, documentation, features, philosophy) match the project's stated priorities

3. **Maintenance Risk** - Assesses long-term viability through bus factor, corporate backing, contribution trends, release cadence, and issue responsiveness

4. **Security Posture** - Evaluates security health including policy, vulnerability history, audit trail, dependency chain, and attack surface

5. **Performance Fit & Scalability** - Measures performance against project-specific requirements, accounting for scaling cliffs and architectural constraints

6. **Adoption & Switching Cost** - Assesses barriers including community size, learning curve, hiring difficulty, and migration costs

7. **Opportunity Cost** - Identifies capabilities sacrificed by choosing each library over alternatives

8. **Trade-off Coherence** - Synthesizes all dimensions into a holistic assessment of whether trade-offs make sense for this specific project

## Key Features

- **Context-Sensitive**: Evaluation is calibrated to project type (hobby vs. enterprise, startup vs. legacy, performance-critical vs. security-sensitive)
- **Comparative**: Scores are relative rankings, not absolute quality ratings
- **Integrative**: All dimensions inform a single holistic judgment rather than being averaged
- **Honest**: Expresses genuine ambiguity when libraries are truly comparable rather than forcing false clarity

## Example Use Cases

- **Fintech Startup**: Selecting a database driver when SOC2 compliance and 50K TPS performance are critical
- **Hobby Project**: Choosing a frontend framework where developer experience and learning resources matter most
- **Enterprise Migration**: Evaluating logging libraries across 200+ microservices with strict license constraints
- **Performance-Critical**: Selecting async runtime for high-frequency trading where latency is life-or-death

## Output Interpretation

The output is a probability distribution where each element corresponds to one candidate library in input order. Higher scores indicate greater overall suitability for the specific project context.

Example: For 3 candidates, output `[0.65, 0.25, 0.10]` means:
- Library 0 is substantially more suitable than alternatives for this project
- Library 1 is a reasonable alternative but has significant trade-offs
- Library 2 is not well-suited for this project

## Implementation

The function uses 8 mapped vector.completion tasks that each evaluate individual libraries against one assessment dimension. Task outputs are aggregated across all dimensions and normalized to produce a final probability distribution.

Each task:
- Receives the project context
- Evaluates the current candidate library
- Produces a binary or ternary judgment (positive/negative or good/acceptable/poor)
- Outputs normalized scores across all candidates

The system automatically weights and combines task outputs using profile settings to produce the final integrated ranking.
