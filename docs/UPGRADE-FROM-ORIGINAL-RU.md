# Обновление исходной версии deeeznuds до RC4

[Главная](../README.ru.md) | [Вся документация](README.md)

Эта инструкция предназначена для Windows 10/11 и перехода **непосредственно с исходной установки `deeeznuds/nbt-id4-carplay` на `v2026.12.24-rc.4`**, без промежуточных RC1–RC3 и без повторного запуска старого автоматического установщика.

Обновляются только `cpd` и пять файлов HMI-плагина. Оригинальный аппаратный `nbt_decoder` уже совпадает с проверенным RC4 и **не заменяется, не останавливается и не перезапускается вручную**.

> [!IMPORTANT]
> Короткий сценарий разрешён только при точном совпадении исходных `cksum` из раздела 5. Если хотя бы один отличается, установка уже изменена либо имеет другую версию: остановитесь и используйте полную [инструкцию установки/обновления](INSTALL-RU.md) после проверки состояния. Не подгоняйте файлы под ожидаемые значения.

## 1. Что появится в RC4

- одно **RADIO** ставит музыку CarPlay на паузу и оставляет играть заводское радио;
- колесико и кнопки у CD в режиме радио переключают только радиостанции, не меняя треки CarPlay;
- возврат с камеры/PDC не выключает заводское радио;
- одно **MEDIA** возвращает музыку CarPlay;
- один качок колесика вверх выбирает предыдущий трек, вниз — следующий;
- кнопки next/previous рядом с CD-дисководом переключают треки CarPlay без дублей;
- первый статус колесика после запуска не вызывает случайное переключение;
- сохраняются 60 fps-запрос RC3, `callgain`, PREOPEN, guard и оригинальный decoder.

## 2. Непрерываемые правила безопасности

- Во время проверок, загрузки и замены файлов двигатель должен работать. Не выполняйте параллельно ISTA, другую диагностику или кодирование.
- Пароль SSH вводите только интерактивно. Не вписывайте его в команды, скрипты и файлы.
- Не запускайте второй `cpd`; перед активацией останавливается только `cpd`.
- **Не останавливайте и не перезапускайте `nbt_decoder` вручную.**
- Не используйте `shutdown`, `/sbin/shutdown`, `mmecli`, `appreset`, `sync`, `pidin args`, отключение аккумулятора или удержание кнопки громкости.
- Не удаляйте `proven`, `boots`, `cpd-boots`, `/var/carplay_bootcnt`, `/var/carplay_hwfail` и другое защитное/диагностическое состояние.
- Камеру и PDC проверяйте только на безопасно стоящем автомобиле.
- При обрыве SSH не повторяйте всю последовательность: сначала проверьте, какие staging-файлы загружены и что уже активировано.

Команды даны для **PowerShell 5.1** по одной строке. Только отдельно отмеченные команды с бинарными `<` и `>` выполняются в `cmd.exe`. PowerShell 7 не требуется.

## 3. Скачать и распаковать

Скачайте из Pre-release `v2026.12.24-rc.4` полный пакет `NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys.zip` и сверьте SHA-256 ZIP со страницей релиза.

В **PowerShell 5.1**:

```powershell
Set-Location -LiteralPath (Join-Path $env:USERPROFILE 'Downloads')
```

```powershell
Expand-Archive -LiteralPath '.\NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys.zip' -DestinationPath (Get-Location) -Force
```

```powershell
Set-Location -LiteralPath '.\NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys'
```

```powershell
$SshOptions = @('-o', 'HostKeyAlgorithms=+ssh-rsa', '-o', 'MACs=+hmac-sha1')
```

```powershell
$Nbt = 'root@169.254.199.99'
```

Проверьте все файлы пакета по внутреннему `SHA256SUMS`:

```powershell
$Bad=@(); Get-Content -LiteralPath '.\SHA256SUMS' | ForEach-Object { if ($_ -notmatch '^([0-9a-f]{64})  ?(.+)$') { $Bad += $_ } else { $p=$Matches[2]; $h=$Matches[1]; if (-not (Test-Path -LiteralPath $p -PathType Leaf)) { $Bad += $p } elseif ((Get-FileHash -Algorithm SHA256 -LiteralPath $p).Hash.ToLowerInvariant() -ne $h) { $Bad += $p } } }; if ($Bad.Count -ne 0) { $Bad; throw 'SHA256SUMS не совпали. Не продолжайте.' } else { 'SHA256SUMS: PASS' }
```

Допустим только `SHA256SUMS: PASS`.

## 4. Контрольные значения RC4

| Файл | `cksum` и размер на NBT | SHA-256 |
|---|---|---|
| `bin/cpd` | `615370039 2028464` | `08cd1e4f55f7feb6d2834f94fe4f801900aeb49d3664ecd0fac7b605e2d2f3a4` |
| `bin/nbt_decoder` — только сверить, не загружать | `102603378 2018252` | `2d5df6c57d27ce8d3eae9057c4a8a1b9eb1afeec0b0a060dce843fb06e3148e9` |
| `plugin/NbtCarPlay.manifest` | `2702077238 615` | `b011b33e32d3536a0be84029ee5b0ac64a253ba1ab0a4636e6c212cfba0d6556` |
| `plugin/NbtCarPlay.xml` | `1663431623 28701` | `6511fe26aa3a1feefefaa63f5d285a1479eabaa05b5e32bc418f3089bc4d06cd` |
| `plugin/NbtCarPlay_ALL_Images.zip` | `2952020891 22` | `8739c76e681f900923b900c9df0ef75cf421d39cabb54650c4b9ad19b6a76d85` |
| `plugin/NbtCarPlay_ALL_Texts.zip` | `1943871174 3891` | `bf520cd4ee2a5e4b1334957452a04177ce9b3721bfc8c7f42dbf664b5c995f14` |
| `plugin/libNbtCarPlay.so` | `551423502 36064` | `367caa095b9ff92c57dce302736ec6930747122880b3a8baf6e60c99d2f25b4f` |

## 5. Проверка исходной установки — ничего не меняет

Подключите ENET напрямую, запустите двигатель и дождитесь полной загрузки NBT.

```powershell
ssh @SshOptions $Nbt 'echo ===SYSTEM===; uname -a; grep -l NBT-B069 /fs/sda0/info/manifest_*.xml; echo ===DAEMON===; cksum /fs/sda0/carplay/cpd /fs/sda0/carplay/nbt_decoder; echo ===PLUGIN===; cd /var/opt/hmi/data/rw/Plugins/NbtCarPlay && cksum NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; echo ===PROCESSES===; pidin | grep -E "cpd|nbt_decoder"'
```

Для исходной версии deeeznuds ожидаются именно:

```text
2566640407 2023824 /fs/sda0/carplay/cpd
102603378 2018252 /fs/sda0/carplay/nbt_decoder
2702077238 615 NbtCarPlay.manifest
1663431623 28701 NbtCarPlay.xml
2952020891 22 NbtCarPlay_ALL_Images.zip
4078771675 3875 NbtCarPlay_ALL_Texts.zip
778029485 32336 libNbtCarPlay.so
```

Проверьте переключатели:

```powershell
ssh @SshOptions $Nbt 'for f in /var/carplay_off /var/carplay_noasrc /var/opt/hmi/data/rw/Plugins/NbtCarPlay/off /var/opt/hmi/data/rw/Plugins/NbtCarPlay/nostart /var/opt/hmi/data/rw/Plugins/NbtCarPlay/noauto /var/opt/hmi/data/rw/Plugins/NbtCarPlay/nopdc; do if [ -e $f ]; then echo present:$f; else echo absent:$f; fi; done'
```

Если хотя бы один перечисленный переключатель присутствует, не удаляйте его автоматически и не используйте этот короткий сценарий: сначала выясните назначение и текущее состояние установки.

## 6. Резервные копии оригинала

Старые `cpd.prev` и `NbtCarPlay_prev` не используются и не перезаписываются. Создаются отдельные RC4-backup.

```powershell
ssh @SshOptions $Nbt 'mount -uw /fs/sda0 && cd /fs/sda0/carplay || exit 1; if [ ! -e cpd.pre-rc4 ]; then cp -p cpd cpd.pre-rc4 || exit 1; fi; cksum cpd cpd.pre-rc4'
```

Обе строки должны быть `2566640407 2023824`.

```powershell
ssh @SshOptions $Nbt 'mkdir -p /var/opt/hmi/data/rw/NbtCarPlay_rc4_backup && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do if [ ! -e /var/opt/hmi/data/rw/NbtCarPlay_rc4_backup/$f ]; then cp -p /var/opt/hmi/data/rw/Plugins/NbtCarPlay/$f /var/opt/hmi/data/rw/NbtCarPlay_rc4_backup/$f || exit 1; fi; done; cd /var/opt/hmi/data/rw/NbtCarPlay_rc4_backup && cksum NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so'
```

Сверьте backup с исходными значениями из раздела 5. Если backup уже существовал с другими значениями, остановитесь и не перезаписывайте его.

## 7. Загрузка нового `cpd` в staging

**Следующие команды выполняются в `cmd.exe` из-за бинарного `<`.**

```bat
cd /d "%USERPROFILE%\Downloads\NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys"
```

```bat
set NBT=root@169.254.199.99
```

```bat
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "mount -uw /fs/sda0 && cat > /fs/sda0/carplay/cpd.rc4.new && chmod 755 /fs/sda0/carplay/cpd.rc4.new && cksum /fs/sda0/carplay/cpd.rc4.new" < bin\cpd
```

Обязательный результат: `615370039 2028464 /fs/sda0/carplay/cpd.rc4.new`. Активный `cpd` пока не изменён.

## 8. Загрузка пяти файлов плагина в отдельный staging

Вернитесь в **PowerShell 5.1**:

```powershell
ssh @SshOptions $Nbt 'rm -rf /var/opt/hmi/data/rw/NbtCarPlay_rc4_new && mkdir -p /var/opt/hmi/data/rw/NbtCarPlay_rc4_new && ls -ld /var/opt/hmi/data/rw/NbtCarPlay_rc4_new'
```

Удаляется только специальный staging-каталог, не активный плагин и не backup.

**Следующие пять загрузок выполняются в `cmd.exe`:**

```bat
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay.manifest && cksum /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay.manifest" < plugin\NbtCarPlay.manifest
```

```bat
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay.xml && cksum /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay.xml" < plugin\NbtCarPlay.xml
```

```bat
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay_ALL_Images.zip && cksum /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay_ALL_Images.zip" < plugin\NbtCarPlay_ALL_Images.zip
```

```bat
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay_ALL_Texts.zip && cksum /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay_ALL_Texts.zip" < plugin\NbtCarPlay_ALL_Texts.zip
```

```bat
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/libNbtCarPlay.so && cksum /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/libNbtCarPlay.so" < plugin\libNbtCarPlay.so
```

В **PowerShell 5.1** установите права и выполните общую проверку:

```powershell
ssh @SshOptions $Nbt 'cd /var/opt/hmi/data/rw/NbtCarPlay_rc4_new && chmod 644 NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip && chmod 755 libNbtCarPlay.so && cksum NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so && ls -l'
```

Сверьте пять строк с таблицей RC4. Не активируйте неполный или несовпавший набор.

## 9. Остановка только `cpd` и активация

```powershell
ssh @SshOptions $Nbt 'slay cpd; sleep 1; pidin | grep cpd'
```

После команды работающий `cpd` не должен оставаться в выводе. `nbt_decoder` не трогайте.

```powershell
ssh @SshOptions $Nbt 'mount -uw /fs/sda0 && cd /fs/sda0/carplay && mv -f cpd.rc4.new cpd && chmod 755 cpd && cksum cpd nbt_decoder'
```

Ожидаются `615370039 2028464` для `cpd` и прежние `102603378 2018252` для decoder.

```powershell
ssh @SshOptions $Nbt 'cd /var/opt/hmi/data/rw && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do mv -f NbtCarPlay_rc4_new/$f Plugins/NbtCarPlay/$f || exit 1; done; cd Plugins/NbtCarPlay && cksum NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so'
```

Сверьте все пять строк с таблицей RC4. Если активация прервалась посередине, не повторяйте весь цикл: сохраните вывод и используйте откат после проверки активного, staging и backup-каталогов.

```powershell
ssh @SshOptions $Nbt 'touch /var/carplay_f6 && ls -l /var/carplay_f6'
```

Защитные файлы и старые переключатели не удаляются.

## 10. Применение

HMI загружает новый плагин только при своём запуске.

- Если доступен пункт **Мультимедиа → CarPlay → «Перезагрузить NBT»**, выберите его один раз.
- Если пункт недоступен, выключите автомобиль, отключите ENET и USB-адаптер, закройте и заприте автомобиль и оставьте его в покое на 35–40 минут для полного сна NBT.

Не заменяйте это командами `appreset`, `shutdown`, `sync`, ручным запуском daemon/decoder или отключением аккумулятора.

## 11. Техническая проверка

Подключите адаптер, дождитесь телефонной сессии и оставьте CarPlay спокойно работать не менее 180 секунд. Не начинайте серию переходов сразу после запуска.

```powershell
ssh @SshOptions $Nbt 'echo ===FILES===; cksum /fs/sda0/carplay/cpd /fs/sda0/carplay/nbt_decoder /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so; echo ===START===; grep "cpd start" /dev/shmem/cpd.log | tail -3; echo ===PROCESS===; pidin | grep cpd; echo ===STALE===; cat /dev/shmem/cpd-hw/decoder.stale; echo ===GUARD===; cd /var/opt/hmi/data/rw/Plugins/NbtCarPlay && for f in proven boots cpd-boots; do echo ===$f===; cat $f 2>/dev/null || echo missing; done; echo ===STATE===; cat /dev/shmem/cpd-hw/state'
```

Ожидаются:

- `cpd 615370039 2028464`, decoder `102603378 2018252`, plugin `551423502 36064`;
- маркер `preopen-v3-callgain-v2-radiopause-v2-trackkeys-v1`;
- один работающий `cpd`, `decoder.stale=0`, `state=running`;
- после 45 секунд `proven=fps60-test1-2026.12.23` и `boots=0`;
- после 180 стабильных секунд с телефоном `cpd-boots=0`.

Не сбрасывайте временные счётчики вручную. При неверном хеше, ошибке запуска, чёрном экране или перезапуске прекратите тест и перейдите к откату.

## 12. Автомобильный smoke-тест

1. Проверьте обычное меню, полный обновляющийся экран CarPlay и музыку.
2. Один раз откройте и закройте PDC, затем камеру. Проверьте возврат без новых ошибок.
3. Одиночным качком вниз выберите следующий трек, одиночным качком вверх — предыдущий.
4. Кнопками возле CD выполните next и previous. Каждое нажатие должно дать ровно одно переключение.
5. Нажмите **RADIO**: музыка CarPlay должна встать на паузу, заводское радио должно продолжать играть. Колесико и кнопки у CD должны переключать только радиостанции.
6. При активном радио проверьте камеру/PDC: радио не должно выключаться.
7. Нажмите **MEDIA** один раз: музыка CarPlay и управление треками должны вернуться.
8. При необходимости включите автомобильный микрофон по [MIC-RU.md](MIC-RU.md), затем сделайте контрольный звонок. Для `callgain` по умолчанию используется `1.0`; настройка описана в [CALLGAIN-RU.md](CALLGAIN-RU.md).

Краткая вспышка **CarPlay → PDC** остаётся известным ограничением. Не повторяйте переходы при перезапуске, зависании, неподвижном кадре или потере звука.

## 13. Сохранение журнала

В **PowerShell 5.1**:

```powershell
ssh @SshOptions $Nbt 'echo ===FILES===; cksum /fs/sda0/carplay/cpd /fs/sda0/carplay/nbt_decoder /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so; echo ===START===; grep "cpd start" /dev/shmem/cpd.log | tail -3; echo ===MFL===; grep mfl /dev/shmem/cpd.log | tail -30; echo ===PANEL===; grep panel /dev/shmem/cpd.log | tail -20; echo ===RADIO===; grep radio /dev/shmem/cpd.log | tail -20; echo ===PREOPEN===; grep -E "PREOPEN|preopen" /dev/shmem/cpd.log | tail -30; echo ===STATE===; cat /dev/shmem/cpd-hw/state; cat /dev/shmem/cpd-hw/decoder.stale' | Tee-Object -FilePath '.\rc4-upgrade-from-original-log.txt'
```

Исходный журнал может содержать идентификаторы телефона, имена устройств и медиаметаданные. Перед публикацией подготовьте обезличенную выдержку; пароль, VIN, MAC/UUID и названия треков не нужны.

## 14. Откат на исходную версию deeeznuds

Decoder во время обновления не менялся, поэтому откат касается только `cpd` и пяти файлов плагина. Не используйте старый installer и его rollback: у него другие backup и логика флагов.

Остановите только `cpd`:

```powershell
ssh @SshOptions $Nbt 'slay cpd; sleep 1; pidin | grep cpd'
```

Подготовьте оригинальный daemon из backup:

```powershell
ssh @SshOptions $Nbt 'mount -uw /fs/sda0 && cd /fs/sda0/carplay && if [ ! -e cpd.pre-rc4 ]; then echo BACKUP_MISSING; exit 1; fi && cp -p cpd.pre-rc4 cpd.original-rollback.new && chmod 755 cpd.original-rollback.new && cksum cpd.original-rollback.new cpd.pre-rc4'
```

Обе строки должны быть `2566640407 2023824`. Только после этого:

```powershell
ssh @SshOptions $Nbt 'cd /fs/sda0/carplay && mv -f cpd.original-rollback.new cpd && cksum cpd'
```

Подготовьте оригинальный плагин:

```powershell
ssh @SshOptions $Nbt 'cd /var/opt/hmi/data/rw && rm -rf NbtCarPlay_rc4_rollback && mkdir -p NbtCarPlay_rc4_rollback && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do if [ ! -e NbtCarPlay_rc4_backup/$f ]; then echo BACKUP_MISSING:$f; exit 1; fi; cp -p NbtCarPlay_rc4_backup/$f NbtCarPlay_rc4_rollback/$f || exit 1; done; cd NbtCarPlay_rc4_rollback && cksum NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so'
```

Сверьте пять строк с исходными значениями из раздела 5. Затем:

```powershell
ssh @SshOptions $Nbt 'cd /var/opt/hmi/data/rw && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do mv -f NbtCarPlay_rc4_rollback/$f Plugins/NbtCarPlay/$f || exit 1; done; cd Plugins/NbtCarPlay && cksum NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so'
```

Примените откат через штатный пункт перезапуска либо полный сон 35–40 минут. Не останавливайте decoder и не удаляйте guard-файлы. Backup сохраните.

## 15. После успешного обновления

- Оставьте активной проверенную RC4 и сохраните backup на NBT.
- Не запускайте поверх неё старый автоматический installer: он вернёт исходные бинарники и не содержит RC4.
- Не заменяйте `nbt_decoder` другим файлом с похожим именем.
- Для последующих выпусков используйте только их собственные проверенные инструкции и контрольные суммы.
