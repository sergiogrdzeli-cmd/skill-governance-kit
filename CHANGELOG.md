# Changelog

All notable changes to this project will be documented in this file.

## [2.0.0] - 2026-01-13

### Added

#### Loom v2 — DSL for Agent Orchestration
- Token-optimized language for LLM agents (~50% reduction)
- Multi-agent primitives: @agent, >>, |{} &
- Trust integration: TN levels map to delegation modes
- Static verification with ^probe queries
- Full specification and cheatsheet

#### Trust Thermometer
- Dynamic delegation modes based on demonstrated performance
- Trust score formula: `T(t) = α × signal × stakes + (1-α) × T(t-1)`
- Four modes: HUMAN_ONLY → ASSIST → GATE → AUTONOMOUS
- Hysteresis to prevent oscillation
- Emergency brake on strong negative signals

#### Skill Distillation
- Bottom-up skill extraction from conversation history
- Five-stage pipeline: History → Tagging → Clustering → Extraction → Validation
- Automatic trigger phrase detection
- Quality criteria extraction from user corrections
- Pattern-based artifact template generation

#### Roles & Governance
- `15_roles_when_and_why.md` — When to introduce roles (3 triggers)
- `55_example_archipelago.md` — Complete HR-tech team governance example
- `role_passport_v2.yaml` — Enhanced role template with Trust integration
- `delivery_gate.yaml` — Client deliverable quality gates
- `audit_config.yaml` — Comprehensive audit trail configuration

#### Production-Ready Skill
- `dos-dashboard` skill with full implementation
  - SKILL.md with DOS/terminal aesthetic guidelines
  - PASSPORT.md with Trust Thermometer integration
  - Design system reference (ASCII art, colors, components)
  - React JSX templates
  - Golden prompts (8 test cases)
  - Negative prompts (9 cases)

#### Deployment Kit
- `deployment/` folder for Claude Projects
- `claude-project-instructions.md` — Ready-to-use instructions
- `knowledge-design-system.md` — DOS design tokens and components
- `dos-dashboard-template.jsx` — React template

### Changed
- README completely rewritten for clarity
- Documentation table updated with new docs
- Examples section expanded

## [1.0.0] - 2026-01-12

### Added
- Initial framework release
- Core documentation (overview, lifecycle, governance, security)
- Basic templates (role passport, skill passport, delegation matrix)
- Example roles (PR Reviewer, Incident Triage)
- Example skill (pr-review-standards)
- GitHub templates (issues, PRs, workflows)
- Validation script
