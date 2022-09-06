The 49-key Casiotone MT-240 has a 9 x 6 matrix interface. I numbered these wires, "1 through 15," as viewed left-to-right from the back of the keybed pcb (1-9 are orange in photos below; 10-15 white).

![1-9 (orange), 10-15 (white)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhk_6ZRA2x1x4O1uzkkVS0KpGYRJPbSziCyQlcOdOgJrmCKUvbnsQDBquZGASOKvJiVt6ZtcfnpooVKU4fZy4lGrzo3aGVvyDrnJ3bLd3L1ilGwxAvK2ibftmKegtr1TM6hurqqo5FI55ZNCMwjzey9MW4wwERahvzp0ysproZzpx3PvnUnoMqvvWYo1g/s3890/IMG_20220906_002656722~2.jpg)

![Closer view of MT-240 keyboard wires](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgpGP-feNJjB0aoQDZLVEIGzuWRfYHpZRS-DZGVqGCxYIdo1QwJV9NpFIhyqnxnvdimlf9PqSLY8eZhCrXoo0i43pKelDKPorNwCaM6u5fQpo0S9WBr4UAOUhRfx6PnH-FXS5v8RMFszrf1f3QJEsgzHebED5NwQtGbE8xzOhOFcF6LbPKn4EO6kW1AWw/s4000/IMG_20220906_002725305~2.jpg)

The table below represents my decision to call the lowest key on the keyboard, "C3," or, MIDI note 48.

| | **10** | **11** | **12** | **13** | **14** | **15** |
| --- |--- |--- |--- |--- |--- |--- |
| **1** | 53 (NOTE_F3) | 52 (NOTE_E3) | 51 (NOTE_DS3) | 50 (NOTE_D3) | 49 (NOTE_CS3) | 48 (NOTE_C3) |
| **2** | 59 (NOTE_B3) | 58 (NOTE_AS3) | 57 (NOTE_A3) | 56 (NOTE_GS3) | 55 (NOTE_G3) | 54 (NOTE_FS3) |
| **3** | 71 (NOTE_B4) | 70 (NOTE_AS4) | 69 (NOTE_A4) | 68 (NOTE_GS4) | 67 (NOTE_G4) | 66 (NOTE_FS4) |
| **4** | - | - | - | - | - | 96 (NOTE_C7) |
| **5** | 95 (NOTE_B6) | 94 (NOTE_AS6) | 93 (NOTE_A6) | 92 (NOTE_GS6) | 91 (NOTE_G6) | 90 (NOTE_FS6) |
| **6** | 89 (NOTE_F6) | 88 (NOTE_E6) | 87 (NOTE_DS6) | 86 (NOTE_D6) | 85 (NOTE_CS6) | 84 (NOTE_C6) |
| **7** | 83 (NOTE_B5) | 82 (NOTE_AS5) | 81 (NOTE_A5) | 80 (NOTE_GS5) | 79 (NOTE_G5) | 78 (NOTE_FS5) |
| **8** | 77 (NOTE_F5) | 76 (NOTE_E5) | 75 (NOTE_DS5) | 74 (NOTE_D5) | 73 (NOTE_CS5) | 72 (NOTE_C5) |
| **9** | 65 (NOTE_F4) | 64 (NOTE_E4) | 63 (NOTE_DS4) | 62 (NOTE_D4) | 61 (NOTE_CS4) | 60 (NOTE_C4) |

[My code](https://github.com/bertjerred/CasioTuno/blob/80f977f6dc88d2fbd325e0bdaa217945dcabbcf0/CasioTuno/CasioTuno.ino) is a modification of an example bundled with [this Arduino library](https://github.com/Chris--A/Keypad).