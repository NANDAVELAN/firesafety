# Flame Detection Alarm (STM32F446RE)

Turns on an LED and a buzzer while a digital flame sensor reports a flame.

## How it works

The main loop reads the sensor pin continuously. When the pin is HIGH, the LED and buzzer turn on. When it is LOW, both turn off.

## Wiring

| Part | Pin | Mode |
|---|---|---|
| Flame sensor digital out | PA1 | Input, pull-up |
| On-board LED (LD2) | PA5 | Output |
| Buzzer | PA6 | Output |

Drive the buzzer through a transistor if it needs more current than a GPIO pin can supply.

## Build and run

1. In STM32CubeIDE, choose **File > Import > Existing Projects into Workspace** and select this folder.
2. Build, then flash a NUCLEO-F446RE over USB.

Application code is in [`Core/Src/main.c`](Core/Src/main.c). Pin settings are in [`flame.ioc`](flame.ioc).

## Limitations

- The code treats HIGH as "flame". Many flame modules output LOW on detection, so check yours and swap the condition if needed.
- PA1 has a pull-up, so a disconnected sensor also triggers the alarm.
- There is no debounce or filtering. A brief flicker switches the outputs.
- This is a learning project, not a certified fire alarm.
