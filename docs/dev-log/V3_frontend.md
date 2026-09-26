# Project Overview

You are working on **SentinelAI** : a reusable, domain-agnostic FastAPI proxy that sits between callers and LLM providers and applies request/response guardrails and evaluation. 

# Document Purpose

This document defines the frontend for the **existing Sentinel AI project**.

Sentinel AI has already been developed through the previous version. The functionality currently present in the repository is the baseline for V3.

Coding agent must inspect and understand the existing UI implementation before making changes and must preserve existing working functionality unless a change is explicitly required by this specificatiaion.

## V3 is an upgrade of the exisitng product, not a greenfield rewrite

# 1. Core Development Principle

The fornend changes must be developed **over the existing codebase**.

Do not:

* rebuild entire Frontend from scratch
* replace working systems without justification
* remove existing features
* create a parallel implementation of functionality that already exists
* introduce unnecessary dependencies
* silently change public APIs
* silently change database schemas in destructive ways
* silently change authentication or authorization behavior


The frontend - UI/UX implementation is the source of truth.

Before implementing a Frontend change:

1. Inspect the existing implementation.
2. Identify what already exists.
3. Reuse existing components where appropriate.
4. Determine what must be extended.
5. Determine what must be refactored.
6. Preserve backward compatibility wherever practical.
7. Implement incrementally.
8. Test the existing functionality.
9. Test the new functionality.
10. Update documentation.

All rules in `CLAUDE.md` remain authoritative and apply to every instruction in this document.


# 2. V3 Non-Goals

The following are explicitly outside the scope of Sentinel's autonomous behavior.

Sentinel must NOT:

* automatically modify source code
* automatically apply patches
* automatically edit configuration
* automatically change infrastructure
* automatically deploy changes
* automatically commit code
* automatically push code to Git repositories
* automatically change production systems
* claim that a vulnerability has been fixed without verification

Sentinel provides recommendations.

The user decides whether and how to implement those recommendations.

# 5. Existing Functionality Is Protected

Before starting Frontend, identify all frontened functionality currently available in the repository.

Create a baseline inventory if one does not already exist.

The inventory should cover the forntend of:

* authentication
* dashboard
* existing navigation
* existing AI/security tests
* model integrations
* provider handling
* BYOK functionality
* managed inference functionality
* findings
* evidence
* reports
* project handling
* API
* SDK
* CLI
* database/storage
* local execution
* cloud functionality
* existing integrations
* existing tests

The frontend must preserve these capabilities.

If an existing frontend must change because of V3 architecture, document:

* current behavior
* required new behavior
* reason for change
* migration approach
* backward compatibility considerations
* tests covering the change


# 6. Frontend Development Rules

The Current frontend looks AI generated and completely AI made. It should look like a proper functional website.

Things that should not be present in the frontend, UI/UX:

- Hash gradients
- Lucide icons
- Pure white background
- rainbow coloring
- drop shadows
- 3 feature cards in a row
- emojis
- liquid glass
- em dashed
- inter/geist/space grotesk
- coloured left stripe
- fake testimonials
- bento grinds
- "its Not X, it's Y"
- checkmark bullets
- 3 pricing tiers
- so corner radius
- purple and black
- no skeleton loaders
- radial orbs
- got grids
- sparkle icons
- animated arrows
- no TOS
- no Privacy Policy
- hover animations
- neon colors
- basic pastel colors

## Non negotiable things in the frontend

- Skeleton loaders
- About the product page
- Installation guide for the product with terminal commands and how to use
- Reference From existing websites, online to see how production specific websites look like
- A page before login, with login and signup buttton on top side
- A proper landing page
- An interactive 3D style landing page
- A project walkthrough, either in a different page or on the main page, that will describe the project and tell why the product is usefull in a breif


# 7. Skills

- **UI/UX-pro-max**: Use this skill to develop the UI and UX by taking live examples and designing the entire website. Also use this skill to develop the UI/UX as well

- **Fronend-design** : The skill to design and refactor the frontend and do better desings

- **Humanizer Skill** : Humanize the entire content that is writen

- **SEO-optimizer** : Every content writen should be SEO optimized for the website

# 8. Before Development

- Make a proper plan before the development before designing frontend.
- Make sure nothing breaks from the exisitng flow and the frontend and backend integration

- The list of Skills that can also be used.