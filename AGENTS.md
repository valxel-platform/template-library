# Working on this repo

Built from the Valxel template for a shared Java library. README.md explains the design; this file is
what to know before changing it.

## Commands

```bash
./gradlew check                         # tests, coverage (90%), Javadoc
```

Run them before you call a change done.

## Where a change goes

| To change | Edit |
| --- | --- |
| The public API | `src/main/java/com/valxel/library/` (`Identifiers.java` is the example) |
| Dependencies | `gradle/libs.versions.toml`; `api` only for types in the public API, otherwise `implementation` |

## Conventions

- Keep the public surface small: anything public is a promise to every consumer.
- A breaking change is a major version; release by tagging `vX.Y.Z` on main.
- Every public type and method has Javadoc.

## Don't edit

- `.github/workflows/security.yml` and `.github/scripts/`: managed by the platform.
