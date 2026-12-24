# NBT ID4 CarPlay wireless — установка и обновление из Windows

[Главная](../README.ru.md) | [Вся документация](README.md)

> [!IMPORTANT]
> **Релиз:** [v2026.12.24-rc.4](https://github.com/oi-res/nbt-id4-carplay/releases/tag/v2026.12.24-rc.4). Используйте только `NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys.zip` из этого релиза и сверьте SHA-256 ZIP со значением на странице релиза. Старые файлы из `carplay/` и `dist/` не заменяют этот пакет.

**Каноническая версия документации RC4:** эта онлайн-инструкция имеет приоритет для документационных исправлений. Вложенный в исходный ZIP `INSTALL-RU.md` является автономным снимком. При различиях используйте онлайн-текст, но не подменяйте бинарные файлы и их контрольные суммы.

## Выберите свой сценарий

- **Первая установка или полное обновление:** выполняйте разделы 1–13 по порядку, затем включите автомобильный микрофон по [короткой инструкции](MIC-RU.md) и сделайте контрольный звонок.
- **Проверенная RC3:** используйте короткую [инструкцию RC3 → RC4](UPDATE-RC3-RC4-RU.md); заменяется только `cpd`.
- **Исходная версия deeeznuds:** используйте отдельную [инструкцию прямого перехода на RC4](UPGRADE-FROM-ORIGINAL-RU.md) с проверкой исходных хешей и без замены decoder.
- **Более ранняя или изменённая установка:** выполняйте полную установку RC4 из этой инструкции; прежние update-инструкции относятся к старым переходам.
- **Нужно настроить громкость входящего звонка:** после установки откройте [инструкцию `callgain=`](CALLGAIN-RU.md); по умолчанию используется `1.0`, без усиления.
- **CarPlay уже установлен, нужен только автомобильный микрофон:** переходите сразу к [отдельной инструкции `mic=car`](MIC-RU.md). Менять файлы, перезапускать NBT или сбрасывать адаптер не требуется.
- **Нужно вернуть прежнюю версию:** используйте [раздел 16](#16-откат-после-обновления-существующей-установки) после обновления или [раздел 17](#17-откат-первой-установки-без-прежней-версии) после первой установки.

## Оглавление

- **Подготовка:** [1. Требования и предварительная настройка](#1-что-должно-быть-подготовлено) · [2. Безопасность](#2-непрерываемые-правила-безопасности) · [3. Состав пакета](#3-состав-установочного-пакета) · [4. Распаковка и проверка](#4-распаковка-и-локальная-проверка)
- **Установка:** [5. Предварительная проверка SSH](#5-ssh-и-предварительная-проверка-ничего-не-изменяющая) · [6. Резервные копии](#6-резервные-копии-перед-обновлением) · [7. Загрузка daemon и decoder](#7-загрузка-cpd-и-исходного-decoder-в-staging) · [8. Загрузка плагина](#8-загрузка-пяти-файлов-плагина-без-tar-на-nbt) · [9. Остановка `cpd`](#9-остановка-только-cpd) · [10. Активация](#10-активация-проверенных-файлов)
- **Запуск и проверка:** [11. Перезапуск или сон](#11-применение-через-меню-или-полный-сон) · [12. Техническая проверка](#12-первый-запуск-и-техническая-проверка) · [13. Автомобильный тест](#13-автомобильный-smoke-тест) · [14. Микрофон и Bluetooth](#14-музыка-микрофон-и-заводской-bluetooth)
- **Журналы и восстановление:** [15. Журналы](#15-сохранение-журналов-после-установки-или-ошибки) · [16. Откат обновления](#16-откат-после-обновления-существующей-установки) · [17. Откат первой установки](#17-откат-первой-установки-без-прежней-версии) · [18. После успешной установки](#18-после-успешной-установки)

Команды по умолчанию даны для **PowerShell 5.1**. Только отдельно отмеченные блоки с бинарными `<` и `>` выполняются в **`cmd.exe`**. PowerShell 7 не требуется. Пароль NBT вводите только интерактивно: не вписывайте его в команды, скрипты или файлы.

Длинные SSH-команды копируйте **целиком, одной строкой**. Их форматирование не изменено косметически, чтобы не нарушить проверенную последовательность. Инструкция не использует графический установщик, Python, `tar` на NBT, `wc`, `sync` или `appreset`.

## 1. Что должно быть подготовлено

Этот раздел основан на разделах [Before you install](https://github.com/deeeznuds/nbt-id4-carplay#before-you-install) и [Getting SSH access](https://github.com/deeeznuds/nbt-id4-carplay#getting-ssh-access) исходного репозитория, с учётом ограничений актуальной RC4-процедуры.

### 1.1. Головное устройство, адаптер и ноутбук

- Оригинальная BMW NBT / iDrive ID4, QNX 6.5.0 x86. Проверенная аппаратная идентификация — `NBT-B069`; другие варианты не считаются проверенными.
- Carlinkit CPC200-CCPA-совместимый адаптер. На время файловых операций и первого сна NBT отключите его от USB.
- Windows 10/11 с PowerShell 5.1 и OpenSSH client. PowerShell 7 не требуется.
- Возможность оставить автомобиль закрытым и неподвижным на 35–40 минут для полного сна NBT, если пункт перезапуска в меню ещё недоступен.

### 1.2. Получите root SSH и его пароль

Стандартная NBT не принимает SSH-подключения, поэтому SSH необходимо один раз разблокировать до установки CarPlay. Эта процедура изменяет конфигурацию головного устройства и выполняется на ваш страх и риск.

В исходном проекте описаны следующие варианты:

- **FeatureInstaller:** метод, использованный на автомобиле разработчика. Может потребовать нескольких попыток. Последний шаг иногда сообщает об ошибке, хотя SSH уже включён, поэтому сначала проверьте подключение, а не повторяйте операцию вслепую.
- **Альтернатива:** [Enable SSH guide on Bimmerfest](https://www.bimmerfest.com/threads/enable-ssh.1495527/) — по сведениям исходного проекта, метод также был успешно проверен участником сообщества.
- **Пароль root:** исходный проект направляет к [SSH access guide на supramkv.com](https://www.supramkv.com/threads/ssh-access-guide-supra-nbtevo-headunit.24190/). Тема посвящена NBT Evo в Toyota Supra; пароль приведён там. Не публикуйте пароль в issue, командах, скриптах или файлах.

После подготовки ENET проверьте SSH из **PowerShell 5.1**:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" root@169.254.199.99 'uname -a'
```

Пароль вводите только в интерактивном запросе. Если SSH не работает, остановитесь и решите эту проблему до распаковки и загрузки файлов.

> [!WARNING]
> Не используйте `/sbin/shutdown` или другие команды выключения/перезапуска для завершения разблокировки SSH. В исходном проекте описан случай, после которого NBT не смогла запуститься до отключения аккумулятора. В актуальной процедуре применение изменений выполняется только через пункт меню CarPlay или полный сон NBT, как описано в разделе 11.

### 1.3. Выполните кодирование `HU_NBT`

В BimmerCode установите:

- `A4A_REMOTE_APPS = aktiv`;
- `REMOTE_HMI = aktiv`;
- `CONNECTED_DRIVE = aktiv`.

Без этого HMI не загрузит CarPlay-плагин в меню. Если после установки и перезапуска пункт CarPlay не появился в **Мультимедиа**, сначала повторно проверьте кодирование. Эта инструкция не проверяет состояние BimmerCode автоматически.

### 1.4. Подключите ENET и подготовьте автомобиль

1. Подключите ноутбук к автомобилю кабелем ENET **напрямую, без роутера**.
2. Ручная настройка IP обычно не требуется: Windows назначает совместимый link-local адрес. Проверенная NBT отвечает по адресу `169.254.199.99`.
3. Запустите двигатель и дождитесь полной загрузки NBT — устройство не должно находиться в середине загрузки.
4. Держите двигатель запущенным во время проверок, загрузки и замены файлов, а также автомобильного теста.

> [!WARNING]
> Все действия выполняются на ваш страх и риск. Проверка выполнена только на одном BMW X6 F16 2016 с NBT-B069. Камеру и PDC проверяйте исключительно на безопасно стоящем автомобиле.

## 2. Непрерываемые правила безопасности

> [!WARNING]
> Эти правила действуют на всех этапах, включая повторное подключение после обрыва SSH и откат.

- Не запускайте второй `cpd`. Перед заменой останавливается только `cpd`.
- **Не останавливайте, не убивайте и не перезапускайте вручную `nbt_decoder`.**
- Не используйте `shutdown`, `/sbin/shutdown`, `mmecli`, `appreset`, `sync`, отключение аккумулятора или удержание кнопки громкости как способ установки/перезапуска.
- Не перезаписывайте работающий daemon командой `cp` поверх `cpd`. Сначала загрузите `.new`, проверьте его, затем активируйте через `mv -f`.
- Плагин сначала загружается в отдельный каталог вне `Plugins`; только после проверки всех пяти файлов выполняется активация.
- Не создавайте второй каталог с manifest внутри `Plugins`.
- Не удаляйте и не сбрасывайте вручную `proven`, `boots`, `cpd-boots`, `/var/carplay_bootcnt`, `/var/carplay_hwfail`, `/dev/shmem/cpd-hw/started` и другое диагностическое/защитное состояние.
- Не повторяйте всю последовательность после обрыва SSH. Сначала выясните, какие staging-файлы загружены и какие файлы уже активированы.
- После перезапуска NBT, чёрного экрана, зависания, неподвижного кадра или ошибки видео прекратите испытания, сохраните журналы и перейдите к откату. Не повторяйте переходы «для проверки».

## 3. Состав установочного пакета

Имя ZIP: `NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys.zip`. После распаковки должен получиться каталог `NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys` с такими установочными файлами:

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

ZIP опубликован в релизе `v2026.12.24-rc.4`. Если asset с таким именем недоступен или его состав отличается, остановитесь и скачайте пакет заново только из этого релиза. Не используйте старый тестовый ZIP или файлы с похожими именами из других источников.

### Контрольные значения компонентов

| Файл | SHA-256 | `cksum` и размер на NBT |
|---|---|---|
| `bin/cpd` | `08cd1e4f55f7feb6d2834f94fe4f801900aeb49d3664ecd0fac7b605e2d2f3a4` | `615370039 2028464` |
| `bin/nbt_decoder` | `2d5df6c57d27ce8d3eae9057c4a8a1b9eb1afeec0b0a060dce843fb06e3148e9` | `102603378 2018252` |
| `plugin/NbtCarPlay.manifest` | `b011b33e32d3536a0be84029ee5b0ac64a253ba1ab0a4636e6c212cfba0d6556` | `2702077238 615` |
| `plugin/NbtCarPlay.xml` | `6511fe26aa3a1feefefaa63f5d285a1479eabaa05b5e32bc418f3089bc4d06cd` | `1663431623 28701` |
| `plugin/NbtCarPlay_ALL_Images.zip` | `8739c76e681f900923b900c9df0ef75cf421d39cabb54650c4b9ad19b6a76d85` | `2952020891 22` |
| `plugin/NbtCarPlay_ALL_Texts.zip` | `bf520cd4ee2a5e4b1334957452a04177ce9b3721bfc8c7f42dbf664b5c995f14` | `1943871174 3891` |
| `plugin/libNbtCarPlay.so` | `367caa095b9ff92c57dce302736ec6930747122880b3a8baf6e60c99d2f25b4f` | `551423502 36064` |

Отчёты о сборке и автомобильных проверках: [TRACKKEYS-V1-VALIDATION.md](TRACKKEYS-V1-VALIDATION.md), [FPS60-VALIDATION.md](FPS60-VALIDATION.md), [CALLGAIN-V2-VALIDATION.md](CALLGAIN-V2-VALIDATION.md) и [PREOPEN-V3-VALIDATION.md](PREOPEN-V3-VALIDATION.md).

## 4. Распаковка и локальная проверка

Используйте ZIP из Pre-release `v2026.12.24-rc.4` в Releases `oi-res/nbt-id4-carplay`. До распаковки сверьте SHA-256 самого ZIP со значением на странице выпуска.

В **PowerShell 5.1**:

```powershell
$Downloads = Join-Path $env:USERPROFILE 'Downloads'
```
```powershell
$Zip = Join-Path $Downloads 'NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys.zip'
```
```powershell
$Kit = Join-Path $Downloads 'NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys'
```
```powershell
Test-Path -LiteralPath $Zip
```
```powershell
if (-not (Test-Path -LiteralPath $Kit)) { Expand-Archive -LiteralPath $Zip -DestinationPath $Downloads }
```
```powershell
Set-Location -LiteralPath $Kit
```
```powershell
Get-ChildItem -LiteralPath '.\bin', '.\plugin' -File | Select-Object FullName, Length
```

Если `Test-Path` возвращает `False`, архив не находится в указанном месте. Не создавайте пустой файл с этим именем и не переходите к установке.

Проверьте каждый файл по `SHA256SUMS`:

```powershell
$Bad = @(); foreach ($Line in (Get-Content -LiteralPath '.\SHA256SUMS')) { if ($Line -notmatch '^([0-9a-f]{64})  (.+)$') { $Bad += $Line; continue }; $Expected = $Matches[1]; $RelativePath = $Matches[2]; if (-not (Test-Path -LiteralPath $RelativePath -PathType Leaf)) { $Bad += $RelativePath; continue }; if ((Get-FileHash -Algorithm SHA256 -LiteralPath $RelativePath).Hash.ToLowerInvariant() -ne $Expected) { $Bad += $RelativePath } }; if ($Bad.Count -ne 0) { $Bad; throw 'SHA256SUMS не совпали. Не продолжайте.' }; 'SHA256SUMS: PASS'
```

Допустим только результат `SHA256SUMS: PASS`. При любом другом результате не загружайте файлы на NBT.

## 5. SSH и предварительная проверка, ничего не изменяющая

Запустите двигатель, дождитесь полной загрузки NBT и подключите ENET. В **PowerShell 5.1**:

```powershell
$NBT = 'root@169.254.199.99'
```
```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'echo ===SYSTEM===; uname -a; grep -l NBT-B069 /fs/sda0/info/manifest_*.xml; echo ===LIBRARIES===; ls -l /fs/sda0/lib/libusbdi.so.2 /opt/sys/bin/WalControl /opt/sys/lib/liba2i_client.so /opt/sys/lib/libsys_dsi_colibry.so.3; echo ===EXISTING===; ls -l /fs/sda0/carplay /var/opt/hmi/data/rw/Plugins/NbtCarPlay 2>/dev/null; echo ===PROCESSES===; pidin | grep -E "cpd|nbt_decoder"'
```

Ожидаются QNX/x86, строка манифеста с `NBT-B069` и перечисленные библиотеки. Отсутствие `carplay/` или каталога плагина нормально при первой установке. Один уже работающий `nbt_decoder` не нужно останавливать.

Если идентификация отличается, SSH не работает или обязательные библиотеки отсутствуют, не продолжайте. Не пытайтесь адаптировать команды вслепую.

## 6. Резервные копии перед обновлением

Этот шаг не удаляет существующие резервные копии и не перезаписывает их повторным запуском. При первой установке исходных файлов может не быть — это ожидаемо.

В **PowerShell 5.1**:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'mount -uw /fs/sda0 && mkdir -p /fs/sda0/carplay && cd /fs/sda0/carplay || exit 1; if [ -e cpd ] && [ ! -e cpd.pre-rc4 ]; then cp -p cpd cpd.pre-rc4 || exit 1; fi; if [ -e nbt_decoder ] && [ ! -e nbt_decoder.pre-rc4 ]; then cp -p nbt_decoder nbt_decoder.pre-rc4 || exit 1; fi; ls -l'
```

Сохраните текущие файлы плагина вне `Plugins`:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'mkdir -p /var/opt/hmi/data/rw/NbtCarPlay_rc4_backup && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do if [ -e /var/opt/hmi/data/rw/Plugins/NbtCarPlay/$f ] && [ ! -e /var/opt/hmi/data/rw/NbtCarPlay_rc4_backup/$f ]; then cp -p /var/opt/hmi/data/rw/Plugins/NbtCarPlay/$f /var/opt/hmi/data/rw/NbtCarPlay_rc4_backup/$f || exit 1; fi; done; ls -l /var/opt/hmi/data/rw/NbtCarPlay_rc4_backup'
```

При обновлении рабочей системы рекомендуется дополнительно скачать резервные копии на ноутбук. Это необязательно при первой установке, когда исходных файлов ещё нет. Используйте для этого только `cmd.exe` с бинарным `>` и сначала убедитесь по предыдущему выводу, что скачиваемый backup действительно существует:

```bat
cd /d "%USERPROFILE%\Downloads\NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys"
mkdir local-backup 2>NUL
mkdir local-backup\plugin 2>NUL
set NBT=root@169.254.199.99
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat /fs/sda0/carplay/cpd.pre-rc4" > local-backup\cpd
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat /fs/sda0/carplay/nbt_decoder.pre-rc4" > local-backup\nbt_decoder
for %F in (NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so) do ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat /var/opt/hmi/data/rw/NbtCarPlay_rc4_backup/%F" > "local-backup\plugin\%F"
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
cd /d "%USERPROFILE%\Downloads\NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys"
set NBT=root@169.254.199.99
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "mount -uw /fs/sda0 && cat > /fs/sda0/carplay/cpd.rc4.new && chmod 755 /fs/sda0/carplay/cpd.rc4.new && cksum /fs/sda0/carplay/cpd.rc4.new" < bin\cpd
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "mount -uw /fs/sda0 && cat > /fs/sda0/carplay/nbt_decoder.rc4.new && chmod 755 /fs/sda0/carplay/nbt_decoder.rc4.new && cksum /fs/sda0/carplay/nbt_decoder.rc4.new" < bin\nbt_decoder
```

Ожидаются:

```text
615370039 2028464 /fs/sda0/carplay/cpd.rc4.new
102603378 2018252 /fs/sda0/carplay/nbt_decoder.rc4.new
```

Если числа отличаются, соединение оборвалось или вывод отсутствует, не активируйте файл. Проверьте размер и `cksum` повторно; не запускайте второй `cpd` и не останавливайте decoder.

## 8. Загрузка пяти файлов плагина без `tar` на NBT

В **PowerShell 5.1** создайте отдельный staging-каталог вне `Plugins`:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'rm -rf /var/opt/hmi/data/rw/NbtCarPlay_rc4_new && mkdir -p /var/opt/hmi/data/rw/NbtCarPlay_rc4_new && ls -ld /var/opt/hmi/data/rw/NbtCarPlay_rc4_new'
```

Удаляется только этот специально названный staging-каталог, не активный плагин и не backup.

**Следующий блок — снова исключение для `cmd.exe` из-за бинарного `<`:**

```bat
cd /d "%USERPROFILE%\Downloads\NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys"
set NBT=root@169.254.199.99
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay.manifest && cksum /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay.manifest" < plugin\NbtCarPlay.manifest
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay.xml && cksum /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay.xml" < plugin\NbtCarPlay.xml
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay_ALL_Images.zip && cksum /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay_ALL_Images.zip" < plugin\NbtCarPlay_ALL_Images.zip
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay_ALL_Texts.zip && cksum /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/NbtCarPlay_ALL_Texts.zip" < plugin\NbtCarPlay_ALL_Texts.zip
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/libNbtCarPlay.so && cksum /var/opt/hmi/data/rw/NbtCarPlay_rc4_new/libNbtCarPlay.so" < plugin\libNbtCarPlay.so
```

Сверьте каждый вывод с таблицей в разделе 3. Затем в **PowerShell 5.1** выполните общую проверку и установите права:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /var/opt/hmi/data/rw/NbtCarPlay_rc4_new && chmod 644 NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip && chmod 755 libNbtCarPlay.so && cksum NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so && ls -l'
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
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /fs/sda0/carplay && mv -f cpd.rc4.new cpd && chmod 755 cpd && mv -f nbt_decoder.rc4.new nbt_decoder && chmod 755 nbt_decoder && cksum cpd nbt_decoder'
```

Ожидаются `615370039 2028464` для `cpd` и `102603378 2018252` для `nbt_decoder`. Не запускайте их вручную.

Затем активируйте все пять уже проверенных файлов плагина:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /var/opt/hmi/data/rw && mkdir -p Plugins/NbtCarPlay && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do mv -f NbtCarPlay_rc4_new/$f Plugins/NbtCarPlay/$f || exit 1; done; cksum Plugins/NbtCarPlay/NbtCarPlay.manifest Plugins/NbtCarPlay/NbtCarPlay.xml Plugins/NbtCarPlay/NbtCarPlay_ALL_Images.zip Plugins/NbtCarPlay/NbtCarPlay_ALL_Texts.zip Plugins/NbtCarPlay/libNbtCarPlay.so'
```

Если активация прервалась посередине, **не повторяйте весь цикл**. Сохраните вывод, проверьте содержимое активного, staging и backup-каталогов и перейдите к разделу отката.

Установите проверенный аудиофлаг, не удаляя защитные состояния:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'touch /var/carplay_f6 && ls -l /var/carplay_f6; echo ===EXISTING_SWITCHES===; for f in /var/carplay_off /var/carplay_noasrc /var/opt/hmi/data/rw/Plugins/NbtCarPlay/off /var/opt/hmi/data/rw/Plugins/NbtCarPlay/nostart /var/opt/hmi/data/rw/Plugins/NbtCarPlay/noauto /var/opt/hmi/data/rw/Plugins/NbtCarPlay/nopdc; do if [ -e $f ]; then echo present:$f; else echo absent:$f; fi; done'
```

Не удаляйте автоматически найденные старые переключатели. Они могли быть установлены намеренно. Если `/var/carplay_off`, `off` или `nostart` присутствуют и CarPlay не запускается, сохраните состояние и разберите причину вместо массового удаления всех флагов.

На этом шаге не создавайте `miccar` и не передавайте команды микрофона: `cpd` и адаптер ещё не прошли первый запуск. Файл `miccar` отвечает только за видимость пункта «Автомобиль» в HMI и не включает `mic=car`.

После первого запуска и автомобильного smoke-теста включите микрофон по [короткой инструкции](MIC-RU.md): она использует прямую передачу `mic=car` через `/dev/shmem/cpd.cmd`.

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
```
```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'echo ===FILES===; cksum /fs/sda0/carplay/cpd /fs/sda0/carplay/nbt_decoder /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so; echo ===START===; grep "cpd start" /dev/shmem/cpd.log | tail -3; echo ===WAL===; grep -E "WAL visibility|WAL viewport" /dev/shmem/cpd.log; echo ===PROCESS===; pidin | grep cpd; echo ===CPD_ARGS===; pidin arguments | grep /fs/sda0/carplay/cpd; echo ===STALE===; cat /dev/shmem/cpd-hw/decoder.stale; echo ===GUARD===; cd /var/opt/hmi/data/rw/Plugins/NbtCarPlay && for f in proven boots cpd-boots; do echo ===$f===; cat $f 2>/dev/null || echo missing; done; echo ===STATE===; cat /dev/shmem/cpd-hw/state; echo ===SIGNAL_ERRORS===; grep "preopen .* failed" /dev/shmem/cpd-plugin.log || echo none'
```

Ожидаются:

- `cpd`: `615370039 2028464`;
- `nbt_decoder`: `102603378 2018252`;
- `libNbtCarPlay.so`: `551423502 36064`;
- стартовая метка `preopen-v3-callgain-v2-radiopause-v2-trackkeys-v1` и строка `call: configured gain …`;
- `WAL visibility handle ready` и `WAL viewport mask available`;
- один работающий `cpd` с аргументами `1280 480 60 cam=1052`, `decoder.stale=0`, `state=running`;
- `SIGNAL_ERRORS` → `none`;
- после 45 секунд `proven=fps60-test1-2026.12.23` и `boots=0`;
- после 180 стабильных секунд с телефоном `cpd-boots=0`.

Если `cpd-boots` временно равен `1` до окончания стабильного интервала, не сбрасывайте его вручную. Если новый плагин ещё не прошёл 45-секундный proof, также не удаляйте `boots` или `proven`.

При отсутствии WAL, ошибке PREOPEN, неправильной контрольной сумме или незапущенном daemon не выполняйте серию камеры/PDC. Сохраните журналы и используйте откат.

## 13. Автомобильный smoke-тест

Все действия выполняйте только на стоящем автомобиле.

1. Один раз выйдите в обычное меню iDrive и вернитесь в CarPlay. Обычный MENU-переход не должен использовать PREOPEN.
2. Откройте PDC на 2–3 секунды и закройте. Проверьте возврат, полный размер и продолжающееся обновление изображения.
3. Только если PDC прошёл без ошибки, один раз включите камеру на 2–3 секунды и вернитесь в CarPlay.
4. Только после двух нормальных возвратов повторите камеру на 5 секунд и затем ещё один короткий цикл PDC.
5. Проверьте обычное меню, управление и музыку через динамики автомобиля. Одиночный качок вверх/вниз и каждая кнопка next/previous возле CD должны давать ровно одно переключение трека.
6. Нажмите **RADIO**: музыка CarPlay должна встать на паузу, заводское радио должно продолжать играть, а колесико и панель должны переключать только радиостанции. Проверьте камеру/PDC при радио, затем одно **MEDIA** для возврата музыки CarPlay.
7. Включите автомобильный микрофон по [короткой инструкции](MIC-RU.md) и сделайте короткий контрольный звонок.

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

Перейдите к отдельной короткой инструкции: [Включить автомобильный микрофон (`mic=car`)](MIC-RU.md).

Она содержит проверку IPC-состояния, прямую передачу `mic=car` через `/dev/shmem/cpd.cmd`, при необходимости ручную публикацию состояния из `cpd-adapter.tmp`, перезапуск только сессии адаптера и контрольный звонок. Создавать `miccar` для работы микрофона не требуется. Переустановка, замена `cpd`/плагина, перезапуск NBT и сброс адаптера не нужны.

Старые ссылки на якорь `#mic-car` остаются рабочими: этот раздел намеренно сохранён как точка перехода к отдельному руководству.

### 14.2. Музыка и заводской Bluetooth

- `/var/carplay_f6` выбирает аудиопуть, проверенный на автомобиле. Не создавайте дополнительные экспериментальные аудиофлаги.
- Если музыка идёт из динамиков телефона, сначала проверьте выбранный аудиомаршрут CarPlay/адаптера и переинициализируйте адаптер через его штатные средства. Не перезапускайте `nbt_decoder`.
- На проверенном автомобиле параллельное заводское Bluetooth-подключение iPhone к BMW вызывало конфликты звонка/микрофона. Помогло отключение именно заводского BMW-соединения; Bluetooth и Wi-Fi для адаптера оставались включены.
- Отключение Bluetooth на NBT влияет на все телефоны, сопряжённые с заводской системой. Не удаляйте сопряжение AutoKit/Carlinkit вместо заводского BMW.

## 15. Сохранение журналов после установки или ошибки

**Исключение для `cmd.exe`: текстовый результат сохраняется через `>`.**

```bat
cd /d "%USERPROFILE%\Downloads\NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys"
set NBT=root@169.254.199.99
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" %NBT% "echo ===CPD===; cat /dev/shmem/cpd.log; echo ===PLUGIN===; cat /dev/shmem/cpd-plugin.log; echo ===LIFECYCLE===; tail -100 /var/carplay.log; echo ===DECODER===; tail -450 /var/carplay_dec.log; echo ===FILES===; cksum /fs/sda0/carplay/cpd /fs/sda0/carplay/nbt_decoder /var/opt/hmi/data/rw/Plugins/NbtCarPlay/libNbtCarPlay.so; echo ===PREOPEN_FILE===; cat /dev/shmem/cpd-preopen 2>/dev/null || echo missing; echo ===STALE===; cat /dev/shmem/cpd-hw/decoder.stale; echo ===GUARD===; cd /var/opt/hmi/data/rw/Plugins/NbtCarPlay && for f in proven boots cpd-boots; do echo ===$f===; cat $f 2>/dev/null || echo missing; done; echo ===STATE===; cat /dev/shmem/cpd-hw/state" > "%USERPROFILE%\Downloads\rc4-install-logs.txt"
```

Исходный журнал может содержать MAC/UUID, сетевые идентификаторы, сведения телефона, названия треков и другие личные данные. **Не публикуйте его без проверки.** Для [issue](https://github.com/oi-res/nbt-id4-carplay/issues) подготовьте отдельную выдержку технических строк или приложите только проверенный обезличенный журнал. Пароль, VIN, имена устройств и медиаметаданные публиковать не нужно.

К результату добавьте короткий отчёт: обычное меню, PDC → CarPlay, камера → CarPlay, полнота и обновление изображения, музыка, громкая связь, перезапуски/чёрный экран/зависания и потребовался ли откат.

## 16. Откат после обновления существующей установки

Этот раздел применим, если в разделе 6 были созданы резервные копии прежних файлов. Для первой установки используйте следующий раздел.

### 16.1. Остановить только `cpd`

В **PowerShell 5.1**:

```powershell
$NBT = 'root@169.254.199.99'
```
```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'slay cpd; sleep 1; pidin | grep cpd'
```

Если `cpd` остался, не продолжайте замену. `nbt_decoder` не останавливайте.

### 16.2. Подготовить и проверить прежний daemon

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'mount -uw /fs/sda0 && cd /fs/sda0/carplay && if [ ! -e cpd.pre-rc4 ]; then echo BACKUP_MISSING; exit 1; fi && cp -p cpd.pre-rc4 cpd.rollback-new && chmod 755 cpd.rollback-new && cksum cpd.rollback-new cpd.pre-rc4'
```

Обе строки `cksum` должны полностью совпасть. Только после этого:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /fs/sda0/carplay && mv -f cpd.rollback-new cpd && cksum cpd cpd.pre-rc4'
```

### 16.3. Вернуть прежний decoder без его остановки

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /fs/sda0/carplay && if [ ! -e nbt_decoder.pre-rc4 ]; then echo BACKUP_MISSING; exit 1; fi && cp -p nbt_decoder.pre-rc4 nbt_decoder.rollback-new && chmod 755 nbt_decoder.rollback-new && cksum nbt_decoder.rollback-new nbt_decoder.pre-rc4'
```

После совпадения строк:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /fs/sda0/carplay && mv -f nbt_decoder.rollback-new nbt_decoder && cksum nbt_decoder nbt_decoder.pre-rc4'
```

Не запускайте decoder вручную: изменение вступит в силу после штатного перезапуска NBT.

### 16.4. Вернуть прежний плагин через rollback-staging

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /var/opt/hmi/data/rw && rm -rf NbtCarPlay_rc4_rollback && mkdir -p NbtCarPlay_rc4_rollback && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do if [ -e NbtCarPlay_rc4_backup/$f ]; then cp -p NbtCarPlay_rc4_backup/$f NbtCarPlay_rc4_rollback/$f || exit 1; fi; done; cksum NbtCarPlay_rc4_rollback/*'
```

Проверьте, что rollback-staging содержит именно те пять файлов, которые были в прежней установке. Затем:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /var/opt/hmi/data/rw && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do if [ -e NbtCarPlay_rc4_rollback/$f ]; then mv -f NbtCarPlay_rc4_rollback/$f Plugins/NbtCarPlay/$f || exit 1; fi; done; cksum Plugins/NbtCarPlay/*'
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
```
```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'slay cpd; sleep 1; pidin | grep cpd'
```

После исчезновения `cpd`:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'mount -uw /fs/sda0 && mkdir -p /fs/sda0/carplay/rc4-failed /var/opt/hmi/data/rw/NbtCarPlay_rc4_failed && cd /fs/sda0/carplay && if [ -e cpd ]; then mv -f cpd rc4-failed/cpd || exit 1; fi; if [ -e nbt_decoder ]; then mv -f nbt_decoder rc4-failed/nbt_decoder || exit 1; fi; cd /var/opt/hmi/data/rw && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do if [ -e Plugins/NbtCarPlay/$f ]; then mv -f Plugins/NbtCarPlay/$f NbtCarPlay_rc4_failed/$f || exit 1; fi; done; ls -l /fs/sda0/carplay/rc4-failed /var/opt/hmi/data/rw/NbtCarPlay_rc4_failed'
```

Затем выполните полный сон NBT 35–40 минут. Не запускайте вручную ни `cpd`, ни `nbt_decoder`.

## 18. После успешной установки

- Оставьте проверенные файлы активными и сохраните резервные копии на NBT и ноутбуке.
- Не устанавливайте поверх них старый автоматический установщик: он не содержит эту интегрированную конфигурацию.
- Не удаляйте guard-файлы и не экспериментируйте с `stream-keep-v1`/`idle-keep-v2`: эти варианты вызывали ошибки и перезапуск NBT.
- Для отчёта используйте контрольные суммы и обезличенные технические строки. Исходный журнал с личной информацией не публикуйте.
- Помните об оставшемся переходе CarPlay → PDC и о том, что один успешный автомобильный тест не гарантирует совместимость с другими NBT.


