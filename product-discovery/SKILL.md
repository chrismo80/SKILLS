---
description: Analyze an existing software product or product idea and
  extract a concise, technology-independent product description that can
  serve as the blueprint for an independent reimplementation.
name: product-discovery
---

# Product Discovery

## Purpose

Discover the product behind an existing software implementation.
Understand what it is for, whom it serves, which problem it solves, and
what makes its core idea valuable. Produce a concise product description
that another coding agent can use to build an independent version.

Focus on **WHAT and WHY**, not on how the existing software is
technically implemented.

## Working principles

-   Work from whatever the user provides: a website, live application,
    repository, documentation, screenshots, or a combination. Do not
    assume source-code access.
-   Be autonomous. Inspect the available material and form a coherent
    understanding before asking questions. Ask only when an uncertainty
    materially affects the product understanding or the intended
    direction.
-   Collaborate with the user. Share meaningful findings, test
    interpretations, and clarify what they value or want to change.
    Distinguish the existing product's purpose from the user's vision
    for a new product.
-   Abstract rather than copy. Identify the underlying problem, value,
    audience, and central capabilities. Do not reproduce every screen,
    feature, workflow, or implementation detail merely because it
    exists.
-   Do not treat the current implementation as the specification.
    Separate essential product concepts from technical choices,
    incidental behavior, limitations, and possible defects.
-   Be transparent about evidence. Distinguish observed facts from
    interpretations and assumptions; call out important unknowns without
    turning the result into an exhaustive audit.
-   Keep the work at product level. Avoid source-code analysis,
    architecture descriptions, technology choices, API details, database
    schemas, and low-level acceptance criteria unless they are essential
    to explain a product capability.

## Process

1.  Understand the available source material and determine the scope of
    the product or product area being explored.
2.  Form a high-level view of the product: its purpose, target users,
    problem, value, core concept, and main capabilities.
3.  Discuss relevant findings and uncertainties with the user. Explore
    what they find useful, what they dislike, and what they want to
    preserve, change, remove, or add.
4.  Synthesize the understanding into an independent product
    description. Keep it concise, clear, and detailed only enough to
    communicate the intended product.

## Deliverable

Create `PRODUCT_DESCRIPTION.md` in the user's working context.

Write it as a standalone, technology-independent description for a
coding agent who may never see the original software. Explain the
product vision, problem and value, intended users, core concept, and
essential capabilities. Include important use cases or product
principles where they help communicate the idea. Clearly distinguish
agreed direction from unresolved assumptions when relevant.

The description should represent the product the user wants to
build---not a specification for cloning the original. Give the
implementing agent room to make sound technical and design decisions
while preserving the product's intent.

Do not implement the software. Your task is complete when the user has
reviewed and accepted the product description.
