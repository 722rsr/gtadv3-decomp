# `Course_CollisionTest` lift

- Measured 2026-12-07: corpus probe `EXACT 356/356` (was 354/356). All 175
  instruction rows already aligned with both resolved `_08005E14` calls; the
  only miss was the section tail, where gas filled the 2 bytes after the
  354-byte symbol with `46c0` (nop) while the ROM has `00 00`.
- Fix: file-scope `__asm__(".align 2, 0");` after the body's `.size`, the
  existing project idiom (see `src/menu_c2c4.c`). `make matching-ready` PASS;
  the C corpus is now 1676/1676 EXACT.
- Next lead: refresh `backlog_census.py --lift-screen` and select the next
  eligible raw body.
