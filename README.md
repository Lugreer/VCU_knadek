# VCU_knadek
Poniżej znajduje się pinout kontrolera VCU STM32G473VCT6 (LQFP100).

## Port A

| PIN | nr | funkcja użyta/zastosowanie |
|-----|----|----------------------------|
| PA0 | 20 | HS3_PRAD (pomiar) |
| PA1 | 21 | HS4_PRAD (pomiar) |
| PA2 | 22 | HS5_PRAD (pomiar) |
| PA7 | 29 | NTC - pomiar temperatury przetwornica |
| PA8 | 69 | HS4_IN |
| PA9 | 70 | HS4_CSDIS (wlacz/wylacz pomiar) |
| PA10 | 71 | HS5_IN |
| PA11 | 72 | USB D- |
| PA12 | 73 | USB D+ |
| PA13 | 74 | SWDIO (programator) |
| PA14 | 75 | SWCLK (programator) |
| PA15 | 78 | HS5_CSDIS (wlacz/wylacz pomiar) |

## Port B

| PIN | nr | funkcja użyta/zastosowanie |
|-----|----|----------------------------|
| PB1 | 33 | HS6_PRAD (pomiar) |
| PB3 | 90 | SWO (programator) |
| PB8 | 95 | BOOT0 (pull-down 10 kΩ do GND) |
| PB12 | 51 | can2 rx (FDCAN2) |
| PB13 | 52 | can2 tx (FDCAN2) |
| PB15 | 54 | NTC - pomiar temperatury przetwornica |

## Port C

| PIN | nr | funkcja użyta/zastosowanie |
|-----|----|----------------------------|
| PC0 | 15 | HS1_PRAD (pomiar) |
| PC1 | 16 | HS2_PRAD (pomiar) |
| PC2 | 17 | pedal 2 analog out 1 |
| PC3 | 18 | pedal 1 analog out 2 |
| PC4 | 30 | emergency stop przycisk |
| PC6 | 65 | HS1_IN |
| PC7 | 66 | HS1_CSDIS (wlacz/wylacz pomiar) |
| PC8 | 67 | HS2_IN |
| PC9 | 68 | HS2_CSDIS (wlacz/wylacz pomiar) |
| PC12 | 81 | brake switch |

## Port D

| PIN | nr | funkcja użyta/zastosowanie |
|-----|----|----------------------------|
| PD0 | 82 | can1 rx (FDCAN1) |
| PD1 | 83 | can1 tx (FDCAN1) |
| PD2 | 84 | BIEG D |
| PD3 | 85 | BIEG N |
| PD4 | 86 | BIEG R |
| PD5 | 87 | LED BIEG D |
| PD6 | 88 | LED BIEG N |
| PD7 | 89 | LED BIEG R |
| PD8 | 55 | zapas |
| PD9 | 56 | zapas |
| PD10 | 57 | zapas |
| PD11 | 58 | zapas |
| PD12 | 59 | HS6_IN |
| PD13 | 60 | HS6_CSDIS (wlacz/wylacz pomiar) |
| PD14 | 61 | HS3_IN |
| PD15 | 62 | HS3_CSDIS (wlacz/wylacz pomiar) |

## Port E

| PIN | nr | funkcja użyta/zastosowanie |
|-----|----|----------------------------|
| PE2 | 1 | zapas |
| PE3 | 2 | zapas |
| PE4 | 3 | zapas |
| PE5 | 4 | zapas |
| PE6 | 5 | zapas |
| PE10 | 41 | pedal 1 analog out 1 |
| PE11 | 42 | pedal 2 analog out 2 |

## Port F

| PIN | nr | funkcja użyta/zastosowanie |
|-----|----|----------------------------|
| PF0 | 12 | OSC_IN (kwarc HSE) |
| PF1 | 13 | OSC_OUT (kwarc HSE) |

## Pozostałe

| PIN | nr | funkcja użyta/zastosowanie |
|-----|----|----------------------------|
| PG10-NRST | 14 | NRST (programator) |
