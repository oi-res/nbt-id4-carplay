# Обновление RC1 → RC2: только daemon с `callgain=`

[Главная](../README.ru.md) | [Вся документация](README.md)

Эта инструкция предназначена для рабочей установки **RC1** с исходным проверенным daemon `cksum 2983348199 2025280`. Обновляется только `/fs/sda0/carplay/cpd`. Плагин, `nbt_decoder`, кодирование, `proven`, счётчики защиты и настройки микрофона не меняются.

Если текущий `cksum` другой, не применяйте эту короткую процедуру: сначала установите полный RC2 по [INSTALL-RU](INSTALL-RU.md) или сохраните состояние для разбора. Экспериментальные промежуточные сборки этой инструкцией не охватываются.

## 1. Контрольные данные

| Файл | RC1 до обновления | RC2 после обновления |
|---|---|---|
| `cpd`, `cksum` и размер | `2983348199 2025280` | `4270586115 2027728` |
| SHA-256 | `659dbb1cfd5317f918de5cccbc58441a33ed0e9ea22b77150a4caca0f03cfc55` | `7b6e5af89c3c726b7e06b4092533171e0f1008fc94999a940b9595acb2a22536` |
| Маркер | `preopen-v3` | `preopen-v3-callgain-v2` |

Используйте только `NBT-CarPlay-callgain-v2-update.zip` из релиза `v2026.12.22-rc.2`. Сверьте SHA-256 ZIP на странице релиза.

## 2. Подготовка и локальная проверка

1. Подключите ENET напрямую, запустите двигатель и дождитесь полной загрузки NBT.
2. Не выполняйте одновременно ISTA/диагностику или кодирование.
3. Не запускайте второй `cpd`, не останавливайте `nbt_decoder`, не используйте `shutdown`, `appreset`, `sync` или удержание ручки громкости.
4. Сохраняйте резервные копии до завершения проверки.

В **PowerShell 5.1**:

```powershell
$Downloads = Join-Path $env:USERPROFILE 'Downloads'
$Zip = Join-Path $Downloads 'NBT-CarPlay-callgain-v2-update.zip'
$Kit = Join-Path $Downloads 'NBT-CarPlay-callgain-v2-update'
Test-Path -LiteralPath $Zip
if (-not (Test-Path -LiteralPath $Kit)) {
    Expand-Archive -LiteralPath $Zip -DestinationPath $Downloads
}
Set-Location -LiteralPath $Kit
Get-Item -LiteralPath '.\bin\cpd' | Select-Object Name, Length
Get-FileHash -LiteralPath '.\bin\cpd' -Algorithm SHA256
```

Ожидаются размер `2027728` и SHA-256 RC2 из таблицы выше. Затем проверьте весь комплект:

```powershell
$Bad = @()
foreach ($Line in (Get-Content -LiteralPath '.\SHA256SUMS')) {
    if ($Line -notmatch '^([0-9a-f]{64})  (.+)$') { $Bad += $Line; continue }
    $Expected = $Matches[1]
    $RelativePath = $Matches[2]
    if (-not (Test-Path -LiteralPath $RelativePath -PathType Leaf)) { $Bad += $RelativePath; continue }
    if ((Get-FileHash -Algorithm SHA256 -LiteralPath $RelativePath).Hash.ToLowerInvariant() -ne $Expected) { $Bad += $RelativePath }
}
if ($Bad.Count -ne 0) { $Bad; throw 'SHA256SUMS не совпали. Не продолжайте.' }
'SHA256SUMS: PASS'
```

Задайте адрес для текущего окна:

```powershell
$NBT = 'root@169.254.199.99'
```

## 3. Проверка RC1 и резервная копия

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'mount -uw /fs/sda0 && cd /fs/sda0/carplay && cksum cpd && if [ -e cpd.pre-callgain-v2 ]; then echo BACKUP_EXISTS; else cp -p cpd cpd.pre-callgain-v2 && echo BACKUP_CREATED; fi && cksum cpd cpd.pre-callgain-v2'
```

Перед продолжением все строки должны соответствовать RC1: `2983348199 2025280`. При первом обновлении ожидается `BACKUP_CREATED`. Если резервная копия уже существует, не перезаписывайте её; допустимо продолжить только при совпадении контрольных сумм.

## 4. Загрузка RC2 в staging

Этот блок выполняется в **`cmd.exe` — исключение для бинарного перенаправления `<`**:

```bat
cd /d "%USERPROFILE%\Downloads\NBT-CarPlay-callgain-v2-update"
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" root@169.254.199.99 "mount -uw /fs/sda0 && cat > /fs/sda0/carplay/cpd.callgain-v2.new && chmod 755 /fs/sda0/carplay/cpd.callgain-v2.new && cksum /fs/sda0/carplay/cpd.callgain-v2.new" < bin\cpd
```

Обязательный результат последней команды:

```text
4270586115 2027728 /fs/sda0/carplay/cpd.callgain-v2.new
```

Отсутствие ошибки `cat` без правильного `cksum` не считается успешной загрузкой. `sync` не используется. При обрыве связи не перезапускайте NBT: проверьте staging и активный файл, затем повторите только необходимый этап.

## 5. Активация проверенного staging-файла

Вернитесь в **PowerShell 5.1**:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /fs/sda0/carplay || exit 1; slay cpd; sleep 1; mv -f cpd.callgain-v2.new cpd && chmod 755 cpd && cksum cpd'
```

Ожидается `4270586115 2027728`. Не запускайте `cpd` вручную.

Примените обновление через **Мультимедиа → CarPlay → Restart NBT** либо через полный штатный сон NBT на 35–40 минут.

## 6. Проверка после запуска

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cksum /fs/sda0/carplay/cpd; for i in 1 2 3 4 5; do read line && echo "$line"; done < /dev/shmem/cpd.log'
```

Ожидаются `4270586115 2027728`, `preopen-v3-callgain-v2` и `call: configured gain …`. Для новой установки значение по умолчанию — `1.00x`.

Проверьте CarPlay, музыку, возврат после камеры/PDC и обычный звонок с `callgain=1.0`. Затем настройте усиление и проверьте сохранение по [CALLGAIN-RU](CALLGAIN-RU.md). Начинайте с `2.0`, а не с максимума.

## 7. Откат к RC1

Сначала подготовьте копию резервного daemon и проверьте её:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'mount -uw /fs/sda0 && cd /fs/sda0/carplay && if [ ! -e cpd.pre-callgain-v2 ]; then echo BACKUP_MISSING; exit 1; fi && cp -p cpd.pre-callgain-v2 cpd.rollback-callgain-v2.new && chmod 755 cpd.rollback-callgain-v2.new && cksum cpd.rollback-callgain-v2.new cpd.pre-callgain-v2'
```

Обе строки должны быть `2983348199 2025280`. Только после этого:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'cd /fs/sda0/carplay || exit 1; slay cpd; sleep 1; mv -f cpd.rollback-callgain-v2.new cpd && cksum cpd'
```

Ожидается `2983348199 2025280`. Примените откат через пункт **Restart NBT** или полный сон. RC1 игнорирует `/var/carplay_callgain`; этот файл можно оставить для следующего обновления. Резервную копию не удаляйте.
