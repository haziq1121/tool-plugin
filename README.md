# tool-plugin

A collection of UI/UX plugins with their actual files and technical documentation.

**[Open the full catalog](KATALOG.md)** for comparisons, use cases and the technical specification of each plugin.

## Available plugins

| Plugin | Used in | Technical / specification coverage | Files | License |
| --- | --- | --- | --- | --- |
| Design (Anthropic) | Claude Code | Handoff specs, design system audits, accessibility reviews | [plugins/design](plugins/design/) | [Apache 2.0](plugins/design/LICENSE) |
| UI/UX Pro Max | Claude Code | Design systems, JSON/CSS tokens, UX checklists, framework-specific guidance | [plugins/ui-ux-pro-max](plugins/ui-ux-pro-max/) | [MIT](plugins/ui-ux-pro-max/LICENSE) |
| Design Systems | Claude Code | Component specs, design tokens, naming, theming | [plugins/design-systems](plugins/design-systems/) | [MIT](plugins/design-systems/LICENSE) |
| UI Design | Claude Code | Grid, spacing, typography, color, responsive layout | [plugins/ui-design](plugins/ui-design/) | [MIT](plugins/ui-design/LICENSE) |
| Interaction Design | Claude Code | States, micro-interactions, forms, loading, errors | [plugins/interaction-design](plugins/interaction-design/) | [MIT](plugins/interaction-design/LICENSE) |
| Design Ops | Claude Code | Handoff specs, QA checklists, design reviews | [plugins/design-ops](plugins/design-ops/) | [MIT](plugins/design-ops/LICENSE) |
| Prototyping & Testing | Claude Code | Wireframe specs, user flows, test plans | [plugins/prototyping-testing](plugins/prototyping-testing/) | [MIT](plugins/prototyping-testing/LICENSE) |
| Frontend Design (Anthropic) | Claude Code | Visual direction for web UI | [plugins/frontend-design](plugins/frontend-design/) | [Apache 2.0](plugins/frontend-design/LICENSE) |
| Web Design Guidelines (Vercel) | Claude Code | UI code review by file and line | [plugins/web-design-guidelines](plugins/web-design-guidelines/) | [MIT](plugins/web-design-guidelines/UPSTREAM.md) |
| UI Design (Hobson) | Claude Code | Web and mobile UI, design systems, responsive layout, accessibility | [plugins/ui-design-hobson](plugins/ui-design-hobson/) | [MIT](plugins/ui-design-hobson/LICENSE) |
| Accessibility Compliance | Claude Code | WCAG 2.2 audits, screen reader and keyboard testing | [plugins/accessibility-compliance](plugins/accessibility-compliance/) | [MIT](plugins/accessibility-compliance/LICENSE) |
| Design Research | Claude Code | Personas, journey maps, interview scripts, usability test plans | [plugins/design-research](plugins/design-research/) | [MIT](plugins/design-research/LICENSE) |
| UX Strategy | Claude Code | Information architecture, UX metrics, service blueprints | [plugins/ux-strategy](plugins/ux-strategy/) | [MIT](plugins/ux-strategy/LICENSE) |
| Designer Toolkit | Claude Code | Design rationale, presentations, UX writing, token audits | [plugins/designer-toolkit](plugins/designer-toolkit/) | [MIT](plugins/designer-toolkit/LICENSE) |
| Visual Critique | Claude Code | Critique of hierarchy, color, typography and composition | [plugins/visual-critique](plugins/visual-critique/) | [MIT](plugins/visual-critique/LICENSE) |
| Figma (official) | Claude Code | Reads design context, variables and components from Figma | Installed directly from the [Figma repo](https://github.com/figma/mcp-server-guide) | [Figma Developer Terms](https://www.figma.com/legal/developer-terms/) |
| Figma Superpowers (prototype) | Figma desktop | Exports design data to SQLite for spec analysis | [plugins/figma-superpowers](plugins/figma-superpowers/) | [MIT](plugins/figma-superpowers/LICENSE) |

The official Figma plugin files are not copied here because the original repo has no license file.

## Install in Claude Code

Register this repo once:

```
/plugin marketplace add haziq1121/tool-plugin
```

Then install the plugins you need:

```
/plugin install design@tool-plugin
/plugin install ui-ux-pro-max@tool-plugin
/plugin install design-systems@tool-plugin
/plugin install ui-design@tool-plugin
/plugin install interaction-design@tool-plugin
/plugin install design-ops@tool-plugin
/plugin install prototyping-testing@tool-plugin
/plugin install frontend-design@tool-plugin
/plugin install web-design-guidelines@tool-plugin
/plugin install ui-design-hobson@tool-plugin
/plugin install accessibility-compliance@tool-plugin
/plugin install design-research@tool-plugin
/plugin install ux-strategy@tool-plugin
/plugin install designer-toolkit@tool-plugin
/plugin install visual-critique@tool-plugin
/plugin install figma@tool-plugin
```

- **Design** also lists connectors for Slack, Figma, Linear, Asana, Atlassian, Notion and Intercom. All are optional and need their own sign-in. The Gmail and Google Calendar connectors have no address in the upstream files, so they do not work.
- **UI/UX Pro Max** requires Python 3.
- **Figma** requires a Figma account.
- **UI Design (Hobson)** is named this way because this repo already has a **UI Design** plugin from MC Dean.

## Technical specification of each plugin

### Design

| Skill | Output |
| --- | --- |
| [design-handoff](plugins/design/skills/design-handoff/SKILL.md) | Layout, breakpoints, design tokens, component props and states, animation, edge cases, accessibility |
| [design-system](plugins/design/skills/design-system/SKILL.md) | Audit of naming, tokens and component completeness; component documentation |
| [accessibility-review](plugins/design/skills/accessibility-review/SKILL.md) | WCAG 2.1 AA review report |

Example: "Prepare a handoff spec for this page, including tokens, states and breakpoints."

### UI/UX Pro Max

| Skill | Output |
| --- | --- |
| [ui-ux-pro-max](plugins/ui-ux-pro-max/.claude/skills/ui-ux-pro-max/SKILL.md) | Recommended styles, colors, fonts, charts and UX guidance |
| [design-system](plugins/ui-ux-pro-max/.claude/skills/design-system/SKILL.md) | Three-layer token structure and component specifications |
| [ui-styling](plugins/ui-ux-pro-max/.claude/skills/ui-styling/SKILL.md) | shadcn/ui and Tailwind CSS guidance |

Example: "Generate a design system for a corporate data center website and export CSS tokens."

### Other plugins

Specifications and usage examples for all other plugins are in the [catalog](KATALOG.md).

### Figma Superpowers

See the [design and behaviour specs](plugins/figma-superpowers/docs/superpowers/specs/) and the [original README](plugins/figma-superpowers/README.md).

## Install Figma Superpowers in Figma

1. Download this repo: **Code → Download ZIP**, then extract it.
2. Open Figma desktop and open a design file.
3. Choose **Plugins → Development → Import plugin from manifest**.
4. Select `plugins/figma-superpowers/manifest.json`.
5. Run **Figma Superpowers** from the Development menu.

How to use it:

- **Copy Selection Context:** gets the context of the selected element.
- **Export Complete File to SQLite:** exports pages, layers, geometry, component links, variables and styles. Give the resulting ZIP to an AI and ask for a specification based on that data.

This plugin extracts design data; it does not automatically guarantee a complete spec document. The Clipboard Bridge tooling can run pasted JavaScript with Figma access, so review the code before running it.

## Review status (18 December 2026)

- The six additional plugins (18 December 2026) were chosen because their original repos are popular (wshobson/agents about 43.9K stars, Owl-Listener/designer-skills about 3.7K), MIT-licensed, and contain only text instructions with no hooks, scripts or MCP servers.
- The copied plugin files match the upstream commits (blob SHAs verified).
- The marketplace and all Claude Code plugin manifests in this repo pass `claude plugin validate`.
- The UI/UX Pro Max design system script runs successfully with Python 3.14.
- Not yet tested: installation through `/plugin install`, the Figma connection, and Figma Superpowers inside Figma.

## Sources

| Plugin | Upstream | Commit |
| --- | --- | --- |
| Design | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins/tree/main/design) | `f25a35d` |
| UI/UX Pro Max | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `b8120d2` |
| Design Systems, UI Design, Interaction Design, Design Ops, Prototyping & Testing, Design Research, UX Strategy, Designer Toolkit, Visual Critique | [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) | `42241ae` |
| UI Design (Hobson), Accessibility Compliance | [wshobson/agents](https://github.com/wshobson/agents) | `ec7a90c` |
| Frontend Design | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design) | `03ee161` |
| Web Design Guidelines | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) | `18e8440` |
| Figma (official) | [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) | `e148867` |
| Figma Superpowers | [hmSchuller/figma-superpowers](https://github.com/hmSchuller/figma-superpowers) | `26a295b` |

Original licenses and attribution are preserved. Details are in each folder's `UPSTREAM.md`.
