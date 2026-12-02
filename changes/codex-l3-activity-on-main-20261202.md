# Codex's shared shell and L3 activity display, merged with main (2026-12-02)

OpenAI Codex's two pull requests from October, #5 (`codex/yellow-phone-20261015`, the shared yellow-phone shell,
footer and Flash Audit metadata) and #4 (`codex/l3-activity-20261016`, the same plus the shared L3 activity display),
both carry "Astra's OK, 2026-10-18" and had conflicted with `main` since the pictures moved to the hub. #4 already
contains #5. Nothing was pushed to Codex's branches: this branch starts at #4's head (`ea120b2`) and merges `main` into
it, so merging it marks both as merged. Same fix as findastra/deck-duck#13 (card 511 P1, agent workflow fixes).

How each conflict was settled:
- **`index.html`:** no conflict. `main` never changed the page, so it is the placeholder page ("The white rabbit is not
  drawn yet.") with Codex's shared shell, footer and L3 activity display added after it, as Codex built it. The page
  with the Launch buttons is the hub's, not this one; the shell makes no network calls and never talks to the launcher.
- **`AGENTS.md`:** both sides kept: `main`'s desktop-appearance, one-art-source and launcher lines, then Codex's shell
  credit.
- **`pet.json`:** everything on `main` unchanged (the launcher's `runs_on`, the hub repository `astras-pet-os`, the
  desktop pet links, the weekly audit and the `vr-launch` tool); Codex's `framework` and `framework_limitations`. The
  credit for Codex's shell and L3 display is added to `built_with` in date order. Left out: Codex's manual audit and its
  `hub.submit` copy dated 2026-10-15, which would have sent the hub an older audit than the weekly one on `main`.

Codex's footer copy follows Astra's newer rules, as the same footer already does in findastra/platform-platypus:
- Astra, 2026-11-13: "on the unified footer, remove all of the social media links except for the GitHub one." The two
  TikToks and their `pole` / `vr` attributes are gone; Find Out More holds only the GitHub link.
- The Take Me Home! link opens the hub's renamed page, `apps/astras-pet-os-20261008.html`; the old address
  (`apps/astras-pet-apps-20261008.html`, the repo's old name) no longer exists.

Not changed: the launcher (`rift-rabbit-20261024.cs`, `vr-launch-20261024.cs`), its build script, README.md and
`sprite.json`.

Claude Opus 5.5 (`claude-opus-5-5`), 2026-12-02.
