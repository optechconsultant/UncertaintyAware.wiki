# ConformalGuard

ConformalGuard is a middleware layer that sits between an application and its language model. It scores LLM outputs for risk and routes them (PASS, REVIEW, FLAG) based on historical calibration data. It does not evaluate truth; it evaluates conformity to trusted patterns.

## Current Status
**Phase:** Architecture & Design  
**Objective:** Define the non-conformity scoring math, system architecture, and evaluation strategy before implementation begins.

## Core Principles
Before reading the technical documentation in the sidebar, understand these three operational rules:

1. **The Scorer is dumb:** It only calculates a mathematical distance between a new answer and past trusted answers. It makes no decisions.
2. **The Flagger routes:** It compares the raw score against a pre-computed threshold (loaded from `pipeline_state.json`) and executes the routing decision.
3. **Calibration is offline:** Thresholds are calculated periodically on a trusted baseline dataset, never at runtime.

## Key Entry Points
- To understand the pipeline flow: [System Architecture](architecture/system-architecture)
- To understand the math: [Scoring Design](design/scoring-design)
- To see the visual layout: [System Overview Diagram](diagrams/system-overview)
