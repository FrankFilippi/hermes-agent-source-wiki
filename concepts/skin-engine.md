---
title: Skin Engine (Skin/Theme)
created: 2026-04-10
updated: 2026-04-10
type: concept
tags: [cli, theme, customization]
sources: [hermes_cli/skin_engine.py]
---

# Skin Engine

## Overview

The visual appearance of the Hermes CLI is entirely YAML-driven. Users can customize colors, spinner animations, and branding copy without modifying code.

## Skin File Structure

Skin files live in `~/.hermes/skins/*.yaml`. All fields are optional, and missing values are inherited from the `default` skin.

```yaml
name: mytheme
description: Custom theme

colors:
  banner_border: "#CD7F32"     # Banner border
  banner_title: "#FFD700"      # Banner title
  banner_accent: "#FFBF00"     # Section title
  ui_accent: "#FFBF00"         # UI accent color
  ui_ok: "#4caf50"             # Success
  ui_error: "#ef5350"          # Error
  ui_warn: "#ffa726"           # Warning
  prompt: "#FFF8DC"            # Input prompt
  response_border: "#FFD700"   # Response box border

spinner:
  waiting_faces: ["(⚔)", "(⛨)"]
  thinking_faces: ["(⌁)", "(<>)"]
  thinking_verbs: ["forging", "plotting"]
  wings: [["⟪⚔", "⚔⟫"], ["⟪▲", "▲⟫"]]

branding:
  agent_name: "My Agent"
  welcome: "Welcome!"
  goodbye: "Bye! ⚕"
  response_label: " ⚕ Response "
  prompt_symbol: "❯ "
```

## Switching Skins

```bash
/skin mytheme          # Switch within a session
hermes config set display.skin mytheme  # Persist the configuration
```

## Each Profile Can Have a Different Skin

Skin files live in each profile's `skins/` directory, so different profiles can use different visual themes.

## Related Pages

- [[configuration-and-profiles]] — Profile system (each profile has its own skins directory)
- [[cli-architecture]] — CLI architecture

## Key Source

- `hermes_cli/skin_engine.py` — Skin loading, inheritance, and rendering
