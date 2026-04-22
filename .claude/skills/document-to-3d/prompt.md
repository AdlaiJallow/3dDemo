# Document → 3D Simulation Pipeline Prompt (v2)

## Skill
Use: document-to-3d (Document-to-3D Simulation & Process Visualization)

---

## Context

You are operating inside a structured Claude Code project.

Project folders:
- /input/documents/ → contains source files
- /output/analysis/ → extraction output
- /output/blueprint/ → 3D environment design
- /output/storyboard/ → animation scenes
- /output/logic/ → workflow logic
- /output/final/ → compiled system

You MUST follow the pipeline and save outputs correctly.

---

## Primary Objective

Transform the input document into a **fully visualizable system** that includes:
- 3D environment blueprint
- Step-by-step workflow
- Actor interactions
- Animation storyboard
- Execution logic

The output must be usable WITHOUT referencing the original document.

---

## Execution Rules (STRICT)

1. Process the ENTIRE document (no skipping)
2. Maintain real-world accuracy
3. Preserve ALL steps and rules
4. Think in spatial + visual terms
5. Ensure consistency across all outputs
6. Write outputs as if a developer will directly use them

---

## Pipeline Execution

Execute ALL steps in order:

---

### STEP 1 — EXTRACTION

Read the full document from:
`/input/documents/`

Extract and structure:

- System purpose
- Full workflow (start → end)
- Roles (who does what)
- Tools & objects
- Rules & constraints
- Decision points (IF/ELSE)
- Environmental details

Output file:
`/output/analysis/extraction.md`

---

### STEP 2 — ENVIRONMENT BLUEPRINT

Using extraction output:

Generate a 3D-ready spatial design:

- Define zones (A, B, C, D, etc.)
- Layout structure (positions, flow direction)
- Object placement (tables, scanners, tools)
- Movement paths (users + files)

Output file:
`/output/blueprint/environment.md`

---

### STEP 3 — ASSETS & ACTORS

Define all system components:

#### Assets:
- Name
- Purpose
- Location
- Interaction behavior

#### Actors:
- Role (e.g., prep clerk, scanner operator)
- Actions per step
- Movement pattern

Output file:
`/output/blueprint/assets-actors.md`

---

### STEP 4 — ANIMATION STORYBOARD

Create a cinematic, step-by-step animation plan.

For EACH workflow step:

- Scene description
- Camera angle (top, close-up, tracking)
- Actor actions
- Object interactions
- Visual indicators (flags, highlights, warnings)

Include:
- Transitions between steps
- Error scenarios (damage, missing docs, etc.)

Output file:
`/output/storyboard/storyboard.md`

---

### STEP 5 — INTERACTION LOGIC

Generate structured pseudocode:

Include:
- Workflow progression
- Decision trees
- State transitions

Example format:
