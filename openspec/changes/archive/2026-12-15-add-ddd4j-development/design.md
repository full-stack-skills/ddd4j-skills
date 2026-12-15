## Context

The package already separates architecture, core, data and runtime guidance. Developers can install one skill at a time. A fresh business repository may have no framework checkout.

## Goals / Non-Goals

Make the minimal path discoverable in English and Chinese. Keep the examples versioned and portable. No new runtime dependencies, Java changes or CI policies.

## Decisions

Use one entry with local references for persistence choices, business examples and review evidence. Use stable identifiers from the DDD4J root guide. Describe the tested source locations relative to a DDD4J checkout and teach fallback to resolved artifacts. Keep specialist corrections close to the original advice.

## Risks / Trade-offs

Version drift can turn sample choices into false constraints. Require checking the target dependency, keep the host examples illustrative and distinguish source inspection from executed tests. Check the isolated skill without sibling files.
