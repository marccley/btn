# Btn

**Btn** is a lightweight Arduino library for reading push buttons. It filters mechanical contact bounce, supports normally open and normally closed wiring, and reports press, hold, release, and long-press events.

[Leia em português](README_pt.md)

## Features

- 50 ms debounce filtering.
- Normally open (`NA`) and normally closed (`NF`) button modes.
- One-shot press and release events.
- Continuous held state and configurable long-press detection.
- No dependencies beyond the Arduino core.

## Requirements

- Arduino IDE or another Arduino-compatible build environment.
- An Arduino board supported by the Arduino core.

## Installation

Copy this repository into your Arduino `libraries` directory, keeping `Btn.h` and `Btn.cpp` at the root of the `Btn` folder. Restart the Arduino IDE if it is open, then include the library with:

```cpp
#include <Btn.h>
```

## Wiring and initialization

Create a button object with its pin, wiring mode, and optional long-press duration in milliseconds:

```cpp
Btn button(pin, mode, longPressMs);
```

- `NA` (normally open) is the default mode. The library configures the pin as `INPUT`; provide an external pull-down resistor so the input does not float.
- `NF` (normally closed) configures the pin as `INPUT_PULLUP`. Wire the normally closed button between the pin and ground.
- The default long-press duration is 3000 ms.

For example, a normally closed button on pin 3 with a 3-second long-press threshold:

```cpp
Btn button(3, NF, 3000);
```

## API

Call these methods regularly from `loop()`. Each call samples the input and updates the debounced state.

| Method | Returns `true` |
| --- | --- |
| `Clicado()` | Once when a press is detected. |
| `Segurado()` | Continuously while the button is pressed. |
| `Liberado()` | Once when a pressed button is released. |
| `Temporizado()` | After the configured duration while the button remains pressed; stays true until release. |

Example:

```cpp
#include <Btn.h>

Btn button(3, NF, 3000);

void setup() {
  Serial.begin(9600);
}

void loop() {
  if (button.Clicado()) {
    Serial.println("Button pressed");
  }

  if (button.Segurado()) {
    // The button is currently held.
  }

  if (button.Temporizado()) {
    Serial.println("Long press detected");
  }

  if (button.Liberado()) {
    Serial.println("Button released");
  }

  delay(10);
}
```

The included example is available at [`examples/ExemploBotao/ExemploBotao.ino`](examples/ExemploBotao/ExemploBotao.ino).

## License

This project is available under the MIT License. See [LICENSE](LICENSE) for details.
