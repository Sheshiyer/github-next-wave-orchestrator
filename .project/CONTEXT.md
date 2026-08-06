# Bounded project context

## Registry evidence

- Registry WorkObject: `program:engineering-orchestration` (`Engineering Orchestration`)
- Knowledge pointer: `20-operations/project-management/paperclip-kpi-skill-routing-2026-05-08.md`
- Repository: `github-next-wave-orchestrator`

## Operating invariants

- Use Codex as the default local approval governor; other clients consume
  the same packet rather than creating competing project state.
- OmniRoute is a model-call transport beneath the project rail, not a
  project or session store.

## Fields needing review

This packet needs review for the following fields before moving to
`reviewed-held`, since this tool could not confidently source them:

- `commands.verify`

## Relocation boundary

This packet is draft-held. The move to a new destination outside the vault
remains blocked until this packet is reviewed, any flagged fields are
resolved, the packet change is committed, an exact manifest is approved,
and a separate live-apply approval exists.
