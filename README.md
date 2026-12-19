# The Displays

## What is this project?

The Displays is a compact, multidisplay built around a perfboard to control two different screens using a Raspberry Pi Pico. 

## What does it do?

This project's main purpose is to showcase small pictures. 
- 0.96" OLED Display: Used for black and white pixel art, designs, text, and names.
- 1.8" TFT LCD Display: Used for full color pictures, small animations, or videos.

## Why does this project exist?

- Versatility: Ive never used the Raspberry Pi before and i want get accustemt to many microcontroller maybe even a logo or sps some day.
- Perfboard Experience: Almost never use a perfboard a prototype i want to use a perfboard for this project and later maybe ill buy a PCB later hence i have already a finished design in KICAD.


## Features

- Multidisplay Operation: Running an I2C OLED and an SPI TFT display.
  - Display 1: 0.96" Monochrome OLED 
  - Display 2: 1.8" ST7735 Color TFT
  
## Components

- Microcontroller: Raspberry Pi Pico
- Display 1: 0.96 Oled Display
- Display 2: 1.8 ST7735 Color Display
- Board/PCB: Perfboard
- Wires: Wires to connect componets on the perfboard which i cant connect only with solder.

## BOM

| Component | Description |
| :--- | :--- |
| Microcontroller | Raspberry Pi Pico |
| Display 1 | 0.96" OLED Display |
| Display 2 | 1.8" ST7735 Color Display |
| Board | Perfboard |
| Wiring | Wires for connections not bridged by solder |

## Tools

- Image convertion: https://img2lcd.com/
- Test Firmware: Visual Studio Code (C++)
- Firmware: Arduino IDE (C++)
    - Required Libraries:
    - Adafruit GFX Library
    - Adafruit SSD1306 //= Oled Screen
    - Adafruit ST7735 and ST7789 Library //= TFT LCD Screen
- Reference assembly: KICAD

## Firmware

Display Test Firmware

<img width="298" height="449" alt="Screenshot 2026-10-28 195900" src="https://github.com/user-attachments/assets/8ef32677-2a59-49bb-8c0d-b62ecc4e45ed" />

<img width="625" height="371" alt="Screenshot 2026-10-31 155540" src="https://github.com/user-attachments/assets/2193b6a5-27ba-4792-8b9a-3f9254c304e2" />

Firmware

<img width="488" height="496" alt="image" src="https://github.com/user-attachments/assets/f899ab5f-6c45-4bab-92e3-e02139d24982" />

## KICAD Refernece

Schematic

<img width="335" height="332" alt="image" src="https://github.com/user-attachments/assets/64ca63af-1278-47d4-bc52-86ebe0a64fda" />

PCB

<img width="538" height="614" alt="image" src="https://github.com/user-attachments/assets/3108a958-342f-411a-83dd-db760f2db4b2" />

<img width="695" height="810" alt="image" src="https://github.com/user-attachments/assets/b04f0c89-3f3c-4068-9b4e-af593419bca8" />

## Extra

First for me using a perfboard and the raspberry pi`s. Pico Pico Pico Pico

Credits: 

Omocat //i used images from the game "Omori"

img2lcd.com //for the image to code convertion

## Bonus

No Bat allowed :(

Idea sketch before i made it for 2 displays.

<img width="544" height="333" alt="image" src="https://github.com/user-attachments/assets/f083dd3d-d42d-4b34-af7c-959f21b47bae" />
