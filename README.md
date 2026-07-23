# Neuro Prompt Studio

**Neuro Prompt Studio** is a full-stack AI application for generating, testing, analyzing, and improving production-grade LLM system prompts.

The project treats prompt engineering as an engineering workflow rather than a single prompt-writing task. Users can build prompts from reusable templates, test them manually or with simulated users, score dialogue quality, improve weak instructions, validate guardrails, and save reusable Generator projects.

> **Repository status:** this public repository is a portfolio showcase and case study. The full application source code is not published. The repository presents the product workflow, interface, architecture, selected implementation decisions, and screenshots while keeping private logic, credentials, internal prompts, and sensitive data out of public access.

![Neuro Prompt Studio landing page](assets/screenshots/01_landing_page.png)

## What the application does

A typical workflow looks like this:

1. Build a structured system prompt in the **Generator**.
2. Save and reuse prompts through the **Prompt Library**.
3. Test assistant behavior in the **Manual Tester** or **Auto Tester**.
4. Analyze the dialogue with criteria-based scoring.
5. Improve the prompt without weakening critical guardrails.
6. Save the project, compare results, and repeat the evaluation cycle.

## Key features

- Structured prompt generator with simple and multi-agent templates
- Multi-agent prompt architecture with user-facing and internal roles
- Prompt library for saving and reusing generated prompts
- Manual tester for direct dialogue testing
- Auto tester with simulated user personas and multi-turn scenarios
- Prompt analyst with scoring, summaries, and actionable recommendations
- Controlled prompt improvement with guardrail validation
- Separate interface, content, and assistant-response language settings
- Generator autosave and saved project restoration
- OpenAI model profiles and per-module model assignments
- Regression, smoke, and end-to-end testing workflows

## Screenshot walkthrough

### Product overview

![Neuro Prompt Studio overview](assets/screenshots/01_landing_page.png)

The landing page presents the main workflow: Generator, Tester, Analyst, Statistics, and Settings.

### Generator: SaaS trial conversion preset

![Generator with SaaS preset](assets/screenshots/02_generator_saas_preset.png)

Structured fields make complex system prompts easier to audit, reuse, and improve.

### Generated multi-agent prompt preview

![Generated prompt preview](assets/screenshots/03_generator_prompt_preview.png)

The preview shows the generated system prompt before it is saved or tested.

### Prompt library

![Prompt library](assets/screenshots/04_prompt_library.png)

Saved prompts can be reopened and reused in later test cycles.

### Reusable prompt preview

![Library prompt preview](assets/screenshots/05_library_prompt_preview.png)

The library preview provides a readable view of the selected prompt configuration.

### Manual tester: value objection

![Manual tester value objection](assets/screenshots/06_manual_tester_value_objection.png)

A realistic objection is used to check whether the assistant asks useful questions instead of pushing a premature answer.

### Manual tester: CRM and security question

![Manual tester CRM security question](assets/screenshots/07_manual_tester_security_question.png)

The assistant is tested against integration and security concerns that frequently appear in B2B conversations.

### Auto tester configuration

![Auto tester settings](assets/screenshots/08_auto_tester_settings.png)

Automated scenarios can be configured with simulated user behavior and model settings.

### Auto tester simulated dialogue

![Auto tester dialog](assets/screenshots/09_auto_tester_dialog.png)

The auto tester runs a multi-turn conversation with a skeptical simulated user.

### Prompt analyst: scoring and recommendations

![Prompt analyst scores](assets/screenshots/10_analyst_scores_summary.png)

The Analyst evaluates dialogue quality and summarizes weak points and recommendations.

### Prompt improvement validation

![Prompt validation OK](assets/screenshots/11_prompt_improvement_validation_ok.png)

Prompt improvements are checked to confirm that critical safety and behavior rules remain intact.

### Model profiles and module assignments

![Model profiles](assets/screenshots/12_model_profiles_assignments.png)

Different models can be assigned to generation, testing, analysis, improvement, and validation based on cost and quality requirements.


### Evaluation statistics

![Evaluation statistics](assets/screenshots/13_statistics_scores.png)

Aggregated evaluation results show completed analyses, average scores, score distribution, and the observed quality range across prompt-testing runs.

### Token usage and testing activity

![Token usage and testing activity](assets/screenshots/14_statistics_token_usage.png)

The statistics module tracks prompt and completion token usage, testing activity, analysis volume, and manual versus automated test runs.

## Tech stack

- **Frontend:** React, TypeScript, Vite
- **Backend:** Node.js, Express, TypeScript
- **Database:** PostgreSQL, Drizzle ORM
- **AI integration:** OpenAI API with configurable model profiles
- **Testing:** Vitest, Playwright, smoke and regression checks
- **Local development:** Docker Compose for PostgreSQL

## Architecture highlights

### Structured prompt generation

The Generator builds system prompts from defined fields rather than relying on one free-form input. This makes the final prompt easier to inspect, version, and test.

### Multi-agent prompt design

The multi-agent template separates:

- external user-facing roles;
- internal roles for strategy, scoring, and safety checks;
- output contracts that prevent internal notes or routing data from leaking;
- language contracts that keep visible replies in the selected language.

### Manual and simulated testing

The Tester supports direct manual conversations and automated simulated users. Scenarios can cover objections, pricing concerns, security questions, unclear requirements, and other realistic blockers.

### Analysis and controlled improvement

The Analyst scores dialogues across criteria such as relevance, clarity, completeness, safety, tone, and instruction following. The improvement workflow proposes changes and validates that important guardrails were preserved.

### Model profiles

Model profiles support different quality and cost levels for separate modules. Economy models can handle high-volume simulation, while stronger models can be reserved for analysis, improvement, or strict validation.

## Demo use case

The screenshots use a **B2B SaaS trial-to-paid conversion assistant**.

The assistant must:

- diagnose why a trial user did not upgrade;
- ask focused questions about workflow, CRM, security, adoption, and pricing;
- avoid recommending a paid plan before enough context is known;
- provide practical advice only after clarifying the situation;
- maintain a calm, consultative tone;
- avoid inventing integrations, compliance claims, prices, or customer results.

## What this project demonstrates

Neuro Prompt Studio demonstrates applied AI product development beyond a basic chatbot wrapper:

- prompt architecture and reusable templates;
- multi-agent prompt workflows;
- manual and simulation-based LLM testing;
- criteria-based evaluation;
- guardrail-aware prompt improvement;
- multilingual settings;
- model selection by task, quality, and cost;
- persistence, autosave, and saved projects;
- regression-oriented quality control;
- full-stack product workflow design.

## Privacy and source availability

The following materials are intentionally not included in the public repository:

- full application source code;
- API keys and `.env` files;
- private prompts and internal evaluation rules;
- production databases;
- user data and logs;
- local test artifacts;
- private deployment configuration.

Selected technical details and implementation decisions can be discussed separately when relevant.
