# Audio Event Recognition Manual

**English** | [한국어](aer-README-ko.md)

The audio event recognition feature takes input from a USB microphone and recognizes sounds such as sirens, alarms and breaking glass with YAMNet. When a sound of interest is recognized, it is shown on the LCD and an MQTT notification is sent to user devices on the network.

You need a USB microphone (UAC) connected to the board, and user devices must be able to reach the board over Ethernet. The first build needs internet access on the host.

In the commands below, `user@host:<SDK>$` means the SDK directory on the host PC (the path chosen in step 1 of the [main manual](README.md)), and `mango@mango:~$` means the board. Type only the part after `$`.

## 1. Build

After running `./build.sh all`, run the following command before flashing the SD card to add this feature to the image. Flash the resulting image to the SD card to use the feature on the board.

```
user@host:<SDK>$ ./build.sh aer
```

To remove the feature from the image, run:

```
user@host:<SDK>$ ./build.sh aer-remove
```

## 2. Set the microphone

Connect the USB microphone to the board, then run the following command on the board to find the microphone's name.

```
mango@mango:~$ arecord -l
```

Find the line for the USB microphone in the output. The name in square brackets is the microphone's name.

```
card 1: <id> [<microphone name>], device 0: USB Audio [USB Audio]
```

Write that name to `mic_name` in the `[audio_input]` section of `/opt/audio-event/config.ini`. The file is owned by root, so edit it with `sudo`.

```
[audio_input]
mic_name = <microphone name>
```

## 3. Start and stop

The feature is disabled when the board first boots. Use the following commands on the board to run it.

| Command | Effect |
|---|---|
| `sudo aer enable` | Start now and at every boot. |
| `sudo aer disable` | Stop now and do not start at boot. |
| `sudo aer start` / `sudo aer stop` | Start or stop now only. This is not kept at the next boot. |
| `sudo aer restart` | Restart. |
| `aer status` | Show the state of every service that makes up AER. |
| `aer log` | Show the logs (`aer log -b` for this boot). |

Once started, the screen shows the sounds heard right now, the input level and the most recent events. When a watched sound is detected, a red alert screen appears. Touch the screen to return to the normal screen; otherwise it returns after `alert_dismiss_sec`.

## 4. Notifications

The board runs an MQTT broker that sends the notifications. To receive them, use an MQTT 3.1.1 client on a user device on the same network. Have the client subscribe to the "audio-event" topic on port 1883 of the board.

When a sound of interest is recognized and an event occurs, the user device receives a message from the broker, in the JSON format below.

```json
{"device":"CRZ AM62x (Linux)","event_id":17,"class":"Siren","score":0.873,"threshold":0.4,"time":1795064602}
```

`time` is in seconds since 1970-01-01 UTC.

## 5. Optional: Configure

`/opt/audio-event/config.ini` holds the settings for audio event recognition. Edit it, then run `sudo aer restart` to apply the changes.

| Setting | Meaning |
|---|---|
| `[board] name` | board name shown on the screen and sent in notifications |
| `[audio_input] mic_name` | microphone name, as shown by `arecord -l` |
| `[detector] cooldown_sec` | cooldown, in seconds, that keeps the same kind of sound from sending notifications repeatedly |
| `[watched_classes] <class index> = <threshold>, <name>` | sound class to watch, its threshold and a name of your choice |
| `[display] alert_dismiss_sec` | seconds the alert screen stays up |
| `[mqtt] broker_port`, `topic` | port and topic that user devices connect to for notifications |

Class indices are listed in `/opt/audio-event/yamnet_class_map.csv`. There are 521 classes, so class indices run from 0 to 520. Thresholds are between 0.0 and 1.0. A lower threshold makes recognition more sensitive.

## 6. Optional: Optimize

```
mango@mango:~$ sudo aer optimize
mango@mango:~$ sudo aer default
```

`aer optimize` makes recognition faster and steadier.

- Runs the quantized YAMNet model with XNNPACK.
- Locks inference memory in DRAM.
- Uses real-time scheduling for inference.
- Puts all AER services on CPUs 1-3, and other processes and the interrupts on CPU 0.

`aer default` undoes these optimizations. Both take effect immediately and are kept across reboots. `aer status` shows whether the optimization is currently applied.

Possible issues with the optimization:
- The quantized model may be somewhat less accurate than the original model.
- In optimize mode, other programs on the board use only CPU 0, so they may run slower.

The time YAMNet inference takes for each frame is logged, in microseconds, to `/var/log/audio-event/inference_latency.log`.
