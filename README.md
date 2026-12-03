# STM32 GPIO Blink (HAL)

A basic embedded systems example for STM32 microcontrollers using the **STM32 HAL** library to toggle a GPIO pin periodically with a delay.

## How It Works

- `HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);`: Toggles the logic state of pin 5 on `GPIOA` (`PA5`, connected to the onboard `LD2` user LED on Nucleo-F411RE).
- `HAL_Delay(500);`: Pauses execution for approximately **500 ms**, resulting in state changes every 0.5 seconds when placed inside a main loop.

## Notes

- `HAL_Delay()` is a blocking call and holds execution at that point until the delay expires.
- For non-blocking timing or multi-tasking setups (such as FreeRTOS), consider using hardware timers/interrupts or RTOS delay primitives.
