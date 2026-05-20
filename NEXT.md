# Next

Working list of what is queued up for DeCTF2 on my fork. Personal notes — should not be merged into upstream `DeZilla01/DeCTF2`; cherry-pick from feature branches rather than merging `main` wholesale when sending PRs upstream.

## Open PRs (waiting on DeZilla01)

- [#1](https://github.com/DeZilla01/DeCTF2/pull/1) — pom portability + config.yml tab fix + LuckPerms guard
- [#2](https://github.com/DeZilla01/DeCTF2/pull/2) — tooling files (`.editorconfig`, `.gitattributes`, `.gitignore`) + parseSigns hardening

DeZilla said he is "currently inactive" but available to talk. No urgency; revisit if no response in a couple weeks.

## Questions for DeZilla when he has time

1. **Where did the original McCTF maps come from?** Personal stash, community archive, or rebuilt from scratch? This is the biggest blocker for me — without map content nothing else really matters.
2. **What is the sign syntax `parseSigns` expects?** It looks for `{key}` and `{key=value}` patterns. Is there a documented list of valid keys (`red`, `blue`, `spawn`, `flag`, etc.) anywhere?
3. **What MC version are the bundled maps saved on?** `small4team.zip` / `default.zip` are data version 3578 (MC 1.20.2), but the plugin targets 1.20.1.
4. **What format is the `.zip`** — just a zipped world folder (region/, level.dat, etc.) or something more specific?
5. **Any in-flight branches I should avoid stepping on?**

## Bugs / cleanup not in PRs yet

- [ ] Bundled default map chunks are MC 1.20.2 data. Need to regenerate on 1.20.1, or bump the API target to a version that accepts them.
- [ ] README claims MC 1.19, pom targets 1.20.1. Trivial doc PR.
- [ ] `pom.xml` `maven.compiler.source` / `target` is `1.8`. Paper 1.20.1 needs JDK 17 at runtime anyway. Bump to 17.
- [ ] `GameMain` (and likely others) uses `System.out.println` in places. Paper nags about it. Should switch to `getLogger().info()`.

## Research before chatting with DeZilla

- [ ] Read `parseSigns` end-to-end and write down every `{key}` / `{key=value}` tag it recognises. Even a partial spec would unblock map authoring.
- [ ] Inspect `default.zip` contents — confirm the layout (region/, level.dat, ...).
- [ ] Search community archives for original McCTF maps. Try: r/MinecraftBrawl, planetminecraft.com for "mcpvp ctf" or "mcbrawl ctf", McPvP nostalgia threads.

## Features queued (from the README kit list)

Maintainer's stated priorities:
- BaseKit (combat foundation — sounds like his next focus)
- Heavy, Soldier, Medic, Archer, Pyro, Ninja

Lower priority per README:
- Engineer (old + new "Demoman"), Chemist, Mage, Dwarf, Elf, Scout, Necro, Angel, Wraith, Paladin, Dragger, Shade, Weirdo, Fashionista, Warlock

## Workflow reminders

- `git fetch upstream && git merge upstream/main` to pull DeZilla's changes when he updates.
- Feature branches off `main`. PR to `DeZilla01/DeCTF2:main` via `gh pr create --repo DeZilla01/DeCTF2`.
- Local `main` is the working trunk on my fork. NEXT.md lives here only — strip it before submitting any PR upstream.
