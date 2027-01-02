# dsh-policy-ledger

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**Плагин диагностики установки и реестра доверия только для чтения для DeepSeek Harness: разбирает локальные `.tgz` в памяти, извлекает заявленные возможности и риск R0–R3, сверяет снимки и диагностирует журналы ошибок.**

![Реальная карточка результата инструмента dsh-policy-ledger в DeepSeek Harness Web UI](docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png)

DSH `>=0.4.0-rc.1 <0.5.0-0` (совместим с режимом PTC `0.4.1-alpha.1`) · Node `^24.22.3 || >=26.13.1` · Apache-2.0 · Разбор в памяти · По умолчанию только чтение

### Первый запрос после установки

> Проведи диагностику установки на встроенном примере: какие возможности объявляет пакет, какой уровень риска и почему упала эта строка лога?

## Обзор

`dsh-policy-ledger` выполняет проверку сторонних плагинов DeepSeek Harness (DSH) перед установкой в режиме только чтения: локальный npm `.tgz` разбирается полностью в памяти (без распаковки на диск и без запуска кода пакета), извлекаются инструменты, bundle/client/bin/skill, скрипты сборки, внешние хосты и ссылки на учетные данные, а затем рассчитывается детерминированный уровень риска R0–R3.

При сбое установки `install_diagnose` относит лог к этапу `resolve` / `fetch` / `extract` / `link` / `build` / `activate` / `unknown`, возвращает код ошибки, первопричину, три шага исправления и оценку уверенности; `install_bundle` собирает обезличенный ZIP-архив с доказательствами.

## Быстрый старт

Установите плагин в профиль DeepSeek Harness:

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

Проверьте регистрацию и запустите встроенный синтетический пример:

```bash
# macOS / Linux
dsh --profile <profile> --dump-config | grep dsh-policy-ledger
# Windows PowerShell
dsh --profile <profile> --dump-config | Select-String dsh-policy-ledger
node samples/quickstart/run.mjs
```

## Основные возможности

- **Снимок возможностей в памяти (`trust_capability_snapshot`)**: извлекает заявленные возможности и риск R0–R3 из `.tgz` без распаковки и запуска кода.
- **Детерминированная оценка R0–R3 (`trust_risk_report` / `trust_risk_matrix`)**: вычисляет R0–R3 по фиксированным весам и строит матрицу рисков по набору пакетов.
- **Сравнение и проверка архива (`trust_diff` / `trust_assert_tarball`)**: сравнивает два снимка или перечитывает `.tgz` с вердиктами `pass` / `missing` / `extra` / `changed`.
- **Диагностика логов и проба среды (`install_diagnose` / `install_probe`)**: определяет этап сбоя и проверяет среду (сетевая проверка с таймаутом 5 с только при `network: true`).
- **Обезличенный ZIP-пакет доказательств (`install_bundle`, локальная запись R1)**: заменяет `token` / `secret` / `password` / `api_key` на `<redacted>` и формирует ZIP с `manifest.json` SHA-256.

## Принцип работы

![Архитектура реестра возможностей и логов dsh-policy-ledger](docs/assets/dsh-policy-ledger-flow-v5-light.svg)

1. **Реестр возможностей**: разбор `.tgz` в памяти через `fflate` (лимиты 8 МиБ вход / 32 МиБ распаковка / 5000 записей) с записью в таблицу `snapshots` домена `trust`.
2. **Реестр инцидентов**: классификация журналов ошибок в таблицу `incidents`.
3. **Сверка и экспорт**: проверка через `trust_diff` / `trust_assert_tarball` или выгрузка обезличенного ZIP.

![Реальный вывод quickstart dsh-policy-ledger](docs/assets/quickstart.png)

## Команды, инструменты и интерфейс

Регистрирует 9 агентных инструментов и предоставляет CLI `dsh-policy-ledger`:

| Инструмент | Риск | Назначение |
| --- | --- | --- |
| `trust_capability_snapshot` | R0 | Разбор `.tgz` в памяти, снимок возможностей и риск R0–R3 |
| `trust_diff` | R0 | Сравнение изменений возможностей и роста риска двух снимков |
| `trust_assert_tarball` / `trust_assert` | R0 | Повторная сверка `.tgz` со снимком |
| `trust_risk_report` / `trust_risk_matrix` | R0 | Разбор факторов риска или матрица R0–R3 для парка пакетов |
| `install_diagnose` / `install_probe` | R0 | Диагностика этапов установки и локальная/сетевая проба |
| `install_bundle` | R1 | Запись обезличенного ZIP с доказательствами (`$DSH_TRUST_HOME/bundles/`) |

Полный список параметров см. в [docs/configuration.md](docs/configuration.md).

## Конфигурация

Ключей Schemastery нет; границы путей задаются тремя переменными окружения ([docs/configuration.md](docs/configuration.md)):

- `DSH_TRUST_HOME`: корень для `bundles/*.zip` и проверки записи (по умолчанию `$DSH_HOME/storages/dsh-policy-ledger`).
- `DSH_TRUST_INPUT_ROOTS`: разрешенные каталоги чтения `.tgz` и логов (выход за пределы дает `E_TRUST_PATH_NOT_ALLOWED`).
- `DSH_HOME`: резервный корень хранилища хоста.

## Границы безопасности, права и ограничения

- **Код целевого пакета не выполняется**: `.tgz` разбирается только в памяти, `postinstall` не запускается.
- **Жесткие лимиты против архивных бомб**: `8 МиБ` на `.tgz` (`E_TRUST_ARCHIVE_LIMIT`), `32 МиБ` распаковки и `5000` записей tar (`E_TRUST_TARBALL_LIMIT`).
- **Не заменяет аудит безопасности**: R0–R3 отражает статические декларации и не служит автоматическим блокировщиком.

## Совместимость

- **DeepSeek Harness**: `>=0.4.0-rc.1 <0.5.0-0` (совместим с `0.4.1-alpha.1` PTC)
- **Node.js**: `^24.22.3 || >=26.13.1`
- **Зависимости времени выполнения**: `fflate`, `zod`

## Расширенное использование

- В рабочей среде задайте `DSH_TRUST_INPUT_ROOTS` для ограничения доступных каталогов.
- Типовые проблемы описаны в [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## FAQ

**Блокирует ли плагин установку автоматически?** Нет; он работает как диагностика только для чтения и реестр доверия (локальную запись выполняет только `install_bundle`).

**Обращается ли `install_probe` в сеть по умолчанию?** Нет; только при явном `network: true` (таймаут 5 с).

**Связь с `dsh-install-audit` / `dsh-install-ledger`?** Они устарели `2026-12-06`; используйте `dsh-policy-ledger`.

## Экосистема и совместимость

`dsh-policy-ledger` входит в семейство плагинов PerryLink для DeepSeek Harness. Полный каталог: [docs/family.md](docs/family.md).

## Разработка и лицензия

```bash
pnpm install --frozen-lockfile
pnpm run check
```

Лицензия: [Apache-2.0](LICENSE).
