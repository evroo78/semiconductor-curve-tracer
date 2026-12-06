# Semiconductor Curve Tracer

A semiconductor curve tracer based on the STM32G431 microcontroller.
It measures current–voltage (I–V) characteristics of diodes, Zener diodes
and transistors and sends the measured data to a PC for plotting.

The project is part of my embedded software engineering portfolio.

## Target hardware

- MCU: STM32G431CBT6 (WeAct STM32G431 Mini Core Board)
- On-chip peripherals planned: ADC, DAC, OPAMP, timers, DMA, UART
- Programming and debugging: ST-LINK via SWD

## Status

Planning. Requirements and architecture are in progress.

## Roadmap

- [ ] Requirements specification
- [ ] Block diagram and safety analysis
- [ ] v0.1: basic measurement module
- [ ] v0.2: automatic diode forward I–V curve