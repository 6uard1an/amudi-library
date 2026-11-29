# Whole-book HOLD catalog hotfix

This commit removes 521 books that the 2026-11-29 Amudi rights register marks as whole-book HOLDs from the public catalog, lean catalog, detail shards, and current branch book directories. References to those books were removed from retained catalog and `book.json` metadata. HOLD means the exact edition's redistribution evidence is unresolved; it does not assert that the underlying work is illegal or copyrighted.

The prior public catalog body SHA-256 was `5365040e8cced64d91fcf698d788229cf36d70b0135b1102fad51efe67fe8633`. The filtered catalog body SHA-256 is `331b4f7ff600221d48e9c8d2f7ecd942a01672f17d7e87cb053d3ecc5e473e42`, containing 5,226 entries. The original source files and rights ledger in the Amudi workspace were not changed by this public catalog hotfix.

Historical GitHub releases and Git history may still contain these works. Removing this catalog listing alone does not delete release assets, invalidate old installed downloads, or prove that the remaining editions are fully cleared. Release asset removal and the final app/package rights audit remain separate required work.
