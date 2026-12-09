# FiiO BTR3 and BTR15 on Linux (Ubuntu/Kubuntu): USB audio and PipeWire troubleshooting

**Language:** [🇺🇦 Українська](README.md) | [🇬🇧 English](README.EN.md)

> **Practical troubleshooting notes and reproducible audio recovery procedures.** This README describes two separate cases in which a FiiO USB DAC is detected by Linux but produces no sound: intermittent audio failures with the BTR3 and no sound from the BTR15 in `EQ DevKit` mode. It also covers testing the built-in Lenovo/Realtek microphone after changing PipeWire settings.
>
> **Important:** These are findings from a specific laptop, not universal fixes. A buffer of `1024` helped with the BTR3, but long-term stability has not been established. For the BTR15, sound was restored by changing settings on the DAC itself, without additional Linux configuration changes. Change one parameter at a time whenever possible and verify the result.

## Table of contents

- [Quick troubleshooting guide](#quick-troubleshooting-guide)
- [Environment and hardware](#environment-and-hardware)
- [FiiO BTR15: no sound in USB DAC mode](#fiio-btr15-no-sound-in-usb-dac-mode)
- [FiiO BTR3: intermittent audio loss](#fiio-btr3-intermittent-audio-loss)
- [Quick test: try a buffer of 1024](#quick-test-try-a-buffer-of-1024)
- [Make the 1024 buffer permanent](#make-the-1024-buffer-permanent)
- [How to revert the settings](#how-to-revert-the-settings)
- [Troubleshooting when audio disappears again](#troubleshooting-when-audio-disappears-again)
- [Direct ALSA test without PipeWire](#direct-alsa-test-without-pipewire)
- [Microphone: noise or loss of recording](#microphone-noise-or-loss-of-recording)
- [What did not help or remains unverified](#what-did-not-help-or-remains-unverified)
- [Useful links](#useful-links)

## Quick troubleshooting guide

| Device | Symptom | What to check first | Result on the tested system |
|---|---|---|---|
| FiiO BTR3 | Audio intermittently disappears, particularly while using Discord | Audio routing, ALSA status, PipeWire logs, temporary quantum of `1024` | Audio was restored; long-term stability has not been established |
| FiiO BTR15 | Device is detected as `FIIO BTR15 EQ DevKit`, but produces no sound | `PC` mode, `UAC 2.0`, built-in `EQ OFF` | Audio was restored; a short test completed without errors |

For the BTR15, **do not start by changing system-wide buffering**. Check the device settings first. At the time of the BTR15 test, a global quantum of `1024` was already configured following the BTR3 troubleshooting. The BTR15 was not tested separately with the default quantum.

## Environment and hardware

These are the specific configurations tested, not requirements for every system.

| Component | BTR3 | BTR15 |
|---|---|---|
| OS | Ubuntu 26.04, GNOME | Kubuntu 26.04.1 LTS, KDE Plasma |
| Audio server | PipeWire 1.6.2 + `pipewire-pulse` | PipeWire 1.6.2 + `pipewire-pulse` |
| Session manager | WirePlumber | WirePlumber |
| Laptop | Lenovo Legion Slim 5 | Lenovo Legion Slim 5 |
| USB DAC | FiiO BTR3 (not BTR3K) | FiiO BTR15 |
| USB ID | `0a12:1243` | `2972:0074` |
| ALSA Card ID | `BTR3` | `DevKit` before the fix, `BTR15` afterward |
| Laptop microphone | Realtek ALC257 | Realtek ALC257 |
| Applications used during troubleshooting | Discord (Snap), Chrome, games/Steam | Google Chrome |

The `speaker-test` version during BTR3 testing was 1.2.15.2. To check the actual WirePlumber version, run `wireplumber --version`; the PipeWire version displayed in the `wpctl status` client list does not establish the WirePlumber version.

## FiiO BTR15: no sound in USB DAC mode

Test date: **December 9, 2026**.

### Symptoms and initial diagnosis

- Video played normally in Chrome, but there was no sound in the headphones.
- The USB DAC was detected by `lsusb`, ALSA and PipeWire; the `snd_usb_audio` driver was loaded.
- The BTR15 was the default audio output, system volume was 40%, and the Chrome audio stream was active on both BTR15 channels.
- PipeWire was running at 48 kHz with a quantum of `1024`; `api.alsa.headroom` was `512` before the fix.
- There were no rules in the user WirePlumber configuration directory. The audio service logs contained no error entries during the 10-minute interval checked.

One notable detail was the USB device name:

```text
ID 2972:0074 FiiO Electronics Technology FIIO BTR15 EQ DevKit
```

ALSA reported `DevKit [FIIO BTR15 EQ DevKit]`, and PipeWire used the following node:

```text
alsa_output.usb-GuangZhou_FIIO_Electronics_Co._Ltd_FIIO_BTR15_EQ_DevKit-00.analog-stereo
```

In this case, the system detected the DAC and routed audio to it. An active audio stream alone did not guarantee that the device was actually producing sound.

### Restoring audio: BTR15 settings

1. Disconnect the USB cable from the DAC.
2. Move the physical mode switch to the upper `PC` position.
3. Turn on the BTR15 and open the menu by holding the power button for approximately 2 seconds.
4. Use the volume buttons to navigate the menu and the multifunction button to confirm selections.
5. Set `EQ` to `OFF`.
6. Under `U-AUDIO`, select `UAC 2.0`.
7. For safe testing, set `GAIN` to `L` (Low) and use a low volume level on the DAC.
8. Restart the BTR15, connect it to the computer and select it as the system audio output.

For more information on the controls, see the [official BTR15 menu instructions](https://www.fiio.com/newsinfo/877125.html) and [BTR15 operating modes](https://www.fiio.com/newsinfo/877126.html).

Audio was restored after this procedure. No additional WirePlumber rules, driver changes, firmware updates or new PipeWire configuration files were needed.

> The main suspect is USB DAC operation with EQ enabled. Since several settings were checked and the device was reconnected at the same time, the effect of EQ alone was not confirmed through a controlled A/B test. `GAIN L` is a recommendation for safe testing, not a proven fix.

### Before and after

| Parameter | Before | After |
|---|---|---|
| USB ID | `2972:0074` | `2972:0074` |
| USB device name | `FIIO BTR15 EQ DevKit` | `FIIO BTR15` |
| ALSA Card ID | `DevKit` | `BTR15` |
| Default output | BTR15 | BTR15 |
| System volume | 40% | 40% |
| PipeWire quantum | `1024` | `1024` |
| PipeWire sample rate | 48000 Hz | 48000 Hz |
| Audio | No sound | Restored |

FiiO explains on the [BTR15 product page](https://www.fiio.com/btr15) that enabling or disabling PEQ in PC/PHONE modes causes a USB reconnection. The FiiO community also contains reports of [DevKit and no sound in PC mode](https://forum.fiio.com/phoneNote/showNoteContent.do?id=202312201447233677679) and [EQ and UAC 2.0 issues in PHONE mode](https://forum.fiio.com/phoneNote/showNoteContent.do?id=202406090824482354030). These are user reports, not proof of an identical defect affecting every BTR15 or firmware version.

### Verification after restoring audio

```bash
lsusb -d 2972:0074
aplay -l
wpctl status
wpctl get-volume @DEFAULT_AUDIO_SINK@
wpctl inspect @DEFAULT_AUDIO_SINK@
```

The expected device name in this mode:

```text
ID 2972:0074 FiiO Electronics Technology FIIO BTR15
card 1: BTR15 [FIIO BTR15], device 0: USB Audio [USB Audio]
```

The card number and numeric PipeWire node ID may change. Start playing music or a video and run:

```bash
cat /proc/asound/BTR15/stream0
cat /proc/asound/BTR15/pcm0p/sub0/hw_params
pw-top -b -n 3
```

If the card still has the ID `DevKit`, use `/proc/asound/DevKit/stream0` for troubleshooting before applying the fix.

The following parameters were observed after audio was restored:

```text
Playback: Status: Running
Format: S32_LE
Channels: 2
Bits: 32
Endpoint: 0x01 (1 OUT) (ASYNC)
```

Actual parameters of the active ALSA stream (`hw_params`):

```text
access: MMAP_INTERLEAVED
format: S32_LE
subformat: STD
channels: 2
rate: 48000 (48000/1)
period_size: 512
buffer_size: 32768
```

| Parameter | Result |
|---|---|
| USB connection | High-Speed, asynchronous USB Audio |
| Available PCM formats | `S16_LE`, `S32_LE` |
| Available PCM sample rates | 44.1, 48, 88.2, 96, 176.4, 192, 352.8, 384 kHz |
| Native DSD | `DSD_U32_BE` advertised by the device; playback was not tested |
| Active PCM format | `S32_LE`, 48 kHz, 2 channels |
| Chrome stream in PipeWire | `F32LE`, 48 kHz, 2 channels |
| PipeWire quantum | 1024 samples (~21.3 ms per cycle at 48 kHz) |
| `ERR` in `pw-top` | 0 for the BTR15 and Chrome during the short test |

The `alsa.resolution_bits = "16"` property in `wpctl inspect` did not mean that active playback was limited to 16 bits: `hw_params` and `pw-top` confirmed the `S32_LE` format. This is the PCM transport format, not proof of 32-bit source quality or the effective resolution of the DAC.

For everyday use, the sample rate was left at 48 kHz. There is no need to force 384 kHz: a higher sample rate does not inherently improve source quality. Support for the listed formats and sample rates was determined from the USB audio descriptors reported by ALSA; actual PCM playback was verified at 48 kHz.

**BTR15 status:** Audio restored, short test completed without errors. Operation with EQ enabled, operation with the default quantum and long-term stability were not tested separately. The firmware version was not recorded during the test.

## FiiO BTR3: intermittent audio loss

### Why might Ubuntu show TaoTronics instead of FiiO?

In GNOME and `lsusb`, the device could appear as:

```text
CSRA64210 [TaoTronics Headset BH-22 in charging mode]
Bus 005 Device 002: ID 0a12:1243 Cambridge Silicon Radio, Ltd
```

However, ALSA reported:

```text
USB-Audio - FiiO BTR3
FiiO BTR3 at usb-0000:08:00.3-1, full speed
```

This does not mean that a TaoTronics device was connected to the laptop. USB ID `0a12:1243` also appears in an [earlier Linux workaround for the BTR3](https://github.com/ReimuNotMoe/FiiO-BTR3-USB-Linux-Workaround). The human-readable label in the USB device database may be inaccurate. Also check `cat /proc/asound/cards` and USB descriptors to identify the device.

The PipeWire node on the tested system:

```text
alsa_output.usb-0a12_FiiO_BTR3_ABCDEF0123456789-00.analog-stereo
```

### Symptoms

- USB audio intermittently disappeared completely, although the BTR3 remained the default output.
- After starting or restarting Discord, audio could also disappear in the browser and other applications.
- The laptop's built-in speakers continued to work.
- In `wpctl status`, audio streams were connected to `FiiO BTR3:playback_FL/FR` and marked as `[active]`, but there was no sound.
- `pactl list short sinks` sometimes showed `RUNNING`, while `/proc/asound/BTR3/stream0` reported `Playback: Status: Stop`. These are states from different layers and must be compared at the same time during actual playback.

The PipeWire logs repeatedly contained the following message (in Ukrainian):

```text
spa.alsa: front:1p: (125 suppressed) snd_pcm_avail after recover: Канал обірвано
```

English equivalent: `snd_pcm_avail after recover: Broken pipe`. This indicates a problem with processing or recovering the ALSA stream (`EPIPE`/XRUN-like condition), but does not establish whether FiiO or Discord is the source of the problem.

### Findings

| Observation / test | Result | What it means |
|---|---|---|
| `pactl info` | `PulseAudio (on PipeWire 1.6.2)` | PipeWire is in use, not a separate PulseAudio daemon |
| `/proc/asound/BTR3/stream0` | `S16_LE`, 2 channels, 44100 and 48000 Hz | Formats advertised by the USB DAC |
| Forced 48 kHz | Audio still disappeared | Changing the sample rate alone was insufficient |
| Built-in speakers | Worked during BTR3 failures | The laptop's entire audio path was not malfunctioning |
| Direct ALSA test `hw:CARD=BTR3` | Test tone was audible | BTR3 and ALSA could work without PipeWire |
| Closing Discord and restarting PipeWire | Audio returned | Reopening streams helped; the cause was not isolated |
| `clock.force-quantum 1024` | Temporarily stabilized audio | Increasing the buffer is a possible workaround |
| Permanent `1024 / 1024 / 1024` | Applied in `pw-metadata` | Configuration loaded; long-term stability has not been established |
| Subsequent microphone tests | Recording restored, noise concerns remained | The cause of the noise was not established |

## Quick test: try a buffer of 1024

For the BTR3, first test the change without editing any files. Close Discord and other audio applications, and restore audio by restarting the services if needed:

```bash
systemctl --user restart pipewire pipewire-pulse wireplumber

# Temporarily force the quantum to 1024 samples
pw-metadata -n settings 0 clock.force-quantum 1024

# Check the settings
pw-metadata -n settings 0 | grep -E 'clock\.(quantum|min-quantum|max-quantum|force-quantum)'
```

Start Discord and test a voice channel, YouTube, games and playback after pausing. This helped at this stage on the tested system, but other audio issues were observed later.

To undo the temporary test:

```bash
pw-metadata -n settings 0 clock.force-quantum 0
```

> `1024` samples at 48 kHz correspond to approximately 21.3 ms per block, not total end-to-end audio latency. A larger buffer may improve stability at the cost of increased latency, particularly in games and microphone monitoring.

## Make the 1024 buffer permanent

Only apply this if the temporary test helped. This setting affects the **entire user-level PipeWire instance**, including the microphone and other audio devices, not just the BTR3. Whether the BTR15 needs this setting has not been established separately.

### 1. Create a separate configuration file

If the file already exists, inspect it and make a backup first.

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

There is no need to copy the entire `/usr/share/pipewire/pipewire.conf` or modify `/etc/pulse/daemon.conf`: PipeWire supports separate drop-in configuration files.

### 2. Restart the audio services

Close Discord and other applications actively recording or playing audio, as they may lose their existing connection to the audio server.

```bash
systemctl --user restart pipewire pipewire-pulse wireplumber
```

Alternatively, reboot the system after saving your work.

### 3. Verify that the configuration was applied

```bash
cat ~/.config/pipewire/pipewire.conf.d/90-audio-buffer.conf
pw-metadata -n settings 0 | grep -E 'clock\.(quantum|min-quantum|max-quantum|force-quantum)'
```

The following values were observed on the tested system after applying the configuration:

```text
clock.quantum       1024
clock.min-quantum   1024
clock.max-quantum   1024
clock.force-quantum 0
```

This is normal: `force-quantum = 0` when the values are set through a configuration file rather than a temporary override. If you see `1024 / 32 / 2048 / 0`, this does not confirm that the quantum is fixed: `1024` may simply be the default value.

## How to revert the settings

If microphone noise, latency or instability occurs, revert only your custom configuration. Close audio applications before restarting the services.

```bash
# Rename the file instead of deleting it
mv ~/.config/pipewire/pipewire.conf.d/90-audio-buffer.conf \
   ~/.config/pipewire/pipewire.conf.d/90-audio-buffer.conf.disabled

systemctl --user restart pipewire pipewire-pulse wireplumber
```

To restore the settings:

```bash
mv ~/.config/pipewire/pipewire.conf.d/90-audio-buffer.conf.disabled \
   ~/.config/pipewire/pipewire.conf.d/90-audio-buffer.conf
systemctl --user restart pipewire pipewire-pulse wireplumber
```

Do not use several experimental configuration files that change the same `default.clock.*` parameters at the same time.

## Troubleshooting when audio disappears again

Check the system during playback, while the FiiO is actually producing no sound.

### Identify the USB DAC and audio devices

```bash
# FiiO BTR3
lsusb -d 0a12:1243

# FiiO BTR15
lsusb -d 2972:0074

cat /proc/asound/cards
aplay -l
```

Select the actual ALSA Card ID from the list (`BTR3`, `BTR15` or `DevKit`):

```bash
CARD=BTR15  # Replace with BTR3 or DevKit if needed
cat "/proc/asound/$CARD/stream0"
cat "/proc/asound/$CARD/pcm0p/sub0/hw_params"
```

`Status: Stop` or `closed` in `hw_params` may be normal when no stream is playing. Compare these states during active playback.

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

Numeric node IDs may change after reconnecting the FiiO or restarting the services. Do not copy old IDs. Use `@DEFAULT_AUDIO_SINK@` and `@DEFAULT_AUDIO_SOURCE@` to refer to the current default devices.

If `pactl` is unavailable:

```bash
sudo apt install pulseaudio-utils
```

These are PulseAudio CLI utilities; installing them does not require replacing PipeWire.

### Audio test through PipeWire

Reduce the DAC volume, make sure the correct output is selected, and play a test recording:

```bash
pw-play /usr/share/sounds/alsa/Front_Center.wav
```

If the file is missing, use another local WAV file. This tests playback through PipeWire, not directly through ALSA.

### Error logs

```bash
journalctl --user \
  -u pipewire -u pipewire-pulse -u wireplumber \
  --since '15 minutes ago' --no-pager | tail -n 100

sudo journalctl -k -b --no-pager | \
  grep -Ei 'snd[-_]usb|usb.*audio|fiio|btr3|btr15' | tail -n 50
```

Look for `snd_pcm_avail after recover`, `Broken pipe`, `xrun`, `underrun` and USB errors. The absence of log entries does not guarantee audible output.

### Quick temporary recovery

For the BTR15, first check `PC`, `UAC 2.0` and `EQ OFF`. If the problem persists, or if the BTR3 is stuck without sound, close audio applications and run:

```bash
systemctl --user restart pipewire pipewire-pulse wireplumber
```

Applications may lose their connection after the restart; reopen them. Restarting resolves the symptom in some cases but does not establish the cause of the failure.

## Direct ALSA test without PipeWire

This test helps isolate the audio server from ALSA and the USB DAC. A test tone was successfully played through the BTR3. This separate direct test was not performed for the BTR15, because restoring audio and verification through PipeWire were already successful.

1. Close Discord, browser calls, games and other audio applications.
2. Take off your headphones and reduce the physical volume on the FiiO: the test tone may be loud.
3. Temporarily stop PipeWire, run the test and make sure to start the services again afterward.

```bash
systemctl --user stop \
  wireplumber.service \
  pipewire-pulse.socket pipewire-pulse.service \
  pipewire.socket pipewire.service

# Tested command for the BTR3
speaker-test -D hw:CARD=BTR3,DEV=0 \
  -c 2 -r 48000 -F S16_LE -t sine -l 1

# For the BTR15, the following command can be used instead:
# speaker-test -D hw:CARD=BTR15,DEV=0 \
#   -c 2 -r 48000 -F S32_LE -t sine -l 1

# Run this even if the test fails
systemctl --user start \
  pipewire.socket pipewire-pulse.socket \
  pipewire.service pipewire-pulse.service wireplumber.service
```

If the test reports `Device or resource busy` (`-16`, `EBUSY`), something is still using the ALSA device. This does not mean that the FiiO is faulty. Identify the process holding the device; do not terminate system processes at random.

If the tone is audible, this confirms that the FiiO and ALSA can work at that moment. Intermittent USB or driver issues are still possible.

## Microphone: noise or loss of recording

During BTR3 troubleshooting, the built-in Realtek ALC257 microphone was used (identified as `card2` during one check), while the BTR3 was used only as a headphone output. Card numbers may change.

After experimenting with the buffer, the microphone sometimes stopped working or recorded noisy audio. The exact cause and a confirmed fix for microphone quality were not established. Quality on Windows may have differed due to different voice processing. No separate microphone test was performed for the BTR15.

### Select the input and make a test recording

```bash
wpctl status
pactl list short sources
wpctl get-volume @DEFAULT_AUDIO_SOURCE@

# If the correct input is selected but muted
wpctl set-mute @DEFAULT_AUDIO_SOURCE@ 0

# Record for 5–10 seconds; stop with Ctrl+C
pw-record /tmp/mic-test.wav

# Play the recording
pw-play /tmp/mic-test.wav
```

If the FiiO is not producing sound, select the laptop's built-in speakers for playback. Otherwise, you may incorrectly conclude that the recording is empty.

### Realtek hardware gain

```bash
cat /proc/asound/cards
grep -H '^Codec:' /proc/asound/card*/codec* 2>/dev/null
alsamixer
```

In `alsamixer`: press `F6` → select the card with ALC257 → press `F5` (all controls) or `F4` (Capture). Look for `Internal Mic Boost`, `Mic Boost` and `Capture`.

During one check, `Internal Mic Boost` showed 53%, but this is not 53 dB and does not establish the cause of the noise. If there is background noise or hiss, note the original value, reduce the gain by one step and compare two recordings under the same conditions. Do not change all the sliders at once.

If a recording made with `pw-record` is clean but Discord audio is noisy, check Discord's voice processing (Noise Suppression, AGC, Echo Cancellation) and the selected input. If the local recording is also noisy, start with ALSA and microphone levels rather than reinstalling Discord.

## What did not help or remains unverified

### BTR3

- **48 kHz alone:** `pw-metadata -n settings 0 clock.force-rate 48000` was applied, but audio still disappeared. The historical workaround for the BTR3's 44.1 kHz issue does not explain this entire case. To undo the temporary override: `pw-metadata -n settings 0 clock.force-rate 0`.
- **WirePlumber automatic suspension:** `session.suspend-timeout-seconds = 0` for the FiiO was discussed, but its effectiveness was not confirmed.
- **`api.alsa.headroom`:** A documented way to add buffering to a specific ALSA node; it may be an alternative to global constraints, but suitable values for the FiiO were not determined or tested.
- **Root cause:** Discord repeatedly triggered the failure scenario, but it was not established as the only faulty component. A BTR3 hardware fault was not established either.
- **Fixed `1024 / 1024 / 1024`:** The setting was applied and helped, but microphone issues and recurring playback failures were observed later. This is a workaround, not a guarantee.

### BTR15

- EQ was not established as the sole cause: PC mode, UAC, EQ and reconnection were checked together.
- Whether the BTR15 needs a global quantum of `1024` was not tested, as it was already in effect before testing.
- No separate WirePlumber rules, new drivers or firmware updates were applied.
- Native DSD, playback at sample rates above 48 kHz and long-term stability were not tested.

For further experiments with device-specific FiiO settings, see the [WirePlumber ALSA documentation](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/alsa.html): `monitor.alsa.rules`, `api.alsa.headroom` and `session.suspend-timeout-seconds`. Do not copy values intended for other hardware without testing them.

## Useful links

### FiiO BTR3

- [FiiO BTR3 USB Linux Workaround — ReimuNotMoe](https://github.com/ReimuNotMoe/FiiO-BTR3-USB-Linux-Workaround) — historical BTR3 issue at 44.1 kHz and USB descriptors.

### FiiO BTR15

- [FiiO BTR15 — official product page](https://www.fiio.com/btr15) — modes, USB DAC operation and PEQ behavior.
- [BTR15: menu instructions](https://www.fiio.com/newsinfo/877125.html) — controls, EQ, U-AUDIO.
- [BTR15: three operating modes](https://www.fiio.com/newsinfo/877126.html) — PC, BT, PHONE.
- [BTR15: using the device as a USB DAC in PC mode](https://www.fiio.com/newsinfo/877130.html).
- [FiiO Community: DevKit and EQ issues in PC mode](https://forum.fiio.com/phoneNote/showNoteContent.do?id=202312201447233677679) — user reports.
- [FiiO Community: BTR15 issues with EQ in USB-DAC (phone mode)](https://forum.fiio.com/phoneNote/showNoteContent.do?id=202406090824482354030) — similar symptoms on other operating systems; not a confirmed identical defect.

### Linux / PipeWire

- [PipeWire: pipewire.conf](https://docs.pipewire.org/page_man_pipewire_conf_5.html) — configuration format and `pipewire.conf.d`.
- [WirePlumber: ALSA configuration](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/alsa.html) — ALSA device rules and buffering.
- [PipeWire/Troubleshooting — ArchWiki](https://wiki.archlinux.org/title/PipeWire/Troubleshooting) — PipeWire/ALSA troubleshooting.
- [Example of Broken pipe errors and quantum testing](https://github.com/pop-os/pop/issues/3225) — similar error, not a confirmed identical defect.

---

**Summary:** The same symptom (a USB DAC being detected but producing no sound) does not necessarily have the same cause. For the BTR3, direct ALSA playback worked, restarting audio services restored sound, and a quantum of `1024` was a useful workaround. For the BTR15, sound was restored after changing the device settings (`PC`, `UAC 2.0`, `EQ OFF`), and a short test confirmed active `S32_LE` PCM playback at 48 kHz without PipeWire errors. No additional system changes were needed for the BTR15. Both cases are documented with the limitations of the tests performed.
