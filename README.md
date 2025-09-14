# bose-wave-ir-remote-codes
arduino IRremote codes for bose wave music system

Use [IRremote](https://github.com/Arduino-IRremote/Arduino-IRremote)

## Wave Music System III
```c++
enum SystemIII {
    power = 0x4C,
    sleep = 0x54,

    mute = 0x1,
    radio = 0x6,
    cd = 0x53,
    aux = 0xF,

    volumeUp = 0x3,
    volumeDown = 0x2,

    preset1 = 0x7,
    preset2,
    preset3,
    preset4,
    preset5,
    preset6 = 0xC,

    // seek/track
    seek = 0x18,
    track = 0x19,

    playPause = 0x1B,
    stopEject = 0x1A,

    // tune/mp3
    tune = 0x57,
    mp3 = 0x58,

    timeSubtract = 0x9E,
    timeAdd = 0x24,

    playmode = 0x21,
    alarms1 = 0x22,
    alarms2 = 0x62,
    alarmSetup = 0xA2
};

IrSender.sendBoseWave(power);

```

## Acoustic Wave Music System II

```
wave music II

pwr 0x0
mute 0x80

fm 0x60
am 0x10
cd 0x53
aux 0xE0

volup 0x40
voldn 0xC0

preset 1 0xB0
2 0x70
3 0xF0
4 0x8
5 0x88
6 0xC

seek 0xA0
track 0x20
play/pause 0x56
stop 0x50

tune 0x30
mp3 0xD0
playmode 0x9E
```
