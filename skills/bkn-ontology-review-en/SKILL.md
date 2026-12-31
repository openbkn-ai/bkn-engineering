---
name: bkn-ontology-review-en
description: Review and optimize OpenBKN business ontologies in English. Use for model simplification, semantic ambiguity, relationship validation, metric reconciliation, and change impact analysis. Prefer the Chinese edition for reports requested in Chinese.
---

# OpenBKN business ontology review

## 1. Purpose and scope

Start with the decision the user needs to make. Assess whether an agent can identify the right objects, follow valid relationships, and support its answer with evidence. Write in English by default. Preserve original model names and technical IDs. Review the whole network for a general assessment. For a focused request, cover the relevant definitions and their dependencies.

Use actual definitions, mappings, calculation rules, and data. Record the network, version, visibility, and evidence gaps. Treat fields omitted from a response as unknown. Separate specification conflicts, business ambiguity, data anomalies, access restrictions, and execution failures. Review only by default. Do not execute actions or change, publish, or delete models or data without explicit authorization.

## 2. Object boundaries and simplification

- For each type, state what one instance represents, what identifies it, when it comes into existence or expires, and who references it. Distinguish entities, roles, events, states, snapshots, and calculated results.
- Compare identity, grain, lifecycle, and business ownership before merging. Similar names alone do not justify a merge. Split types that mix distinct grains. Reuse authoritative definitions across domains.
- Preserve the identity of lines that can be fulfilled, assessed, traced, or referenced independently. They may appear under a parent. Map pure bridge tables to relationships. Values describing only the association may belong on the edge. Keep associations as objects when they need their own identity, approval, or audit trail.
- Choose data properties, logic properties, object metrics, or analytical views according to the output grain. Check metric and downstream dependencies before retiring aggregates or wide tables. Preserve historical reconstruction. Table names, few relationships, or many properties alone do not justify removal.
- Separate business navigation, model definitions, and physical storage. Concept groups organize objects without guaranteeing retrieval restrictions. Child presentation, shared references, and analytical views are design choices. Do not invent BKN types for them.

## 3. Core BKN rules

Apply the rules below according to the target platform and BKN specification version. A complete package without `bkn_spec` follows baseline 2.x rules. A partial response cannot establish the version. Events in 2.1 and 3.0 require platform support. Recommend 3.0 declarations only where supported. Missing optional declarations are not violations.

**Identity and properties**

- IDs must be unique within each type. Ordinary objects require at least one primary key and exactly one display key. An incremental key is optional. Keys must reference eligible data properties. Check every composite key component. A display key does not establish identity.
- Compare technical names, display names, descriptions, aliases, types, and mapped fields. Check overloaded terms, business roles, units, currencies, tax treatment, precision, enumerations, nulls, zeros, and defaults. Separate observations, inferences, plans, and simulations.
- In 3.0, use `Semantic` to distinguish occurrence time, validity, and status. Check type compatibility, paired time fields, `Required`, property constraints, and value type compatibility. Validate source data separately.
- Under the current BKN rules, logic properties use read-only Cypher anchored to the full identity of the current instance. Return one scalar column and at most one row. Zero rows yield null. Check parameter declarations, usage, and `ValueFrom` bindings. Keep multirow series as metrics or analytical results.

**Relationships and reasoning**

- Read each relationship in both directions using a source, business verb, and target. Resolve repeated names by endpoint. Check organization, time, version, and origin type. Header-level evidence cannot identify a particular line.
- For `direct`, check both endpoint keys. For `indirect`, check the backing resource and both mappings. For `filtered_cross_join`, establish that every pair of filtered instances is valid. In 3.0, only indirect relationships support edge properties. These cannot map to join columns.
- In 3.0, `Cardinality` limits distinct counterpart instances and `required` sets a minimum of one. Multiple indirect edges can connect the same pair. Count endpoints and edges separately. Consider symmetry and transitivity only for self-relationships. Direct cardinality does not bound a traversal across multiple levels.
- Separate confidence in `verification` from priority in `importance`. Flag inferred links as unconfirmed. A `fallback_for` relationship must share direction and endpoints with an active many-to-one or one-to-one primary relationship. Use it only when a source instance demonstrably has no primary counterpart. Never infer absence from permissions, filters, failure, or truncation.

**Metrics, actions, and evolution**

- Check metric ownership, version, grain, numerator, denominator, baseline, time window, filters, and additivity. Look for distinct IDs sharing a name, version differences, and pinned dependencies.
- Separate events from current state. Check action operation type, bound objects, triggers, preconditions, parameters, impact, and risk dependencies. Distinguish declared actions from verified executable ones.
- Preserve stable IDs where possible. In 3.0, record deprecation and its reason in `lifecycle`. A `replaced_by` target must be a different active definition of the same type. Check affected endpoints, fallback paths, and consumers. Document cross-type migrations separately.

## 4. Verify business conclusions

Trace critical questions through object selection, traversal, calculation, and conclusion. Compare paths an agent could confuse and explain how the answer changes. Where read access permits, test null and duplicate keys, unmatched and multiply matched records, quantities and amounts before and after joins, date boundaries, and exceptional states.

Align permissions, scope, periods, and versions. Record filters and denominators. Reconcile the finest comparable grain before totals. Matching totals cannot prove row-level agreement. Distinguish real zeros, absent data, restricted visibility, and execution failures. When testing is impossible, specify how to verify the issue and leave the cause open.

## 5. Deliverables

Lead with the most consequential findings and recommended order of work. For a full review, report coverage, disposition of each object type and relationship, and separate counts for changes to navigation and model definitions. Keep focused reviews scoped to relevant findings.

For each finding, provide priority, exact ID, evidence, business consequence, proposed definition or mapping, and acceptance criteria. P0 affects decisions or actions, P1 affects traceability or consistency, and P2 improves clarity. For merges, conversions, and retirements include replacement paths, dependencies, historical retention, and rollback conditions. Raise only open questions that could change the recommendation.
