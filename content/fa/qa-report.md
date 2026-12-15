# Source QA — jalal-al-uyun-18747 (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 89 |
| blocks | 4149 |
| source → extracted chars | 939,700 → 939,977 (0.0% lost) |
| print page markers | 605 |
| footnote refs / bodies | 1208 / 1186 |

## Blocking (0)

- none

## Warnings (5)

- 138 paragraph(s) shorter than 12 chars — check for fragments
- 3 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست مطالب; فهرست منابع
- 34 footnote reference(s) with no body (first: ch-006: ['3'])
- 14 orphan footnote body(ies) (first: ch-007: ['2'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
