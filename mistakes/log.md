# Журнал ошибок (основной источник)

Формат и классификация — `methodology/data-formats.md` §2.
**Следующий свободный ID:** M-0004

<!-- Новые записи добавляются в конец -->

### M-0001 · 2026-12-10 · Grammar, Tenses · systematic (предварительно)
- original: If I have known about the bug earlier, I would have fixed it yesterday.
- corrected: If I had known about the bug earlier, I would have fixed it yesterday.
- why: 3-й тип условных (нереальное прошлое): в части с if — Past Perfect (had + V3), в главной — would have + V3. Главную часть ученик построил верно.
- pattern: — (1 случай; при повторе → паттерн)
- priority: medium
- fix: после диагностики — тема G-023: 6–8 предложений по рабочим ситуациям, затем проверки по SRS
- checks:

### M-0002 · 2026-12-10 · Grammar, Tenses · systematic (предварительно)
- original: The new version of our app released last Friday.
- corrected: The new version of our app was released last Friday.
- why: версия не выпускает себя сама — действие над ней, нужен страдательный залог: was/were + V3. Типично для русскоговорящих («версия вышла»). Без was иногда пишут в медиа-жаргоне, но в стандартном и рабочем английском — was released.
- pattern: — (1 случай; при повторе → паттерн)
- priority: medium
- fix: G-017: active vs passive на IT-примерах (deployed, fixed, merged, released)
- checks:

### M-0003 · 2026-12-10 · Grammar · systematic (предварительно)
- original: I'm looking forward to work with your team.
- corrected: I'm looking forward to working with your team.
- why: в look forward to «to» — предлог, а после предлога глагол идёт с -ing. Так же: be used to, object to, when it comes to.
- pattern: — (1 случай)
- priority: medium (фраза частая в рабочей переписке)
- fix: G-019: глаголы/выражения с -ing vs to-infinitive; шаблоны деловых писем
- checks:
