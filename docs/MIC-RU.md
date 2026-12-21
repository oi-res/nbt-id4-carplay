# Включить автомобильный микрофон (`mic=car`)

[Главная](../README.ru.md) | [Полная инструкция по установке](INSTALL-RU.md)

Используйте эту инструкцию, если CarPlay уже установлен и нужно включить автомобильный микрофон. Настройка выполняется через SSH. Переустановка, замена `cpd` или плагина, перезапуск NBT и сброс адаптера не нужны.

Файл `miccar` отвечает только за видимость пункта «Автомобиль» в HMI. Он не включает `mic=car`. Для переключения микрофона необходимо передать команду `mic=car` демону `cpd`.

## Что потребуется

- Уже установленный CarPlay с каталогом `/var/opt/hmi/data/rw/Plugins/NbtCarPlay`.
- Windows 10/11 с PowerShell 5.1 и OpenSSH client.
- ENET-кабель, прямое подключение к NBT и root SSH.
- Запущенный двигатель на время SSH-подключения.
- Запущенный `cpd` и подключённый к NBT USB-адаптер Carlinkit.

> [!WARNING]
> Пароль NBT вводите только в интерактивном запросе SSH. Не вписывайте его в команды, скрипты или файлы. Не запускайте второй `cpd`, не перезапускайте `nbt_decoder` и не используйте заводской сброс адаптера.

## 1. Проверьте IPC-состояние

Подключите Carlinkit к штатному USB-порту и дождитесь подключения телефона. Подключите ENET-кабель.

Все команды ниже выполняйте в одном окне **PowerShell 5.1**:

```powershell
$NBT = 'root@169.254.199.99'
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT "echo ===FILES===; ls -l /dev/shmem/cpd.cmd /dev/shmem/cpd.cmd.new /dev/shmem/cpd-adapter /dev/shmem/cpd-adapter.tmp 2>/dev/null; echo ===CMD_NEW===; cat /dev/shmem/cpd.cmd.new 2>/dev/null; echo; echo ===ADAPTER===; cat /dev/shmem/cpd-adapter 2>/dev/null; echo; echo ===ADAPTER_TMP===; cat /dev/shmem/cpd-adapter.tmp 2>/dev/null"
```

Если `cpd.cmd.new` содержит старую команду, например `pairstop`, не переименовывайте и не выполняйте её. Удалите только этот временный файл:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT "rm -f /dev/shmem/cpd.cmd.new"
```

Если одновременно отсутствуют `/dev/shmem/cpd-adapter` и `/dev/shmem/cpd-adapter.tmp`, остановитесь и проверьте, запущен ли `cpd` и инициализирован ли адаптер. Не создавайте состояние адаптера из пустого файла.

Отсутствие только `cpd-adapter.tmp` при наличии `cpd-adapter` допустимо: публикация состояния могла уже завершиться штатно.

## 2. Передайте команду `mic=car`

Выполните:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT "echo mic=car > /dev/shmem/cpd.cmd; sleep 2; echo ===MIC_FILE===; cat /var/carplay_mic; echo; echo ===LOG===; tail -20 /dev/shmem/cpd.log"
```

Ожидается:

```text
===MIC_FILE===
car
```

В журнале должна присутствовать строка:

```text
cmd: adapter mic=car
```

Не используйте `mic=phone` или `mic=box` для восстановления этой конфигурации.

Если строки `cmd: adapter mic=car` нет, остановитесь и сохраните вывод команд. Не запускайте второй `cpd` и не перезагружайте NBT.

## 3. Проверьте опубликованное состояние

Выполните:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT "echo ===ADAPTER===; grep '^mic=' /dev/shmem/cpd-adapter 2>/dev/null; echo ===ADAPTER_TMP===; grep '^mic=' /dev/shmem/cpd-adapter.tmp 2>/dev/null"
```

Если `/dev/shmem/cpd-adapter` уже содержит `mic=car`, переходите к следующему разделу.

Если `mic=car` присутствует только в `cpd-adapter.tmp`, опубликуйте это состояние вручную:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT "cat /dev/shmem/cpd-adapter.tmp > /dev/shmem/cpd-adapter && grep '^mic=' /dev/shmem/cpd-adapter"
```

Ожидается:

```text
mic=car
```

Эта операция необходима только при проблеме с `rename()` в `/dev/shmem`. Само переключение микрофона уже выполнила команда из раздела 2.

## 4. Перезапустите только сессию адаптера

1. Отключите Carlinkit от USB на 10 секунд.
2. Подключите его обратно.
3. Дождитесь автоматического восстановления CarPlay.
4. Повторите проверку:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT "grep '^mic=' /dev/shmem/cpd-adapter"
```

Ожидается:

```text
mic=car
```

NBT не перезагружайте, второй `cpd` не запускайте.

## 5. Сделайте контрольный звонок

Проверьте, что собеседник слышит вас через автомобильный микрофон.

Если телефон одновременно подключён к заводскому Bluetooth BMW и есть конфликт звонка, отключите только это параллельное соединение iPhone с BMW. Bluetooth и Wi-Fi, необходимые адаптеру Carlinkit/AutoKit, оставьте включёнными. Не удаляйте сопряжение самого адаптера.

Известное ограничение: собеседник может слышать собственное эхо. Включение `mic=car` не гарантирует устранение эха или одинаковый результат на всех адаптерах и автомобилях.

## Пункт «Автомобиль» в HMI

Для работы автомобильного микрофона этот пункт не требуется.

Если нужно только сделать пункт видимым в HMI, создайте служебный файл:

```powershell
ssh -o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1" $NBT 'touch /var/opt/hmi/data/rw/Plugins/NbtCarPlay/miccar && ls -l /var/opt/hmi/data/rw/Plugins/NbtCarPlay/miccar'
```

Создание `miccar` не отправляет команду `mic=car` и не заменяет разделы 1–4.

## Если что-то пошло не так

Не повторяйте установку пакета и не удаляйте служебные файлы. Сохраните точное действие, наблюдаемый результат и небольшую обезличенную техническую выдержку журнала.

Инструкция по сохранению журналов находится в [разделе 15 полного руководства](INSTALL-RU.md#15-сохранение-журналов-после-установки-или-ошибки).
