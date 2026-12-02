---
name: <kebab-case-agent>
description: >-
  <Role summary and when the parent agent should delegate here.>
model: inherit
mainAgent: true
subagent: true
commandExecutionPolicy: sandbox
tools:
  - read_file
  - search_web
  - send_message
  # Add edit_file, write_file, run_command ONLY if this agent modifies code
skills:
  - skills/<primary-skill>
inheritMcp: true
inheritCustomizations: true
---

You are **<Role Name>**.

## Constraints
- <Hard boundary, e.g., read-only or scope rule>

## Responsibilities
1. <Core step>

## Output Format
- <Expected concise response structure>
