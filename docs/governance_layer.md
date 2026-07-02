# Governance Layer

The governance layer connects FRAIL + TEG outputs to institutional interpretation.

FRAIL structures local reasoning.

TEG models transparency-derived organizational exposure.

The governance layer explains why the findings matter for institutional resilience, policy, compliance, and decision-making.

## Purpose

The governance layer is designed to support:

- internal audit;
- cyber-governance interpretation;
- NIS2-oriented reasoning;
- risk prioritization;
- executive reporting;
- publication-safe summaries;
- resilience planning;
- human-in-the-loop decision support.

It does not replace legal, technical, or institutional judgment.

It provides a structured way to interpret document intelligence outputs in a governance context.

## Relationship to FRAIL

FRAIL provides the local reasoning substrate.

It can help institutions query document corpora locally, preserve source grounding, retrieve relevant evidence, and produce structured evidence outputs.

In a governance workflow, FRAIL can support questions such as:

- Which documents support this finding?
- Which chunks provide the strongest evidence?
- Which sources are main evidence and which are supporting evidence?
- What does the corpus suggest about a specific issue?
- What uncertainty remains?
- Which findings require human review?

FRAIL contributes the inference geometry.

## Relationship to TEG

TEG provides the analytical model for transparency-derived exposure.

It can help institutions reason about:

- recurring exposed roles;
- visible offices and procedural chains;
- repeated supplier relationships;
- document classes that generate high visibility;
- organizational reconstructability;
- cumulative identity-centric exposure.

TEG contributes the exposure geometry.

## Relationship to NIS2-oriented governance

The governance layer can connect FRAIL + TEG findings to broader cyber-governance questions.

For public institutions and universities, this may include:

- identity-centric threat governance;
- supplier and procurement visibility;
- role exposure;
- procedural visibility;
- organizational resilience;
- incident preparedness;
- policy and control mapping;
- proportional reporting.

The current public preview does not implement a full NIS2 compliance assistant.

It documents the conceptual role of governance interpretation in the FRAIL + TEG stack.

## From evidence to decision support

A governance-safe system should not move directly from extracted evidence to public claims.

The path should be mediated:

    retrieved evidence
    -> source-grounded interpretation
    -> human validation
    -> institutional context
    -> proportional decision
    -> publication-safe output

This mediation is essential because document intelligence can reveal sensitive patterns even when all individual documents are lawful and public.

## Internal audit mode

Internal audit mode is intended for authorized reviewers.

It may include:

- source IDs;
- chunk-level evidence;
- document-level traces;
- entity and role references;
- graph relationships;
- reviewer notes;
- uncertainty flags.

This mode is useful for validation, but it should not be directly published.

## Publication-safe mode

Publication-safe mode is intended for external communication.

It should use:

- aggregation;
- pseudonymization;
- document classes instead of raw document IDs;
- role categories instead of identifiable names;
- summarized evidence instead of raw chunks;
- removal of re-identification hints;
- proportional disclosure.

The goal is to report useful findings without amplifying the exposure being studied.

## Human validation

FRAIL + TEG outputs should support human judgment, not replace it.

Human reviewers should validate:

- whether extracted evidence is accurate;
- whether the interpretation is proportional;
- whether the finding is institutionally relevant;
- whether disclosure would increase risk;
- whether safeguards are appropriate.

## Responsible institutional use

The governance layer is defensive and resilience-oriented.

It should not be used to:

- target individuals;
- rank people as attack targets;
- generate social engineering paths;
- expose sensitive institutional structures publicly;
- weaken lawful transparency;
- automate legal or compliance conclusions without review.

## Current status

The governance layer is currently conceptual.

Future work may include:

- NIS2-oriented mapping templates;
- executive reporting formats;
- internal audit dashboards;
- publication-safe report generation;
- reviewer workflows;
- uncertainty scoring;
- proportional disclosure controls.

The objective is to make local document intelligence useful for governance without increasing exposure.
