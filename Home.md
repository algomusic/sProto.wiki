# Getting started with the sProto PCB and Template sketch

## The sProto board

The sProto is a PCB for mounting an ESP32 DevKit board for DIY development of electronic musical instruments and coding projects. It includes headers for the ESP32 DevKit, pins for connecting the ESP32 GPIOs, a DAC and jack socket for audio output, components for TRS MIDI input and output, an SD card slot, three potentiometers, one button, and four multi-use capacitive touch pads.

## Getting Started with the sProto PCB

To start programming and developing with the sProto board, you need a 44-pin ESP32-S3 DevKit board with pin headers soldered on. Insert the board into the header sockets of the sProto with the USB connectors facing toward the edge of the sProto. Check that the edge pin configurations between the ESP32-S3 board and the sProto align. Power the DevKit board via USB, a power indicator on the DevKit board should light up, and power will then flow through to the sProto. Upload the sProto_Template sketch using the Arduino IDE and test that user interface controls and input/output ports all work.

## The sProto Template sketch

The `sProto_template` sketch is a starting point for coding the sProto and ESP32 with the Arduino IDE. It describes a small monophonic synthesizer that runs on the sProto PCB and an ESP32-S3 DevKit. It can be extended to write your own instrument in the Arduino IDE. A sawtooth oscillator makes the sound; a filter, an amplitude envelope, and a gain control shape it. Three dials, four touch pads, and MIDI can control the instrument.

It uses the [M16](https://github.com/algomusic/M16) audio library and the [MultiControl](https://github.com/algomusic/MultiControl) library for the dials and touch pads. Install both libraries and the ESP32 board package before compiling. Open `sProto_template/sProto_template.ino` in the Arduino IDE; the two `.h` files in the same folder are part of the sketch and appear as additional tabs. Keep all three files together.

## The three files

| File | What it contains |
| --- | --- |
| `sProto_template.ino` | The sound objects, Arduino `setup()` and `loop()`, and M16 `audioUpdate()`. |
| `controls.h` | The sProto dial, button, and touch pad objects, plus functions that read the dials and pads. |
| `midi.h` | MIDI input and output setup, message handling, and a helper for sending notes. |

The main sketch includes the two headers with `#include "controls.h"` and `#include "midi.h"`. Their functions can then be called from `loop()`. The template declares its sound objects before including these files so the control and MIDI functions can refer to the same oscillator, filter, envelope, and gain object.

## Start with an ordinary Arduino sketch

Every Arduino sketch has two familiar functions:

```cpp
void setup() {
  // Runs once when the board starts.
}

void loop() {
  // Runs repeatedly while the board is on.
}
```

In this template, `setup()` starts the Serial connection, chooses a sawtooth waveform and initial pitch, sets the filter and envelope, assigns the sProto DAC pins, and finally calls `audioStart()`. `audioStart()` starts M16's audio processing, so configure the audio objects and I2S pins before calling it.

```cpp
seti2sPins(38, 39, 40, -1); // bit clock, word select, DAC data out, no audio input
audioStart();
```

`loop()` repeatedly checks the physical controls and incoming MIDI:

```cpp
void loop() {
  readPots();
  readTouchPads();
  readMidi();
}
```

The ESP32-S3 audio engine runs independently of `loop()`. You do not need to call `audioUpdate()` yourself. Keeping the input reading in `loop()` also keeps slow control work out of the audio processing function.

## Add M16's `audioUpdate()`

An M16 audio sketch also defines `audioUpdate()`. M16 calls it for each audio frame. The template builds one sample by passing it through the sound objects in order:

```cpp
void audioUpdate() {
  int32_t sample = osc1.next();
  sample = filter1.next(sample);
  sample = (ampEnv1.next() * sample) >> 16;
  sample = outputGain.next(sample);
  audioBlockWrite(sample, sample);
}
```

`osc1.next()` generates a sample. `filter1.next()` changes its tone. `ampEnv1.next()` supplies the changing loudness after a note starts or releases, and `outputGain.next()` sets the final level. `audioBlockWrite(left, right)` sends one frame to the DAC; here the same sample goes to both stereo channels. Call it once for each invocation of `audioUpdate()`.

Audio processing happens many thousands of times per second. Keep `audioUpdate()` short. Read controls, handle MIDI, and print debugging messages from `loop()`, then let the audio objects use the settings those functions change.

## Read the controls in `controls.h`

`controls.h` creates three dial objects on GPIOs 5–7, a button on GPIO 8, and four touch pads on GPIOs 1–4. The button is declared but the template does not give it an action yet, so it is available for your own feature.

`readPots()` checks whether each dial has changed. Dial 1 sets the base pitch, dial 2 sets the filter cutoff, and dial 3 sets the output level. `readPotChanged()` returns a negative value when there is no new setting, so the sketch only updates an audio object when needed.

`readTouchPads()` uses the base pitch from dial 1. Pads 1–4 add 0, 2, 4, or 5 semitones respectively. Touching a pad starts the amplitude envelope; releasing the last held pad starts its release. The `padActive` array remembers earlier pad states so a held pad does not retrigger on every pass through `loop()`.

## Read MIDI in `midi.h`

`midi.h` creates an M16 `MIDI16` object with sProto's ESP32-S3 MIDI pins: GPIO 42 for receive and GPIO 47 for transmit. The default `midiChannel` is 1, using the channel numbers shown on MIDI devices. `readMidi()` is called from `loop()` and processes all messages currently available.

On the selected channel, MIDI note-on sets the oscillator pitch and starts the envelope. Note-off starts its release; a note-on with velocity zero is also treated as note-off. Control Change (CC) numbers 8, 9, and 10 adjust pitch, filter cutoff, and output level in this starter sketch. The `sendMidiNote()` helper shows how to send note-on and note-off messages from your own code.

The template selects `MIDI_THRU_OFF` in `setup()`, so channel messages are not copied to MIDI output. MIDI Real-Time messages still pass through. If you later choose `MIDI_THRU_UNUSED`, the existing `forwardUnhandledMessage()` call can forward channel messages that the sketch does not handle.

**When adapting the MIDI controls:** MIDI CC values range from 0 to 127, while the current CC 8 and 9 `map()` calls use 1024 as their input maximum and CC 10 passes its value directly to gain. As written, these CCs cover only part of the available pitch, filter, and gain ranges.

## Make your first change

Try changing `osc1.sawGen()` to another oscillator waveform supported by M16, such as sqrGen or triGen, or change the four values in `padOffset` to make a different set of notes. Compile and upload the sketch, then use a dial or pad to hear the result. Make one change at a time so you can tell which line changed the sound.

The I2S and MIDI pin numbers above are for the sProto ESP32-S3 PCB. If you use a different board, check its wiring before changing those pin assignments. A successful compile confirms the code builds; hearing audio and receiving MIDI also require the corresponding hardware connections.

## Warnings and Safety Information

**Warnings**
- Compatibility: the sProto PCB is designed for use only with a 44-pin ESP32-S3 DevKit board. Other DevKit boards have different pin layouts and may short circuit or be damaged if inserted.
- Power: power the board only through the USB-C connector on the ESP32-S3 DevKit, using a regulated 5 V USB supply. Do not feed external power into the sProto headers or the DAC at the same time as USB power.
- Logic levels: the ESP32-S3 GPIOs are 3.3 V and are not 5 V tolerant. Never apply 5 V to a GPIO, the I2S DAC, or the touch pads; use level shifting for any external circuit that runs at 5 V.
- Operation: use only on a dry, non-conductive surface. Avoid contact with conductive materials, liquids, or extreme temperatures while powered.
- Handling: disconnect USB power before inserting or removing the DevKit board, SD card, MIDI TRS cables, or headphones. Do not solder, assemble, or modify the board while it is powered.
- Audio output: set a low volume before connecting headphones or a powered speaker, then raise it gradually to avoid sudden loud signals and hearing damage.
- MIDI Out: only connect MIDI output to MIDI input on another device; do not connect a MIDI input to the output port.

**Instructions for Safe Use**
- Handle the sProto by the edges; avoid touching the DevKit's connectors or ICs when powered.
- Keep away from moisture, dust, and strong vibrations.
- Do not operate in exposed or damp conditions.
- Unplug the board if it becomes hot, smells of burning, or behaves unexpectedly.