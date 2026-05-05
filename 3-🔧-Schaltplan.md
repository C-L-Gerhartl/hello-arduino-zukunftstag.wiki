
# Schaltplan (textuell beschrieben)

## LEDs
- **Rote LED**
  - Arduino **Pin 11**
  - Pin → **220 Ω Widerstand** → LED → **GND**

- **Grüne LED**
  - Arduino **Pin 10**
  - Pin → **220 Ω Widerstand** → LED → **GND**

- **Blaue LED**
  - Arduino **Pin 9**
  - Pin → **220 Ω Widerstand** → LED → **GND**

Jede LED hat **einen eigenen Vorwiderstand** und ist **nicht** in Reihe geschaltet.

## Taster
- **SWITCH01**
  - Arduino **Pin 2**
  - Pin → Taster → **GND**

- **SWITCH02**
  - Arduino **Pin 4**
  - Pin → Taster → **GND**

Die Taster werden mit `INPUT_PULLUP` betrieben:
- gedrückt → LOW
- nicht gedrückt → HIGH

## Masse (GND)
- Alle GND‑Anschlüsse sind miteinander verbunden.

