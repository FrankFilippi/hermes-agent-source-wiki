# Wiki Schema

## Domain
Hermes Agent — the architecture and implementation details of an AI Agent framework, with a focus on the Skills System, the Memory System, the Tool System, and the interaction mechanisms between them. Covers Nous Research's hermes-agent open-source project.

## Conventions
- File names: lowercase + hyphens, no spaces (e.g. `skills-system.md`)
- Every wiki page must begin with YAML frontmatter
- Use wiki bidirectional links (e.g. [[tool-registry-architecture]]) to connect pages (at least 2 outbound links per page)
- When updating a page, you must update the `updated` date
- New pages must be added to the corresponding category in `index.md`
- Every operation must be appended to `log.md`

## Frontmatter
```yaml
---
title: Page Title
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | comparison | query | summary
tags: [from the taxonomy below]
sources: [raw/articles/source-filename.md]
---
```

## Tag Taxonomy
- **Architecture**: architecture, module, component, interface, reliability, fault-tolerance, interrupt, extensibility
- **Meta**: comparison, architecture-diagram, code-pattern, best-practice
- **Skills**: skill, skill-sync, skill-management, skill-lifecycle, skills-guard
- **Memory**: memory, memory-provider, session-search, user-profile, session-store
- **Tools**: tool, toolset, tool-registry, terminal-tool, browser-tool, terminal, environments
- **Agent**: agent, agent-loop, prompt-builder, context-compression, delegation
- **Gateway**: gateway, platform, telegram, discord, messaging, multi-platform
- **CLI**: cli, command, setup, config, ux, profile
- **Performance**: performance, concurrency, cost-optimization, caching, model-routing, fuzzy-matching
- **Security**: security, injection-defense, credentials, isolation
- **Data**: data-generation, training, trajectory
- **Operations**: cron, automation, scheduling, mcp, plugins, configuration
- **Context**: context-management
- **Model**: anthropic

## Page Thresholds
- **Create a page**: when an entity/concept appears across 2+ sources, or is the core content of some source
- **Update an existing page**: when a source mentions content already covered
- **Do not create a page**: for incidental mentions, minor details, or content outside the domain
- **Split a page**: when it exceeds ~200 lines, split into subtopics and cross-link them
- **Archive a page**: when content is fully superseded, move it to `_archive/` and remove it from the index

## Entity Pages
One page per entity. Includes:
- Overview / what it is
- Key facts (file paths, class names, key functions)
- Relationships to other entities (using wiki bidirectional links)
- Source-code references

## Concept Pages
One page per concept. Includes:
- Definition / explanation
- Current state of knowledge
- Open questions or controversies
- Related concepts (using wiki bidirectional links)

## Comparison Pages
Comparative analysis. Includes:
- What is being compared and why
- Comparison dimensions (table form recommended)
- Conclusion or synthesis
- Sources

## Update Policy
When new information conflicts with existing content:
1. Check dates — newer sources usually supersede older ones
2. If there is a genuine contradiction, record both statements and note the date and source
3. Mark in frontmatter: `contradictions: [page-name]`
4. Flag it in the lint report for the user to review
