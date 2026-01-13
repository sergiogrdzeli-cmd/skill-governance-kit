# 🎯 Skill Governance Kit

**Operating system for AI-assisted work: Skills define capabilities, Trust controls autonomy, Roles ensure accountability.**

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Docs: CC BY 4.0](https://img.shields.io/badge/Docs-CC%20BY%204.0-green.svg)](https://creativecommons.org/licenses/by/4.0/)

---

## 🤔 What Problem Does This Solve?

AI assistants are powerful but chaotic:
- **No memory** of how you like things done
- **Inconsistent quality** across similar tasks
- **Unclear responsibility** when things go wrong
- **No audit trail** for compliance

This kit provides structure for AI-assisted work that scales from solo use to teams.

---

## 🧱 Three Building Blocks

| Layer | What It Does | When You Need It |
|-------|--------------|------------------|
| **Skills** | Define HOW AI performs tasks | Always |
| **Trust** | Control HOW MUCH autonomy AI gets | When quality matters |
| **Roles** | Define WHO is accountable | When team or clients involved |

```
Solo practitioner     →  Skills
+ Quality control     →  + Trust Thermometer  
+ Team collaboration  →  + Roles
+ Client deliverables →  + Delivery Gates
+ Compliance needs    →  + Audit Trail
```

---

## 🚀 Quick Start

### For Individual Use (5 minutes)

1. **Create a Claude Project** at [claude.ai](https://claude.ai)
2. **Copy** `deployment/claude-project-instructions.md` into Project Instructions
3. **Upload** `deployment/knowledge-design-system.md` to Project Knowledge
4. **Use it:**
   ```
   You: "Create a dashboard from this Excel file"
   Claude: [Creates professional Dropbox-style dashboard]
   ```

### For Teams (30 minutes)

1. Fork this repository
2. Define roles in `roles/` using `templates/role_passport_v2.yaml`
3. Configure delivery gates in `governance/` using `templates/delivery_gate.yaml`
4. Set up audit logging with `templates/audit_config.yaml`

---

## 📁 Repository Structure

```
skill-governance-kit/
├── docs/                    # Methodology & concepts
│   ├── 00_overview.md       # Start here
│   ├── 15_roles_when_and_why.md   # When to add roles
│   ├── 55_example_archipelago.md  # Complete team example
│   ├── 60_trust_thermometer.md    # Dynamic delegation
│   └── 70_skill_distillation.md   # Extract skills from history
│
├── loom/                    # DSL for agent orchestration
│   ├── SPEC.md              # Full language specification
│   ├── EXAMPLES.md          # Practical examples
│   └── CHEATSHEET.md        # Quick reference
│
├── templates/               # Ready-to-use templates
│   ├── role_passport_v2.yaml      # Role definition
│   ├── delivery_gate.yaml         # Client delivery workflow
│   ├── audit_config.yaml          # Audit trail setup
│   └── skill_passport.md          # Skill metadata
│
├── skills/                  # Example skills
│   └── dos-dashboard/       # Production-ready skill
│       ├── SKILL.md         # Instructions
│       ├── PASSPORT.md      # Metadata + Trust config
│       ├── references/      # Design system, components
│       └── tests/           # Golden & negative prompts
│
├── deployment/              # Ready for Claude Projects
│   ├── claude-project-instructions.md
│   ├── knowledge-design-system.md
│   └── dos-dashboard-template.jsx
│
└── roles/                   # Example role definitions
```

---

## 🌡️ Trust Thermometer

Skills earn autonomy through demonstrated performance:

```
HUMAN_ONLY → ASSIST → GATE → AUTONOMOUS
    ↑          ↑        ↑         ↑
  T<0.2     T<0.4    T<0.7     T≥0.7

Trust is hard to earn, easy to lose.
```

**How it works:**
- Start conservative (ASSIST mode)
- Each accepted output increases trust
- Rejections drop trust immediately
- Mode adapts automatically

See [60_trust_thermometer.md](docs/60_trust_thermometer.md)

---

## 🧬 Skill Distillation

Extract skills from your conversation history instead of writing from scratch:

```
History → Tagging → Clustering → Pattern Extraction → SKILL.md
```

**What gets extracted:**
- Trigger phrases (from your actual requests)
- Quality criteria (from your corrections)
- Output templates (from successful artifacts)
- Test cases (from real conversations)

See [70_skill_distillation.md](docs/70_skill_distillation.md)

---

## 👥 When to Add Roles

Roles add accountability overhead. Only introduce when you hit these triggers:

| Trigger | Problem Without Roles | What Roles Add |
|---------|----------------------|----------------|
| **Team + shared AI** | "Who configured this?" | Ownership, permissions |
| **Client deliverables** | "Who approved sending this?" | Sign-off gates |
| **Audit requirements** | "What happened when?" | Full traceability |

**Checklist:**
- [ ] More than 1 person using AI?
- [ ] Outputs go to external clients?
- [ ] Investors/compliance need audit trail?
- [ ] Had a "who did this?" incident?

**≥2 checks** → Add Roles. **0-1** → Skills + Trust is enough.

See [15_roles_when_and_why.md](docs/15_roles_when_and_why.md)

---

## 📖 Documentation

| Document | Purpose |
|----------|---------|
| [00_overview](docs/00_overview.md) | Core concepts |
| [15_roles_when_and_why](docs/15_roles_when_and_why.md) | When roles become necessary |
| [20_skill_lifecycle](docs/20_skill_lifecycle.md) | Draft → Beta → GA |
| [40_security](docs/40_security.md) | Threat model & checklist |
| [55_example_archipelago](docs/55_example_archipelago.md) | Complete team example |
| [60_trust_thermometer](docs/60_trust_thermometer.md) | Dynamic delegation |
| [70_skill_distillation](docs/70_skill_distillation.md) | Bottom-up skill extraction |

---

## 🔤 Loom v2 — DSL for Agent Orchestration

Loom is a domain-specific language optimized for LLM agents. It reduces token usage by ~50% while providing provable execution semantics.

**Core symbols:**
```
$node: args    Define function       >    Pipe data
!var           Commit to sink        ?    Guard/assert
@role TN       Agent + trust level   >>   Delegate
|{} &          Fork + join           ~    Log reasoning
```

**Example: Trust-routed skill**
```loom
$dashboard: input
  input > parse > !data
  T7 { !data > render > !out }
  T4 { !data > render > !d >> @human > !out }
  !out
```

See [loom/SPEC.md](loom/SPEC.md) and [loom/CHEATSHEET.md](loom/CHEATSHEET.md)

---

## 🎯 Example: dos-dashboard Skill

A production-ready skill included in this kit:

**Triggers:**
- "сделай дашборд", "create dashboard"
- "визуализация", "visualization"
- "инфографика", "infographic"

**Output:** React JSX artifacts with DOS/terminal aesthetic:
- ASCII box borders (╔═╗║╚╝)
- Monospace fonts
- Green-on-black color scheme
- Scanline effects
- Interactive filters

**Trust Integration:** Starts at GATE mode, earns AUTONOMOUS after consistent quality.

See [skills/dos-dashboard/](skills/dos-dashboard/)

---

## 🛠️ Templates

| Template | Use Case |
|----------|----------|
| `role_passport_v2.yaml` | Define team member permissions |
| `delivery_gate.yaml` | Quality gates for client work |
| `audit_config.yaml` | Compliance logging setup |
| `skill_passport.md` | Skill metadata & governance |

---

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Good first contributions:**
- New skill implementations
- Translations
- Additional templates
- Documentation improvements

---

## 📄 License

- **Documentation:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Code & Templates:** [Apache-2.0](LICENSE)

---

## 🙏 Acknowledgments

Built through extensive experimentation with AI-assisted workflows. Special thanks to everyone who shared their patterns and pain points.

---

**Ready to start?** → [docs/00_overview.md](docs/00_overview.md)

**Just want the dashboard skill?** → [deployment/](deployment/)

**Have questions?** → [Open an Issue](../../issues/new)
