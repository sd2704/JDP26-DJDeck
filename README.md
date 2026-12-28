# STM32 DJ Deck

A small DJ deck with digital audio effects and an analog filter that is tuned with light.

Sean DiMattio and Sawyer Mercier<br>
UMass Amherst, ECE 304 Junior Design Project (JDP26), spring 2026

An STM32 plays a stored audio sample at 44.1 kHz and adds mute, echo or reverb. The sound then goes through a low-pass filter on a circuit board we designed in KiCad. Turning a knob sweeps the filter from about 100 Hz to 12 kHz.

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/0b47d421-171f-4ae8-9c57-08f4d496a7bc" />

<img width="467" height="322" alt="image" src="https://github.com/user-attachments/assets/dcbd3a7d-4405-4e97-99af-91144dd9f913" />


## How it works

```mermaid
flowchart LR
    S[Stored audio sample] --> E[Effects: mute, echo, reverb]
    K[Keyboard commands] --> E
    E --> D[12-bit DAC]
    D --> F[Analog low-pass filter]
    P[Filter knob] --> W[PWM signals]
    W --> F
    F --> O[Audio output]
```

### Audio effects

A hardware timer (TIM6) triggers an interrupt 44,100 times per second. Each time, the code reads one sample, applies the effects and sends the result to the DAC.

| Key | Effect | How it works |
|---|---|---|
| `m` | Mute | Silences the output |
| `e` | Echo | Adds a quieter copy from about 136 ms earlier |
| `r` | Reverb | Adds three quieter copies from about 15, 35 and 55 ms earlier |

Press a key again to turn that effect off. Echo and reverb use circular buffers to store past samples.

### Filter

<img width="962" height="401" alt="image" src="https://github.com/user-attachments/assets/0febed29-1272-4a0f-af1f-b47449477b4d" />


The filter is a Sallen-Key low-pass design built around a TLV2372 op-amp. Its cutoff depends on two resistances, which come from two NSL-32R2 optocouplers. Each one has an LED facing a light-sensitive resistor:

1. The STM32 reads the knob and picks one of 16 steps.
2. Each step sets the PWM signals that drive the two LEDs.
3. Brighter LEDs lower the resistance, which raises the cutoff frequency.

We measured the optocouplers to choose the PWM values for each step. With 4.7 nF capacitors, the filter needs about 339 kΩ at 100 Hz and 2.8 kΩ at 12 kHz.

### Circuit board

<img width="910" height="662" alt="image" src="https://github.com/user-attachments/assets/bafbf984-f66f-4126-97b5-f8126e620641" />


## Hardware

- STM32 Nucleo-F303RE
- TLV2372 op-amp
- 2 NSL-32R2 optocouplers
- 10 kΩ volume potentiometer on the filter board
- Potentiometer for the filter knob
- Speaker
- Custom filter PCB, plus resistors and capacitors shown in the schematic

| Nucleo pin | Connects to |
|---|---|
| PA4 | Audio out from the DAC to the filter |
| PA0 | Filter knob |
| D11 | PWM1 on the filter board |
| D12 | PWM2 on the filter board |

## Run it

Built with PlatformIO and the Arduino framework.

1. Open the project in VS Code with the PlatformIO extension.
2. Connect the Nucleo by USB, then build and upload.
3. Open the serial monitor at 115200 baud.
4. The sample plays on a loop. Press `m`, `e` or `r` to toggle effects, and turn the knob to move the filter.

The serial monitor shows each effect turning on or off, and the new cutoff frequency when you turn the knob. The audio sample is stored in `audio_array.h`.

## What went wrong, and what we learned

- **Audio jack:** we first wired the jack straight into the filter, so the STM32 had no way to add effects. We removed it and rewired the board so the DAC feeds the filter.
- **Volume knob:** its footprint didn't match the real part, which grounded the wrong pin. We removed it and connected it with wires, as shown below.
- **Live audio:** we planned to process live audio, but hardware limits led us to use a stored sample instead.

![The filter board with its volume knob attached by wires](dj-deck-rework.jpg)

Next time, we would check every footprint against its datasheet and plan the full signal path before ordering the board.

## Who did what

We designed and built the project together. For the effects, Sean worked on echo and Sawyer worked on reverb.
