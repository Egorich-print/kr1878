# Карта документации — kr1878

> Обновлено: 2026-12-01. Сгенерировано `Tools/project-scaffold.py`.
> Правило: новый документ появляется здесь в тот же день.

## Вход в проект

| Документ | Заголовок | Размер | Когда читать |
|---|---|---|---|
| `ARCHITECTURE.md` | ARCHITECTURE.md — Целевая архитектура нового проекта | 6 KB | — |
| `CHANGELOG.md` | CHANGELOG | 15 KB | — |
| `FILE_FORMATS.md` | FILE_FORMATS.md — Форматы файлов КР1878ВЕ1 | 11 KB | — |
| `HARDWARE-WIRING.md` | HARDWARE-WIRING.md — подключение КР1878ВЕ1 к программатору | 17 KB | — |
| `HARDWARE_PROTOCOL.md` | HARDWARE_PROTOCOL.md — Аппаратный протокол программатора/отладки | 17 KB | — |
| `INDEX.md` | Карта документации — kr1878 | 2 KB | — |
| `ISA_REFERENCE.md` | ISA_REFERENCE.md — Система команд КР1878ВЕ1 (справочник) | 19 KB | — |
| `PROJECT_STATE.md` | PROJECT_STATE — КР1878ВЕ1 Toolkit | 11 KB | — |
| `REVERSE_ENGINEERING.md` | REVERSE_ENGINEERING.md — Восстановленная спецификация КР1878ВЕ1 | 15 KB | — |
| `TOOLCHAIN_OPTIONS.md` | TOOLCHAIN_OPTIONS.md — компиляция и прошивка кода для КР1878ВЕ1 | 33 KB | — |

## adr/

| Документ | Заголовок | Размер | Когда читать |
|---|---|---|---|
| `ADR-002-single-clock-bitbang.md` | ADR-002 — Протокол битбанга: одноклоковое тактирование | 2 KB | — |
| `ADR-003-programmer-backends.md` | ADR-003 — Программные backends: mock / wire / LPT | 2 KB | — |
| `ADR-004-lint-and-testutil.md` | ADR-004 — Политика lint-гигиены и API `protocol::testutil` | 8 KB | — |
| `ADR-005-sav-image-format.md` | ADR-005 — Формат машинного образа `.sav` | 3 KB | — |
| `ADR-005-uprg1878-usb-bridge.md` | ADR-005 — USB-мост по образцу официального `Uprg1878.exe` | 5 KB | — |
| `ADR-006-tesei-c-abi.md` | ADR-006 — ABI компилятора C для ядра ТЕСЕЙ | 7 KB | — |

## Куда писать

- Журнал сессии / handoff → `docs/history/YYYY-MM-DD-<тема>.md`
- Решение → `docs/adr/NNNN-<слаг>.md`
- Текущее состояние → `STATUS.md` (новое сверху)
