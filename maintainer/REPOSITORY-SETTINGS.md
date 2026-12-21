# Настройки репозитория и публикация документации

Этот файл предназначен для maintainer и не является частью пользовательской установки.

## 1. Структура изменений

Скопируйте файлы комплекта в корень репозитория с сохранением относительных путей:

```text
README.md
README.ru.md
docs/README.md
docs/INSTALL-RU.md
docs/MIC-RU.md
docs/LEGACY.md
docs/PREOPEN-V3-VALIDATION.md
carplay/README.md
dist/README.md
maintainer/RELEASE-NOTES-RU.md
maintainer/REPOSITORY-SETTINGS.md
```

Каталоги `carplay/` и `dist/` пока не перемещаются: это сохраняет старые внешние ссылки. Добавленные в них README создают предупреждение непосредственно в месте, где пользователь видит legacy-файлы.

## 2. Настройки GitHub, которые нельзя изменить через Markdown

Перед публикацией обновлённого README:

1. **Settings → General → Features → Issues:** включить Issues. Пока Issues выключены, не публиковать призыв отправлять отчёты в issue tracker.
2. **About → Description:**

   ```text
   Verified CarPlay packages and installation guides for BMW NBT ID4
   ```

3. **About → Website:**

   ```text
   https://github.com/oi-res/nbt-id4-carplay/releases/tag/v2026.12.21-rc.1
   ```

4. **About → Topics:** добавить `bmw`, `nbt`, `carplay`, `qnx`, `idrive`.
5. Обновить текст существующего релиза из `maintainer/RELEASE-NOTES-RU.md`.

Если ZIP не пересобирается, его текущий SHA-256 остаётся:

```text
4e630e4cc2f43ff8ba1283bad1a6049eb2d51104d9858d9c435ad0cd0993c311
```

Если ZIP пересобран даже только ради документации, обязательно вычислить новый SHA-256 и заменить значение в описании релиза. Нельзя сохранять старый хеш рядом с новым asset.

## 3. Шаблон issue

После включения Issues создайте `.github/ISSUE_TEMPLATE/bug-report.yml`:

```yaml
name: Installation or release problem
description: Report an RC1 installation, update, microphone or rollback problem
title: "[RC1]: "
labels: [bug]
body:
  - type: markdown
    attributes:
      value: |
        Do not include passwords, raw personal logs, VINs, device names or media metadata.
  - type: input
    id: vehicle
    attributes:
      label: Vehicle and head unit
      description: For example, BMW X6 F16 2016 / NBT-B069 / QNX 6.5.0 x86
    validations:
      required: true
  - type: input
    id: adapter
    attributes:
      label: CarPlay adapter
    validations:
      required: true
  - type: input
    id: release
    attributes:
      label: Release and ZIP SHA-256
      placeholder: v2026.12.21-rc.1 / 4e630e…
    validations:
      required: true
  - type: dropdown
    id: scenario
    attributes:
      label: Scenario
      options:
        - First installation
        - Update
        - Microphone only
        - Rollback
        - Documentation
    validations:
      required: true
  - type: textarea
    id: action
    attributes:
      label: Exact action and expected result
    validations:
      required: true
  - type: textarea
    id: observed
    attributes:
      label: Observed result
      description: Include error messages and whether the head unit restarted, hung or showed a black screen
    validations:
      required: true
  - type: textarea
    id: logs
    attributes:
      label: Reviewed and sanitized technical log excerpt
      description: Relevant lines only; remove personal identifiers and media metadata
  - type: checkboxes
    id: privacy
    attributes:
      label: Privacy check
      options:
        - label: I reviewed the report and removed passwords and personal information
          required: true
```

При необходимости создайте пустой `bug` label или удалите строку `labels: [bug]` перед сохранением шаблона.

## 4. Канонические документы и следующие релизы

Для уже опубликованного RC1 действует правило:

- онлайн `docs/INSTALL-RU.md` — канонический текст документационных исправлений;
- `INSTALL-RU.md` внутри исходного ZIP — автономный снимок;
- бинарники RC1 и их хеши остаются прежними;
- различия в оформлении не являются основанием менять компоненты.

Начиная со следующего релиза:

1. Зафиксировать исходный коммит daemon/plugin и коммит документации.
2. Формировать `INSTALL-RU.md`, `MIC-RU.md`, `VALIDATION.md` и остальные документы пакета из этого коммита.
3. Проверить все относительные ссылки в ZIP: ссылки на файлы репозитория должны быть абсолютными, если целевой файл не включён в пакет.
4. Вычислить SHA-256 ZIP после окончательной сборки и только затем публиковать описание.
5. Не использовать выражения future package или wait for a package после публикации asset.
6. Проверить README на двух языках: одинаковый релиз, одинаковые ограничения и одинаковый статус платформ.

## 5. Правила редактирования команд

SSH-команды в руководстве не переносились и не переписывались ради визуального сокращения. Любое введение общих переменных, helper-скриптов, многострочных команд или изменение порядка проверок требует отдельного технического review и проверки на совместимой NBT.

До такой проверки разрешены только безопасные изменения вокруг команд: оглавление, пояснения, ожидаемый вывод, предупреждения и ссылки. Копировать длинные команды нужно целиком, одной строкой.
