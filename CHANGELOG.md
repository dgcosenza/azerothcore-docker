# Changelog

All notable changes to the `dgcosenza/ac-wotlk-*` Debian 13 container packaging and CI workflows are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Maintained by **Daniel G. Cosenza from FNX Labs**.

---
<!-- changelog:auto -->

## [17.0.0-dev-501c0ac] — 2027-01-02

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (501c0ac)`, Modules `mod-ale (279d095)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from f22d734 to 501c0ac.
  - 8f2d891: fix(Core/Groups): Show group members in battlegrounds correctly (#29833)
  - b7818cf: chore(DB): import pending files
  - 48f8ea4: fix(Core/Items): Check bank and trade when socketing gems (#29848)
  - f2858df: feat(Scripts/Commands): Add .go gameobject name (#29825)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (20 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:a85de080fc718a2fa2bf216c71e649819d7f080671905033efca743d5b57ddf1` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-f22d734] — 2027-01-01

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (f22d734)`, Modules `mod-ale (279d095)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from c030748 to f22d734.
  - bc30ff1: fix(DB/Locales): Correct Korean acore_string argument slots (#29703)
  - 1fa4673: chore(DB): import pending files
  - 011668a: refactor(Core/Server): Drop AccountMgr.h from WorldSession.h (#29698)
  - cb20a67: feat(Core/Scripting): Add PlayerScript hook OnPlayerCanConsumeAmmo (#29620)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (20 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:027a80cf83ab6fafb79431c6dab3ace6d46d8d362c4045df8cec2d45f5759669` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-c030748] — 2026-12-31

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (c030748)`, Modules `mod-ale (279d095)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 2073390 to c030748.
  - 1cf4830: fix(Scripts/Quest): Make demon Varedis immune until the book is used (#29653)
  - ec816d9: chore(CI): Stop hung jobs from holding a runner for 6 hours (#29143)
  - 5243c78: docs(Agents): Require changelogs for breaking changes (#29711)
  - e5d5560: chore(DB): import pending files
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (20 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:0e166af907ea7efd3bae482153ed34d724caab428cb6d478b0b44e578ffcf292` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-2073390] — 2026-12-30

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (2073390)`, Modules `mod-ale (1e15a07)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 61e466c to 2073390.
  - ce71161: fix(Core/Quests): Limit quest reputation to the factions of the quest (#29618)
  - 72e821d: fix(DB/SmartAI): Unlock statue when Atoph is gone (#29539)
  - bc84c0b: chore(DB): import pending files
  - b41f10d: fix(Core/Pets): Let mounted hunters use the stable (#29626)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (19 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:ca09a00d2313999eb114580d42c3caf13009a33798639988ef960be86f9dd606` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-61e466c] — 2026-12-29

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (61e466c)`, Modules `mod-ale (1e15a07)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 7dba05d to 61e466c.
  - ba7d6fd: fix(DB/Vendor): Restock the Halaa weapons in 30 minutes (#29523)
  - 770b955: fix(DB/Creature): Complete the arena vendors of Seasons 6 to 8 (#29466)
  - b5be2c4: fix(Core/Movement): Replace waypoint paths safely on reload (#29513)
  - 1fe9bc2: fix(DB/SAI): Let Alterac Valley creatures use their abilities (#29434)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (19 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:09426d67d78c9cb73c87bc8572a355188971709b2d80e8ff1ab9a406c57b56db` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-7dba05d] — 2026-12-28

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (7dba05d)`, Modules `mod-ale (17cbb99)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 5b46939 to 7dba05d.
  - 88c353a: fix(Core/Spells): Let weapon procs without a set rate follow abilities (#29488)
  - 4d48097: fix(Scripts/Items): Let Death Knight strikes proc Shadowmourne (#29484)
  - e1c1bc6: fix(Core/Guild): Show a new guild name and tabard without a relog (#29483)
  - 0c71169: fix(Core/Graveyard): Use the graveyards of single areas (#29460)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (19 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:40d8d79f61c9267cb817c473c811bad53a116f621b9c4b2ce725d74ada6d6edf` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-5b46939] — 2026-12-27

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (5b46939)`, Modules `mod-ale (17cbb99)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 8a90409 to 5b46939.
  - 0098cea: fix(Scripts/World): Cast healthstones from the Soulwell itself (#29362)
  - 3728aaf: fix(Core/Spells): Clear the client's GCD under .cheat cooldown (#29371)
  - 972c41f: fix(Core/Spells): Cancel growth effects that do not fit (#29374)
  - 440a5ae: perf(DB/Characters): Index the PvP stats and arena log tables (#29402)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (19 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:d9fb2869650a9aea50692074dfb8bc24b037536fb972b0ae089085550b95bdaa` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-8a90409] — 2026-12-26

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (8a90409)`, Modules `mod-ale (17cbb99)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from c98c52b to 8a90409.
  - c7f4802: chore(DB): import pending files
  - be0162e: fix(Core/Spells): Apply percent cooldown modifiers after flat ones (#29305)
  - 7eafcc9: fix(Core/Pet): Cast area pet spells and answer spells without a target (#29303)
  - 7769701: fix(Core/Summons): Link the companion by its summon slot (#29307)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (19 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:0a5d510dfd05bca0d54af0db6db360023443ce4a0bc669330f6bfac2afa6c139` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-c98c52b] — 2026-12-25

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (c98c52b)`, Modules `mod-ale (17cbb99)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from fd78439 to c98c52b.
  - 78c94d1: refactor(Core/Threading): Skip redundant LockedQueue locks when empty (#29291)
  - 2a3b0e0: refactor(Core/Packets): Use geometric growth in ByteBuffer::append (#29294)
  - 6c7b232: fix(Core/Quests): Fix quest failure, escort popups and spell quests (#29293)
  - 878551d: fix(Core/Loot): Count items another group is rolling for (#29282)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (19 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:b4b9c7113f4b5c487afd93231d367843552e017658889366fef556be080aab62` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [17.0.0-dev-5f9a610] — 2026-12-24

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (5f9a610)`, Modules `mod-ale (17cbb99)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from f8e991b to 5f9a610.
  - 9ca73b2: fix(Scripts/Pet): Correct Ebon Gargoyle departure flight (#29084)
  - 0c624c4: chore(DB): import pending files
  - 4902d33: fix(DB/CreatureText): Stop Sartharion from spamming his Lava Strike yells (#29170)
  - e2bb2b6: chore(DB): import pending files
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (19 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:5cdd3d6856cf5145e7454491a6df9c6cd9a668621b09454c409161269f44fece` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [17.0.0-dev-4280513] — 2026-12-23

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (4280513)`, Modules `mod-ale (17cbb99)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 31a3a34 to 4280513.
  - 4280513: refactor(Core/Misc): Fix MSVC conversion warnings (#29161)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (19 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:00bd70dab9a320dd468d151a592c29c91e4a3e644b26e3304746b811f36c3264` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [17.0.0-dev-adf1c44] — 2026-12-22

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (adf1c44)`, Modules `mod-ale (17cbb99)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from ccbd079 to adf1c44.
  - 9cc3868: fix(Core/Spells): Keep active auras when a cast is DR immune (#29127)
  - c34a821: fix(Core/Warden): Judge results after a timing failure, check lengths (#29122)
  - 08d517d: fix(Core/Items): Require a banker for bank items, a vendor for refunds (#29119)
  - 2c3fb19: fix(Core/Gossip): Check the menu id and option cost before scripts run (#29118)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (16 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:dd312b2f04c92d1ee77fa0441da51eb55b1b3efca4f5c1b41dd21a6cfc3a96e7` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [17.0.0-dev-21969f5] — 2026-12-21

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (21969f5)`, Modules `mod-ale (d7ebd23)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from be4c9c1 to 21969f5.
  - 7ee4e32: fix(Core/Spells): check the caster's bags for caster-targeted create-item effects (#29091)
  - 3eff8bc: fix(Scripts/EversongWoods): Teleport ghosts at Duskwither Spire orbs (#29089)
  - 82740d0: chore(DB): import pending files
  - c2e97bb: fix(Core/Spells): Send Raise Dead's cooldown event when its ghoul dies (#29092)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (16 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:41593c1f29c0217fe26ff6b0d88f9b51ab245ebfdd7aa91b50b70f9666bbf6fa` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-be4c9c1] — 2026-12-20

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (be4c9c1)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 064a41b to be4c9c1.
  - d88c19c: fix(DB/SAI): Fuse Black Bloods of Draenor into a Draenor Blood Terror (#28910)
  - 3cc5444: chore(DB): import pending files
  - d5aac0f: fix(DB/Creature): IoC vehicles fire one missile at level 80 (#28869)
  - 9ace27f: chore(DB): import pending files
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (16 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:3f0c2c15e9762342325e4db775a5aa7ae28559c554d1842d044003a63463b82a` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-064a41b] — 2026-12-19

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (064a41b)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from ad589e5 to 064a41b.
  - c5ded20: fix(DB/SAI): Let AV recruiters replace insignias (#28918)
  - 1f1f15c: chore(DB): import pending files
  - ef0e7fa: fix(DB/Loot): Add missing trash loot to Stoic Mammoth (#28912)
  - b953c9a: chore(DB): import pending files
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (16 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:d8fd8782add41bc24386eee933a40b5d20d6af9656e3b4d49f8b15f8f8c47138` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-ad589e5] — 2026-12-18

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (ad589e5)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 05414bd to ad589e5.
  - 51653c2: fix(Core/Pet): Restore scaling auras on the temporary Raise Dead ghoul (#28909)
  - ff8fb08: chore(DB): import pending files
  - e495334: fix(Core/Chat): Keep racial languages in two side interaction chat (#28767)
  - 497cedc: fix(Core/Loot): Hide quest items no master loot candidate can loot (#28897)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (14 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:8e9dc106c3b9b6ab8b122eaf2dda3fee7557793987cc10611fbcce43f89db650` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-05414bd] — 2026-12-17

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (05414bd)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 8d145b2 to 05414bd.
  - 03e672b: fix(DB/Creature): Rebuild Ember Clutch from sniffs (#28851)
  - d7ddd32: fix(DB/Creature): Rebuild Halgrind from sniffs (#28857)
  - abbfe0f: fix(DB/Gameobject): Pool Spotted Hippogryph Down over all its spots (#28889)
  - adc03c1: chore(DB): import pending files
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (14 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:0c897a09678ffa0dd142adb3f2c739e296cc8385d046e40b8fc31a626b520df4` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-8d145b2] — 2026-12-14

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (8d145b2)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 4e71dde to 8d145b2.
  - 4fc9833: fix(Core/Accounts): Reject invalid UTF-8 in AccountMgr string checks (#28776)
  - 3798e33: fix(Core/Spells): Keep party and raid area auras off totems (#28856)
  - b5a1e2e: docs(Agents): Name sniffs by build only in SOURCE (#28853)
  - 358c7db: fix(DB/Instance): Check the raid leader for ICC heroic access (#28863)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (11 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:a4459a434fd2d77e33e9cf077448620eb5be8afa53fff4a6ba4c2fc31f882227` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-4e71dde] — 2026-12-13

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (4e71dde)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from d06a5ef to 4e71dde.
  - 04f8574: fix(DB/Gossip): Fix Loh'atu's pre-quest greeting (#28841)
  - 1ecb4da: fix(Core/Spells): Start a queued cast's GCD where the previous one ended (#28843)
  - d132844: chore(DB): import pending files
  - f6eb332: fix(DB/SAI): replace waypoint cast scripts with SmartAI (#28769)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (11 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:5d95669dd29a79af083447b9723f3756b20161448fc49065fada6d866c4b7a79` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [17.0.0-dev-fc82655] — 2026-12-12

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (fc82655)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 9937495 to fc82655.
  - efe1460: fix(Core/Groups): Pass leadership on when the leader stays offline (#28727)
  - 55db6dc: fix(Core/GameObject): Play despawn animation for single-use traps (#28775)
  - 94b84f9: fix(Core/BG): Send the SotA Titan Relic capture message to both teams (#28818)
  - 8684924: fix(Scripts/Quest): Give the Aquementas totem without being his target (#28832)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (11 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:94df10d2595f43540b92cd5d252cab69ba69c9e931fcd38897dd83be65b96b62` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-9937495] — 2026-12-11

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (9937495)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 2d647b2 to 9937495.
  - 8a76e85: fix(Scripts/Ulduar): Keep Mimiron's phase 4 Laser Barrage beam on its damage (#28765)
  - 9937495: fix(Core/Warden): Count the full size of page and driver checks (#28794)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (11 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:2184e28f26d4b9fdd53b9b5cdd2d47f6f9416cc93711a1a11fb5349b11cff7aa` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-2d647b2] — 2026-12-10

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (2d647b2)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from fb8debd to 2d647b2.
  - a918e76: fix(Core/Auction): Reply to refused bids, sales and cancels (#28781)
  - bfd6747: fix(Core/Chat): Fix built-in channel rejoin, join replies and owner text (#28762)
  - 4702334: fix(Core): Send SMSG_INVALIDATE_PLAYER and SMSG_GROUP_CANCEL (#28774)
  - eb1136c: fix(Core/Stats): Fix character sheet dodge, parry, spell power and AP (#28772)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (11 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:bc75f61432b547d7a3170046095836305a7fcc37e563cac0128550552cba0e42` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-fb8debd] — 2026-12-09

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (fb8debd)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from e15fa12 to fb8debd.
  - c8cce2f: fix(Core/Network): Add pre-login deadlines to world and auth sockets (#28748)
  - af4bbba: fix(Scripts/StormPeaks): Add Iron Watcher speed-up and emotes (#28750)
  - 73b1aa0: chore(DB): import pending files
  - 7b4eeeb: fix(Core/Movement): Let knockbacks override server jumps on players (#28753)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (11 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:6e1d24a7c3e649202f8720991ab89837380f216ef1877d8371cb376169ddd2ad` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-e15fa12] — 2026-12-08

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (e15fa12)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from b0049ff to e15fa12.
  - 193c0df: fix(Core/Chat): Fix BG raid warnings and AFK/DND handling (#28737)
  - e2ac2eb: fix(DB/Gameobject): Remove unpooled legacy Bloodmyst Isle ore veins (#28632)
  - 131b1e8: chore(DB): import pending files
  - 2b2c2f4: fix(Scripts/UtgardePinnacle): Correct Svala's flight, hover and death (#28664)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (11 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:4b9c626d544d24ae45c0361ace54af1f1bfd82c4cffbb33761bdc369b4b52c89` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-b0049ff] — 2026-12-07

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (b0049ff)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from d5111ca to b0049ff.
  - 44c6f68: fix(Scripts/Spells): Let HoTs proc healing trinkets (#28713)
  - 3db98c5: fix(Core/Player): Check state for spirit healers and resurrection (#28716)
  - 2ffd276: fix(Core/Spells): Stop redirected chain spells from jumping (#28717)
  - b895ce1: chore(DB): import pending files
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (11 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:10e1fff1127efca3302d1dcef452568ecb72ad40f399931de24ee1be4889db80` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-d5111ca] — 2026-12-06

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (d5111ca)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from e4c6b21 to d5111ca.
  - 2e86f16: fix(Core/Globals): Reserve character GUIDs retained by achievements (#28329)
  - 670e825: fix(Core/Quests): Keep WotLK skill points valid (#28434)
  - 3381cc1: fix(DB/Spells): Make Bone Storm ignore armor (#28702)
  - 55e6d8a: chore(DB): import pending files
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (11 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:590a23ab54fe49d2a9d20c44f51405daf2f752fd3ea197ab0f798b0a48421944` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-e4c6b21] — 2026-12-05

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (e4c6b21)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from dd740eb to e4c6b21.
  - 113820f: chore(DB): import pending files
  - 85b6e27: fix(Scripts/DireMaul): Implement the Warlock Dreadsteed ritual (#28619)
  - 6cf7482: chore(DB): import pending files
  - 6d16b10: fix(Scripts/Pet): Restore the Argent Squire gossip (#28022)
- CVEs resolved since previous scan: `CVE-2026-107494`, `CVE-2026-124709`.
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:210814b58a1ecbd45ae3f7f82d20cd0500fd1f4eb59f86841cb5661dde9360ee` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-dd740eb] — 2026-12-04

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (dd740eb)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 78e9e92 to dd740eb.
  - 015d1cf: chore(DB): import pending files
  - 5bfa34d: fix(Core/Movement): Send SMSG_FLIGHT_SPLINE_SYNC for cyclic splines (#28660)
  - 165bdfd: fix(Scripts/Moonglade): Start No Mere Dream escort from Grasp of the Emerald Dream (#28631)
  - 438aa6f: chore(DB): import pending files
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (13 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:4e926be5b0144ef81d9048dd3657c011a5ac5cbd8b3bcb582f3ba6c9428c2aff` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-78e9e92] — 2026-12-03

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (78e9e92)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 4754888 to 78e9e92.
  - cf64b31: fix(Core/Groups): Send each aura's flags in SMSG_PARTY_MEMBER_STATS (#28637)
  - 0785d0d: fix(Core/Handlers): Send the subcode the client reads in SMSG_READ_ITEM_FAILED (#28642)
  - f209529: fix(Core/Handlers): Send the trade update sequence the client expects (#28641)
  - 082ad0d: fix(Core/Packets): Send absorbed before resisted in SMSG_ENVIRONMENTAL_DAMAGE_LOG (#28640)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (13 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:40e3468f2c2eac0b13403c13220f53bd953f9b2fb02681e6d1611a07213631a3` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-4754888] — 2026-12-02

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (4754888)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 0cb60ea to 4754888.
  - 6d117f5: fix(DB/SpellGroup): Stop Faerie Fire armor reduction stacking with minor armor debuffs (#28620)
  - 95c0f8d: chore(DB): import pending files
  - 67c96ee: fix(DB/Ulduar): Despawn Molgeim's Rune of Power after 37s (#28629)
  - 4754888: chore(DB): import pending files
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (13 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:caa1ae235fee33d2d8d8a5f406dc2f7577433e8d8b5c03dac73bc61bb494f115` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-0cb60ea] — 2026-12-01

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (0cb60ea)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream status: no new upstream release since previous build; refreshed base OS and dependencies.
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (13 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:1569d58151c7bb7da6cd43afd9811948055cc67ef05d97dae2262c9429fad897` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-0cb60ea] — 2026-11-30

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (0cb60ea)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 6d30321 to 0cb60ea.
  - fbb8ff6: fix(Core/Spells): Fire CAST phase procs for triggered spells (#28609)
  - 701393e: chore(DB): import pending files
  - f982184: fix(DB/Scholomance): Make Vectus and Marduk hostile on Dawn's Gambit (#28616)
  - 509db9e: chore(DB): import pending files
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (13 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR + GitLab): `dgcosenza/ac-wotlk-worldserver@sha256:218f24e10097a36292d091ebd826eb30be0a99ec7db025c3816bb57411308bc9` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-6d30321] — 2026-11-29

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (6d30321)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 0456e5c to 6d30321.
  - 6b30a18: chore(DB): import pending files
  - f785e2b: fix(DB/Quest): Implement Sar'this Event for quest The Soul Cannon of Reth'hedron (#27897)
  - 8faa69a: chore(DB): import pending files
  - 9471e19: fix(Scripts/Spells): Extend Rupture damage with Glyph of Backstab (#28332)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (13 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/ac-wotlk-worldserver@sha256:3ced08e5f39b5638f796dacfa058631ae28424365aeb41328182f6cfe8338ef1` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-0456e5c] — 2026-11-28

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (0456e5c)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 65e5a98 to 0456e5c.
  - 57d7b10: fix(Core/Vehicle): Keep a player vehicle's passengers across a map change (#28590)
  - 54dc2f3: fix(Core/Spells): Fix autocast conditions and stacking for hunter pet abilities (#27422)
  - 14e95f0: fix(Core/Guild): Show items put in a new bank tab (#28586)
  - 5b770cc: fix(Core/Petitions): Keep unsigned charters signable after restart (#28589)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (13 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/ac-wotlk-worldserver@sha256:adf93462d220db4438bd0d9a3a400703a05e7bb0da7aef25956a57cfd29a7d65` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [17.0.0-dev-65e5a98] — 2026-11-27

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (65e5a98)`, Modules `mod-ale (a186f59)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream changes:
  - AzerothCore master advanced from 8e27b16 to 65e5a98.
  - 8fc3b09: fix(Core/Pet): Avoid cooldowns on failed casts (#27170)
  - 65e5a98: feat(CI): List failed e2e tests on the run summary (#28585)
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (13 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/ac-wotlk-worldserver@sha256:f27569b557603516b824acbe2950a374aab72c22b889aee7c46c319046279ce9` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [17.0.0-dev-cda3f63] — 2026-11-26

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (cda3f63)`, Modules `mod-ale (84b85cc)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream status: no new upstream release since previous build; refreshed base OS and dependencies.
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (13 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/ac-wotlk-worldserver@sha256:dbaadd6fb194eeef4557b394a9b486b91bd5e31aede26de6ee9ddb79b120307f` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [17.0.0-dev-5aa4795] — 2026-11-25

### Automated Daily Build
- Verified components: AzerothCore `17.0.0-dev (5aa4795)`, Modules `mod-ale (84b85cc)`, Targets `authserver, worldserver, db-import`, MySQL Client `Oracle MySQL 8.4 LTS`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64` (native smoke tests + Dive efficiency gate).
- Upstream status: no new upstream release since previous build; refreshed base OS and dependencies.
- Vulnerability gate: **0 fixable Critical/High** in Trivy and Grype (SBOM scan) (13 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/ac-wotlk-worldserver@sha256:5dc05b7333cb3d1c8121639bf05d393a2c15601177207e7b702989f4b172c204` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).
---

## [17.0.0-dev-3a25f72] — 2026-11-24

### Added
- Initial multi-target **Debian 13 (`trixie-slim`)** source build for **AzerothCore WotLK** (`authserver`, `worldserver`, and `db-import`) compiled with Clang 19, Ninja, and statically linked Boost.
- Full drop-in parity with `acore/ac-wotlk-*` (`/azerothcore/entrypoint.sh`, `/azerothcore/env/dist/*`, non-root `acore` UID/GID `1000`, `mysql`/`mysqladmin` clients, `tini` PID 1, `no-new-privileges:true`, TCP healthchecks).
- Seven-step automated daily CI pipeline (`.github/workflows/daily.yml`) with Buildx/ccache caching, Trivy and Grype fixable Critical/High blocking gates on all three images, Syft SPDX SBOMs, smoke tests (`tests/smoke.sh`), automated docs/Hub sync, and `ci-failure` issue alerting.
