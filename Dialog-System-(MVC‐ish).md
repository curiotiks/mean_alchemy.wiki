## 1) Purpose
Provide a lightweight, modular dialog flow for *Mean Alchemy* (Unity 2022.1.7f1) that supports:
- **Linear lines** with a Next button
- **Simple branching choices** with buttons  
…while keeping UI, logic, and content cleanly separated so it’s easy to style, test, and extend later (conditions, logging, or a node graph).

---

## 2) Architecture (MVC-ish)

- **Model:** `ConversationAsset` (ScriptableObject with steps)
- **View:** `DialogUI` (renders the panel: speaker name, line text, Next/choices)
- **Controller:** `DialogController` (opens/closes panel, tells the View what to show, wires button callbacks)
- **Flow (orchestrator):** `ConversationRunner` (decides *what’s next* by walking the `ConversationAsset`)

> Mental model: **UI paints (View), Controller drives, Runner decides the route, Model stores the words.**


```mermaid
flowchart TB
  M[Model-ConversationAsset]
  R[Flow / Runner-ConversationRunner]
  C[Controller-DialogController]
  V[View-DialogUI on DialogPanel]

  M -- "steps (data)" --> R
  R -- "decides next" --> C
  C -- "opens panel & binds callbacks" --> V
```

---

## 3) What each script does (quick bullets)

**ConversationAsset (Model)**
- Stores the dialog content as an ordered list of **steps**
- Each step is either:
  - a **line** (speaker + text + `nextIndex`), or
  - a **choice** prompt (speaker + text + list of buttons that jump to step indices)
- No logic—just data

**ConversationRunner (Flow)**
- Holds the current step index and **advances** the conversation
- For a line: asks the Controller to show it; on Next, moves to `nextIndex` or ends
- For choices: builds the buttons; each click jumps to the target step or ends
- Owns **what comes next**; never touches UI directly

**DialogController (Controller)**
- Opens/closes the dialog panel
- Tells the View to show a **line** (with Next) or **choices**
- Wires the button callbacks provided by the Runner
- Optionally disables player movement while dialog is open
- Optional default UI focus for keyboard/gamepad

**DialogUI (View)**
- Pure presentation on the **DialogPanel**:
  - Show/hide the panel
  - Set speaker name and line text
  - Show/hide the **Next** button
  - Clear and spawn **choice** buttons
  - Bind click listeners (provided by Controller)
- No decisions about conversation flow

**Prefabs**
- **DialogPanel**: contains `SpeakerName`, `LineText`, `ChoicesGroup`, `NextButton`
- **ChoiceButton**: reusable button style for response options

---

## 4) How to assemble it in Unity (step-by-step)

**A. Prerequisites**
- TextMeshPro Essentials imported
- An `EventSystem` in the scene
- Use your existing `UI_Canvas` (Screen Space – Overlay)

**B. Build or place the UI prefab**
- Under `UI_Canvas`, add **DialogPanel** with this structure:
  - `Content` (Vertical Layout Group + padding)
    - `SpeakerName` (TMP Text)
    - `LineText` (TMP Text)
    - `ChoicesGroup` (inactive by default; Vertical Layout Group + Content Size Fitter)
    - `NextButton` (Button with TMP child)
- Keep **DialogPanel inactive** by default

**C. Add the View**
- On **DialogPanel**, add **`DialogUI`**
- Assign references in the Inspector:
  - `panel` → DialogPanel root
  - `speakerName` → SpeakerName
  - `lineText` → LineText
  - `nextButton` → NextButton
  - `choicesGroup` → ChoicesGroup
  - `choiceButtonPrefab` → ChoiceButton prefab

**D. Add Controller + Runner**
- Create an empty GameObject **DialogSystem**
  - Add **`DialogController`**
    - Assign `ui` → the `DialogUI` on DialogPanel
    - (Optional) assign your player movement script to temporarily disable
    - (Optional) assign a default focus object (e.g., NextButton)
  - Add **`ConversationRunner`**
    - Assign `controller` → the `DialogController` above
    - Assign `conversation` → a `ConversationAsset` you’ll create next

**E. Author your conversation**
- Create a **`ConversationAsset`** (Right-click → Create → Dialog → Conversation)
- Fill a few steps:
  - Lines with `nextIndex` to continue or `-1` to end
  - Choice prompts with labeled options that jump to target step indices

**F. Trigger it from gameplay**
- In your NPC collision script, when colliding with the Player:
  - **Call** the Runner’s `Begin()` (e.g., locate the `ConversationRunner` in the scene and start it)
- The Runner will:
  - Ask the Controller to open the panel and render the first step
  - Advance on **Next** or **choice** clicks
  - Call the Controller to **End** (close) when a step targets `-1`

**G. Quick test checklist**
- DialogPanel shows on collision
- **Next** advances lines; **choices** jump to the correct step
- Dialog closes at the end; player control resumes (if you chose to disable it)

**Common gotchas**
- Panel doesn’t show → Controller’s `ui` not assigned, or DialogUI’s `panel` reference missing
- Next does nothing → The line’s callback wasn’t bound (ensure you’re using the provided Controller/Runner)
- Choices don’t appear → `choicesGroup` / `choiceButtonPrefab` not assigned, or layout components missing
- Collision not firing → Check Player tag and 2D collider/Rigidbody setup (trigger vs collision)

---

**Unity:** 2022.1.7f1  
**Dependencies:** TextMeshPro (Essentials)  
**Scope:** Linear lines + simple branching; easy to extend with conditions/logging later