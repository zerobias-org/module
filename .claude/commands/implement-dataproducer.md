---
description: Implement the DataProducer interface for an existing module
argument-hint: <module-identifier>
---

Implement DataProducer for module: $1

`$1` is `<vendor>-[<suite>-]<service>`. The module must already exist with working `<Tag>Api` producers and a green gate.

Follow @.claude/skills/dataproducer-implementation/SKILL.md from "Before starting" through Step 11 (gate). Missing tag operations come first, via `/add-operation`.

Then commit per the `git-and-sdlc` skill: stage by path inside the module directory only, show the owner the files and the message, and ask before committing.
