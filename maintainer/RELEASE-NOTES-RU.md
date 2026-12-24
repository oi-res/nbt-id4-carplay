## Что нового для пользователя

- **RADIO теперь работает предсказуемо:** одно нажатие ставит музыку CarPlay на паузу и оставляет заводское радио. Возврат с камеры/PDC не выключает радио; одно **MEDIA** возвращает музыку CarPlay.
- **Нет лишних переключений треков в режиме радио:** колесико, iDrive и кнопки у CD управляют только заводскими радиостанциями, пока активен radio mode.
- **Полноценное управление треками:** одиночный качок вверх выбирает предыдущий трек, вниз — следующий; кнопки next/previous возле CD-дисковода работают без дублей.
- **Нет стартового фантомного переключения:** первый статус колесика после запуска daemon используется только как baseline.
- **Прежняя конфигурация сохранена:** RC3-плагин с 60 fps-запросом, `callgain`, PREOPEN, `mic=car`, guard и оригинальный `nbt_decoder` не менялись.

## Скачать и установить

1. Выберите пакет на странице `v2026.12.24-rc.4`:
   - **Полная установка или полное обновление:** [NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys.zip](https://github.com/oi-res/nbt-id4-carplay/releases/download/v2026.12.24-rc.4/NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys.zip).
   - **Только чистая проверенная RC3 → RC4:** [NBT-CarPlay-trackkeys-v1-update.zip](https://github.com/oi-res/nbt-id4-carplay/releases/download/v2026.12.24-rc.4/NBT-CarPlay-trackkeys-v1-update.zip). Заменяется только `cpd`; RC3 rollback прилагается.
2. Сверьте размер и SHA-256 соответствующего ZIP, затем проверьте внутренний `SHA256SUMS`:

   ```text
   NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys.zip
   1582879 bytes
   24b3b9bf8a9ef3e2e351cca02f211565ccea969938dd3dc3fef46a2335e18f0d

   NBT-CarPlay-trackkeys-v1-update.zip
   1606139 bytes
   55510be6001365306bf353dca2d62ac5aae32c758d722e79e04f4abe5defaf06
   ```
3. Откройте подходящую инструкцию:
   - [полная установка и полное обновление](https://github.com/oi-res/nbt-id4-carplay/blob/v2026.12.24-rc.4/docs/INSTALL-RU.md);
   - [прямое обновление исходной версии deeeznuds → RC4](https://github.com/oi-res/nbt-id4-carplay/blob/v2026.12.24-rc.4/docs/UPGRADE-FROM-ORIGINAL-RU.md) — отдельные проверки оригинальных хешей, backup, откат и сохранение оригинального decoder;
   - [короткое обновление RC3 → RC4](https://github.com/oi-res/nbt-id4-carplay/blob/v2026.12.24-rc.4/docs/UPDATE-RC3-RC4-RU.md) — backup, staging, roundtrip, тест и откат.
4. После установки проверьте одиночные качки, кнопки у CD, RADIO/MEDIA, камеру/PDC, музыку и звонок.

Старые автоматические установщики в `dist/` и payloads в `carplay/` **не содержат RC4** и не заменяют эти ZIP. Промежуточные diagnostic/audio и radiopause-тестовые пакеты не являются установочными assets этого выпуска.

## Проверенная конфигурация

Четырнадцать новых policy checks и полные daemon/video gate/PREOPEN/audio/adapter/HMI/guard host tests прошли. Чистая QNX-сборка исходного RC4 commit выполнена; ELF NEEDED и undefined symbols совпали с испытанным `cpd`; source patch roundtrip воспроизвёл исходное дерево.

Точный `cpd` проверен на одном **BMW X6 F16 2016 / NBT-B069 / QNX 6.5.0 x86** с Carlinkit CPC200-CCPA-совместимым адаптером:

- предыдущий трек срабатывает с одного качка вверх;
- кнопки у CD дают по одному переключению без дублей;
- самопроизвольного переключения после запуска нет;
- радио, камера/PDC и возврат через MEDIA сохраняются;
- новых ошибок изображения или звука пользователь не обнаружил;
- итоговое состояние `state=running`.

Это результат проверки одного автомобиля, одного телефона и одного адаптера, а не обещание совместимости с другими конфигурациями. Отдельный сценарий deeeznuds → RC4 является проверенной по файлам и командам процедурой миграции; сам переход на втором автомобиле не выполнялся.

## Известные ограничения

- Краткая вспышка **CarPlay → PDC** сохраняется. Исправленные ранее возвраты camera/PDC → CarPlay не менялись.
- Значение `60` — запрос адаптеру, а не гарантия 60 fps; ограничения RC3 сохраняются.
- При автомобильном микрофоне собеседник может слышать собственное эхо.
- Автоматические installers для RC4 не пересобраны.
- Переход deeeznuds → RC4 разрешён только при точном совпадении исходных контрольных сумм; изменённую установку нельзя обновлять вслепую по короткой инструкции.

## Технические сведения

Daemon/plugin source: [`4c279699b03f2a27f5cfe7ab4552980278552188`](https://github.com/oi-res/nbt-next-carplay/commit/4c279699b03f2a27f5cfe7ab4552980278552188), source tree `db007f195aedd8bf89350e9d50e03b3f0b90ed29`.

RC4 `cpd`: SHA-256 `08cd1e4f55f7feb6d2834f94fe4f801900aeb49d3664ecd0fac7b605e2d2f3a4`, `cksum 615370039 2028464`, маркер `preopen-v3-callgain-v2-radiopause-v2-trackkeys-v1`.

Неизменённые компоненты: RC3 plugin — SHA-256 `367caa095b9ff92c57dce302736ec6930747122880b3a8baf6e60c99d2f25b4f`, `cksum 551423502 36064`; `nbt_decoder` — SHA-256 `2d5df6c57d27ce8d3eae9057c4a8a1b9eb1afeec0b0a060dce843fb06e3148e9`, `cksum 102603378 2018252`.

RC3 rollback `cpd`: SHA-256 `7b6e5af89c3c726b7e06b4092533171e0f1008fc94999a940b9595acb2a22536`, `cksum 4270586115 2027728`.

Методика и обезличенные доказательства: [TRACKKEYS-V1-VALIDATION](https://github.com/oi-res/nbt-id4-carplay/blob/v2026.12.24-rc.4/docs/TRACKKEYS-V1-VALIDATION.md), а также `VALIDATION.md` и `evidence/` внутри ZIP. Хеши компонентов не заменяют SHA-256 самих ZIP.

`nbt_decoder` взят без изменений из исходного дистрибутива; его точная исходная ревизия и integration patch не установлены. Подробности — в `SOURCE.md`. Автоматические GitHub-assets **Source code** относятся к документационному репозиторию; исходники daemon/plugin находятся по явной ссылке на source commit выше.

## Лицензия и конфиденциальность

Использование только некоммерческое: сохраняйте `LICENSE`, `NOTICE.txt`, Required Notice и `licenses/`.

**Не публикуйте исходные журналы с личной информацией; используйте только проверенные обезличенные выдержки.** Пароли, VIN, MAC/UUID, имена устройств и медиаметаданные для отчёта об ошибке не нужны. Музыкальные WAV и приватный QNX SDK не распространяются в пакетах.
