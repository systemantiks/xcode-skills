# Xcode Skills

A collection of [Claude Code](https://claude.com/claude-code) Skills for Xcode extracted from Xcode 27 beta. Each skill packages focused, authoritative guidance that Claude loads on demand to write, review, modernize, and harden Swift, SwiftUI, UIKit, and C code and are provided within the Xcode bundle.

## Skills

| Skill | What it does |
| --- | --- |
| [`audit-xcode-security-settings`](audit-xcode-security-settings/) | Audits an Xcode project's security posture and progressively enables hardening build settings, compiler warnings, static analyzer checkers, and Enhanced Security features. |
| [`c-bounds-safety`](c-bounds-safety/) | Guides adoption of the C `-fbounds-safety` language extension — pointer annotations, build settings and modes, and runtime debugging of bounds violations. |
| [`device-interaction`](device-interaction/) | Verifies iOS app behavior on device or simulator via screenshots, UI hierarchy inspection, and touch interactions. |
| [`swiftui-specialist`](swiftui-specialist/) | Best practices and idiomatic patterns for writing and reviewing SwiftUI code. |
| [`swiftui-whats-new-27`](swiftui-whats-new-27/) | New SwiftUI APIs, behaviors, and deprecations introduced in the 2027 OS releases (iOS/macOS/watchOS/tvOS/visionOS 27). |
| [`test-modernizer`](test-modernizer/) | Modernizes test suites to use modern Swift Testing features or migrates them from XCTest. |
| [`uikit-app-modernization`](uikit-app-modernization/) | Modernizes UIKit apps for multi-window environments by replacing legacy shared-state APIs with context-appropriate alternatives. |

## Structure

Each skill lives in its own directory and follows the Claude Code skill layout:

```
<skill-name>/
├── SKILL.md          # Skill definition: name, description, and trigger guidance
├── references/       # On-demand reference material loaded when relevant
└── scripts/          # Optional helper scripts
```

The `SKILL.md` frontmatter (`name`, `description`, and trigger notes) tells Claude when to activate the skill; the `references/` files keep detailed guidance out of the main context until it's needed.

## Usage

Place a skill directory where Claude Code discovers skills — for example under `~/.claude/skills/` for personal use or `.claude/skills/` within a project. Claude loads the relevant skill automatically based on the task at hand. It's likely these skills would be picked up by your agent if you link directly through Xcode. 

See the [Claude Code skills documentation](https://docs.claude.com/en/docs/claude-code/skills) for details.