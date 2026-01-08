# VectorShift Frontend Technical Assessment – Complete Guide

This document summarizes the **entire discussion** and provides a **clear, end‑to‑end guide** to complete the VectorShift Frontend Technical Assessment in a **clean, scalable, and interview‑ready** way.

---

## Assessment Overview

**Tech Stack**
- Frontend: **JavaScript + React**
- Backend: **Python + FastAPI**

**Parts**
1. Node Abstraction
2. Styling
3. Text Node Logic
4. Backend Integration

Goal: Build a **scalable, well‑designed AI workflow UI** with clean frontend architecture and a simple backend integration.

---

## Part 1: Node Abstraction

### What “Node Abstraction” Means

> Centralize shared node logic (layout, styling, handles) into a reusable base component so new node types can be created via **configuration**, not copy‑paste.

In short:
> **Build nodes by configuration, not duplication.**

---

### Why This Matters
- VectorShift builds **node‑based AI workflows**
- Node count will grow (10 → 50 → 100+)
- Abstraction enables **fast iteration + consistent UI**

---

### Recommended Architecture

```
/frontend/src/
 ├─ nodes/
 │   ├─ BaseNode.jsx
 │   ├─ InputNode.jsx
 │   ├─ OutputNode.jsx
 │   ├─ LLMNode.jsx
 │   ├─ TextNode.jsx
 │   └─ (new nodes)
```

---

### BaseNode Responsibilities
- Common container UI
- Title/header
- Shared styling
- Dynamic handle rendering
- Accept custom content via `children`

Conceptual API:
```
<BaseNode
  title="Node Title"
  inputs={[{ id: "input1" }]}
  outputs={[{ id: "output1" }]}
>
  {/* Custom content */}
</BaseNode>
```

---

### Specialized Nodes
Each node file should:
- Be **small (10–20 lines)**
- Only define:
  - Title
  - Handles
  - Inner content

No layout duplication.

---

### Five New Demo Nodes (Suggested)
1. Number Input Node
2. Boolean Switch Node
3. API Call Node
4. Conditional Node (true/false outputs)
5. Delay / Timer Node

Purpose: **show how fast new nodes can be created**.

---

### Success Checklist
- No repeated layout code
- Handles rendered dynamically
- Styles controlled from one place
- New node creation < 5 minutes

---

## Part 2: Styling

### What They’re Testing
- Design system thinking
- Visual consistency
- Readability for complex UIs

> Clarity > Flashiness

---

### Styling Strategy
Choose **one approach** and stay consistent:
- ✅ Tailwind CSS (recommended)
- CSS Modules
- styled-components

---

### Design Direction
- Neutral light/dark theme
- Subtle borders or shadows
- One accent color
- Clean typography

Think: **Professional AI product UI**.

---

### Components to Style

#### 1. Nodes (Most Important)
- Card-like layout
- Title bar
- Rounded corners
- Clear handle visuals

#### 2. Canvas
- Subtle background (grid or neutral)
- Not pure white

#### 3. Inputs & Controls
- Consistent padding
- Clear focus states
- Uniform font sizing

#### 4. States
- Hover
- Selected node
- Disabled
- Error

---

### Design System Thinking
Create informal tokens:
- Spacing scale (4 / 8 / 12 / 16)
- Font hierarchy
- Color variables

Centralize styles in `BaseNode` and shared components.

---

## Part 3: Text Node Logic

### Goal
Enhance the **Text Node** with:
1. Auto‑resizing text input
2. Dynamic variables → dynamic input handles

---

### 1. Auto‑Resizing Text Node

Behavior:
- Textarea grows with content
- Node grows automatically
- No internal scrollbars

Approach:
- On text change:
  - Reset height
  - Set height = `scrollHeight`

Result: Better typing visibility and UX.

---

### 2. Variable Detection Logic

Users can write:
```
Hello {{ userName }}, score: {{score}}
```

Each `{{variable}}`:
- Must be a **valid JavaScript variable name**
- Creates an **input handle on the left**

---

### Variable Parsing

Use regex to:
- Detect `{{ }}` blocks
- Validate JS identifiers

Conceptual pattern:
```
{{ someVariable }}
```

Steps:
1. Extract variables
2. Remove duplicates
3. Store in state
4. Render handles dynamically

---

### Handle Lifecycle
- Add variable → handle appears
- Remove variable → handle disappears
- Duplicates → single handle
- Invalid names → ignored

---

### UX Enhancements (Optional but Strong)
- Evenly spaced handles
- Variable label near handle
- Smooth resize transitions
- Placeholder hint:
  > Use {{variableName}} to create inputs

---

### Interview Explanation (Strong Answer)
> “I treat the Text node as a template. I parse the text for valid JavaScript-style placeholders, store them as reactive state, and dynamically generate input handles. The textarea auto-resizes using scrollHeight to maintain visibility.”

---

## Part 4: Backend Integration

### Objective
Connect frontend pipeline → backend → user feedback.

---

### Flow
1. User builds pipeline
2. Clicks **Submit**
3. Frontend sends nodes + edges
4. Backend:
   - Counts nodes
   - Counts edges
   - Checks DAG
5. Frontend shows result alert

---

### Frontend (`submit.js`)
- POST request to `/pipelines/parse`
- Send `{ nodes, edges }`
- Use async/await
- Handle success + error

---

### Backend (`main.py`)

#### Responsibilities
- Accept nodes & edges
- Count:
  - `num_nodes = len(nodes)`
  - `num_edges = len(edges)`
- Validate DAG

---

### DAG Validation
Use **topological sort (Kahn’s Algorithm)**:
- Build adjacency list
- Track in-degrees
- Remove nodes with 0 in-degree
- If all nodes processed → DAG

Edge cases:
- Empty graph → DAG
- Self-loop → NOT DAG
- Simple cycle → NOT DAG

---

### Response Format (Exact)
```
{
  "num_nodes": int,
  "num_edges": int,
  "is_dag": bool
}
```

---

### Frontend Alert (User-Friendly)
Example:
```
Pipeline Summary
Nodes: 5
Edges: 4
Valid DAG: Yes ✅
```

---

## README (Very Important)

Include sections:
- Overview
- Tech stack
- Architecture decisions
- Trade-offs
- How to run

Example line:
> “I introduced a BaseNode abstraction to centralize layout, styling, and handle logic, enabling new node types to be created with minimal boilerplate.”

---

## Final Evaluation Criteria (Implicit)

VectorShift is asking:
> “Can we trust this person to build UI for AI workflows independently?”

You score high if your solution shows:
- Clean abstractions
- Scalable patterns
- Thoughtful UX
- Correct backend logic
- Clear communication

---

## Final Advice

- Don’t over‑engineer
- Don’t leave TODOs
- Keep everything readable
- Make it feel like a **real product**, not an assignment

If this guide is followed, the submission will feel **senior, cohesive, and production‑ready**.

