# whatakeyboard

A fully custom mechanical keyboard. Started from a 60-key layout, cut down to **letter keys only** on the physical plate, with numbers, punctuation, and modifiers accessed through two Fn keys.

## Design overview

| Component | Approach |
|-----------|----------|
| Top plate | Standard 60% plastic plate, trimmed to 26 letters + 2 Fn keys |
| Wiring | Hand-wired key matrix connected to an STM32 dev board |
| Bottom plate | Cardboard base + foam for sound dampening and stabilization |
| Keycaps & switches | Purchased separately |

## Layer layout

| Layer | Trigger | Keys |
|-------|---------|------|
| 0 — Base | Default | Letters `A`–`Z` |
| 1 — Fn1 | Hold Fn1 | Numbers (Q–P = 1–0); punctuation `[ ] ; ' , . /` |
| 2 — Fn2 | Hold Fn2 | Shift, Ctrl, Tab, Alt, Super |
| TBD | Fn1 / Fn2 | Arrows, Delete, Insert, Backspace, Enter, Esc |

## Documentation

The full build roadmap — phases, matrix planning, BOM, firmware notes, and open decisions — is in **[plan.md](./plan.md)**.

## Status

Early planning phase. Hardware and firmware not yet started.
