# BI Solution Architect Prompt Builder Skill

An interactive onboarding wizard designed to help users dynamically compile a rich-context BI solution architecture prompt. Instead of manual configuration, it interviews the user step-by-step and populates industry-specific defaults for business models, technical stacks, paths, and user roles.

---

## 🚀 Installation

To install this skill directly into your AI agent workspace, run the following command from the root of your workspace:

```bash
npx skills@latest add EmmanuelEtoabasi/bi-prompt-builder
```

This command will:
1. Download the skill files and defaults.
2. Structure them inside your `.agents/skills/bi-prompt-builder` directory.
3. Automatically update `skills-lock.json` in your workspace.

---

## 🛠️ How it Works

The skill implements a **Dynamic Inference Engine** across 5 sequential conversational steps:

1. **Step 1: Industry Seed Lookup**: Asks for your Company Name and Industry Sector to load context-appropriate defaults.
2. **Step 2: Profile & Operating Model**: Offers tailored operating models, revenue mixes, and business scales.
3. **Step 3: Path & Horizon Directives**: Recommends either Path A (Bottom-Up) or Path B (Top-Down) and a starting horizon (Strategic, Operational, or Analytical).
4. **Step 4: Infrastructure & Tech Stack**: Recommends default data sources (e.g., PostgreSQL, Stripe, Shopify) and an analytics stack (e.g., dbt, Snowflake, PowerBI).
5. **Step 5: Audience & Adoption Goals**: Proposes key decision-maker roles and adoption goals for the BI implementation.

---

## 📦 Files in the Repository

- **[SKILL.md](SKILL.md)**: Contains the startup protocol, conversational rules, logic gates, and the assembly template.
- **[DEFAULTS.md](DEFAULTS.md)**: A lookup database containing business, pathing, infrastructure, and audience defaults for various industries (such as SaaS, Retail, Logistics, Renewable Energy, and more).
