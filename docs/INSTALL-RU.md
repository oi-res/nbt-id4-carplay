# NBT ID4 CarPlay wireless — установка и обновление из Windows

> **Загрузка:** используйте `NBT-CarPlay-preopen-v3-clean-main.zip` из Pre-release `v2026.12.21-rc.1` на [странице Releases](https://github.com/oi-res/nbt-id4-carplay/releases) репозитория `oi-res/nbt-id4-carplay`. Если этот ZIP отсутствует, пакет пока недоступен. Старые файлы из `carplay/` и `dist/` не заменяют этот пакет.

## Выберите свой сценарий

- **Первая установка или обновление:** выполняйте разделы 1–13 по порядку, затем включите автомобильный микрофон по разделу 14.1 и сделайте контрольный звонок.
- **CarPlay уже установлен, не работает только громкая связь:** переходите сразу к [разделу 14.1](#mic-car). Менять файлы, перезапускать NBT или сбрасывать адаптер не требуется.
- **Нужно вернуть прежнюю версию:** используйте раздел 16 после обновления или раздел 17 после первой установки.

Команды по умолчанию даны для **PowerShell 5.1**. Только отдельно отмеченные блоки с бинарными `<` и `>` выполняются в **`cmd.exe`**. PowerShell 7 не требуется. Пароль NBT вводите только интерактивно: не вписывайте его в команды, скрипты или файлы.

Инструкция не использует графический установщик, Python, `tar` на NBT, `wc`, `sync` или `appreset`.

## 1. Что должно быть подготовлено

- Оригинальная BMW NBT / iDrive ID4, QNX 6.5.0 x86. Проверенная аппаратная идентификация — `NBT-B069`; другие варианты не считаются проверенными.
- Выполненное кодирование `HU_NBT`: `A4A_REMOTE_APPS = aktiv`, `REMOTE_HMI = aktiv`, `CONNECTED_DRIVE = aktiv`.
- Carlinkit CPC200-CCPA-совместимый адаптер. На время файловых операций и первого сна NBT отключите его от USB.
- ENET-кабель и прямое подключение ноутбука к автомобилю без роутера.
- Root SSH на NBT. Пароль вводится только интерактивно и не записывается в команды, скрипты или файлы.
- Windows 10/11 с PowerShell 5.1 и OpenSSH client. PowerShell 7 не требуется.
- Запущенный двигатель на всё время проверок, загрузки, замены файлов и автомобильного теста.
- Возможность оставить автомобиль закрытым и неподвижным на 35–40 минут для полного сна NBT, если пункт перезапуска в меню ещё недоступен.

**Все действия вы выполняете на свой страх и риск.** Проверка выполнена только на одном BMW X6 F16 2016 с NBT-B069. Камеру и PDC проверяйте исключительно на безопасно стоящем автомобиле.

## 2. Непрерываемые правила безопасности

- Не запускайте второй `cpd`. Перед заменой останавливается только `cpd`.
- **Не останавливайте, не убивайте и не перезапускайте вручную `nbt_decoder`.**
- Не используйте `shutdown`, `mmecli`, `appreset`, `sync`, отключение аккумулятора или удержание кнопки громкости как способ установки/перезапуска.
- Не перезаписывайте работающий daemon командой `cp` поверх `cpd`. Сначала загрузите `.new`, проверьте его, затем активируйте через `mv -f`.
- Плагин сначала загружается в отдельный каталог вне `Plugins`; только после проверки всех пяти файлов выполняется активация.
- Не создавайте второй каталог с manifest внутри `Plugins`.
- Не удаляйте и не сбрасывайте вручную `proven`, `boots`, `cpd-boots`, `/var/carplay_bootcnt`, `/var/carplay_hwfail`, `/dev/shmem/cpd-hw/started` и другое диагностическое/защитное состояние.
- Не повторяйте всю последовательность после обрыва SSH. Сначала выясните, какие staging-файлы загружены и какие файлы уже активированы.
- После перезапуска NBT, чёрного экрана, зависания, неподвижного кадра или ошибки видео прекратите испытания, сохраните журналы и перейдите к откату. Не повторяйте переходы «для проверки».

## 3. Состав установочного пакета

Имя ZIP: `NBT-CarPlay-preopen-v3-clean-main.zip`. После распаковки должен получиться каталог `NBT-CarPlay-preopen-v3-clean-main` с такими установочными файлами:

```text
SHA256SUMS
bin/cpd
bin/nbt_decoder
plugin/NbtCarPlay.manifest
plugin/NbtCarPlay.xml
plugin/NbtCarPlay_ALL_Images.zip
plugin/NbtCarPlay_ALL_Texts.zip
plugin/libNbtCarPlay.so
```

В пакете также должны находиться лицензии и Required Notice. `cpd.debug`, QNX toolchain и экспериментальные `stream-keep`/`idle-keep` не являются установочными файлами.

Если ZIP с таким именем и составом ещё отсутствует в Releases, остановитесь: это означает, что публикация пакета ещё не выполнена. Не используйте вместо него старый тестовый ZIP или файлы с похожими именами из других источников.

### Контрольные значения компонентов

| Файл | SHA-256 | `cksum` и размер на NBT |
|---|---|---|
| `bin/cpd` | `659dbb1cfd5317f918de5cccbc58441a33ed0e9ea22b77150a4caca0f03cfc55` | `2983348199 2025280` |
| `bin/nbt_decoder` | `2d5df6c57d27ce8d3eae9057c4a8a1b9eb1afeec0b0a060dce843fb06e3148e9` | `102603378 2018252` |
| `plugin/NbtCarPlay.manifest` | `b011b33e32d3536a0be84029ee5b0ac64a253ba1ab0a4636e6c212cfba0d6556` | `2702077238 615` |
| `plugin/NbtCarPlay.xml` | `6511fe26aa3a1feefefaa63f5d285a1479eabaa05b5e32bc418f3089bc4d06cd` | `1663431623 28701` |
| `plugin/NbtCarPlay_ALL_Images.zip` | `8739c76e681f900923b900c9df0ef75cf421d39cabb54650c4b9ad19b6a76d85` | `2952020891 22` |
| `plugin/NbtCarPlay_ALL_Texts.zip` | `bf520cd4ee2a5e4b1334957452a04177ce9b3721bfc8c7f42dbf664b5c995f14` | `1943871174 3891` |
| `plugin/libNbtCarPlay.so` | `32bd3bac711602e08491fc556e6d48ab921f458f2abfabf1a6a1a36599495a8a` | `1724484724 36064` |

Полный отчёт о сборке и автомобильной проверке: [PREOPEN-V3-VALIDATION.md](PREOPEN-V3-VALIDATION.md).

## 4. Распаковка и локальная проверка

Используйте ZIP из Pre-release `v2026.12.21-rc.1` в Releases `oi-res/nbt-id4-carplay`. До распаковки сверьте SHA-256 самого ZIP со значением на странице выпуска.

В **PowerShell 5.1**:

```powershell
$Downloads = Join-Path $env:USERPROFILE 'Downloads'
$Zip = Join-Path $Downloads 'NBT-CarPlay-preopen-v3-clean-main.zip'
$Kit = Join-Path $Downloads 'NBT-CarPlay-preopen-v3-clean-main'

Test-Path -LiteralPath $Zip
if (-not (Test-Path -LiteralPath $Kit)) {
    Expand-Archive -LiteralPath $Zip -DestinationPath $Downloads
}
Set-Location -LiteralPath $Kit
Get-ChildItem -LiteralPath '.\bin', '.\plugin' -File | Select-Object FullName, Length
```

Если `Test-Path` возвращает `False`, архив не находится в указанном месте. Не создавайте пустой файл с этим именем и не переходите к установке.

Проверьте каждый файл по `SHA256SUMS`:

```powershell
$Bad = @()
foreach ($Line in (Get-Content -LiteralPath '.\SHA256SUMS')) {
    if ($Line -notmatch '^([0-9a-f]{64})  (.+)$') {
        $Bad += $Line
        continue
    }
    $Expected = $Matches[1]
    $RelativePath = $Matches[2]
    if (-not (Test-Path -LiteralPath $RelativePath -PathType Leaf)) {
        $Bad += $RelativePath
        continue
    }
    $Actual = (Get-FileHash -Algorithm SHA256 -LiteralPath $RelativePath).Hash.ToLowerInvariant()
    if ($Actual -ne $Expected) { $Bad += $RelativePath }
}
if ($Bad.Count -ne 0) {
    $Bad
    throw 'SHA256SUMS не совпали. Не продолжайте.'
}
'SHA256SUMS: PASS'
```

Допустим только результат `SHA256SUMS: PASS`. При любом другом результате не загружайте файлы на NBT.

## 5. SSH и предварительная проверка, ничего не изменяющая

Запустите двигатель, дождитесь полной загрузки NBT и подключите ENET. В **PowerShell 5.1**:

```powershell
$NBT = 'root@169.254.199.99'
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'echo ===SYSTEM===; uname -a; grep -l NBT-B069 /fs/sda0/info/manifest_*.xml; echo ===LIBRARIES===; ls -l /fs/sda0/lib/libusbdi.so.2 /opt/sys/bin/WalControl /opt/sys/lib/liba2i_client.so /opt/sys/lib/libsys_dsi_colibry.so.3; echo ===EXISTING===; ls -l /fs/sda0/carplay /var/opt/hmi/data/rw/Plugins/NbtCarPlay 2>/dev/null; echo ===PROCESSES===; pidin | grep -E "cpd|nbt_decoder"'
```

Ожидаются QNX/x86, строка манифеста с `NBT-B069` и перечисленные библиотеки. Отсутствие `carplay/` или каталога плагина нормально при первой установке. Один уже работающий `nbt_decoder` не нужно останавливать.

Если идентификация отличается, SSH не работает или обязательные библиотеки отсутствуют, не продолжайте. Не пытайтесь адаптировать команды вслепую.

## 6. Резервные копии перед обновлением

Этот шаг не удаляет существующие резервные копии и не перезаписывает их повторным запуском. При первой установке исходных файлов может не быть — это ожидаемо.

В **PowerShell 5.1**:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'mount -uw /fs/sda0 && mkdir -p /fs/sda0/carplay && cd /fs/sda0/carplay || exit 1; if [ -e cpd ] && [ ! -e cpd.pre-preopen-v3 ]; then cp -p cpd cpd.pre-preopen-v3 || exit 1; fi; if [ -e nbt_decoder ] && [ ! -e nbt_decoder.pre-preopen-v3 ]; then cp -p nbt_decoder nbt_decoder.pre-preopen-v3 || exit 1; fi; ls -l'
```

Сохраните текущие файлы плагина вне `Plugins`:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'mkdir -p /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_backup && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do if [ -e /var/opt/hmi/data/rw/Plugins/NbtCarPlay/$f ] && [ ! -e /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_backup/$f ]; then cp -p /var/opt/hmi/data/rw/Plugins/NbtCarPlay/$f /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_backup/$f || exit 1; fi; done; ls -l /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_backup'
```

При обновлении рабочей системы рекомендуется дополнительно скачать резервные копии на ноутбук. Это необязательно при первой установке, когда исходных файлов ещё нет. Используйте для этого только `cmd.exe` с бинарным `>` и сначала убедитесь по предыдущему выводу, что скачиваемый backup действительно существует:

```bat
cd /d "%USERPROFILE%\Downloads\NBT-CarPlay-preopen-v3-clean-main"
mkdir local-backup 2>NUL
mkdir local-backup\plugin 2>NUL
set NBT=root@169.254.199.99
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat /fs/sda0/carplay/cpd.pre-preopen-v3" > local-backup\cpd
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat /fs/sda0/carplay/nbt_decoder.pre-preopen-v3" > local-backup\nbt_decoder
for %F in (NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so) do ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_backup/%F" > "local-backup\plugin\%F"
```

Вернитесь в PowerShell и сравните размеры локальных копий с удалённым `ls -l`:

```powershell
Get-ChildItem -LiteralPath '.\local-backup', '.\local-backup\plugin' -File | Select-Object FullName, Length
```

Пустой или явно неполный локальный файл не считается резервной копией. Основные backup на NBT в любом случае сохраняйте.

## 7. Загрузка `cpd` и исходного decoder в staging

Текущие активные файлы на этом шаге ещё не заменяются.

**Исключение: следующий блок выполняется в `cmd.exe`, поскольку используется бинарное `<`.** Каждая команда должна завершиться выводом ожидаемого `cksum`; отсутствие сообщения об ошибке само по себе не доказывает успешную загрузку.

```bat
cd /d "%USERPROFILE%\Downloads\NBT-CarPlay-preopen-v3-clean-main"
set NBT=root@169.254.199.99
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "mount -uw /fs/sda0 && cat > /fs/sda0/carplay/cpd.preopen-v3.new && chmod 755 /fs/sda0/carplay/cpd.preopen-v3.new && cksum /fs/sda0/carplay/cpd.preopen-v3.new" < bin\cpd
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "mount -uw /fs/sda0 && cat > /fs/sda0/carplay/nbt_decoder.preopen-v3.new && chmod 755 /fs/sda0/carplay/nbt_decoder.preopen-v3.new && cksum /fs/sda0/carplay/nbt_decoder.preopen-v3.new" < bin\nbt_decoder
```

Ожидаются:

```text
2983348199 2025280 /fs/sda0/carplay/cpd.preopen-v3.new
102603378 2018252 /fs/sda0/carplay/nbt_decoder.preopen-v3.new
```

Если числа отличаются, соединение оборвалось или вывод отсутствует, не активируйте файл. Проверьте размер и `cksum` повторно; не запускайте второй `cpd` и не останавливайте decoder.

## 8. Загрузка пяти файлов плагина без `tar` на NBT

В **PowerShell 5.1** создайте отдельный staging-каталог вне `Plugins`:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'rm -rf /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_new && mkdir -p /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_new && ls -ld /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_new'
```

Удаляется только этот специально названный staging-каталог, не активный плагин и не backup.

**Следующий блок — снова исключение для `cmd.exe` из-за бинарного `<`:**

```bat
cd /d "%USERPROFILE%\Downloads\NBT-CarPlay-preopen-v3-clean-main"
set NBT=root@169.254.199.99
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_new/NbtCarPlay.manifest && cksum /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_new/NbtCarPlay.manifest" < plugin\NbtCarPlay.manifest
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_new/NbtCarPlay.xml && cksum /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_new/NbtCarPlay.xml" < plugin\NbtCarPlay.xml
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_new/NbtCarPlay_ALL_Images.zip && cksum /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_new/NbtCarPlay_ALL_Images.zip" < plugin\NbtCarPlay_ALL_Images.zip
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_new/NbtCarPlay_ALL_Texts.zip && cksum /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_new/NbtCarPlay_ALL_Texts.zip" < plugin\NbtCarPlay_ALL_Texts.zip
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_new/libNbtCarPlay.so && cksum /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_new/libNbtCarPlay.so" < plugin\libNbtCarPlay.so
```

Сверьте каждый вывод с таблицей в разделе 3. Затем в **PowerShell 5.1** выполните общую проверку и установите права:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_new && chmod 644 NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip && chmod 755 libNbtCarPlay.so && cksum NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so && ls -l'
```

Должны присутствовать ровно пять файлов с ожидаемыми размерами и контрольными суммами. Если хотя бы один не совпал, не активируйте плагин частично.

## 9. Остановка только `cpd`

В **PowerShell 5.1**:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'slay cpd; sleep 1; pidin | grep cpd'
```

При первой установке сообщение, что процесс не найден, допустимо. После команды работающий `cpd` не должен оставаться в выводе. Если он остался, остановитесь и не запускайте второй экземпляр. `nbt_decoder` не трогайте.

## 10. Активация проверенных файлов

Сначала активируйте daemon и decoder:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /fs/sda0/carplay && mv -f cpd.preopen-v3.new cpd && chmod 755 cpd && mv -f nbt_decoder.preopen-v3.new nbt_decoder && chmod 755 nbt_decoder && cksum cpd nbt_decoder'
```

Ожидаются `2983348199 2025280` для `cpd` и `102603378 2018252` для `nbt_decoder`. Не запускайте их вручную.

Затем активируйте все пять уже проверенных файлов плагина:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /var/opt/hmi/data/rw && mkdir -p Plugins/NbtCarPlay && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do mv -f NbtCarPlay_preopen_v3_new/$f Plugins/NbtCarPlay/$f || exit 1; done; cksum Plugins/NbtCarPlay/NbtCarPlay.manifest Plugins/NbtCarPlay/NbtCarPlay.xml Plugins/NbtCarPlay/NbtCarPlay_ALL_Images.zip Plugins/NbtCarPlay/NbtCarPlay_ALL_Texts.zip Plugins/NbtCarPlay/libNbtCarPlay.so'
```

Если активация прервалась посередине, **не повторяйте весь цикл**. Сохраните вывод, проверьте содержимое активного, staging и backup-каталогов и перейдите к разделу отката.

Установите проверенный аудиофлаг, не удаляя защитные состояния:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'touch /var/carplay_f6 && ls -l /var/carplay_f6; echo ===EXISTING_SWITCHES===; for f in /var/carplay_off /var/carplay_noasrc /var/opt/hmi/data/rw/Plugins/NbtCarPlay/off /var/opt/hmi/data/rw/Plugins/NbtCarPlay/nostart /var/opt/hmi/data/rw/Plugins/NbtCarPlay/noauto /var/opt/hmi/data/rw/Plugins/NbtCarPlay/nopdc; do if [ -e $f ]; then echo present:$f; else echo absent:$f; fi; done'
```

Не удаляйте автоматически найденные старые переключатели. Они могли быть установлены намеренно. Если `/var/carplay_off`, `off` или `nostart` присутствуют и CarPlay не запускается, сохраните состояние и разберите причину вместо массового удаления всех флагов.

Теперь разрешите отображение пункта **«Микрофон → Машина»**. Это удобно сделать сразу, чтобы после первого запуска не возвращаться к SSH:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'touch /var/opt/hmi/data/rw/Plugins/NbtCarPlay/miccar && ls -l /var/opt/hmi/data/rw/Plugins/NbtCarPlay/miccar'
```

Ожидается одна строка `ls -l` для `miccar`. Этот пустой служебный файл **только показывает пункт меню** и не меняет выбранный микрофон сам. Сам выбор `mic=car` выполняется после запуска по разделу 14.1.

## 11. Применение через меню или полный сон

HMI загружает плагин только при своём старте.

### Если обновляется рабочая установка и пункт уже доступен

Один раз выберите **Мультимедиа → CarPlay → «Перезагрузить NBT»**. Не используйте SSH-команды для перезапуска. Дождитесь полной загрузки, не запускайте повторный перезапуск из-за задержки меню.

### Если это первая установка или пункт недоступен

1. Выключите автомобиль.
2. Отключите ENET, USB-флешки и Carlinkit/AutoKit.
3. Закройте и заприте автомобиль.
4. Оставьте его в покое на **35–40 минут**. Не открывайте двери и багажник во время ожидания.
5. Запустите автомобиль и дождитесь полной загрузки iDrive.

Не заменяйте сон командами `appreset`, `shutdown`, `sync`, ручным запуском daemon/decoder или отключением аккумулятора.

## 12. Первый запуск и техническая проверка

Сначала проверьте наличие **Мультимедиа → CarPlay**, затем подключите адаптер и дождитесь телефонной сессии. Оставьте CarPlay спокойно работать не менее **180 секунд**. Не выполняйте серию переходов сразу после запуска.

В **PowerShell 5.1**:

```powershell
$NBT = 'root@169.254.199.99'
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'echo ===FILES===; cksum /fs/sda0/carplay/cpd /fs/sda0/carplay/nbt_decoder /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so; echo ===START===; grep "cpd start" /dev/shmem/cpd.log | tail -3; echo ===WAL===; grep -E "WAL visibility|WAL viewport" /dev/shmem/cpd.log; echo ===PROCESS===; pidin | grep cpd; echo ===STALE===; cat /dev/shmem/cpd-hw/decoder.stale; echo ===GUARD===; cd /var/opt/hmi/data/rw/Plugins/NbtCarPlay && for f in proven boots cpd-boots; do echo ===$f===; cat $f 2>/dev/null || echo missing; done; echo ===STATE===; cat /dev/shmem/cpd-hw/state; echo ===SIGNAL_ERRORS===; grep "preopen .* failed" /dev/shmem/cpd-plugin.log || echo none'
```

Ожидаются:

- `cpd`: `2983348199 2025280`;
- `nbt_decoder`: `102603378 2018252`;
- `libNbtCarPlay.so`: `1724484724 36064`;
- стартовая метка `preopen-v3`;
- `WAL visibility handle ready` и `WAL viewport mask available`;
- один работающий `cpd`, `decoder.stale=0`, `state=running`;
- `SIGNAL_ERRORS` → `none`;
- после 45 секунд `proven=preopen-v2-2026.12.19` и `boots=0`;
- после 180 стабильных секунд с телефоном `cpd-boots=0`.

Если `cpd-boots` временно равен `1` до окончания стабильного интервала, не сбрасывайте его вручную. Если новый плагин ещё не прошёл 45-секундный proof, также не удаляйте `boots` или `proven`.

При отсутствии WAL, ошибке PREOPEN, неправильной контрольной сумме или незапущенном daemon не выполняйте серию камеры/PDC. Сохраните журналы и используйте откат.

## 13. Автомобильный smoke-тест

Все действия выполняйте только на стоящем автомобиле.

1. Один раз выйдите в обычное меню iDrive и вернитесь в CarPlay. Обычный MENU-переход не должен использовать PREOPEN.
2. Откройте PDC на 2–3 секунды и закройте. Проверьте возврат, полный размер и продолжающееся обновление изображения.
3. Только если PDC прошёл без ошибки, один раз включите камеру на 2–3 секунды и вернитесь в CarPlay.
4. Только после двух нормальных возвратов повторите камеру на 5 секунд и затем ещё один короткий цикл PDC.
5. Проверьте обычное меню, управление и музыку через динамики автомобиля. Затем включите автомобильный микрофон по разделу 14.1 и сделайте короткий контрольный звонок.

Техническая последовательность нормального возврата камеры/PDC:

```text
plugin: preopen requested
hw: preopen viewport masked to 1x1
hw: picture preopen, WAL window held invisible
hw: video input resumed, key frame asked
hw: key frame received, video gate open
hw: preopen viewport restored
hw: picture wanted, preopen ready, WAL window shown
```

Известное ограничение: краткая вспышка в направлении **CarPlay → PDC** пока остаётся. Это отдельный переход, который не был изменён. Возвраты camera/PDC → CarPlay в проверенной конфигурации проходили без промежуточной вспышки.

Немедленно прекратите тест при перезапуске NBT, чёрном экране, зависании, неподвижном кадре, ошибке видео, неправильной работе камеры, полноэкранном CarPlay поверх iDrive, обрезке изображения, потере звука или громкой связи.

## 14. Музыка, микрофон и заводской Bluetooth

<a id="mic-car"></a>
### 14.1. Включить автомобильный микрофон (`mic=car`)

Если CarPlay уже установлен, выполните только эти шаги. Переустановка, замена `cpd`/плагина, перезапуск NBT и **«Сброс адаптера» не нужны**.

**Шаг 1. Покажите пункт «Машина» в меню.** Запустите двигатель, подключите ENET и выполните в **PowerShell 5.1**:

```powershell
$NBT = 'root@169.254.199.99'
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'touch /var/opt/hmi/data/rw/Plugins/NbtCarPlay/miccar && ls -l /var/opt/hmi/data/rw/Plugins/NbtCarPlay/miccar'
```

Введите пароль NBT только в интерактивном запросе SSH. Ожидается строка `ls -l` для `miccar`. Если каталог плагина отсутствует или команда сообщает об ошибке, остановитесь: сначала нужна корректная установка по разделам 1–13.

**Шаг 2. Выберите микрофон в меню NBT.**

1. Подключите USB-адаптер и дождитесь подключения телефона.
2. Откройте **Мультимедиа → CarPlay → Микрофон → Машина**.
3. Если пункта **«Машина»** ещё нет, выйдите из экрана CarPlay, откройте его заново и подождите 1–2 секунды. Файл `miccar` не удаляйте.

**Шаг 3. Проверьте выбор.** Возле **«Машина»** должна быть отметка выбора. При подключённом адаптере можно дополнительно проверить технически в **PowerShell 5.1**:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT "grep '^mic=' /dev/shmem/cpd-adapter"
```

Ожидается:

```text
mic=car
```

**Шаг 4. Только если настройка не применилась,** безопасно отключите USB-адаптер, подключите его обратно и дождитесь повторного подключения телефона. Не запускайте второй `cpd`, не перезапускайте `nbt_decoder` и не используйте заводской сброс адаптера.

**Шаг 5. Устраните возможный конфликт звонка.** Если телефон одновременно подключён к заводскому Bluetooth BMW, отключите только это параллельное соединение iPhone с BMW. Bluetooth и Wi-Fi, необходимые адаптеру Carlinkit/AutoKit, оставьте включёнными. Не удаляйте сопряжение самого адаптера.

**Шаг 6. Сделайте короткий контрольный звонок.** Проверьте, что собеседник слышит вас через автомобильный микрофон. Известное ограничение исходного проекта: собеседник может слышать собственное эхо. Эта инструкция документирует порядок включения `mic=car`, но не обещает устранение эха или одинаковый результат на всех адаптерах и автомобилях.

### 14.2. Музыка и заводской Bluetooth

- `/var/carplay_f6` выбирает аудиопуть, проверенный на автомобиле. Не создавайте дополнительные экспериментальные аудиофлаги.
- Если музыка идёт из динамиков телефона, сначала проверьте выбранный аудиомаршрут CarPlay/адаптера и переинициализируйте адаптер через его штатные средства. Не перезапускайте `nbt_decoder`.
- На проверенном автомобиле параллельное заводское Bluetooth-подключение iPhone к BMW вызывало конфликты звонка/микрофона. Помогло отключение именно заводского BMW-соединения; Bluetooth и Wi-Fi для адаптера оставались включены.
- Отключение Bluetooth на NBT влияет на все телефоны, сопряжённые с заводской системой. Не удаляйте сопряжение AutoKit/Carlinkit вместо заводского BMW.

## 15. Сохранение журналов после установки или ошибки

**Исключение для `cmd.exe`: текстовый результат сохраняется через `>`.**

```bat
cd /d "%USERPROFILE%\Downloads\NBT-CarPlay-preopen-v3-clean-main"
set NBT=root@169.254.199.99
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "echo ===CPD===; cat /dev/shmem/cpd.log; echo ===PLUGIN===; cat /dev/shmem/cpd-plugin.log; echo ===LIFECYCLE===; tail -100 /var/carplay.log; echo ===DECODER===; tail -450 /var/carplay_dec.log; echo ===FILES===; cksum /fs/sda0/carplay/cpd /fs/sda0/carplay/nbt_decoder /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so; echo ===PREOPEN_FILE===; cat /dev/shmem/cpd-preopen 2>/dev/null || echo missing; echo ===STALE===; cat /dev/shmem/cpd-hw/decoder.stale; echo ===GUARD===; cd /var/opt/hmi/data/rw/Plugins/NbtCarPlay && for f in proven boots cpd-boots; do echo ===$f===; cat $f 2>/dev/null || echo missing; done; echo ===STATE===; cat /dev/shmem/cpd-hw/state" > "%USERPROFILE%\Downloads\preopen-v3-install-logs.txt"
```

Исходный журнал может содержать MAC/UUID, сетевые идентификаторы, сведения телефона, названия треков и другие личные данные. **Не публикуйте его без проверки.** Для issue подготовьте отдельную выдержку из технических строк или приложите только уже проверенный sanitized log. Пароль, VIN, имена устройств и media metadata публиковать не нужно.

К результату добавьте короткий отчёт: обычное меню, PDC → CarPlay, камера → CarPlay, полнота и обновление изображения, музыка, громкая связь, перезапуски/чёрный экран/зависания и потребовался ли откат.

## 16. Откат после обновления существующей установки

Этот раздел применим, если в разделе 6 были созданы резервные копии прежних файлов. Для первой установки используйте следующий раздел.

### 16.1. Остановить только `cpd`

В **PowerShell 5.1**:

```powershell
$NBT = 'root@169.254.199.99'
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'slay cpd; sleep 1; pidin | grep cpd'
```

Если `cpd` остался, не продолжайте замену. `nbt_decoder` не останавливайте.

### 16.2. Подготовить и проверить прежний daemon

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'mount -uw /fs/sda0 && cd /fs/sda0/carplay && if [ ! -e cpd.pre-preopen-v3 ]; then echo BACKUP_MISSING; exit 1; fi && cp -p cpd.pre-preopen-v3 cpd.rollback-new && chmod 755 cpd.rollback-new && cksum cpd.rollback-new cpd.pre-preopen-v3'
```

Обе строки `cksum` должны полностью совпасть. Только после этого:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /fs/sda0/carplay && mv -f cpd.rollback-new cpd && cksum cpd cpd.pre-preopen-v3'
```

### 16.3. Вернуть прежний decoder без его остановки

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /fs/sda0/carplay && if [ ! -e nbt_decoder.pre-preopen-v3 ]; then echo BACKUP_MISSING; exit 1; fi && cp -p nbt_decoder.pre-preopen-v3 nbt_decoder.rollback-new && chmod 755 nbt_decoder.rollback-new && cksum nbt_decoder.rollback-new nbt_decoder.pre-preopen-v3'
```

После совпадения строк:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /fs/sda0/carplay && mv -f nbt_decoder.rollback-new nbt_decoder && cksum nbt_decoder nbt_decoder.pre-preopen-v3'
```

Не запускайте decoder вручную: изменение вступит в силу после штатного перезапуска NBT.

### 16.4. Вернуть прежний плагин через rollback-staging

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /var/opt/hmi/data/rw && rm -rf NbtCarPlay_preopen_v3_rollback && mkdir -p NbtCarPlay_preopen_v3_rollback && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do if [ -e NbtCarPlay_preopen_v3_backup/$f ]; then cp -p NbtCarPlay_preopen_v3_backup/$f NbtCarPlay_preopen_v3_rollback/$f || exit 1; fi; done; cksum NbtCarPlay_preopen_v3_rollback/*'
```

Проверьте, что rollback-staging содержит именно те пять файлов, которые были в прежней установке. Затем:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /var/opt/hmi/data/rw && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do if [ -e NbtCarPlay_preopen_v3_rollback/$f ]; then mv -f NbtCarPlay_preopen_v3_rollback/$f Plugins/NbtCarPlay/$f || exit 1; fi; done; cksum Plugins/NbtCarPlay/*'
```

Если backup отсутствует, повреждён или набор файлов неполон, не заменяйте активный плагин непроверенными остатками. Сохраните состояние и используйте локальную резервную копию только после отдельной проверки её размеров и происхождения.

### 16.5. Применить откат

Один раз выберите **Мультимедиа → CarPlay → «Перезагрузить NBT»**, если восстановленная прежняя конфигурация предоставляет этот пункт. Иначе используйте полный сон 35–40 минут, как в разделе 11. Не используйте SSH-команды перезапуска и не отключайте аккумулятор.

После загрузки проверьте `cksum`, один `cpd` и штатную работу прежней версии. Backup не удаляйте.

## 17. Откат первой установки без прежней версии

Если до установки CarPlay файлов не было, откат означает отключение новой конфигурации без удаления диагностических данных. Активные файлы перемещаются в карантинные каталоги вне `Plugins`, а не стираются.

**Не выполняйте этот раздел, если `nbt_decoder` или другие файлы существовали до установки либо предыстория неясна.** В таком случае сохраните состояние и используйте раздел 16 с проверенными резервными копиями. Не перемещайте и не удаляйте decoder, который не был создан именно этой процедурой.

В **PowerShell 5.1**:

```powershell
$NBT = 'root@169.254.199.99'
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'slay cpd; sleep 1; pidin | grep cpd'
```

После исчезновения `cpd`:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'mount -uw /fs/sda0 && mkdir -p /fs/sda0/carplay/preopen-v3-failed /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_failed && cd /fs/sda0/carplay && if [ -e cpd ]; then mv -f cpd preopen-v3-failed/cpd || exit 1; fi; if [ -e nbt_decoder ]; then mv -f nbt_decoder preopen-v3-failed/nbt_decoder || exit 1; fi; cd /var/opt/hmi/data/rw && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do if [ -e Plugins/NbtCarPlay/$f ]; then mv -f Plugins/NbtCarPlay/$f NbtCarPlay_preopen_v3_failed/$f || exit 1; fi; done; ls -l /fs/sda0/carplay/preopen-v3-failed /var/opt/hmi/data/rw/NbtCarPlay_preopen_v3_failed'
```

Затем выполните полный сон NBT 35–40 минут. Не запускайте вручную ни `cpd`, ни `nbt_decoder`.

## 18. После успешной установки

- Оставьте проверенные файлы активными и сохраните резервные копии на NBT и ноутбуке.
- Не устанавливайте поверх них старый автоматический installer: он не содержит эту интегрированную конфигурацию.
- Не удаляйте guard-файлы и не экспериментируйте с `stream-keep-v1`/`idle-keep-v2`: эти варианты вызывали ошибки и перезапуск NBT.
- Для отчёта используйте контрольные суммы и обезличенные технические строки. Исходный журнал с личной информацией не публикуйте.
- Помните об оставшемся переходе CarPlay → PDC и о том, что один успешный автомобильный тест не гарантирует совместимость с другими NBT.
