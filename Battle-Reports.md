Got it 👍 — here’s the **full Markdown document** you can copy-paste straight into your GitHub wiki:  

```markdown
# Battle Report Structure

The **Battle Report** is a structured JSON object created by the `CombatManager` and sent to the database through the `GameLogger`.  
It captures both **turn-by-turn details** and a **battle summary**.

---

## Top-Level Layout

```jsonc
{
  "turns": [ /* array of turn data */ ],
  "summary": { /* battle summary data */ }
}
```

---

## 1. Turns (Detailed Exchange Log)

Each element in the `turns` array represents **one round of combat**.  
It records what action was taken, the result, and the current HP values.

```jsonc
{
  "turn_index": 1,
  "player_action": "attack",    // or "defend"
  "damage_dealt": 12,
  "player_hp": 85,
  "enemy_hp": 60,
  "timestamp": "2025-09-19T10:15:32Z"
}
```

**Fields:**

- `turn_index` → sequential counter starting from 1  
- `player_action` → `"attack"` or `"defend"` (the button pressed)  
- `damage_dealt` → integer value of damage inflicted this turn  
- `player_hp` / `enemy_hp` → hit points after the turn is resolved  
- `timestamp` → ISO8601 UTC timestamp when the action was taken  

---

## 2. Summary (Battle Metadata)

The `summary` object provides aggregate information about the battle.

```jsonc
{
  "start_time": "2025-09-19T10:15:00Z",
  "end_time": "2025-09-19T10:16:10Z",
  "duration_seconds": 70,
  "avg_action_delay": 3.5,
  "winner": "player"   // or "enemy"
}
```

**Fields:**

- `start_time` → UTC timestamp when the battle began  
- `end_time` → UTC timestamp when the battle ended  
- `duration_seconds` → total battle length in seconds  
- `avg_action_delay` → average time (in seconds) between player button presses  
- `winner` → outcome of the battle (`"player"` or `"enemy"`)  

---

## Storage Design

- The **summary** is stored in `game_events.event_data` (JSONB).  
- The **turns** are bulk-inserted into the `battle_turns` table, linked by `game_event_id`.  

This separation allows efficient querying:

- Aggregate queries use the summary JSONB.  
- Detailed analysis or replay uses the turn-level table.  

---

## Example Battle Report

```jsonc
{
  "turns": [
    {
      "turn_index": 1,
      "player_action": "attack",
      "damage_dealt": 8,
      "player_hp": 100,
      "enemy_hp": 92,
      "timestamp": "2025-09-19T10:15:05Z"
    },
    {
      "turn_index": 2,
      "player_action": "defend",
      "damage_dealt": 0,
      "player_hp": 96,
      "enemy_hp": 92,
      "timestamp": "2025-09-19T10:15:12Z"
    },
    {
      "turn_index": 3,
      "player_action": "attack",
      "damage_dealt": 12,
      "player_hp": 96,
      "enemy_hp": 80,
      "timestamp": "2025-09-19T10:15:20Z"
    }
  ],
  "summary": {
    "start_time": "2025-09-19T10:15:00Z",
    "end_time": "2025-09-19T10:15:45Z",
    "duration_seconds": 45,
    "avg_action_delay": 7.5,
    "winner": "player"
  }
}
```
```

---

Do you also want me to draft a **matching SQL schema doc snippet** for the `battle_turns` table so that your wiki shows both the payload structure and the DB table structure?