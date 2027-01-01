# ESP32 MP3 Player
This is an open source, MP3 player built using an ESP32 and includes a custom 3D-printed semi-case and physical music control buttons.
With version 1, the style of the enclosure is more open with visible electronics so I would NOT recommend moving it around a lot. I do plan on a more compact design and true portable safe case in version 2 by February or possibly January

## FEATURES 
- MP3 using a DFPlayer Mini
- 0.96" OLED Display to show music info
- Potentiometer for volume controls
- Physical push-buttons for music controls
- Rechargeable 1S LiPo 
- USB-C charging
- 3D printed case

## HARDWARE
| Component | Model |
|---|---|
| Microcontroller | ESP32 DevKit V1 |
| Audio Module | DFPlayer Mini |
| Display | 0.96" SSD1306 OLED |
| Battery | 1S 3.7V Li-Po |
| Charging Module | TP4056 with Protection Circuit |
| Boost Converter | AA306-C |
| Storage | 8GB microSD Card |

### ‼ For the full detailed hardware list read > hardware/components.md ‼ 

## STRUCTURE

```
esp32-mp3-player/
│
├── docs/ # Assembly instructions & notes
├── hardware/ # Circuit Diagrams & Wiring & Component List
├── src/ # Source Code
├── cad/ # 3D models and files for the case
├── media/ # Product photos
│
├── platformio.ini
├── .gitignore
└── README.md
```

## CURRENT STATUS
In Development - Possible Release V1: 5/1/27

## CREDITS
> Created by Aarav Mohanty

## LICENSES
> Information to be added before first public release


