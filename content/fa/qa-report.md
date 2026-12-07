# Source QA — jalal-al-uyun-18747 (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 90 |
| blocks | 4661 |
| source → extracted chars | 940,059 → 940,060 (-0.0% lost) |
| print page markers | 605 |
| footnote refs / bodies | 1209 / 1191 |

## Blocking (0)

- none

## Warnings (5)

- duplicate chapter title x14: اشاره
- 194 paragraph(s) shorter than 12 chars — check for fragments
- 1 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست مطالب; فهرست منابع
- 17 footnote reference(s) with no body (first: ch-007: ['3'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
