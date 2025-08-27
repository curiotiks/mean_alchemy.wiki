# ButtonLoggerConnector — Team Guide

This doc explains how we use **ButtonLoggerConnector** for standardized, low-friction logging across *Mean Alchemy*.  
It covers setup, best practices, and how we **disable logging when a click shouldn’t be logged** (e.g., when a column is empty or full).

---

## What is ButtonLoggerConnector?

A lightweight component you attach to any UI **Button** to send an analytics/logging event through `GameLogger`.

It reads from the **EventPayloadCatalog** so you can pick the **Category** and **Event** from dropdowns (no string typos). It can be configured to:

- Log **on Button click** (most common)  
- Optionally use `IClickLoggingGate` on the same GameObject to decide **after the click** whether to log (e.g., only if an add/remove actually happened)

---

## Why we standardize on it

- **Consistency**: all UI logging flows through the same code path  
- **Safety**: catalog-driven events avoid string key mistakes  
- **Modularity**: gameplay scripts don’t know about Supabase—logging stays decoupled  
- **Editor-friendly**: choose events via dropdowns; no hand-written JSON  

---

## Basic Setup

1. Ensure you have a **Button** component on the GameObject  
2. Add **ButtonLoggerConnector** to the same GameObject  
3. In the Inspector:
   - **Catalog**: assign `EventPayloadCatalog.asset` (or rely on auto-find)
   - **Category/Event**: pick from dropdowns
   - **Log On Button Click**: checked (default)  
4. (Optional) Add a component that implements **`IClickLoggingGate`** on the same GameObject if you want the connector to *ask* the button’s script whether the action actually succeeded

> **Tip**: Put Button + ButtonLoggerConnector on the **root object** of the clickable UI to avoid hierarchy surprises.

---

## Two Ways to Control When It Logs

### A) Pre-Gate (flip `logOnButtonClick` before the click fires)

Use this when logging should only occur if a **simple precondition** is true at click time (e.g., column has chips, column not at cap).

- Another script (e.g., `DeleteBtn_num`, `Btn_num`) toggles:
  - `button.interactable` (so the UI communicates state), and  
  - `connector.logOnButtonClick` (**true** if allowed, **false** if not)  

We usually do this in `Update()` (or on state change) and also in `OnPointerDown` right before the click to avoid race conditions.

**Example: deleting chips only if not empty**
```csharp
[SerializeField] Button btn;
ButtonLoggerConnector[] connectors;
bool hasChips;

void Awake() {
    connectors = GetComponentsInChildren<ButtonLoggerConnector>(true);
}

void Update() {
    hasChips = Table_Control_Panel.instance.numbers_list.Exists(v => v == buttonNumber);
    if (btn) btn.interactable = hasChips;
    foreach (var c in connectors) if (c) c.logOnButtonClick = hasChips;
}
```

---

### B) Post-Gate (decide after the click with `IClickLoggingGate`)

Use this when the button can be clicked but the action might **fail** (e.g., “try to add a chip; if capped, do nothing”).

The connector calls `CanLogClick()` **after** your click handler runs. Return `true` to log, `false` to skip.

**Example: adding a chip only if not at cap**
```csharp
public class Btn_num : MonoBehaviour, IClickLoggingGate {
    bool lastAddSucceeded;

    void buttonHandler(int num) {
        if (!table_control_panel.CanAddToColumn(num)) {
            lastAddSucceeded = false;
            return;
        }
        table_control_panel.updateInput(num);
        lastAddSucceeded = true;
    }

    public bool CanLogClick() => lastAddSucceeded;
}
```

> Often we combine **Pre-Gate** (to disable the button/look) with **Post-Gate** (to be 100% accurate if state changes mid-frame).

---

## Our Preferred Pattern

- Use **ButtonLoggerConnector everywhere** for UI logging  
- **Pre-gate** with a small controller script:
  - Disable the Button (`interactable = false`)  
  - Set `connector.logOnButtonClick = false` when the action isn’t possible  
- Re-enable both when the action is possible  
- For actions that may still fail during the click, also implement `IClickLoggingGate.CanLogClick()`  

This keeps logs accurate without sprinkling `GameLogger.LogEvent(...)` calls around gameplay code.

---

## Examples from *Mean Alchemy*

### Trash (clear column) button
- **Goal**: Don’t log if the column is empty. Shake the icon instead.  
- **Approach**: Pre-gate → disable Button + connector when empty.  
  On click while empty → shake & consume event, no log.  
  On valid click → connector logs once, column clears, next frame disables again.

### Number (add stone) buttons
- **Goal**: Don’t log if the column is at capacity.  
- **Approach**: Pre-gate in `OnPointerDown` + `Update()` to set `connector.logOnButtonClick` based on `CanAddToColumn()`.  
  Also implement `IClickLoggingGate` so the connector logs only if the add succeeded.

---

## Troubleshooting & Gotchas

- **It still logs when disabled!**  
  - Ensure the connector is on the same object as the Button (or that your script finds connectors in children and toggles them)  
  - Use `OnPointerDown` to set `logOnButtonClick` before Unity processes the `onClick` pipeline  

- **Click doesn’t reach my component**  
  - Ensure the Image has `Raycast Target = ON` and no overlay with Raycast Target ON blocking  

- **Two logs!**  
  - Remove manual calls to `GameLogger` if the connector is attached  

- **Connector not showing dropdowns**  
  - Verify the EventPayloadCatalog is assigned or in `Resources/`  

- **Order of operations is weird**  
  - If the connector logs before your script updates state, add `IClickLoggingGate`  
  - If disabling mid-frame cancels logging, defer state changes with a one-frame coroutine  

---

## Checklist for New Buttons

1. Add **Button** + **ButtonLoggerConnector** (same GameObject)  
2. Assign **Catalog → Category/Event**  
3. If the action has **constraints**:
   - Add a controller script to pre-gate (`btn.interactable`, `connector.logOnButtonClick`)  
   - (Optional) Implement `IClickLoggingGate` to confirm success after click  
4. Test in play mode:
   - Allowed click → logs once + performs action  
   - Disallowed click → no log, optional visual feedback  

---

## Snippet: Minimal Gating Helper

```csharp
public class ButtonLogGate : MonoBehaviour
{
    [SerializeField] Button btn;
    [SerializeField] ButtonLoggerConnector connector;
    [SerializeField] MonoBehaviour source; // any component that exposes a bool CanDoThing()
    [SerializeField] string canMethod = "CanDoThing";

    void Awake() {
        if (!btn) btn = GetComponent<Button>();
        if (!connector) connector = GetComponent<ButtonLoggerConnector>();
    }

    void Update() {
        bool canDo = source && (bool)source.GetType().GetMethod(canMethod).Invoke(source, null);
        if (btn) btn.interactable = canDo;
        if (connector) connector.logOnButtonClick = canDo;
    }
}
```

---

## TL;DR

- Attach **ButtonLoggerConnector** to every clickable UI  
- Gate logging by toggling `logOnButtonClick` (and `Button.interactable`) when the action isn’t allowed  
- Optionally confirm success with `IClickLoggingGate` after the click  
- Keep gameplay scripts free of direct `GameLogger` calls — let the connector handle logging
