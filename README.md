# FiiO BTR3 та BTR15 на Linux (Ubuntu/Kubuntu): діагностика USB-аудіо та PipeWire

**Language:** [🇺🇦 Українська](README.md) | [🇬🇧 English](README.EN.md)

> **Практичний журнал діагностики та відтворювані способи відновлення звуку.** У цьому README описано два окремі випадки, коли USB DAC FiiO визначається в Linux, але не відтворює звук: періодичні збої BTR3 та відсутність звуку BTR15 у режимі `EQ DevKit`. Також наведено перевірку вбудованого мікрофона Lenovo/Realtek після змін у PipeWire.
>
> **Важливо:** це результати перевірок на конкретному ноутбуці, а не універсальні виправлення. Для BTR3 допоміг буфер `1024`, але довготривала стабільність не доведена. Для BTR15 звук відновився після зміни налаштувань самого ЦАПа без додаткових змін у Linux. Змінюйте параметри по одному, якщо це можливо, та перевіряйте результат.

## Зміст

- [Швидкий вибір рішення](#швидкий-вибір-рішення)
- [Середовище та обладнання](#середовище-та-обладнання)
- [FiiO BTR15: немає звуку в режимі USB DAC](#fiio-btr15-немає-звуку-в-режимі-usb-dac)
- [FiiO BTR3: періодичне зникнення звуку](#fiio-btr3-періодичне-зникнення-звуку)
- [Швидкий спосіб: перевірити буфер 1024](#швидкий-спосіб-перевірити-буфер-1024)
- [Зробити буфер 1024 постійним](#зробити-буфер-1024-постійним)
- [Як скасувати налаштування](#як-скасувати-налаштування)
- [Діагностика, коли звук знову зник](#діагностика-коли-звук-знову-зник)
- [Прямий тест ALSA без PipeWire](#прямий-тест-alsa-без-pipewire)
- [Мікрофон: шуми або зникнення запису](#мікрофон-шуми-або-зникнення-запису)
- [Що не допомогло або не було підтверджено](#що-не-допомогло-або-не-було-підтверджено)
- [Корисні посилання](#корисні-посилання)

## Швидкий вибір рішення

| Пристрій | Симптом | Що перевірити спочатку | Результат у дослідженій системі |
|---|---|---|---|
| FiiO BTR3 | Звук періодично зникає, зокрема під час роботи Discord | Маршрутизацію, стан ALSA, журнали PipeWire, тимчасовий quantum `1024` | Звук відновлювався; довготривала стабільність не доведена |
| FiiO BTR15 | Пристрій визначається як `FIIO BTR15 EQ DevKit`, але звуку немає | Режим `PC`, `UAC 2.0`, вбудований `EQ OFF` | Звук відновився, короткий тест пройшов без помилок |

Для BTR15 **не починайте зі зміни системної буферизації**. Спочатку перевірте налаштування самого пристрою. На момент тестування BTR15 глобальний quantum `1024` уже був налаштований після діагностики BTR3; роботу BTR15 зі стандартним quantum окремо не перевіряли.

## Середовище та обладнання

Це конкретні перевірені конфігурації, а не вимоги до всіх систем.

| Компонент | BTR3 | BTR15 |
|---|---|---|
| ОС | Ubuntu 26.04, GNOME | Kubuntu 26.04.1 LTS, KDE Plasma |
| Аудіосервер | PipeWire 1.6.2 + `pipewire-pulse` | PipeWire 1.6.2 + `pipewire-pulse` |
| Менеджер сесії | WirePlumber | WirePlumber |
| Ноутбук | Lenovo Legion Slim 5 | Lenovo Legion Slim 5 |
| USB DAC | FiiO BTR3 (не BTR3K) | FiiO BTR15 |
| USB ID | `0a12:1243` | `2972:0074` |
| ALSA Card ID | `BTR3` | `DevKit` до виправлення, `BTR15` після |
| Мікрофон ноутбука | Realtek ALC257 | Realtek ALC257 |
| Програми під час діагностики | Discord (Snap), Chrome, ігри/Steam | Google Chrome |

Версія `speaker-test` під час тестування BTR3: 1.2.15.2. Версію самого WirePlumber можна перевірити командою `wireplumber --version`; версія PipeWire у списку клієнтів `wpctl status` не є підтвердженням версії WirePlumber.

## FiiO BTR15: немає звуку в режимі USB DAC

Дата перевірки: **9 грудня 2026 року**.

### Симптоми та початкова діагностика

- Відео в Chrome відтворювалося, але звуку в навушниках не було.
- USB DAC визначався в `lsusb`, ALSA та PipeWire; драйвер `snd_usb_audio` був завантажений.
- BTR15 був виходом за замовчуванням, гучність системи становила 40%, аудіопотік Chrome був активним на обох каналах BTR15.
- PipeWire працював на 48 кГц із quantum `1024`; `api.alsa.headroom` до виправлення становив `512`.
- У користувацькому каталозі конфігурації WirePlumber правил не було. У журналі аудіослужб за перевірені 10 хвилин записів про помилки не було.

Особливістю була назва USB-пристрою:

```text
ID 2972:0074 FiiO Electronics Technology FIIO BTR15 EQ DevKit
```

ALSA показувала `DevKit [FIIO BTR15 EQ DevKit]`, а PipeWire використовував вузол:

```text
alsa_output.usb-GuangZhou_FIIO_Electronics_Co._Ltd_FIIO_BTR15_EQ_DevKit-00.analog-stereo
```

Тобто в цьому випадку система бачила ЦАП і маршрутизувала на нього звук. Сам факт активного аудіопотоку не гарантував, що звук фактично виходить із пристрою.

### Відновлення звуку: налаштування BTR15

1. Від'єднайте USB-кабель від ЦАПа.
2. Переведіть фізичний перемикач у верхнє положення `PC`.
3. Увімкніть BTR15 та відкрийте меню, утримуючи кнопку живлення приблизно 2 секунди.
4. Кнопками гучності перемикайте пункти меню, багатофункціональною кнопкою підтверджуйте вибір.
5. Установіть `EQ` у положення `OFF`.
6. У пункті `U-AUDIO` виберіть `UAC 2.0`.
7. Для безпечного тестування встановіть `GAIN` у положення `L` (Low) та невелику гучність на ЦАПі.
8. Перезапустіть BTR15, підключіть його до комп'ютера та виберіть як аудіовихід у системі.

Докладніше про керування: [офіційна інструкція меню BTR15](https://www.fiio.com/newsinfo/877125.html) та [режими роботи BTR15](https://www.fiio.com/newsinfo/877126.html).

Після цієї послідовності звук відновився. Додаткових правил WirePlumber, змін драйвера, оновлення прошивки або нових конфігів PipeWire не знадобилося.

> Основна підозра — робота USB DAC із ввімкненим EQ. Оскільки одночасно перевірили кілька налаштувань і перепідключили пристрій, окремий вплив EQ не був підтверджений контрольованим A/B-тестом. `GAIN L` є рекомендацією для безпечного тесту, а не доведеним виправленням.

### Результат до та після

| Параметр | До | Після |
|---|---|---|
| USB ID | `2972:0074` | `2972:0074` |
| Назва USB-пристрою | `FIIO BTR15 EQ DevKit` | `FIIO BTR15` |
| ALSA Card ID | `DevKit` | `BTR15` |
| Вихід за замовчуванням | BTR15 | BTR15 |
| Гучність системи | 40% | 40% |
| PipeWire Quantum | `1024` | `1024` |
| Частота PipeWire | 48000 Гц | 48000 Гц |
| Звук | Відсутній | Відновився |

FiiO пояснює на [сторінці BTR15](https://www.fiio.com/btr15), що ввімкнення або вимкнення PEQ у режимах PC/PHONE спричиняє перепідключення USB. У спільноті FiiO також описані схожі випадки [DevKit та відсутності звуку в PC mode](https://forum.fiio.com/phoneNote/showNoteContent.do?id=202312201447233677679) і [проблем із EQ та UAC 2.0 в PHONE mode](https://forum.fiio.com/phoneNote/showNoteContent.do?id=202406090824482354030). Це повідомлення користувачів, а не доказ однакового дефекту для всіх BTR15 або версій прошивки.

### Перевірка після відновлення

```bash
lsusb -d 2972:0074
aplay -l
wpctl status
wpctl get-volume @DEFAULT_AUDIO_SINK@
wpctl inspect @DEFAULT_AUDIO_SINK@
```

Очікувана назва в цьому режимі:

```text
ID 2972:0074 FiiO Electronics Technology FIIO BTR15
card 1: BTR15 [FIIO BTR15], device 0: USB Audio [USB Audio]
```

Номер карти та цифровий ID вузла PipeWire можуть змінюватися. Увімкніть музику або відео та виконайте:

```bash
cat /proc/asound/BTR15/stream0
cat /proc/asound/BTR15/pcm0p/sub0/hw_params
pw-top -b -n 3
```

Якщо карта досі має ID `DevKit`, використовуйте `/proc/asound/DevKit/stream0` для діагностики до виправлення.

Після відновлення отримано такі параметри:

```text
Playback: Status: Running
Format: S32_LE
Channels: 2
Bits: 32
Endpoint: 0x01 (1 OUT) (ASYNC)
```

Фактичні параметри активного ALSA-потоку (`hw_params`):

```text
access: MMAP_INTERLEAVED
format: S32_LE
subformat: STD
channels: 2
rate: 48000 (48000/1)
period_size: 512
buffer_size: 32768
```

| Параметр | Результат |
|---|---|
| USB-з'єднання | High-Speed, асинхронний USB Audio |
| Доступні PCM-формати | `S16_LE`, `S32_LE` |
| Доступні PCM-частоти | 44,1; 48; 88,2; 96; 176,4; 192; 352,8; 384 кГц |
| Native DSD | `DSD_U32_BE` декларується пристроєм; відтворення не тестувалося |
| Активний PCM-формат | `S32_LE`, 48 кГц, 2 канали |
| Потік Chrome у PipeWire | `F32LE`, 48 кГц, 2 канали |
| PipeWire Quantum | 1024 семпли (~21,3 мс на цикл при 48 кГц) |
| `ERR` у `pw-top` | 0 для BTR15 і Chrome за час короткої перевірки |

Параметр `alsa.resolution_bits = "16"` у `wpctl inspect` не означав, що активне відтворення обмежене 16 бітами: `hw_params` та `pw-top` підтвердили формат `S32_LE`. Це формат передачі PCM, а не доказ 32-бітної якості вихідного запису чи ефективної розрядності ЦАПа.

Для повсякденного використання залишено 48 кГц. Примусово встановлювати 384 кГц не потрібно: більша частота сама собою не покращує якість джерела. Підтримка перелічених форматів і частот визначена за USB-дескрипторами ALSA; реально перевірено відтворення PCM на 48 кГц.

**Статус BTR15:** звук відновлено, короткий тест без помилок. Робота з активним EQ, зі стандартним quantum та довготривала стабільність окремо не перевірялися. Версію прошивки під час тесту не зафіксовано.

## FiiO BTR3: періодичне зникнення звуку

### Чому Ubuntu може показувати TaoTronics замість FiiO?

У GNOME та `lsusb` пристрій міг з'являтися як:

```text
CSRA64210 [TaoTronics Headset BH-22 in charging mode]
Bus 005 Device 002: ID 0a12:1243 Cambridge Silicon Radio, Ltd
```

Але ALSA показувала:

```text
USB-Audio - FiiO BTR3
FiiO BTR3 at usb-0000:08:00.3-1, full speed
```

Це не означає, що до ноутбука підключили TaoTronics. USB ID `0a12:1243` присутній і в [ранішому Linux workaround для BTR3](https://github.com/ReimuNotMoe/FiiO-BTR3-USB-Linux-Workaround). Підпис у базі USB-пристроїв може бути неточним. Для ідентифікації дивіться також `cat /proc/asound/cards` та USB-дескриптори.

Вузол PipeWire у дослідженій системі:

```text
alsa_output.usb-0a12_FiiO_BTR3_ABCDEF0123456789-00.analog-stereo
```

### Симптоми

- Звук через USB періодично повністю зникав, хоча BTR3 залишався виходом за замовчуванням.
- Після запуску або перезапуску Discord звук міг зникнути також у браузері та інших програмах.
- Вбудовані динаміки ноутбука продовжували працювати.
- У `wpctl status` аудіопотоки були з'єднані з `FiiO BTR3:playback_FL/FR` і позначені як `[active]`, але звуку не було.
- `pactl list short sinks` інколи показував `RUNNING`, а `/proc/asound/BTR3/stream0` — `Playback: Status: Stop`. Це стани різних рівнів, які потрібно звіряти одночасно під час реального відтворення.

У журналі PipeWire багато разів повторювалося:

```text
spa.alsa: front:1p: (125 suppressed) snd_pcm_avail after recover: Канал обірвано
```

Англійський відповідник: `snd_pcm_avail after recover: Broken pipe`. Це вказує на проблему обробки/відновлення ALSA-потоку (`EPIPE`/XRUN-подібний стан), але не доводить, що її джерело саме FiiO або Discord.

### Що вдалося встановити

| Спостереження / тест | Результат | Що це означає |
|---|---|---|
| `pactl info` | `PulseAudio (on PipeWire 1.6.2)` | Використовується PipeWire, а не окремий PulseAudio daemon |
| `/proc/asound/BTR3/stream0` | `S16_LE`, 2 канали, 44100 і 48000 Гц | Декларовані формати USB DAC |
| Примусові 48 кГц | Звук усе одно зникав | Однієї зміни частоти недостатньо |
| Вбудовані динаміки | Працювали під час збою BTR3 | Загальний аудіотракт не був повністю несправний |
| Прямий ALSA-тест `hw:CARD=BTR3` | Тестовий тон було чути | BTR3 та ALSA могли працювати без PipeWire |
| Закриття Discord і перезапуск PipeWire | Звук повертався | Перевідкриття потоків допомагало; причина не ізольована |
| `clock.force-quantum 1024` | Тимчасово стабілізувало звук | Збільшення буфера є можливим workaround |
| Постійний `1024 / 1024 / 1024` | Застосувався в `pw-metadata` | Конфіг завантажився; тривала стабільність не доведена |
| Подальші тести мікрофона | Запис відновлено, питання шуму залишилися | Причина шуму не встановлена |

## Швидкий спосіб: перевірити буфер 1024

Для BTR3 спочатку протестуйте зміну без редагування файлів. Закрийте Discord та інші аудіопрограми, за потреби відновіть звук перезапуском служб:

```bash
systemctl --user restart pipewire pipewire-pulse wireplumber

# Тимчасово зафіксувати quantum на 1024 семплах
pw-metadata -n settings 0 clock.force-quantum 1024

# Перевірити налаштування
pw-metadata -n settings 0 | grep -E 'clock\.(quantum|min-quantum|max-quantum|force-quantum)'
```

Запустіть Discord, перевірте голосовий канал, YouTube, ігри та відтворення після паузи. У дослідженій системі це допомогло на цьому етапі, але надалі спостерігалися інші аудіопроблеми.

Скасувати тимчасовий тест:

```bash
pw-metadata -n settings 0 clock.force-quantum 0
```

> `1024` семпли при 48 кГц — приблизно 21,3 мс на блок, а не повна наскрізна затримка звуку. Більший буфер може підвищити стабільність за рахунок затримки, зокрема в іграх і моніторингу мікрофона.

## Зробити буфер 1024 постійним

Застосовуйте лише якщо тимчасовий тест допоміг. Налаштування впливає на **весь користувацький PipeWire**, включно з мікрофоном та іншими аудіопристроями, а не лише на BTR3. Для BTR15 необхідність такого налаштування окремо не встановлена.

### 1. Створіть окремий конфіг

Якщо файл уже існує, спочатку перегляньте його та збережіть резервну копію.

```bash
mkdir -p ~/.config/pipewire/pipewire.conf.d

cat > ~/.config/pipewire/pipewire.conf.d/90-audio-buffer.conf <<'EOF_CONF'
context.properties = {
    default.clock.quantum = 1024
    default.clock.min-quantum = 1024
    default.clock.max-quantum = 1024
}
EOF_CONF
```

Не потрібно копіювати повний `/usr/share/pipewire/pipewire.conf` або змінювати `/etc/pulse/daemon.conf`: PipeWire підтримує окремі drop-in конфігурації.

### 2. Перезапустіть аудіослужби

Закрийте Discord та інші програми з активним захопленням/відтворенням — вони можуть втратити старе підключення до аудіосервера.

```bash
systemctl --user restart pipewire pipewire-pulse wireplumber
```

Або перезавантажте систему після збереження відкритої роботи.

### 3. Перевірте, що конфіг застосувався

```bash
cat ~/.config/pipewire/pipewire.conf.d/90-audio-buffer.conf
pw-metadata -n settings 0 | grep -E 'clock\.(quantum|min-quantum|max-quantum|force-quantum)'
```

У дослідженій системі після застосування було:

```text
clock.quantum       1024
clock.min-quantum   1024
clock.max-quantum   1024
clock.force-quantum 0
```

Це нормально: `force-quantum = 0`, коли значення встановлено конфігом, а не тимчасовим override. Якщо бачите `1024 / 32 / 2048 / 0`, це не підтверджує фіксацію quantum: `1024` може бути лише стандартним значенням.

## Як скасувати налаштування

Якщо з'явилися шуми мікрофона, затримки або нестабільність, скасуйте лише власний конфіг. Закрийте аудіопрограми перед перезапуском.

```bash
# Перейменовуємо, а не видаляємо
mv ~/.config/pipewire/pipewire.conf.d/90-audio-buffer.conf \
   ~/.config/pipewire/pipewire.conf.d/90-audio-buffer.conf.disabled

systemctl --user restart pipewire pipewire-pulse wireplumber
```

Щоб повернути налаштування:

```bash
mv ~/.config/pipewire/pipewire.conf.d/90-audio-buffer.conf.disabled \
   ~/.config/pipewire/pipewire.conf.d/90-audio-buffer.conf
systemctl --user restart pipewire pipewire-pulse wireplumber
```

Не запускайте одночасно кілька експериментальних конфігів, які змінюють ті самі `default.clock.*` параметри.

## Діагностика, коли звук знову зник

Перевіряйте стан під час відтворення, коли звуку у FiiO фактично немає.

### Ідентифікація USB DAC та звукових пристроїв

```bash
# FiiO BTR3
lsusb -d 0a12:1243

# FiiO BTR15
lsusb -d 2972:0074

cat /proc/asound/cards
aplay -l
```

Виберіть фактичний ALSA Card ID зі списку (`BTR3`, `BTR15` або `DevKit`):

```bash
CARD=BTR15  # замініть на BTR3 або DevKit за потреби
cat "/proc/asound/$CARD/stream0"
cat "/proc/asound/$CARD/pcm0p/sub0/hw_params"
```

`Status: Stop` або `closed` у `hw_params` можуть бути нормальними, коли потік не відтворюється. Порівнюйте стани під час активного сигналу.

### PipeWire / WirePlumber

```bash
LANG=C pactl info | grep -E 'Server Name|Default Sink|Default Source'
pactl list short sinks
pactl list short sources
pactl list short sink-inputs
wpctl status
wpctl inspect @DEFAULT_AUDIO_SINK@
wpctl get-volume @DEFAULT_AUDIO_SINK@
pw-metadata -n settings
pw-top -b -n 3
```

Цифрові ID вузлів можуть змінюватися після перепідключення FiiO або перезапуску служб. Не копіюйте старі ID. Використовуйте `@DEFAULT_AUDIO_SINK@` та `@DEFAULT_AUDIO_SOURCE@` для поточних пристроїв.

Якщо `pactl` відсутній:

```bash
sudo apt install pulseaudio-utils
```

Це CLI-утиліти PulseAudio; встановлення не вимагає заміни PipeWire.

### Тест звуку через PipeWire

Зменште гучність ЦАПа, переконайтеся, що обрано потрібний вихід, та запустіть тестовий запис:

```bash
pw-play /usr/share/sounds/alsa/Front_Center.wav
```

Якщо файл відсутній, використайте інший локальний WAV-файл. Це тест через PipeWire, а не прямий тест ALSA.

### Журнал помилок

```bash
journalctl --user \
  -u pipewire -u pipewire-pulse -u wireplumber \
  --since '15 minutes ago' --no-pager | tail -n 100

sudo journalctl -k -b --no-pager | \
  grep -Ei 'snd[-_]usb|usb.*audio|fiio|btr3|btr15' | tail -n 50
```

Шукайте `snd_pcm_avail after recover`, `Broken pipe`, `xrun`, `underrun` та USB-помилки. Відсутність записів не гарантує, що фізичний звук є.

### Швидке тимчасове відновлення

Для BTR15 спочатку перевірте `PC`, `UAC 2.0` і `EQ OFF`. Якщо проблема залишається, або BTR3 завис без звуку, закрийте аудіопрограми та виконайте:

```bash
systemctl --user restart pipewire pipewire-pulse wireplumber
```

Після рестарту застосунки можуть втратити підключення; відкрийте їх заново. Перезапуск усуває симптом у деяких випадках, але не доводить причину збою.

## Прямий тест ALSA без PipeWire

Тест допомагає відокремити аудіосервер від ALSA/USB DAC. Для BTR3 він успішно відтворив тон. Для BTR15 цей окремий прямий тест не проводився, бо відновлення звуку та перевірка через PipeWire вже були успішними.

1. Закрийте Discord, браузерні дзвінки, ігри та інші аудіопрограми.
2. Зніміть навушники та зменште фізичну гучність FiiO: тестовий тон може бути гучним.
3. Тимчасово зупиніть PipeWire, виконайте тест та обов'язково запустіть служби знову.

```bash
systemctl --user stop \
  wireplumber.service \
  pipewire-pulse.socket pipewire-pulse.service \
  pipewire.socket pipewire.service

# Перевірена команда для BTR3
speaker-test -D hw:CARD=BTR3,DEV=0 \
  -c 2 -r 48000 -F S16_LE -t sine -l 1

# Для BTR15 замість попередньої команди можна використати:
# speaker-test -D hw:CARD=BTR15,DEV=0 \
#   -c 2 -r 48000 -F S32_LE -t sine -l 1

# Виконайте навіть якщо тест завершився помилкою
systemctl --user start \
  pipewire.socket pipewire-pulse.socket \
  pipewire.service pipewire-pulse.service wireplumber.service
```

Якщо тест повідомляє `Device or resource busy` (`-16`, `EBUSY`), хтось усе ще використовує ALSA-пристрій. Це не означає несправність FiiO. З'ясуйте, який процес утримує пристрій, не завершуйте навмання системні процеси.

Якщо тон чути, це підтверджує, що в цей момент FiiO + ALSA здатні працювати. Періодичні USB/драйверні проблеми при цьому не виключаються.

## Мікрофон: шуми або зникнення запису

Під час діагностики BTR3 використовувався вбудований Realtek ALC257 (під час однієї перевірки — `card2`), а BTR3 був лише виходом навушників. Номери карт можуть змінюватися.

Після експериментів із буфером мікрофон іноді переставав працювати або записував із шумами. Точної причини та підтвердженого виправлення якості мікрофона не встановлено. На Windows якість могла відрізнятися через іншу обробку голосу. Для BTR15 окреме тестування мікрофона не проводилося.

### Вибір джерела та контрольний запис

```bash
wpctl status
pactl list short sources
wpctl get-volume @DEFAULT_AUDIO_SOURCE@

# Якщо джерело правильно вибране, але приглушене
wpctl set-mute @DEFAULT_AUDIO_SOURCE@ 0

# Запис 5–10 секунд; зупинити Ctrl+C
pw-record /tmp/mic-test.wav

# Прослуховування запису
pw-play /tmp/mic-test.wav
```

Якщо FiiO не відтворює, виберіть вбудовані динаміки ноутбука для прослуховування, інакше можна помилково вирішити, що запис порожній.

### Апаратне підсилення Realtek

```bash
cat /proc/asound/cards
grep -H '^Codec:' /proc/asound/card*/codec* 2>/dev/null
alsamixer
```

В `alsamixer`: `F6` → карта з ALC257 → `F5` (усі регулятори) або `F4` (Capture). Шукайте `Internal Mic Boost`, `Mic Boost`, `Capture`.

У конкретній перевірці `Internal Mic Boost` показував 53%, але це не 53 dB і не доказ причини шуму. Якщо є фон або шипіння, зафіксуйте початкове значення, зменште підсилення на один крок і порівняйте два записи за однакових умов. Не змінюйте всі повзунки відразу.

Якщо запис у `pw-record` чистий, а в Discord шумний, перевіряйте обробку голосу Discord (Noise Suppression, AGC, Echo Cancellation) та вибране джерело. Якщо шумний і локальний запис, починайте з ALSA та рівнів мікрофона, а не з перевстановлення Discord.

## Що не допомогло або не було підтверджено

### BTR3

- **Лише 48 кГц:** `pw-metadata -n settings 0 clock.force-rate 48000` застосовувалося, але звук далі зникав. Історичне рішення проблеми BTR3 на 44,1 кГц не пояснює весь цей випадок. Скасування тимчасового override: `pw-metadata -n settings 0 clock.force-rate 0`.
- **Автоматичне призупинення WirePlumber:** обговорювалося `session.suspend-timeout-seconds = 0` для FiiO, але ефективність не підтверджена.
- **`api.alsa.headroom`:** документований спосіб додаткової буферизації конкретного ALSA-вузла; може бути альтернативою глобальному обмеженню, але значення для FiiO не підбирали й не перевірили.
- **Остаточна причина:** Discord неодноразово запускав сценарій збою, але не доведено, що він є єдиним дефектним компонентом. Апаратна несправність BTR3 також не доведена.
- **Жорстке `1024 / 1024 / 1024`:** налаштування застосувалося й допомогло, проте надалі виникали питання роботи мікрофона та повторні збої відтворення. Це workaround, не гарантія.

### BTR15

- Не доведено, що саме EQ є єдиною причиною: одночасно перевірили режим PC, UAC, EQ і перепідключення.
- Не перевірено, чи потрібен BTR15 глобальний quantum `1024`, оскільки він уже діяв до тесту.
- Окремі правила WirePlumber, нові драйвери та оновлення прошивки не застосовувалися.
- Native DSD, відтворення на частотах понад 48 кГц та довготривала стабільність не тестувалися.

Для подальших експериментів із параметрами конкретного FiiO дивіться [документацію ALSA у WirePlumber](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/alsa.html): `monitor.alsa.rules`, `api.alsa.headroom` і `session.suspend-timeout-seconds`. Не копіюйте значення для іншого обладнання без перевірки.

## Корисні посилання

### FiiO BTR3

- [FiiO BTR3 USB Linux Workaround — ReimuNotMoe](https://github.com/ReimuNotMoe/FiiO-BTR3-USB-Linux-Workaround) — історична проблема BTR3 на 44,1 кГц та USB-дескриптори.

### FiiO BTR15

- [FiiO BTR15 — офіційна сторінка](https://www.fiio.com/btr15) — режими, USB DAC та особливості PEQ.
- [BTR15: інструкція меню](https://www.fiio.com/newsinfo/877125.html) — керування, EQ, U-AUDIO.
- [BTR15: три режими роботи](https://www.fiio.com/newsinfo/877126.html) — PC, BT, PHONE.
- [BTR15: використання як USB DAC у PC mode](https://www.fiio.com/newsinfo/877130.html).
- [FiiO Community: DevKit і проблеми EQ в PC mode](https://forum.fiio.com/phoneNote/showNoteContent.do?id=202312201447233677679) — повідомлення користувачів.
- [FiiO Community: BTR15 issues with EQ in USB-DAC (phone mode)](https://forum.fiio.com/phoneNote/showNoteContent.do?id=202406090824482354030) — схожі симптоми в інших ОС; не підтверджений ідентичний дефект.

### Linux / PipeWire

- [PipeWire: pipewire.conf](https://docs.pipewire.org/page_man_pipewire_conf_5.html) — формат конфігів і `pipewire.conf.d`.
- [WirePlumber: ALSA configuration](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/alsa.html) — правила для ALSA-пристроїв та буферизація.
- [PipeWire/Troubleshooting — ArchWiki](https://wiki.archlinux.org/title/PipeWire/Troubleshooting) — діагностика PipeWire/ALSA.
- [Приклад Broken pipe та тесту quantum](https://github.com/pop-os/pop/issues/3225) — схожа помилка, не підтверджений ідентичний дефект.

---

**Підсумок:** однаковий симптом (USB DAC визначається, але мовчить) не обов'язково має однакову причину. Для BTR3 прямий ALSA-тест працював, перезапуск аудіослужб відновлював звук, а quantum `1024` був корисним workaround. Для BTR15 звук відновився після зміни налаштувань самого пристрою (`PC`, `UAC 2.0`, `EQ OFF`), а коротка перевірка підтвердила активне відтворення PCM `S32_LE` на 48 кГц без помилок PipeWire. Додаткові системні зміни для BTR15 не знадобилися. Обидва випадки описані з урахуванням обмежень проведених тестів.
