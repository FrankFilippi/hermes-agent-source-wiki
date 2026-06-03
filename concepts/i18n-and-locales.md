---
title: i18n Internationalization and Multi-Language Architecture
created: 2026-05-20
updated: 2026-05-20
type: concept
tags: [i18n, locales, ux]
source_files:
  - agent/i18n.py
  - locales/
verified_against: hermes-agent HEAD (2026-05-20)
---

# i18n Internationalization (v0.13.0)

`agent/i18n.py` + `locales/*.yaml` introduce a **thin-slice** internationalization — translating only "the static strings that Hermes itself displays to the user", leaving agent output, logs, and stack traces untouched.

## 1. Design Principle: Thin Slice

Direct quote from the source comment (`agent/i18n.py:1-20`):

> Scope (thin slice, by design): only the highest-impact static strings shown to the user by Hermes itself —— approval prompts, a handful of gateway slash command replies, restart-drain notices. **Agent-generated output, log lines, error tracebacks, tool outputs, and slash-command descriptions all stay in English.**

**Why thin?**

| Not translated | Rationale |
|--------|------|
| Agent output | the LLM adapts to the user's language, not decided by Hermes |
| Log lines | for developers; English is easier to grep |
| Tool output | same as above, and mostly structured data |
| Error tracebacks | Python's own; Hermes shouldn't intercept them |
| Slash-command descriptions | the agent reads them too, so mixed languages instead confuse the model |

Translated:

- approval prompts (the dangerous-command confirmation the user sees N times a day)
- a few gateway slash-command replies
- restart-drain notices ("the gateway restarts in 30 seconds, X sessions entering drain")

## 2. Resolution Order

```python
# agent/i18n.py
def t(key: str, *, lang: Optional[str] = None, **fmt_args) -> str:
    """Translate static string identified by `key`.

    Language resolution order:
        1. Explicit ``lang=`` argument (tests / temporary override)
        2. ``HERMES_LANGUAGE`` env var
        3. ``display.language`` in config.yaml
        4. ``"en"`` (baseline)
    """
```

The catalog is a **flat dict of path keys** (e.g. `approval.choose_long`, `gateway.draining`), not a nested tree — simple, with O(1) lookup.

## 3. File Layout

```
locales/
├── en.yaml      # baseline; keys missing in Hermes always fall back from here
├── zh.yaml      # Simplified Chinese
├── zh-hant.yaml # Traditional Chinese (v0.13.0+)
├── ja.yaml
├── de.yaml
├── es.yaml
├── fr.yaml
├── tr.yaml
├── uk.yaml      # Ukrainian
├── af.yaml      # Afrikaans
├── ga.yaml      # Irish
├── hu.yaml      # Hungarian
├── it.yaml
├── ko.yaml
├── pt.yaml      # Portuguese
└── ru.yaml      # Russian
```

**16 YAML files** as of HEAD. The "7 first-class production languages" highlighted in the release notes are the subset with complete coverage + tests + translated documentation site: **zh / ja / de / es / fr / uk / tr**. The other 9 are community-contributed best-effort translations.

The documentation site (`website/`) added a **zh-Hans translation** in sync (v0.13.0 PR #20329).

## 4. Fallback Chain

```python
def t(key, lang=None, **fmt_args):
    # 1. look in the user-lang catalog
    # 2. if not found, look in the en catalog
    # 3. if still not found, return the key itself (e.g. "approval.choose")
    # 4. if any step raises, return the key itself — never crash the agent
```

> This is the key invariant of "**broken catalog never crashes the agent**" — i18n is the display layer and must never become a point of failure for availability.

## 5. Practical Usage

```python
from agent.i18n import t

# simple string
print(t("approval.choose_long"))

# with parameters
print(t("gateway.draining", count=3))
# zh.yaml:  gateway:
#             draining: "网关 30 秒后重启 — {count} 个会话进入 drain"

# explicit language override
print(t("approval.choose_long", lang="zh"))
```

## 6. Relationship with Existing Systems

| System | Goes through i18n? |
|------|-------------|
| approval / dangerous-command prompt | **Yes** |
| gateway slash-command replies (partial) | **Yes** |
| restart drain notice | **Yes** |
| TUI's fixed labels (e.g. "Status", "Press 'q' to quit") | TUI's own locale subset |
| Web Dashboard | dashboard has independent i18n (since v0.11.0, English + Chinese) |
| LLM system prompt | **No** (English, to keep the model's best behavior) |
| skill descriptions | **No** (the agent reads them too) |
| tool output | **No** |
| errors / logs | **No** |

---

## 7. Invariants

- The catalog is always a **flat dict** + dotted path keys.
- A missing key always falls back to English; a missing English key always falls back to the key string itself.
- The resolution order is fixed: `lang=` → `HERMES_LANGUAGE` → config → `"en"`.
- **Do not translate** agent-generated content; only translate what the Hermes framework itself says.
- A translation failure never crashes.

## 8. Verification

```
agent/i18n.py:1-30          docstring explicitly states the "thin slice" principle + resolution order
locales/*.yaml              16 language files
website/docs/i18n/          the documentation site's zh-Hans translation path
```
