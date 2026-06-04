# Changelog

All notable changes to this project will be documented in this file.

This project follows a simple release format inspired by Keep a Changelog and uses semantic versioning where practical.

## [0.2.0] - 2026-06-04

Documentation and discoverability polish, plus a more approachable trigger.

### Added

- `think:` as an alias for the `lm:` typed trigger, for users who prefer a plainer word.
- A "Related" section linking the companion skill [gentle-sanity-check](https://github.com/gentle-ai-lab/gentle-sanity-check) and the gentle-ai-lab family, in both README and SKILL.md.
- An explicit note that the skill shapes the agent's disposition and never blocks a clear work request.
- A front-loaded one-line contrast with plan mode in the README.
- `AGENTS.md` called out as a generic instruction target.

### Changed

- Cleaned the README source by removing stray leading indentation introduced during an earlier paste. Rendering is unchanged.

## [0.1.0] - 2026-06-04

Initial release of Gentle Project Lounge, an instruction-only skill for explicit thinking space before implementation.

This release focuses on a small but common problem: coding agents often treat every useful thought as an action request. Gentle Project Lounge gives agents a calmer pattern for receiving uncertainty, preserving project context, and moving into implementation only when the user asks.

The activation model is conservative by design: users opt into lounge mode with `lm:`, configured voice cues, or a dedicated sidecar/lounge thread. Clear implementation requests should proceed normally.

### Release Notes

- Introduces a quiet lounge mode for thinking aloud with coding agents before implementation begins.
- Adds `lm:` as the short typed trigger for lounge mode.
- Adds a multilingual voice trigger reference with opening cues, closing cues, and user-defined trigger patterns.
- Documents optional agent-name triggers and implementation words for voice users.
- Documents strict, guided, and ambient activation modes, with strict as the recommended default.
- Defines exclusions so clear requests to edit, code, run commands, commit, push, publish, or continue implementation proceed normally.
- Adds a Lounge snapshot format for showing what was captured and what was not acted on.
- Trims default status labels to Conversation only, Candidate task, and Ready for handoff.
- Defines accidental activation protection for voice cues followed by clear action requests.
- Provides a concise implementation handoff format that preserves intent without over-specifying the work or silently starting implementation.
- Adds tool-specific installation and adaptation paths for Codex, Claude Code, Cursor, GitHub Copilot, and generic Markdown instruction systems.
- Includes realistic conversation examples for typed triggers, voice triggers, custom trigger patterns, accidental activation protection, and handoff.
- Documents safety and privacy boundaries for instruction-only use.

### Added

- Initial public release of the `gentle-project-lounge` Agent Skill.
- Instruction-only `SKILL.md` with trigger conditions, lounge behavior, boundaries, handoff format, and tone guidance.
- Reference notes explaining the philosophy behind low-pressure project conversation.
- Practical examples for staying in lounge mode and handing off to implementation.
- Repository documentation for installation, safety, compatibility, and contributions.
