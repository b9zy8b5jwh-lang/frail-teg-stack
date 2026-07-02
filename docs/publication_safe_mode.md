# Publication-Safe Mode

Publication-safe mode is a core principle of the FRAIL + TEG Stack.

This repository describes the principle at a high level.

It does not disclose source code, operational prompts, extraction pipelines, scoring logic, datasets, production workflows, real corpora, or implementation details.

## Why publication-safe mode matters

FRAIL + TEG studies cumulative exposure emerging from lawful administrative transparency publications.

This creates a paradox.

The analysis may be useful for institutional defense, but publishing detailed findings can increase the very exposure being studied.

Publication-safe mode exists to prevent defensive analysis from becoming an adversarial map.

## Internal audit mode

Internal audit mode refers to authorized, restricted, non-public review.

It may involve sensitive material such as:

- source traces;
- entity references;
- role references;
- office references;
- supplier references;
- document relationships;
- exposure candidates;
- reviewer annotations;
- uncertainty notes.

Internal audit material should remain controlled.

It should not be directly published.

## Publication-safe mode

Publication-safe mode refers to public communication, academic discussion, executive summaries, institutional positioning, or external documentation.

Publication-safe outputs should prefer:

- aggregate descriptions;
- conceptual explanations;
- pseudonymized examples;
- synthetic examples;
- document categories instead of raw document identifiers;
- role categories instead of identifiable names;
- summarized evidence instead of raw traces;
- high-level graph patterns instead of entity-level paths;
- uncertainty statements;
- methodological limitations;
- ethical safeguards.

## Transformation principles

Before any public communication based on real material, reviewers should apply the following principles.

### Aggregate

Replace individual-level findings with aggregate patterns whenever possible.

### Pseudonymize

Replace identifiable names, offices, suppliers, procurement codes, and document identifiers with stable non-reversible pseudonyms where needed.

### Generalize

Replace precise operational details with higher-level categories.

### Remove re-identification hints

Remove rare details, exact dates, exact document titles, uncommon combinations, and direct source identifiers.

### Separate method from target

Explain the research logic without exposing an institution-specific target map.

### Preserve uncertainty

Avoid overstating confidence.

Include limitations, review status, and uncertainty.

## Public repository boundary

The current public repository follows publication-safe mode by design.

It includes:

- authorship;
- conceptual positioning;
- high-level architecture;
- ethical framing;
- governance-safe disclosure principles;
- non-operational documentation.

It intentionally excludes:

- source code;
- operational prompts;
- extraction pipelines;
- scoring logic;
- datasets;
- real administrative corpora;
- real institutional analyses;
- identifiable entities;
- raw source traces;
- operational exposure reports;
- commercial implementation rights.

## Human review checklist

Before publishing any FRAIL + TEG related material, reviewers should ask:

- Does this identify a real person?
- Does this reveal a real procedural chain?
- Does this expose a supplier-role-office relationship?
- Does this make social engineering easier?
- Does this reveal where evidence can be found?
- Does this disclose a central node in an institution?
- Does this include rare details that allow re-identification?
- Is the finding necessary to disclose publicly?
- Can the same point be made with a synthetic or aggregated example?
- Has uncertainty been clearly stated?

## Ownership

All rights are reserved.

No permission is granted to reproduce, implement, commercialize, modify, distribute, sublicense, operationalize, or create derivative works from FRAIL, TEG, their integration, or the FRAIL + TEG Stack without prior written authorization.
