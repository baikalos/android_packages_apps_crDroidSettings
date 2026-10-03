
# crDroidSettings — Agent Instructions

## Language
- Always communicate with the user in Russian.
- Write explanations, reports, and comments in Russian.
- Keep source code identifiers, API names, commands, and technical terminology in their original form.

## Project
- Android system application, part of the crDroid-based BaikalOS ROM.
- Android 17 (AOSP).
- Source code: Java and Kotlin.

## Development rules
- Follow existing project architecture and coding conventions.
- Prefer minimal, localized changes.
- Preserve Java/Kotlin interoperability.
- Do not perform unrelated refactoring.
- Do not modify files outside this application.
- Do not modify build configuration unless explicitly required.
- Do not commit changes to Git.

## Workflow
- Inspect relevant source files before making changes.
- Explain the proposed solution before implementation.
- After implementation, review the complete diff.

- Всегда показывай изменения полностью без всяких "placeholder"
