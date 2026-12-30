# Crew-Based AI Wellness Coach

**Meghana Gandhi | AI Architecture · AI Engineering**

Personalised wellness applications involve interconnected ingredient, dietary, grocery, nutritional and budget considerations. This project explores how specialised AI agents, sequential task orchestration and multimodal tools can coordinate these responsibilities through structured outputs.

## Application Demo

| NourishBot — Recipe Generation | NourishBot — Nutritional Analysis |
| :---: | :---: |
| [![Image-based recipe generation](docs/images/wellness-recipe.png)](docs/images/wellness-recipe.png) | [![Image-based nutritional analysis](docs/images/wellness-analysis.png)](docs/images/wellness-analysis.png) |

[Watch NourishBot Application Demo](https://youtu.be/l4Hpy-CYtew)

## Engineering Journey

| Milestone | Engineering focus |
| --- | --- |
| [01 — Structured Multi-Agent Meal & Grocery Planning](#milestone-01--structured-multi-agent-meal--grocery-planning) | Progressive agent specialisation, task dependencies and structured planning. |
| [02 — NourishBot: Multimodal Wellness Application](#milestone-02--nourishbot-multimodal-wellness-application) | Purpose-specific crews, vision-language inference and application integration. |

## Milestone 01 — Structured Multi-Agent Meal & Grocery Planning

**Challenge:** Interdependent planning tasks require consistent ingredient quantities, dietary preferences, grocery cost estimates and nutritional information. Free-form outputs are difficult to reuse across subsequent tasks.

**Engineering contribution:**

- Implemented sequential CrewAI workflows with progressively specialised agents.
- Defined Pydantic output contracts for structured information exchange.
- Established explicit task dependencies and separated role and task configuration from Python orchestration using YAML.
- Integrated external search to support research tasks.

### Six-agent planning architecture

```mermaid
flowchart TD
    A["Meal · Servings · Budget · Dietary preferences"] --> B["1. Meal Planner & Recipe Researcher"]
    B --> C["2. Shopping Organizer"]
    C --> D["3. Budget Advisor"]
    D --> E["4. Nutrition Analyst"]
    E --> F["5. Leftover Manager"]
    F --> G["6. Report Compiler"]
    G --> H["Consolidated planning report"]
    B -. "Task context" .-> E
    C -.-> E
```

The diagram depicts sequential execution and the nutrition task's dependencies on the earlier meal, shopping and budget outputs.

### Progressive multi-agent experimentation

| Crew configuration | Capability introduced | Engineering rationale |
| --- | --- | --- |
| 1 agent | Structured meal planning | Establish a recipe and ingredient list. |
| 2 agents | Categorised grocery planning | Separate shopping responsibilities from meal planning. |
| 5 agents | Budget analysis, leftover management and reporting | Extend functional coverage through new specialist tasks. |
| 6 agents | Dedicated nutrition analysis | Add a domain-specific agent that consumes earlier planning context. |

### Selected recorded execution evidence

| Configuration | Observed output |
| --- | --- |
| 1 agent | Structured meal plan for four servings, including an ingredient list. |
| 2 agents | Categorised shopping list with quantities and estimated item costs. |
| 5 agents | Consolidated planning guide containing budget and leftover-management suggestions. |
| 6 agents | Structured nutritional estimates and suggested ingredient alternatives, with a separate vegetarian meal used for this run. |

**Evaluation scope:** These demonstrations establish expanding functional coverage, not a controlled accuracy, latency or cost benchmark. The final experiment uses different meal requirements.

### Python excerpt — Explicit task context

The nutrition task receives earlier outputs through an explicit dependency rather than relying on an unstructured conversation.

```python
context=[meal_planning_task, shopping_task, budget_task]
```

**Outcome:** The planning workflow evolves from a single responsibility into a modular six-agent system with structured information exchange.

## Milestone 02 — NourishBot: Multimodal Wellness Application

**Challenge:** Manual ingredient entry creates friction. Image-based recipe generation and nutritional estimation require different processing objectives.

**Engineering contribution:**

- Developed a reusable base crew with four specialist agents and custom tools.
- Used Llama 4 Maverick for image-based ingredient extraction and nutrient estimation.
- Used IBM Granite for dietary filtering.
- Implemented distinct recipe and analysis crews, selected explicitly in the Gradio interface instead of relying on an additional LLM routing decision.
- Used Pydantic schemas to support structured recipe and nutrient reports.

### Purpose-specific crew architecture

```mermaid
flowchart TD
    A["Image + optional dietary preferences"] --> B["Gradio: user selects workflow"]
    B --> C["Recipe crew"]
    B --> D["Analysis crew"]
    C --> E["Vision agent · Llama 4 Maverick"]
    E --> F["Dietary agent · IBM Granite"]
    F --> G["Recipe agent"]
    G --> H["Structured recipe ideas"]
    D --> I["Nutrient analysis agent · Llama 4 Maverick"]
    I --> J["Structured nutrient report"]
```

The recipe workflow executes three specialist agents sequentially. The analysis workflow uses a single specialist agent, avoiding unnecessary orchestration.

### Key engineering decisions

| Decision | Rationale |
| --- | --- |
| Explicit workflow selection | Predictable application routing without another model decision. |
| Model specialisation | Separate vision-language processing and dietary filtering responsibilities. |
| Shared crew configuration | Reuse agent definitions and tools across purpose-specific workflows. |
| Structured outputs | Convert crew results into application-friendly reports. |

### Python excerpt — Sequential crew execution

```python
return Crew(
    agents=agents,
    tasks=tasks,
    process=Process.sequential,
    verbose=True
)
```

**Outcome:** Two distinct application workflows demonstrate multimodal input handling, coordinated execution and structured report presentation.

**Evaluation scope:** The screenshots and video demonstrate application functionality. Image-based nutrition estimates, ingredient identification and dietary filtering have not been clinically or independently validated; the prototype is not a medical or dietary advice service.

## Technology Stack

Python · CrewAI · Pydantic · YAML · IBM Granite · Llama 4 Maverick · IBM watsonx.ai · Gradio

## Business Applicability

| Domain | Potential application |
| --- | --- |
| Digital wellness | Personalised meal-planning assistance and nutritional awareness. |
| Food retail & grocery | Ingredient-based recommendations and shopping assistance. |
| Budget-aware planning | Coordinated grocery cost estimation. |
| Sustainability | Leftover utilisation and food-waste reduction. |

These are potential applications of the architecture, not verified commercial deployment outcomes.

## About This Repository

This is a public engineering showcase of two implemented crew-based workflows. It includes selected architecture diagrams, implementation excerpts and recorded application evidence. Full source code, prompts, configurations, datasets and credentials are not distributed.

[LinkedIn](https://linkedin.com/in/meghana-gandhi24) · [GitHub](https://github.com/meghnagandhi24)
