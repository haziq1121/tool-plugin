# UI/UX Plugin Catalog

The plugins in this repo, what they are for, and the technical specifications they can produce. Updated 18 December 2026.

**17 plugins:** 15 with full files for Claude Code, 1 link to the official Figma plugin, and 1 for Figma desktop.

Each plugin below lists all of its skills and commands: **156 skills**, **39 commands** and **4 agents**.

## Choose by task

| What you want to do | Plugin to use |
| --- | --- |
| Write a technical spec for developers | [Design](#1-design) |
| Write a spec for one component (props, states, variants) | [Design Systems](#5-design-systems) |
| Set the grid, spacing, typography and responsive layout | [UI Design](#6-ui-design) |
| Write specs for interactions, forms, loading and errors | [Interaction Design](#7-interaction-design) |
| Check that the developer's build matches the design | [Design Ops](#8-design-ops) |
| Create wireframes, user flows and test plans | [Prototyping & Testing](#9-prototyping--testing) |
| Build a web page that looks distinctive | [Frontend Design](#10-frontend-design) |
| Review existing UI code | [Web Design Guidelines](#11-web-design-guidelines) |
| UI for mobile apps (iOS, Android, React Native) | [UI Design (Hobson)](#12-ui-design-hobson) |
| Accessibility audits against WCAG 2.2 and screen reader testing | [Accessibility Compliance](#13-accessibility-compliance) |
| User research: personas, interviews, surveys | [Design Research](#14-design-research) |
| UX strategy, information architecture and metrics | [UX Strategy](#15-ux-strategy) |
| Design rationale, presentations and UI text | [Designer Toolkit](#16-designer-toolkit) |
| Critique the look of a finished screen | [Visual Critique](#17-visual-critique) |
| Review UI, accessibility or on-screen text | [Design](#1-design) |
| Decide the colors, fonts and style of a website or app | [UI/UX Pro Max](#2-uiux-pro-max) |
| Generate design tokens (JSON or CSS) | [UI/UX Pro Max](#2-uiux-pro-max) |
| Turn a Figma design into code, or code into Figma | [Figma](#3-figma-official) |
| Export an entire Figma file for AI analysis | [Figma Superpowers](#4-figma-superpowers) |

## Comparison

| | Design | UI/UX Pro Max | Figma (official) | Figma Superpowers |
| --- | --- | --- | --- | --- |
| **Author** | Anthropic | nextlevelbuilder | Figma | hmSchuller |
| **Version** | 1.2.0 | 2.15.0 | 2.2.268 | Prototype |
| **Runs in** | Claude Code | Claude Code | Claude Code | Figma desktop |
| **Requirements** | None | Python 3 | Figma account | Figma desktop |
| **Needs Figma?** | Optional | No | Yes | Yes |
| **License** | Apache 2.0 | MIT | Figma Developer Terms | MIT |
| **Files in repo** | Yes | Yes | No, link only | Yes |

### Additional plugins

| | Author | Version | Runs in | Requirements | License |
| --- | --- | --- | --- | --- | --- |
| **Design Systems** | MC Dean | 1.0.0 | Claude Code | None | MIT |
| **UI Design** | MC Dean | 1.0.0 | Claude Code | None | MIT |
| **Interaction Design** | MC Dean | 1.0.0 | Claude Code | None | MIT |
| **Design Ops** | MC Dean | 1.0.0 | Claude Code | None | MIT |
| **Prototyping & Testing** | MC Dean | 1.0.0 | Claude Code | None | MIT |
| **Frontend Design** | Anthropic | 1.1.1 | Claude Code | None | Apache 2.0 |
| **Web Design Guidelines** | Vercel | 1.1.0 | Claude Code | None | MIT |
| **UI Design (Hobson)** | Seth Hobson | 1.0.5 | Claude Code | None | MIT |
| **Accessibility Compliance** | Seth Hobson | 1.2.5 | Claude Code | None | MIT |
| **Design Research** | MC Dean | 1.0.0 | Claude Code | None | MIT |
| **UX Strategy** | MC Dean | 1.0.0 | Claude Code | None | MIT |
| **Designer Toolkit** | MC Dean | 1.0.0 | Claude Code | None | MIT |
| **Visual Critique** | MC Dean | 1.1.0 | Claude Code | None | MIT |

All additional plugins contain text instructions only, with no hooks or scripts, and their files are included in the repo.

---

## 1. Design

**For:** writing specs, reviewing designs and keeping the design system consistent.
**Files:** [plugins/design](plugins/design/)

### Technical specification produced

| Section | Contents |
| --- | --- |
| Layout | Grid; desktop, tablet and mobile breakpoints |
| Measurements | Padding, margins and widths |
| Design tokens | Token names, values and usage |
| Components | Variants, props and notes |
| States | Default, hover, active, disabled, loading, error, empty |
| Animation | Trigger, duration (ms) and easing |
| Edge cases | Empty data, long text, slow connections |
| Accessibility | Focus order, ARIA, keyboard, screen reader |

### Skills

| Skill | Use |
| --- | --- |
| [design-handoff](plugins/design/skills/design-handoff/SKILL.md) | Write specs for developers |
| [design-system](plugins/design/skills/design-system/SKILL.md) | Audit, document or extend a design system |
| [accessibility-review](plugins/design/skills/accessibility-review/SKILL.md) | WCAG 2.1 AA review |
| [design-critique](plugins/design/skills/design-critique/SKILL.md) | Feedback on usability, hierarchy and consistency |
| [ux-copy](plugins/design/skills/ux-copy/SKILL.md) | Button text, error messages and empty states |
| [user-research](plugins/design/skills/user-research/SKILL.md) | Plan user research |
| [research-synthesis](plugins/design/skills/research-synthesis/SKILL.md) | Summarize user research findings |

**Example:** "Create a handoff spec for this page, including tokens, states and breakpoints."

**Limits:** exact measurements depend on the design provided. Without a Figma connection, specs are made from screenshots or descriptions.

---

## 2. UI/UX Pro Max

**For:** deciding the look and style of a UI based on reference data.
**Files:** [plugins/ui-ux-pro-max](plugins/ui-ux-pro-max/)

### Technical specification produced

| Section | Contents |
| --- | --- |
| Color | Hex codes by role: primary, secondary, accent, background, text |
| Typography | Heading and body font pairings |
| Design tokens | JSON export (W3C DTCG format) or CSS variables |
| Checklist | Text contrast, keyboard focus, reduced motion, screen sizes |
| Code guidance | 23 stacks, including React, Next.js, Vue, Tailwind, Flutter and SwiftUI |

**Reference data:** 80 styles, 194 color palettes, 74 font pairings, 141 UX guidelines and 25 chart types.

### Skills

| Skill | Use |
| --- | --- |
| [ui-ux-pro-max](plugins/ui-ux-pro-max/.claude/skills/ui-ux-pro-max/SKILL.md) | Design system recommendations and UX guidance |
| [design-system](plugins/ui-ux-pro-max/.claude/skills/design-system/SKILL.md) | Three-layer tokens and component specifications |
| [ui-styling](plugins/ui-ux-pro-max/.claude/skills/ui-styling/SKILL.md) | shadcn/ui and Tailwind CSS |
| [brand](plugins/ui-ux-pro-max/.claude/skills/brand/SKILL.md) | Brand identity and voice |
| [design](plugins/ui-ux-pro-max/.claude/skills/design/SKILL.md) | Logos, icons and corporate materials |
| [banner-design](plugins/ui-ux-pro-max/.claude/skills/banner-design/SKILL.md) | Website, ad and social media banners |
| [slides](plugins/ui-ux-pro-max/.claude/skills/slides/SKILL.md) | HTML slides |

**Example:** "Generate a design system for a corporate data center website and export CSS tokens."

**Limits:** the output is a general recommendation and must be adapted to the company's brand. Some image-generation features, such as logos, use external AI services.

---

## 3. Figma (official)

**For:** connecting Claude Code to Figma files.
**Source:** [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)

### Technical data it can read

| Section | Contents |
| --- | --- |
| Design context | Structure and details of the selected elements |
| Variables | Color, spacing and other token values |
| Components | Libraries and component-to-code mapping (Code Connect) |
| Motion | Animation data for conversion to code |

### Skills

| Skill | Function |
| --- | --- |
| figma-design-to-code | Turn a Figma design into code |
| figma-generate-design | Build or update a page in Figma from code |
| figma-generate-library | Build a design system, tokens and components in Figma |
| figma-spec | Write, review and comment on spec documents in Figma |
| figma-code-connect | Map Figma components to code |
| figma-code-workflows | Import a project, HTML or GitHub repo into Figma |
| figma-add-prototyping | Add prototype interactions and navigation |
| figma-implement-motion | Turn Figma animation into code |
| figma-use-motion | Add or change animation in Figma |
| figma-generate-diagram | Generate flowcharts, ERDs, sequence diagrams and Gantt charts |
| figma-use-figjam | Create and edit FigJam boards |
| figma-use-slides | Create and edit Figma Slides |
| figma-create-new-file | Create Design, FigJam or Slides files |
| figma-use | Basics of reading and changing Figma files |
| figma-swiftui | Convert between Figma and SwiftUI |
| figma-3d-transforms | 3D, perspective and isometric effects |
| figma-shaders | Create shader effects and fills |
| figma-generative-plugins | Create generative plugins in Figma |

**Example:** paste a Figma link, then write "Turn this design into React code."

**Limits:** requires a Figma sign-in, and access depends on file permissions. Figma states these skills are still in Beta. The plugin files are not copied here because the original repo has no license file.

---

## 4. Figma Superpowers

**For:** exporting design data directly from Figma, with no external server.
**Files:** [plugins/figma-superpowers](plugins/figma-superpowers/)

### Technical data exported

| Section | Contents |
| --- | --- |
| Structure | All pages and layers |
| Geometry | Element positions and sizes |
| Tokens | Local variables, modes and styles |
| Components | Links between components |

The result is a ZIP file containing a SQLite database and a prompt for the AI.

### Functions

| Function | Use |
| --- | --- |
| Evaluate & Scan File | Scan the Figma file |
| Copy Selection Context | Copy the context of the selected element |
| Export Complete File to SQLite | Export the entire file to a database |
| Copy System Prompt | Copy the instructions for the AI |
| Tooling Clipboard Bridge | Run scripts from the AI inside Figma and produce a change report |

**Plugin specs:** [docs/superpowers/specs](plugins/figma-superpowers/docs/superpowers/specs/)

**Example:** click **Export Complete File to SQLite**, give the result to an AI, then ask "Prepare a layout, typography and token spec."

**Limits:** still a prototype and not yet verified in real Figma. Clipboard Bridge can run pasted JavaScript, so review the code first.

---

## 5. Design Systems

**For:** component specifications and design tokens.
**Files:** [plugins/design-systems](plugins/design-systems/)

**11 skills**

| Skill | Function |
| --- | --- |
| [accessibility-audit](plugins/design-systems/skills/accessibility-audit/SKILL.md) | Audit an existing UI against WCAG, with severity levels and fixes |
| [component-spec](plugins/design-systems/skills/component-spec/SKILL.md) | Spec for one component: props, states, variants, accessibility and usage rules |
| [design-system-governance](plugins/design-systems/skills/design-system-governance/SKILL.md) | How the design system is managed: contributions, versioning and retiring old components |
| [design-token](plugins/design-systems/skills/design-token/SKILL.md) | Color, spacing, typography and elevation tokens, with usage rules |
| [documentation-template](plugins/design-systems/skills/documentation-template/SKILL.md) | Documentation templates for components and patterns |
| [icon-system](plugins/design-systems/skills/icon-system/SKILL.md) | Icon spec: grid, sizes, stroke weight and naming |
| [localization-design](plugins/design-systems/skills/localization-design/SKILL.md) | Multi-language support, right-to-left text and local formats |
| [motion-system](plugins/design-systems/skills/motion-system/SKILL.md) | Animation tokens: duration, easing and reduced motion |
| [naming-convention](plugins/design-systems/skills/naming-convention/SKILL.md) | Naming rules for components, tokens and layers |
| [pattern-library](plugins/design-systems/skills/pattern-library/SKILL.md) | Pattern documentation: problem, solution and examples |
| [theming-system](plugins/design-systems/skills/theming-system/SKILL.md) | Brand themes, dark mode and high contrast through tokens |

**3 commands**

| Command | Function |
| --- | --- |
| [`/design-systems:audit-system`](plugins/design-systems/commands/audit-system.md) | Full design system audit |
| [`/design-systems:create-component`](plugins/design-systems/commands/create-component.md) | Build a component spec end to end |
| [`/design-systems:tokenize`](plugins/design-systems/commands/tokenize.md) | Extract tokens from an existing design or stylesheet |

**Example:** "Write a component spec for this website's primary button."

---

## 6. UI Design

**For:** the visual foundations of a screen.
**Files:** [plugins/ui-design](plugins/ui-design/)

**19 skills**

| Skill | Function |
| --- | --- |
| [aesthetic-usability](plugins/ui-design/skills/aesthetic-usability/SKILL.md) | How visual polish affects perceived ease of use |
| [color-system](plugins/ui-design/skills/color-system/SKILL.md) | Color scales, color roles and contrast checks |
| [dark-mode-design](plugins/ui-design/skills/dark-mode-design/SKILL.md) | Convert a light palette to dark mode |
| [data-visualization](plugins/ui-design/skills/data-visualization/SKILL.md) | Choose chart types and how to display data |
| [illustration-style](plugins/ui-design/skills/illustration-style/SKILL.md) | Illustration style guide |
| [law-of-closure](plugins/ui-design/skills/law-of-closure/SKILL.md) | Use partial shapes to reduce lines |
| [law-of-common-region](plugins/ui-design/skills/law-of-common-region/SKILL.md) | Group elements with a shared container or background |
| [law-of-continuity](plugins/ui-design/skills/law-of-continuity/SKILL.md) | Guide the user's eye through aligned layouts |
| [law-of-figure-ground](plugins/ui-design/skills/law-of-figure-ground/SKILL.md) | Separate foreground and background layers, for example modals |
| [law-of-proximity](plugins/ui-design/skills/law-of-proximity/SKILL.md) | Group elements through spacing |
| [law-of-similarity](plugins/ui-design/skills/law-of-similarity/SKILL.md) | Show relationships through shared color, shape or size |
| [layout-grid](plugins/ui-design/skills/layout-grid/SKILL.md) | Columns, gutters, margins and breakpoints |
| [platform-conventions](plugins/ui-design/skills/platform-conventions/SKILL.md) | iOS and Android design rules |
| [readable-measure](plugins/ui-design/skills/readable-measure/SKILL.md) | Comfortable line length for reading |
| [responsive-design](plugins/ui-design/skills/responsive-design/SKILL.md) | Layout by screen size and input method |
| [spacing-system](plugins/ui-design/skills/spacing-system/SKILL.md) | Spacing scale and when to use each size |
| [typography-scale](plugins/ui-design/skills/typography-scale/SKILL.md) | Text size, weight and line-height scale |
| [visual-hierarchy](plugins/ui-design/skills/visual-hierarchy/SKILL.md) | Order of visual priority on a screen |
| [von-restorff-effect](plugins/ui-design/skills/von-restorff-effect/SKILL.md) | Make the single most important element stand out |

**5 commands**

| Command | Function |
| --- | --- |
| [`/ui-design:color-palette`](plugins/ui-design/commands/color-palette.md) | Build a complete color palette and its documentation |
| [`/ui-design:design-screen`](plugins/ui-design/commands/design-screen.md) | Design a full screen from a description |
| [`/ui-design:platform-audit`](plugins/ui-design/commands/platform-audit.md) | Audit against iOS and Android rules |
| [`/ui-design:responsive-audit`](plugins/ui-design/commands/responsive-audit.md) | Responsive audit at every breakpoint |
| [`/ui-design:type-system`](plugins/ui-design/commands/type-system.md) | Build a complete typography system |

**Example:** "Set the layout grid and typography scale for this website."

---

## 7. Interaction Design

**For:** how the UI behaves when users interact with it.
**Files:** [plugins/interaction-design](plugins/interaction-design/)

**22 skills**

| Skill | Function |
| --- | --- |
| [animation-principles](plugins/interaction-design/skills/animation-principles/SKILL.md) | Animation principles for a single UI motion |
| [conversational-ux](plugins/interaction-design/skills/conversational-ux/SKILL.md) | Voice and conversational interface design |
| [doherty-threshold](plugins/interaction-design/skills/doherty-threshold/SKILL.md) | Target system response under 400 ms |
| [error-handling-ux](plugins/interaction-design/skills/error-handling-ux/SKILL.md) | Prevent, detect and recover from errors |
| [feedback-patterns](plugins/interaction-design/skills/feedback-patterns/SKILL.md) | Confirmations, status and notifications |
| [fitts-law](plugins/interaction-design/skills/fitts-law/SKILL.md) | Button size and position so they are easy to press |
| [form-design](plugins/interaction-design/skills/form-design/SKILL.md) | Field order, validation and form submission |
| [gesture-patterns](plugins/interaction-design/skills/gesture-patterns/SKILL.md) | Swipe, drag and long-press |
| [hicks-law](plugins/interaction-design/skills/hicks-law/SKILL.md) | Reduce choices so decisions are faster |
| [interfaces-that-feel](plugins/interaction-design/skills/interfaces-that-feel/SKILL.md) | Add feeling to a UI that seems stiff |
| [jakobs-law](plugins/interaction-design/skills/jakobs-law/SKILL.md) | Follow habits users bring from other products |
| [loading-states](plugins/interaction-design/skills/loading-states/SKILL.md) | Spinners, skeletons and progressive display |
| [micro-interaction-spec](plugins/interaction-design/skills/micro-interaction-spec/SKILL.md) | Spec for one interaction: trigger, rules, feedback and loops |
| [millers-law](plugins/interaction-design/skills/millers-law/SKILL.md) | Break information into small groups |
| [navigation-patterns](plugins/interaction-design/skills/navigation-patterns/SKILL.md) | Choose tabs, drawers or another navigation structure |
| [onboarding-design](plugins/interaction-design/skills/onboarding-design/SKILL.md) | The user's first-time experience |
| [peak-end-rule](plugins/interaction-design/skills/peak-end-rule/SKILL.md) | Design the peak and closing moments of a flow |
| [search-ux](plugins/interaction-design/skills/search-ux/SKILL.md) | Search, filters and no-results states |
| [serial-position-effect](plugins/interaction-design/skills/serial-position-effect/SKILL.md) | Place important items at the start and end of a list |
| [state-machine](plugins/interaction-design/skills/state-machine/SKILL.md) | Component states, events and transitions |
| [teslers-law](plugins/interaction-design/skills/teslers-law/SKILL.md) | Decide whether the system or the user carries the complexity |
| [zeigarnik-effect](plugins/interaction-design/skills/zeigarnik-effect/SKILL.md) | Progress and drafts so users come back and continue |

**5 commands**

| Command | Function |
| --- | --- |
| [`/interaction-design:design-form`](plugins/interaction-design/commands/design-form.md) | Design a form end to end |
| [`/interaction-design:design-interaction`](plugins/interaction-design/commands/design-interaction.md) | Design a full interaction flow |
| [`/interaction-design:design-onboarding`](plugins/interaction-design/commands/design-onboarding.md) | Design a full onboarding |
| [`/interaction-design:error-flow`](plugins/interaction-design/commands/error-flow.md) | Design a full error flow |
| [`/interaction-design:map-states`](plugins/interaction-design/commands/map-states.md) | Map all of a component's states and transitions |

**Example:** "Write an interaction spec for the contact us form, including errors and loading."

---

## 8. Design Ops

**For:** handoff and quality control.
**Files:** [plugins/design-ops](plugins/design-ops/)

**9 skills**

| Skill | Function |
| --- | --- |
| [design-critique](plugins/design-ops/skills/design-critique/SKILL.md) | Run design critique sessions with the team |
| [design-debt-audit](plugins/design-ops/skills/design-debt-audit/SKILL.md) | List and prioritize accumulated design issues |
| [design-impact-reporting](plugins/design-ops/skills/design-impact-reporting/SKILL.md) | Report the impact of design to management |
| [design-qa-checklist](plugins/design-ops/skills/design-qa-checklist/SKILL.md) | Checklist for comparing the finished build with the design |
| [design-review-process](plugins/design-ops/skills/design-review-process/SKILL.md) | Criteria, review stages and approval |
| [design-sprint-plan](plugins/design-ops/skills/design-sprint-plan/SKILL.md) | Plan a design sprint through to prototype testing |
| [handoff-spec](plugins/design-ops/skills/handoff-spec/SKILL.md) | Measurements, behavior, assets, states and edge cases for developers |
| [team-workflow](plugins/design-ops/skills/team-workflow/SKILL.md) | Team routines, tasks and tools |
| [version-control-strategy](plugins/design-ops/skills/version-control-strategy/SKILL.md) | Versioning, naming and releasing design files |

**3 commands**

| Command | Function |
| --- | --- |
| [`/design-ops:handoff`](plugins/design-ops/commands/handoff.md) | Full handoff package including a QA checklist |
| [`/design-ops:plan-sprint`](plugins/design-ops/commands/plan-sprint.md) | Plan a full design sprint |
| [`/design-ops:setup-workflow`](plugins/design-ops/commands/setup-workflow.md) | Set up the team's way of working |

**Example:** "Create a QA checklist to compare the finished website with the design."

---

## 9. Prototyping & Testing

**For:** planning and testing designs.
**Files:** [plugins/prototyping-testing](plugins/prototyping-testing/)

**10 skills**

| Skill | Function |
| --- | --- |
| [a-b-test-design](plugins/prototyping-testing/skills/a-b-test-design/SKILL.md) | A/B test hypothesis, variants, metrics and sample size |
| [accessibility-test-plan](plugins/prototyping-testing/skills/accessibility-test-plan/SKILL.md) | Test plan with assistive technology users |
| [click-test-plan](plugins/prototyping-testing/skills/click-test-plan/SKILL.md) | Test whether users find what they are looking for |
| [concept-selection](plugins/prototyping-testing/skills/concept-selection/SKILL.md) | Choose the best concept against criteria |
| [heuristic-evaluation](plugins/prototyping-testing/skills/heuristic-evaluation/SKILL.md) | Expert review against Nielsen's heuristics |
| [parallel-concepts](plugins/prototyping-testing/skills/parallel-concepts/SKILL.md) | Produce several different solutions at once |
| [prototype-strategy](plugins/prototyping-testing/skills/prototype-strategy/SKILL.md) | Choose the prototype type and level of detail |
| [test-scenario](plugins/prototyping-testing/skills/test-scenario/SKILL.md) | Task scenarios and success criteria |
| [user-flow-diagram](plugins/prototyping-testing/skills/user-flow-diagram/SKILL.md) | Screen paths, decisions and branches |
| [wireframe-spec](plugins/prototyping-testing/skills/wireframe-spec/SKILL.md) | Content priority, component placement and annotations |

**5 commands**

| Command | Function |
| --- | --- |
| [`/prototyping-testing:evaluate`](plugins/prototyping-testing/commands/evaluate.md) | Full heuristic evaluation |
| [`/prototyping-testing:experiment`](plugins/prototyping-testing/commands/experiment.md) | Design a full A/B test |
| [`/prototyping-testing:explore-options`](plugins/prototyping-testing/commands/explore-options.md) | Explore several concepts and choose one |
| [`/prototyping-testing:prototype-plan`](plugins/prototyping-testing/commands/prototype-plan.md) | Prototype and test plan |
| [`/prototyping-testing:test-plan`](plugins/prototyping-testing/commands/test-plan.md) | Choose a test method and build its plan |

**Example:** "Create a user flow for a visitor who wants to request a quote."

---

## 10. Frontend Design

**For:** building web UI that does not look like a template.
**Files:** [plugins/frontend-design](plugins/frontend-design/)

| Main skill | Technical specification / use |
| --- | --- |
| [frontend-design](plugins/frontend-design/skills/frontend-design/SKILL.md) | Visual direction, typography, color and layout |

**Example:** "Redesign this website's hero section to make it more distinctive."

---

## 11. Web Design Guidelines

**For:** reviewing existing UI code.
**Files:** [plugins/web-design-guidelines](plugins/web-design-guidelines/)

| Main skill | Technical specification / use |
| --- | --- |
| [web-design-guidelines](plugins/web-design-guidelines/skills/web-design-guidelines/SKILL.md) | Issue report by file and line number, including accessibility |

**Example:** "Review index.html against the web design guidelines."

---

## 12. UI Design (Hobson)

**For:** web and mobile UI/UX: design systems, responsive layout, accessibility and components.
**Author:** Seth Hobson
**Files:** [plugins/ui-design-hobson](plugins/ui-design-hobson/)

**9 skills**

| Skill | Function |
| --- | --- |
| [accessibility-compliance](plugins/ui-design-hobson/skills/accessibility-compliance/SKILL.md) | Interfaces that meet WCAG 2.2, including mobile and assistive technology |
| [design-system-patterns](plugins/ui-design-hobson/skills/design-system-patterns/SKILL.md) | Design tokens, theming and component architecture |
| [interaction-design](plugins/ui-design-hobson/skills/interaction-design/SKILL.md) | Micro-interactions, animation, transitions and feedback |
| [mobile-android-design](plugins/ui-design-hobson/skills/mobile-android-design/SKILL.md) | Material Design 3 and Jetpack Compose for Android |
| [mobile-ios-design](plugins/ui-design-hobson/skills/mobile-ios-design/SKILL.md) | Human Interface Guidelines and SwiftUI for iOS |
| [react-native-design](plugins/ui-design-hobson/skills/react-native-design/SKILL.md) | React Native styling, navigation and animation |
| [responsive-design](plugins/ui-design-hobson/skills/responsive-design/SKILL.md) | Container queries, fluid typography, CSS Grid and mobile-first breakpoints |
| [visual-design-foundations](plugins/ui-design-hobson/skills/visual-design-foundations/SKILL.md) | Typography, color, spacing and icons |
| [web-component-design](plugins/ui-design-hobson/skills/web-component-design/SKILL.md) | React, Vue and Svelte component patterns |

**4 commands**

| Command | Function |
| --- | --- |
| [`/ui-design-hobson:accessibility-audit`](plugins/ui-design-hobson/commands/accessibility-audit.md) | Audit UI code against WCAG |
| [`/ui-design-hobson:create-component`](plugins/ui-design-hobson/commands/create-component.md) | Build a component step by step |
| [`/ui-design-hobson:design-review`](plugins/ui-design-hobson/commands/design-review.md) | Review an existing UI for issues and improvements |
| [`/ui-design-hobson:design-system-setup`](plugins/ui-design-hobson/commands/design-system-setup.md) | Start a design system with tokens |

**3 agents**

| Agent | Function |
| --- | --- |
| [accessibility-expert](plugins/ui-design-hobson/agents/accessibility-expert.md) | Accessibility and WCAG expert |
| [design-system-architect](plugins/ui-design-hobson/agents/design-system-architect.md) | Expert in tokens, component libraries and theming |
| [ui-designer](plugins/ui-design-hobson/agents/ui-designer.md) | Expert in components, layout and visual design |

**Example:** "Review the UI of this page and suggest improvements for desktop and phone."

---

## 13. Accessibility Compliance

**For:** accessibility audits against WCAG 2.2.
**Author:** Seth Hobson
**Files:** [plugins/accessibility-compliance](plugins/accessibility-compliance/)

**2 skills**

| Skill | Function |
| --- | --- |
| [screen-reader-testing](plugins/accessibility-compliance/skills/screen-reader-testing/SKILL.md) | Testing with VoiceOver, NVDA and JAWS |
| [wcag-audit-patterns](plugins/accessibility-compliance/skills/wcag-audit-patterns/SKILL.md) | WCAG 2.2 audit: automated tests, manual checks and fixes |

**1 command**

| Command | Function |
| --- | --- |
| [`/accessibility-compliance:accessibility-audit`](plugins/accessibility-compliance/commands/accessibility-audit.md) | WCAG audit with axe-core, keyboard and screen reader |

**1 agent**

| Agent | Function |
| --- | --- |
| [ui-visual-validator](plugins/accessibility-compliance/agents/ui-visual-validator.md) | Visual UI review, design system compliance and accessibility |

**Example:** "Audit the accessibility of the home page against WCAG 2.2 AA."

---

## 14. Design Research

**For:** user research: personas, interviews and usability testing.
**Author:** MC Dean
**Files:** [plugins/design-research](plugins/design-research/)

**14 skills**

| Skill | Function |
| --- | --- |
| [affinity-diagram](plugins/design-research/skills/affinity-diagram/SKILL.md) | Group qualitative data into themes and insights |
| [behavioural-analytics](plugins/design-research/skills/behavioural-analytics/SKILL.md) | Read funnels, retention and event data from a design perspective |
| [card-sort-analysis](plugins/design-research/skills/card-sort-analysis/SKILL.md) | Analyze card sorts into groups and labels |
| [diary-study-plan](plugins/design-research/skills/diary-study-plan/SKILL.md) | Diary study plan: questions, frequency, duration and participants |
| [empathy-map](plugins/design-research/skills/empathy-map/SKILL.md) | Says, Thinks, Does, Feels map for one user |
| [interview-script](plugins/design-research/skills/interview-script/SKILL.md) | Structured interview guide |
| [jobs-to-be-done](plugins/design-research/skills/jobs-to-be-done/SKILL.md) | Map users' functional, emotional and social jobs |
| [journey-map](plugins/design-research/skills/journey-map/SKILL.md) | User journey: stages, touchpoints, emotions and pain points |
| [qual-quant-triangulation](plugins/design-research/skills/qual-quant-triangulation/SKILL.md) | Reconcile numeric data with what users say |
| [research-repository](plugins/design-research/skills/research-repository/SKILL.md) | Searchable repository of research findings |
| [summarize-interview](plugins/design-research/skills/summarize-interview/SKILL.md) | Summarize interview transcripts into themes and actions |
| [survey-design](plugins/design-research/skills/survey-design/SKILL.md) | Unbiased surveys: questions, scales and sampling |
| [usability-test-plan](plugins/design-research/skills/usability-test-plan/SKILL.md) | Usability test plan: research questions, participants, metrics |
| [user-persona](plugins/design-research/skills/user-persona/SKILL.md) | Research-based personas |

**4 commands**

| Command | Function |
| --- | --- |
| [`/design-research:discover`](plugins/design-research/commands/discover.md) | Full research cycle: personas, empathy map and journey map |
| [`/design-research:interview`](plugins/design-research/commands/interview.md) | Prepare a script or summarize an interview |
| [`/design-research:synthesize`](plugins/design-research/commands/synthesize.md) | Synthesize research data into themes and insights |
| [`/design-research:test-plan`](plugins/design-research/commands/test-plan.md) | Full usability study flow |

**Example:** "Prepare a usability test plan for this website."

---

## 15. UX Strategy

**For:** UX strategy, content structure and metrics.
**Author:** MC Dean
**Files:** [plugins/ux-strategy](plugins/ux-strategy/)

**12 skills**

| Skill | Function |
| --- | --- |
| [business-design](plugins/ux-strategy/skills/business-design/SKILL.md) | Make the case for design in terms of business value |
| [competitive-analysis](plugins/ux-strategy/skills/competitive-analysis/SKILL.md) | Compare competitor UX: patterns, features and gaps |
| [content-strategy](plugins/ux-strategy/skills/content-strategy/SKILL.md) | What content is needed, how it is structured and who owns it |
| [design-brief](plugins/ux-strategy/skills/design-brief/SKILL.md) | Project brief: problem, constraints, audience and success measures |
| [design-principles](plugins/ux-strategy/skills/design-principles/SKILL.md) | Design principles for settling disagreements |
| [experience-map](plugins/ux-strategy/skills/experience-map/SKILL.md) | Map all touchpoints and channels in a service |
| [information-architecture](plugins/ux-strategy/skills/information-architecture/SKILL.md) | Content structure, labels and navigation |
| [metrics-definition](plugins/ux-strategy/skills/metrics-definition/SKILL.md) | UX metrics and KPIs |
| [north-star-vision](plugins/ux-strategy/skills/north-star-vision/SKILL.md) | Long-term product vision |
| [opportunity-framework](plugins/ux-strategy/skills/opportunity-framework/SKILL.md) | Assess and rank opportunities by impact and effort |
| [service-blueprint](plugins/ux-strategy/skills/service-blueprint/SKILL.md) | Service delivery map: front stage, back stage and systems |
| [stakeholder-alignment](plugins/ux-strategy/skills/stakeholder-alignment/SKILL.md) | Responsibility matrix, decision rights and communication plan |

**3 commands**

| Command | Function |
| --- | --- |
| [`/ux-strategy:benchmark`](plugins/ux-strategy/commands/benchmark.md) | Competitor benchmark and gap analysis |
| [`/ux-strategy:frame-problem`](plugins/ux-strategy/commands/frame-problem.md) | Turn a vague challenge into a clear problem definition |
| [`/ux-strategy:strategize`](plugins/ux-strategy/commands/strategize.md) | Complete UX strategy for a product or feature |

**Example:** "Organize the information architecture for the Longmotive website."

---

## 16. Designer Toolkit

**For:** design rationale, presentations, case studies and UX writing.
**Author:** MC Dean
**Files:** [plugins/designer-toolkit](plugins/designer-toolkit/)

**7 skills**

| Skill | Function |
| --- | --- |
| [case-study](plugins/designer-toolkit/skills/case-study/SKILL.md) | Portfolio case study: narrative, process and results |
| [design-negotiation](plugins/designer-toolkit/skills/design-negotiation/SKILL.md) | Defend quality, scope and timelines with evidence |
| [design-rationale](plugins/designer-toolkit/skills/design-rationale/SKILL.md) | Link design decisions to user and business needs |
| [design-system-adoption](plugins/designer-toolkit/skills/design-system-adoption/SKILL.md) | Strategy for getting a design system used |
| [design-token-audit](plugins/designer-toolkit/skills/design-token-audit/SKILL.md) | Token usage audit: coverage, drift and hard-coded values |
| [presentation-deck](plugins/designer-toolkit/skills/presentation-deck/SKILL.md) | Design presentation structure for a specific audience |
| [ux-writing](plugins/designer-toolkit/skills/ux-writing/SKILL.md) | Interface text: microcopy, error messages, empty states and CTAs |

**4 commands**

| Command | Function |
| --- | --- |
| [`/designer-toolkit:build-presentation`](plugins/designer-toolkit/commands/build-presentation.md) | Build a design presentation end to end |
| [`/designer-toolkit:start-here`](plugins/designer-toolkit/commands/start-here.md) | Find the right command for your task |
| [`/designer-toolkit:write-case-study`](plugins/designer-toolkit/commands/write-case-study.md) | Write a portfolio case study |
| [`/designer-toolkit:write-rationale`](plugins/designer-toolkit/commands/write-rationale.md) | Write the rationale for several design decisions |

**Example:** "Write the design rationale for the Enquire button change."

---

## 17. Visual Critique

**For:** critiquing the look of a finished screen.
**Author:** MC Dean
**Files:** [plugins/visual-critique](plugins/visual-critique/)

**7 skills**

| Skill | Function |
| --- | --- |
| [critique-affordance](plugins/visual-critique/skills/critique-affordance/SKILL.md) | What looks clickable, states and CTA clarity |
| [critique-brand-consistency](plugins/visual-critique/skills/critique-brand-consistency/SKILL.md) | Compare the screen with brand files (mood, voice, tokens) |
| [critique-color](plugins/visual-critique/skills/critique-color/SKILL.md) | Contrast, palette harmony and color meaning |
| [critique-composition](plugins/visual-critique/skills/critique-composition/SKILL.md) | Balance, white space, rhythm and grouping |
| [critique-information-density](plugins/visual-critique/skills/critique-information-density/SKILL.md) | Cognitive load, content priority and scanning patterns |
| [critique-typography](plugins/visual-critique/skills/critique-typography/SKILL.md) | Scale, readability, consistency and tokens |
| [critique-visual-hierarchy](plugins/visual-critique/skills/critique-visual-hierarchy/SKILL.md) | Entry points, eye flow and emphasis |

**2 commands**

| Command | Function |
| --- | --- |
| [`/visual-critique:critique-screen`](plugins/visual-critique/commands/critique-screen.md) | Run all seven critiques and produce a prioritized fix list |
| [`/visual-critique:critique-ux`](plugins/visual-critique/commands/critique-ux.md) | UX critique: affordance, information density and hierarchy |

**Example:** "Critique the look of the home page and list what to fix first."

---
## How to install

See the [README](README.md#install-in-claude-code) for installation instructions and test status.
