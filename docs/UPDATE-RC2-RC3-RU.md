# Обновление RC2 → RC3: 60 fps, установка, измерение и откат

## 1. Что делает эта сборка

Короткое обновление предназначено только для рабочей установки **v2026.12.22-rc.2 / preopen-v3-callgain-v2** на BMW NBT ID4. Результат — Pre-release **v2026.12.23-rc.3** с уже проверенным на автомобиле плагином.

В RC2 плагин запускал daemon так: `cpd 1280 480 30 cam=1052`. В fps60-test1 изменён один параметр: `cpd 1280 480 60 cam=1052`. Так плагин просит Carlinkit CPC200-CCPA выдать поток 1280×480@60. Аппаратный `nbt_decoder` уже был настроен на 60 обновлений/с и не меняется.

Заменяется только `/var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so`. Файлы `cpd`, `nbt_decoder`, XML, тексты, изображения, настройки микрофона и `callgain` не трогаются.

**60 в команде запуска — запрос адаптеру, который сам по себе не гарантирует реальные 60 fps на любой конфигурации.** На проверенном автомобиле результат подтверждён; после обновления другой конфигурации его нужно измерить по `/var/carplay_dec.log` при движущемся содержимом CarPlay.

## 2. Контрольные значения

| Файл | Размер | `cksum` | SHA-256 |
|---|---:|---:|---|
| `libNbtCarPlay.fps60-test1.so` | 36064 | `551423502 36064` | `367caa095b9ff92c57dce302736ec6930747122880b3a8baf6e60c99d2f25b4f` |
| `rollback/libNbtCarPlay.rc2.so` | 36064 | `1724484724 36064` | `32bd3bac711602e08491fc556e6d48ab921f458f2abfabf1a6a1a36599495a8a` |

Перед установкой на NBT должны быть именно эти компоненты RC2:

```text
4270586115 2027728 /fs/sda0/carplay/cpd
102603378 2018252 /fs/sda0/carplay/nbt_decoder
1724484724   36064 /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so
```

При любом другом значении остановитесь и сохраните вывод. Эта короткая процедура не рассчитана на RC1 или промежуточные экспериментальные сборки.

## 3. Правила безопасности

- Двигатель запущен на всё время загрузки, установки, перезапуска и испытаний. Автомобиль стоит в безопасном месте.
- Не выполняйте одновременно ISTA/диагностику или кодирование.
- **Не останавливайте и не убивайте `nbt_decoder`; не запускайте его вручную.**
- `cpd` останавливать и заменять не нужно. Не запускайте второй `cpd`.
- Не используйте `shutdown`, `mmecli`, `appreset`, `sync`, отключение аккумулятора или удержание кнопки громкости.
- Не перезаписывайте загруженную библиотеку через `cp`: сначала отдельный `.new`, проверка, затем `mv -f`.
- Не удаляйте и не сбрасывайте `proven`, `boots`, `cpd-boots`, `/var/carplay_hwfail`, `/dev/shmem/cpd-hw/started` и другое защитное состояние.
- Не перезапускайте NBT повторно подряд. Новой сборке нужно спокойно проработать не менее 45 секунд для собственной отметки `proven`.
- Пароль NBT вводите только интерактивно; не записывайте его в команды и файлы.
- После перезапуска NBT, чёрного экрана, зависания, неподвижного кадра или ошибки видео прекратите испытания, сохраните журнал и выполните откат. Не повторяйте переходы «для проверки».

Все команды ниже даны **по одной строке**. Если закрыли PowerShell и открыли его заново, снова задайте `$NBT` командой из шага 4.

## 4. Распаковать и проверить комплект

Поместите `NBT-CarPlay-fps60-update.zip` в папку `Downloads` текущего пользователя Windows.

В **PowerShell 5.1**, по очереди:

```powershell
Set-Location (Join-Path $env:USERPROFILE 'Downloads')
```

```powershell
Expand-Archive -LiteralPath '.\NBT-CarPlay-fps60-update.zip' -DestinationPath (Get-Location) -Force
```

```powershell
Set-Location -LiteralPath '.\NBT-CarPlay-fps60-update'
```

```powershell
$NBT = 'root@169.254.199.99'
```

```powershell
Get-Item -LiteralPath '.\libNbtCarPlay.fps60-test1.so', '.\rollback\libNbtCarPlay.rc2.so' | Select-Object Name, Length
```

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\libNbtCarPlay.fps60-test1.so', '.\rollback\libNbtCarPlay.rc2.so' | Select-Object Path, Hash
```

Оба размера должны быть `36064`; хеши должны совпасть с таблицей в разделе 2. При несовпадении не продолжайте.

## 5. Проверить RC2 на автомобиле, ничего не меняя

В **PowerShell 5.1**:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'echo ===FILES===; cksum /fs/sda0/carplay/cpd /fs/sda0/carplay/nbt_decoder /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so; echo ===STALE===; cat /dev/shmem/cpd-hw/decoder.stale; echo ===HWFAIL===; if [ -e /var/carplay_hwfail ]; then cat /var/carplay_hwfail; else echo absent; fi; echo ===GUARD===; cd /var/opt/hmi/data/rw/Plugins/NbtCarPlay && for f in proven boots cpd-boots; do echo ===$f===; cat $f 2>/dev/null || echo missing; done'
```

Сверьте три `cksum` с разделом 2. В `decoder.stale` должен быть `0`, `HWFAIL` должен быть `absent`. Значения `proven`, `boots`, `cpd-boots` только запомните, не меняйте.

## 6. Сохранить действующий плагин RC2 на NBT

В **PowerShell 5.1**:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'mkdir -p /var/opt/hmi/data/rw/NbtCarPlay_fps60_test1_backup && if [ ! -e /var/opt/hmi/data/rw/NbtCarPlay_fps60_test1_backup/libNbtCarPlay.so ]; then cp -p /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so /var/opt/hmi/data/rw/NbtCarPlay_fps60_test1_backup/libNbtCarPlay.so || exit 1; fi && cksum /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so /var/opt/hmi/data/rw/NbtCarPlay_fps60_test1_backup/libNbtCarPlay.so'
```

Обе строки должны быть `1724484724 36064`. Существующая резервная копия не перезаписывается. При другом результате остановитесь.

## 7. Загрузить fps60 как отдельный staging-файл

**Исключение: этот шаг выполняется в `cmd.exe`, потому что используется бинарное перенаправление `<`.** По очереди:

```bat
cd /d "%USERPROFILE%\Downloads\NBT-CarPlay-fps60-update"
```

```bat
set NBT=root@169.254.199.99
```

```bat
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/libNbtCarPlay.so.fps60-test1.new && cksum /var/opt/hmi/data/rw/libNbtCarPlay.so.fps60-test1.new" < libNbtCarPlay.fps60-test1.so
```

Ожидается одна строка:

```text
551423502 36064 /var/opt/hmi/data/rw/libNbtCarPlay.so.fps60-test1.new
```

Отсутствие ошибки `cat` без правильного `cksum` успехом не считается. `sync` не используется.

## 8. Проверить обратное скачивание

Оставаясь в **`cmd.exe`** — это тоже исключение из-за `>`:

```bat
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat /var/opt/hmi/data/rw/libNbtCarPlay.so.fps60-test1.new" > libNbtCarPlay.fps60-test1.roundtrip.so
```

Вернитесь в **PowerShell 5.1** в каталоге комплекта:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\libNbtCarPlay.fps60-test1.so', '.\libNbtCarPlay.fps60-test1.roundtrip.so' | Select-Object Path, Hash
```

Оба хеша должны быть `367caa095b9ff92c57dce302736ec6930747122880b3a8baf6e60c99d2f25b4f`.

## 9. Установить только плагин

В **PowerShell 5.1**:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'mv -f /var/opt/hmi/data/rw/libNbtCarPlay.so.fps60-test1.new /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so && chmod 755 /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so && cksum /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so /fs/sda0/carplay/cpd /fs/sda0/carplay/nbt_decoder'
```

Ожидаются:

```text
551423502   36064 /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so
4270586115 2027728 /fs/sda0/carplay/cpd
102603378 2018252 /fs/sda0/carplay/nbt_decoder
```

Не запускайте и не останавливайте `cpd` или `nbt_decoder` вручную.

## 10. Один штатный перезапуск и проверка версии

Выберите **Мультимедиа → CarPlay → «Перезагрузить NBT»**. Не используйте SSH-команды для перезапуска.

После появления CarPlay оставьте сессию спокойно работать не менее **180 секунд**. Не перезапускайте повторно, если меню появляется не сразу. Через 45 секунд стабильной HMI-сессии новая сборка должна записать собственный `proven`.

Затем в **PowerShell 5.1**:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'echo ===FILES===; cksum /fs/sda0/carplay/cpd /fs/sda0/carplay/nbt_decoder /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so; echo ===CPD_ARGS===; pidin arguments | grep /fs/sda0/carplay/cpd; echo ===CPD_START===; grep cpd.start /dev/shmem/cpd.log | tail -3; echo ===HWFAIL===; if [ -e /var/carplay_hwfail ]; then cat /var/carplay_hwfail; else echo absent; fi; echo ===STALE===; cat /dev/shmem/cpd-hw/decoder.stale; echo ===GUARD===; cd /var/opt/hmi/data/rw/Plugins/NbtCarPlay && for f in proven boots cpd-boots; do echo ===$f===; cat $f 2>/dev/null || echo missing; done; echo ===STATE===; cat /dev/shmem/cpd-hw/state'
```

Ожидаются:

- в `CPD_ARGS` процесс `/fs/sda0/carplay/cpd 1280 480 60 cam=1052`;
- стартовая метка daemon остаётся `preopen-v3-callgain-v2`;
- `proven` → `fps60-test1-2026.12.23`;
- `HWFAIL` → `absent`, `decoder.stale` → `0`, `state` → `running`;
- контрольные суммы соответствуют разделу 9.

Если аргумент остался `30`, новый плагин не применился: не измеряйте FPS и не меняйте другие файлы. Если `proven` не появился, `HWFAIL` существует или состояние не `running`, сохраните журнал по разделу 13 и выполните откат.

## 11. Измерить реальные FPS

На неподвижном экране низкая частота кадров нормальна и ничего не доказывает. Все действия — на стоящем автомобиле.

1. Откройте CarPlay и в течение примерно 30 секунд непрерывно прокручивайте длинный список либо используйте движущуюся/масштабируемую карту. Не оставляйте статичный домашний экран.
2. Сразу после движения выполните в **PowerShell 5.1**:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'tail -35 /var/carplay_dec.log'
```

3. Если строки `stats` попали только на неподвижный период, повторите измерение при движении и снова снимите последние строки. Не повторяйте тест после ошибки или зависания.

Как читать результат:

- **`decoded` устойчиво около 58–60/s, `shown` близко к `decoded`, повторов и ошибок мало или нет** — реальный поток и показ около 60 fps подтверждены в этом сценарии.
- **`decoded` около 30/s при аргументе `60`** — адаптер или телефон фактически остались на 30; NBT не превращает 30 входных кадров в 60 уникальных.
- **Плавающие 40–59/s** — устойчивые 60 не подтверждены; возможны ограничения адаптера, Wi-Fi, битрейта или телефона.
- **Много `repeats`** — декодер повторяет прежний кадр; по одному `shown` нельзя считать это 60 уникальными кадрами.
- **Растущие `replaced`, `errors`, `while hidden`, выпадения изображения** — результат неуспешный; сохраните журнал и откатитесь.
- Строки `hw: ... pictures decoded by the car` подтверждают аппаратное декодирование; программный fallback и любой `carplay_hwfail` для этого теста нежелательны.

Точное `60.0` в каждой пятисекундной строке не обязательно. Важны устойчивые значения около 60 именно во время непрерывного обновления изображения.

## 12. Функциональная проверка

Только если FPS-тест прошёл без ошибок:

1. Проверьте обычный выход в меню iDrive и возврат в CarPlay.
2. Проверьте музыку через динамики автомобиля, управление и отсутствие новых задержек/рассинхронизации.
3. Один раз проверьте PDC → CarPlay, затем камеру → CarPlay. При мелькании оцените, не появилась ли новая задержка или неподвижный кадр.
4. Если используется автомобильный микрофон, сделайте короткий контрольный звонок и убедитесь, что прежняя настройка `callgain` сохранилась.

Немедленно прекратите испытания при перезапуске NBT, чёрном экране, неподвижном кадре, сообщении об ошибке видео, неправильной работе камеры или звука. Сохраните журнал и выполните откат.

## 13. Сохранить полный журнал результата

**Исключение для `cmd.exe`: текстовый результат сохраняется через `>`.** По очереди:

```bat
cd /d "%USERPROFILE%\Downloads"
```

```bat
set NBT=root@169.254.199.99
```

```bat
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "echo ===FPS_STATS===; tail -180 /var/carplay_dec.log; echo ===CPD===; cat /dev/shmem/cpd.log; echo ===PLUGIN===; cat /dev/shmem/cpd-plugin.log; echo ===FILES===; cksum /fs/sda0/carplay/cpd /fs/sda0/carplay/nbt_decoder /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so; echo ===ARGS===; pidin arguments | grep /fs/sda0/carplay/cpd; echo ===HWFAIL===; if [ -e /var/carplay_hwfail ]; then cat /var/carplay_hwfail; else echo absent; fi; echo ===STALE===; cat /dev/shmem/cpd-hw/decoder.stale; echo ===GUARD===; cd /var/opt/hmi/data/rw/Plugins/NbtCarPlay && for f in proven boots cpd-boots; do echo ===$f===; cat $f 2>/dev/null || echo missing; done; echo ===STATE===; cat /dev/shmem/cpd-hw/state" > NBT-CarPlay-fps60-update-logs.txt
```

Пришлите `%USERPROFILE%\Downloads\NBT-CarPlay-fps60-update-logs.txt` и коротко укажите:

- чем наполняли экран во время измерения: прокрутка списка / движущаяся карта / другое;
- типичные строки `decoded/shown` и были ли `repeats`, `replaced`, `errors`;
- плавность относительно RC2: лучше / одинаково / хуже;
- обычное меню, PDC, камера, музыка и звонок: норма / что изменилось;
- были ли перезапуски, чёрный экран, зависания и потребовался ли откат.

Журнал может содержать идентификаторы телефона и другие личные данные. Не публикуйте его без предварительной проверки и обезличивания.

## 14. Откат на RC2

Откат возвращает только плагин RC2. `cpd`, `nbt_decoder`, настройки микрофона и `callgain` не меняются. Защитные файлы вручную не очищаются.

### 14.1. Подготовить копию из резервной копии на NBT

В **PowerShell 5.1**:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'if [ ! -e /var/opt/hmi/data/rw/NbtCarPlay_fps60_test1_backup/libNbtCarPlay.so ]; then echo BACKUP_MISSING; exit 1; fi && cp -p /var/opt/hmi/data/rw/NbtCarPlay_fps60_test1_backup/libNbtCarPlay.so /var/opt/hmi/data/rw/libNbtCarPlay.so.rc2-rollback.new && chmod 755 /var/opt/hmi/data/rw/libNbtCarPlay.so.rc2-rollback.new && cksum /var/opt/hmi/data/rw/NbtCarPlay_fps60_test1_backup/libNbtCarPlay.so /var/opt/hmi/data/rw/libNbtCarPlay.so.rc2-rollback.new'
```

Обе строки должны быть `1724484724 36064`. Только после совпадения переходите к 14.3.

### 14.2. Если резервная копия недоступна: загрузить приложенный RC2

Это запасной вариант вместо 14.1. В **`cmd.exe`**, из каталога комплекта — исключение из-за `<`:

```bat
cd /d "%USERPROFILE%\Downloads\NBT-CarPlay-fps60-update"
```

```bat
set NBT=root@169.254.199.99
```

```bat
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/libNbtCarPlay.so.rc2-rollback.new && chmod 755 /var/opt/hmi/data/rw/libNbtCarPlay.so.rc2-rollback.new && cksum /var/opt/hmi/data/rw/libNbtCarPlay.so.rc2-rollback.new" < rollback\libNbtCarPlay.rc2.so
```

Ожидается `1724484724 36064`. При другом значении не активируйте файл.

### 14.3. Активировать RC2

В **PowerShell 5.1**:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'mv -f /var/opt/hmi/data/rw/libNbtCarPlay.so.rc2-rollback.new /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so && cksum /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so /fs/sda0/carplay/cpd /fs/sda0/carplay/nbt_decoder'
```

Ожидаются прежние строки RC2 из раздела 2. Затем один раз выберите **Мультимедиа → CarPlay → «Перезагрузить NBT»**. Плагин RC2 имеет идентификатор `preopen-v2-2026.12.19` и должен заново спокойно пройти свой 45-секундный proof. Не запускайте `cpd` или `nbt_decoder` вручную и не удаляйте резервную копию.

## 15. Статус RC3 и проверка результата

Приложенный плагин уже прошёл автомобильный тест на одной конфигурации и публикуется без изменения байтов. Его внутренний `proven` намеренно остаётся `fps60-test1-2026.12.23`, а выпуск называется RC3. Подробности и обезличенные доказательства приведены в `FPS60-VALIDATION.md`.

На другом адаптере или телефоне снова проверьте реальные `decoded/shown`: аргумент `60` сам по себе не гарантирует 60 fps. Если Carlinkit продолжит отдавать 30 fps, разбирайте ограничение адаптера/телефона/Wi-Fi, а не увеличивайте другие параметры вслепую.
