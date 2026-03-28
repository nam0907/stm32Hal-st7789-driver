# stm32Hal-st7789-driver

* Version: 1.0.1
* Build:  20260328 

Simple **ST7789 OLED LCD driver for STM32** using HAL SPI.

This library allows STM32 microcontrollers to communicate with the ST7789 LCD module for display purposes.

---

## Features

* Set individual pixel on screen
* Clear entire display
* Clear specific window area
* HAL SPI compatible
* Lightweight and easy to integrate

---

## Hardware

* MCU: STM32
* LCD: ST7789
* Interface: SPI

Typical connection:

|ST7789  | STM32    |
| ------ | ------- |
| VCC    | 3V3     |
| GND    | GND     |
| SDA    | MOSI    |
| SCL    | SCK     |
| DC     | B14     |
| CS     | B12     |
| BL     | 3V3     |

---

## Config in STM32CubeMX

### **SPI config**
* Mode: Transmit Only Master
* Prescaler: 2
* CPOL: Low
* CPHA: 1 Edge
* NSS: Software

![SPI Config](assets/img/SPI_Config.png)

---

### **DC and CS Pin config**
* Mode: Output Push-Pull
* Pull: No Pull-up/Pull-down
* Output Level: Low

![DC and CS pin config](assets/img/GPIO_Config.png)

---

### **Clock config**
* System Clock: 72 MHz
* RCC: Crystal/Ceramic Resonator

![Clock config](assets/img/Clock_Config.png)
![RCC config](assets/img/RCC_Config.png)

---


## Usage

**If you want use this driver to draw graphic ui please include these file in your project:**
*	Graphic.c/.h 		// Provide helper functions for GUI on LCD
*	UTF8.c/.h 			// Provide helper functions for UTF8 font

[Download GUI library](https://github.com/nam0907/gui-helper.git)

### Include driver

```c
#include "ST7789.h"
```

### Initialize

```c
ST7789_Typedef ST7789;

ST7789_INIT(&ST7789,&hspi2); 
```

### Set pixel

```c
ST7789_SET_PX(&ST7789,int16_t x, int16_t y,uint32_t color);
```

### Clear

```c
ST7789_CLEAR(&ST7789);
```

---

### Clear Window

```c
ST7789_CLEAR_WINDOW(&ST7789,int16_t x, int16_t y, int16_t w, int16_t h);
```

---

## Supported Platforms

* STM32 HAL.
* Tested on STM32F1 / STM32F4

---

## License

This project is open-source and free to use.

---

## Author

**Nam**
