# Обновление проверенной RC3 до RC4

[Главная](../README.ru.md) | [Вся документация](README.md)

Pre-release `v2026.12.24-rc.4`. Этот короткий сценарий предназначен **только для рабочей чистой `v2026.12.23-rc.3`**. Заменяется только `cpd`; RC3-плагин 60 fps, `nbt_decoder`, `callgain`, микрофон, PREOPEN и guard не меняются.

Для исходной версии deeeznuds используйте отдельную [инструкцию прямого перехода на RC4](UPGRADE-FROM-ORIGINAL-RU.md). Для diagnostic/audio экспериментальных версий и промежуточных radiopause-комплектов этот update-only сценарий не предназначен: используйте полную проверенную установку либо соответствующий им откат на RC3.

## 1. Что нового

- **RADIO** одним нажатием ставит музыку CarPlay на паузу и оставляет заводское радио.
- В режиме радио колесико, iDrive и кнопки у CD не отправляют CarPlay next/previous; возврат с камеры/PDC не перехватывает аудиомаршрут.
- **MEDIA** одним нажатием возвращает музыку CarPlay.
- Один качок колесика вверх выбирает предыдущий трек, вниз — следующий.
- Кнопки next/previous возле CD-дисковода переключают треки CarPlay.
- Первый статус колесика после запуска игнорируется, поэтому стартовый `0xFF` не вызывает фантомное переключение.
- Повторные состояния кнопок панели без отпускания отфильтровываются.

Точная версия проверена на автомобиле пользователя: одиночные качки и кнопки панели работают без дублей, самопроизвольного переключения нет, радио, камера/PDC и возврат через MEDIA сохраняются, новых ошибок изображения или звука нет.

## 2. Контрольные значения

| Файл | Назначение | `cksum` и размер | SHA-256 |
|---|---|---|---|
| `cpd.trackkeys-v1` | Новый RC4 daemon | `615370039 2028464` | `08cd1e4f55f7feb6d2834f94fe4f801900aeb49d3664ecd0fac7b605e2d2f3a4` |
| `rollback/cpd.rc3` | Откат на чистую RC3 | `4270586115 2027728` | `7b6e5af89c3c726b7e06b4092533171e0f1008fc94999a940b9595acb2a22536` |

Перед обновлением обязательны:

```text
4270586115 2027728 /fs/sda0/carplay/cpd
102603378 2018252 /fs/sda0/carplay/nbt_decoder
551423502 36064 /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so
```

Если `cpd` уже имеет `615370039 2028464`, RC4 daemon уже установлен: повторное обновление не нужно.

## 3. Безопасность

- Двигатель должен работать во время загрузки, замены и проверок. Не выполняйте параллельно ISTA или кодирование.
- Пароль SSH вводите только интерактивно.
- Не запускайте второй `cpd`; не останавливайте и не перезапускайте `nbt_decoder` вручную.
- Не используйте `shutdown`, `mmecli`, `appreset`, `sync`, `pidin args`, отключение аккумулятора или удержание кнопки громкости.
- Не удаляйте `proven`, `boots`, `cpd-boots`, `/var/carplay_hwfail` и другое защитное состояние.
- При обрыве соединения сначала проверьте staging и активный файл, не повторяйте всю последовательность.

Команды выполняются в **PowerShell 5.1** по одной строке. Бинарные `<` и `>` — только в отдельно отмеченных командах `cmd.exe`.

## 4. Распаковка и локальная проверка

Скачайте `NBT-CarPlay-trackkeys-v1-update.zip` из RC4 и сверьте SHA-256 ZIP на странице релиза.

```powershell
Set-Location -LiteralPath (Join-Path $env:USERPROFILE 'Downloads')
```

```powershell
Expand-Archive -LiteralPath '.\NBT-CarPlay-trackkeys-v1-update.zip' -DestinationPath (Get-Location) -Force
```

```powershell
Set-Location -LiteralPath '.\NBT-CarPlay-trackkeys-v1-update'
```

```powershell
$SshOptions = @('-o', 'HostKeyAlgorithms=+ssh-rsa', '-o', 'MACs=+hmac-sha1')
```

```powershell
$Nbt = 'root@169.254.199.99'
```

```powershell
$Bad=@(); Get-Content -LiteralPath '.\SHA256SUMS' | ForEach-Object { if ($_ -notmatch '^([0-9a-f]{64})  ?(.+)$') { $Bad += $_ } else { $p=$Matches[2]; $h=$Matches[1]; if (-not (Test-Path -LiteralPath $p -PathType Leaf)) { $Bad += $p } elseif ((Get-FileHash -Algorithm SHA256 -LiteralPath $p).Hash.ToLowerInvariant() -ne $h) { $Bad += $p } } }; if ($Bad.Count -ne 0) { $Bad; throw 'SHA256SUMS не совпали. Не продолжайте.' } else { 'SHA256SUMS: PASS' }
```

Допустим только `SHA256SUMS: PASS`.

## 5. Проверка исходной RC3 и backup

```powershell
ssh @SshOptions $Nbt 'cksum /fs/sda0/carplay/cpd /fs/sda0/carplay/nbt_decoder /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so; pidin | grep cpd; cat /var/carplay_callgain 2>/dev/null || echo callgain-default-1.0' | Tee-Object -FilePath '.\before-rc4.txt'
```

Сверьте три обязательные строки с разделом 2. При другом `cpd` не продолжайте короткое обновление.

```powershell
ssh @SshOptions $Nbt 'if [ -e /var/cpd-before-rc4 ]; then echo BACKUP_EXISTS; else cp -p /fs/sda0/carplay/cpd /var/cpd-before-rc4 && echo BACKUP_CREATED; fi; cksum /fs/sda0/carplay/cpd /var/cpd-before-rc4'
```

Обе строки должны быть `4270586115 2027728`. Существующую копию с другим результатом не перезаписывайте.

## 6. Загрузка и roundtrip-проверка

В **`cmd.exe`**:

```bat
cd /d "%USERPROFILE%\Downloads\NBT-CarPlay-trackkeys-v1-update"
```

```bat
set NBT=root@169.254.199.99
```

```bat
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "mount -uw /fs/sda0 && cat > /fs/sda0/carplay/cpd.rc4.new && chmod 755 /fs/sda0/carplay/cpd.rc4.new && cksum /fs/sda0/carplay/cpd.rc4.new" < cpd.trackkeys-v1
```

Обязательный результат: `615370039 2028464`.

Обратное скачивание также выполняется в **`cmd.exe`**:

```bat
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat /fs/sda0/carplay/cpd.rc4.new" > cpd.rc4.roundtrip
```

В **PowerShell 5.1**:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\cpd.trackkeys-v1', '.\cpd.rc4.roundtrip'
```

Оба хеша должны быть `08cd1e4f55f7feb6d2834f94fe4f801900aeb49d3664ecd0fac7b605e2d2f3a4`.

## 7. Активация и запуск

```powershell
ssh @SshOptions $Nbt 'mount -uw /fs/sda0 && slay cpd; sleep 1; mv -f /fs/sda0/carplay/cpd.rc4.new /fs/sda0/carplay/cpd && chmod 755 /fs/sda0/carplay/cpd && cksum /fs/sda0/carplay/cpd; pidin | grep cpd'
```

Итоговый `cksum` должен быть `615370039 2028464`; работающий `cpd` после остановки не должен оставаться в последней строке вывода.

Перезапустите NBT один раз через **Мультимедиа → CarPlay → «Перезагрузить NBT»**. Не останавливайте decoder вручную. После появления CarPlay оставьте сессию спокойно работать не менее 45 секунд.

```powershell
ssh @SshOptions $Nbt 'cksum /fs/sda0/carplay/cpd /fs/sda0/carplay/nbt_decoder /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so; pidin | grep cpd; grep "cpd start" /dev/shmem/cpd.log | tail -1; cat /var/carplay_callgain 2>/dev/null || echo callgain-default-1.0; cat /dev/shmem/cpd-hw/decoder.stale; cat /dev/shmem/cpd-hw/state'
```

Ожидаются маркер `preopen-v3-callgain-v2-radiopause-v2-trackkeys-v1`, прежний `callgain`, `decoder.stale=0` и `state=running`.

## 8. Автомобильный тест

### A. Колесико и панель

1. В CarPlay включите музыку.
2. Одиночный качок вниз должен выбрать следующий трек, одиночный качок вверх — предыдущий.
3. Повторите по одному качку в каждую сторону: одно действие должно давать ровно одно переключение.
4. Нажмите next и previous возле CD по одному разу, затем повторите с отпусканием. Дублей быть не должно.
5. После запуска не должно быть самопроизвольной смены трека; первый MFL-статус в журнале должен быть `ignored`.

### B. Радио, камера/PDC и MEDIA

1. Нажмите **RADIO**. Колесико и кнопки у CD должны переключать радиостанции, но не треки CarPlay.
2. При активном радио откройте и закройте камеру/PDC: радио должно продолжать играть.
3. Нажмите **MEDIA** один раз: музыка CarPlay и управление её треками должны вернуться.
4. Проверьте обычное меню, изображение, музыку и контрольный звонок.

При перезапуске NBT, чёрном экране, неподвижном кадре, двойных переключениях или новой проблеме со звуком прекратите тест и выполните откат.

## 9. Журнал результата

```powershell
ssh @SshOptions $Nbt 'echo ===FILES===; cksum /fs/sda0/carplay/cpd /fs/sda0/carplay/nbt_decoder /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so; echo ===START===; grep "cpd start" /dev/shmem/cpd.log | tail -1; echo ===MFL===; grep mfl /dev/shmem/cpd.log | tail -30; echo ===PANEL===; grep panel /dev/shmem/cpd.log | tail -20; echo ===RADIO===; grep radio /dev/shmem/cpd.log | tail -20; echo ===AROUTE===; grep aroute /dev/shmem/cpd.log | tail -20; echo ===STATE===; cat /dev/shmem/cpd-hw/state; cat /dev/shmem/cpd-hw/decoder.stale' | Tee-Object -FilePath '.\rc4-update-car-log.txt'
```

Перед публикацией журнала удалите личные идентификаторы и медиаметаданные. Пароль, VIN, MAC/UUID и названия треков для отчёта не нужны.

## 10. Откат на RC3

В **`cmd.exe`** из каталога update-пакета:

```bat
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "mount -uw /fs/sda0 && cat > /fs/sda0/carplay/cpd.rc3-rollback.new && chmod 755 /fs/sda0/carplay/cpd.rc3-rollback.new && cksum /fs/sda0/carplay/cpd.rc3-rollback.new" < rollback\cpd.rc3
```

Обязательный результат: `4270586115 2027728`.

В **PowerShell 5.1**:

```powershell
ssh @SshOptions $Nbt 'mount -uw /fs/sda0 && slay cpd; sleep 1; mv -f /fs/sda0/carplay/cpd.rc3-rollback.new /fs/sda0/carplay/cpd && chmod 755 /fs/sda0/carplay/cpd && cksum /fs/sda0/carplay/cpd'
```

Итог должен быть `4270586115 2027728`. Перезапустите NBT через меню. Плагин, decoder, `callgain`, микрофон и guard-файлы не меняются.
