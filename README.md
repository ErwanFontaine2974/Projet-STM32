> 🇫🇷 [Version française](README.md)

# STM32 Nucleo-F446RE Music Synthesizer (`libopencm3`)

Embedded C firmware for the **STM32 Nucleo-F446RE** board built with `libopencm3` and direct register manipulation. It plays a background melody on a PWM buzzer, accepts live note and control commands over USART2, and adjusts volume using an analog potentiometer on ADC1.

> **Repository note:** The final project is located in **`Projet/`**. Other directories (such as `TP1/`) contain earlier introductory lab exercises.

## Features

- **PWM Buzzer Playback:** Generates tones with `TIM4` (`CH4` on `PB9`), driven by a `1 kHz` SysTick interrupt (`systick_init(1000)`).
- **Live Serial Control (`USART2` at 9600 8N1):**
  - `a`–`f`: Play notes (`262 Hz`–`988 Hz` base frequencies, shifted by `offset`)
  - `space`: Silence (`0 Hz`)
  - `+` / `-`: Adjust frequency offset
  - `*`: Toggle background melody playback
  - `!`: Toggle input override behavior
- **Analog Volume Control:** Reads a potentiometer on `ADC1` channel 8 (`PB0`) to update the PWM duty cycle.
- **User I/O:** Configures `LD2` (`PA5`), input button (`PB8`), and `PC13` external interrupt (`EXTI15_10_IRQ`).

## Hardware & Pinout

| Signal / Peripheral | Pin / Channel | Notes |
| --- | --- | --- |
| LD2 (User LED) | `PA5` | Output |
| USART2 TX / RX | `PA2` / `PA3` | `AF7`, `9600 8N1` |
| User Button IRQ | `PC13` | `EXTI13`, falling edge |
| Extra Button / Input | `PB8` | Input |
| Potentiometer | `PB0` | `ADC1` channel 8 |
| Buzzer (PWM) | `PB9` | `TIM4_CH4` (`AF2`) |

## Project Structure

```text
.
├── README.md
├── Projet/
│   ├── main.c          # Application logic, ISRs, and peripheral setup
│   └── Makefile        # Build configuration (DEVICE=stm32f446re)
├── common/
│   └── sys/            # Shared system helpers (clock.c, init.c, power.c, serial_io.c, syscalls.c)
├── rules.mk            # Shared build/flash rules (referenced as ../rules.mk)
└── libopencm3/         # libopencm3 library and link scripts
