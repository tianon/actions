<!-- remove from file when complete; keep a double space between TODO entries so they're more readable / digestible -->
<!-- sub-bullets (2-space indent, `-`, cuddled -- no blank line between parent and sub-bullets, nor between sibling sub-bullets) are for related side notes subordinate to the main item but distinct enough to stand alone -- use a semicolon continuation for the same thought, a sub-bullet for a related angle, and a new top-level entry for a separate concern; sub-sub-bullets are fine too -->

- privilege: automatically update PR titles to remove "chore:" (open source is not a chore)

- setup-go: we need some way to weaponize the `stable` + `oldstable` + `go.mod` pattern
  - for starters, we should document it
  - we need some way to auto-skip one of the legs if they're even with another (because `go.mod` points at stable or oldstable, for example)
  - often `go.mod` will point at an older release of one of the two release branches, so there's no duplication even though it looks like there is, so that should be documented too
