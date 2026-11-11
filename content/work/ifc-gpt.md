---
title: IFC-GPT
slug: ifc-gpt
summary: Turning a building description into an IFC model through a planned, checked workflow.
status: Prototype
period: '2026'
role: Author of the public code and visual material
repository: https://github.com/ngyathin16/ifc-gpt2.0
technologies: [Python, LangGraph, FastAPI, IfcOpenShell]
---

## The problem

A natural-language description leaves plenty of room for interpretation. Producing a building model also requires concrete geometry and structured IFC data. The useful engineering problem is connecting those two representations while making intermediate decisions and failures visible.

## The approach

The public repository separates intake and planning from IFC generation, checking, and repair. LangGraph organizes the workflow, deterministic building primitives generate the model, and a FastAPI service exposes it to a frontend. Hong Kong Modular Integrated Construction provides the domain context.

The repository contains automated test files and validation components. Their existence is useful evidence of the design, but current passing counts and performance results need a fresh run before publication.

## Contribution

Harold confirmed ownership of the repository's code and visual material during the portfolio interview. This case study describes the public prototype. Employment contributions and co-developed platforms are described separately in the experience section.

## What this version does not establish

The current modification flow regenerates a model rather than performing a precise edit to an existing element. The graph can export after the bounded repair budget is exhausted, so an exported file is not proof that every check passed. The included checks do not establish building-code compliance or certification.

These limits are useful discussion points: they show where planning, validation, and export contracts need to become stronger before relying on the system for real projects.

## Evidence

- [Repository](https://github.com/ngyathin16/ifc-gpt2.0)
- [Workflow graph](https://github.com/ngyathin16/ifc-gpt2.0/blob/main/agent/graph.py)
- [Export step](https://github.com/ngyathin16/ifc-gpt2.0/blob/main/agent/nodes/export.py)
- [Included IDS specification](https://github.com/ngyathin16/ifc-gpt2.0/blob/main/validation/ids/hk_code.ids)

Editorial status: working case-study content. Capture a current model screenshot and run the repository before publishing further outcome claims.
