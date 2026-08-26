# embtawsk1 — STM32 Nucleo-G474RE LED Blink

A mini embedded systems project that blinks the onboard LED (LD2) and an 
external LED separately on an STM32 Nucleo-G474RE, using STM32 HAL and 
`HAL_Delay()`.

## Hardware

| Component          | Pin  | Notes                                      |
|---------------------|------|---------------------------------------------|
| Onboard LED (LD2)   | PA5  | Built into the board, no wiring needed      |
| External LED        | PB0  | 220–330Ω resistor in series, LED to GND     |

## Software / Tools

- STM32CubeIDE
- STM32 HAL Driver Library
- Target board: NUCLEO-G474RE

## How it works

Each LED is toggled independently in the main loop with its own delay:

1. External:
```c
HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_0);   // External LED
HAL_Delay(1000);
```
2. Onboard:
```c
HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);   // Onboard LED (LD2)
HAL_Delay(1000);
```


## Build & Flash

1. Open STM32CubeIDE → create a project for board **NUCLEO-G474RE**.
2. Configure PA5 and PB0 as GPIO_Output in the `.ioc` file → generate code.
3. Add the toggle + delay logic inside `USER CODE BEGIN WHILE` in `main.c`.
4. Click **Build** (hammer icon), then **Run** (play icon) to flash over 
   the onboard ST-LINK.

## Project Structure
