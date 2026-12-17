# advent nfc card

this is a PCB card that uses NFC to send data to a supported phone/reader and light up a small SMD LED. this uses the NT3H2111W0FHKH chip for NFC communication since it's small, cheap and easy to use. a 220 nanofarad capacitor is connected between VCC and GND for stability. the LED has a 47 ohm resistor because of LED current limits.

the card is shaped as a rounded rectangle because it's simple and im too lazy to think of anything else that doesn't look like either an arbitrary bezier or something that wastes a lot of space. there is a hole near a corner to put a lanyard loop or something through, it has the same radius as the PCB's corner so that it looks good.

the logo was made in Desmos because that is the vector art tool that I like the most. [graph link](https://www.desmos.com/calculator/9koro3w8hu)

## screenshots

![schematic](https://cdn.hackclub.com/01a2830a-f1e9-7889-857a-72c990eeba8d/Screenshot%202026-12-17%20at%202.07.27%E2%80%AFPM.png)

![pcb](https://cdn.hackclub.com/01a2830b-4bb0-7ff7-b8bd-95522fb2af8e/Screenshot%202026-12-17%20at%202.08.00%E2%80%AFPM.png)

![3d viewer screenshot front](https://cdn.hackclub.com/01a2830b-a32f-7fe3-874b-82c5835c92e6/Screenshot%202026-12-17%20at%202.08.21%E2%80%AFPM.png)

![3d viewer screenshot back](https://cdn.hackclub.com/01a2830b-fec0-7fa5-9f8f-c5c371077e8b/Screenshot%202026-12-17%20at%202.08.48%E2%80%AFPM.png)

![logo graph screenshot](https://cdn.hackclub.com/01a28312-cbd4-769b-a230-59818ab9a484/Screenshot%202026-12-17%20at%202.16.08%E2%80%AFPM.png)

## bill of materials

see bom.csv for more info

Designator | Footprint | Quantity | Value | LCSC Part # | Price
|----------|-----------|----------|-------|-------------|-------
C1         | 0603      | 1        | 220n  | -           | $0.0078
D1         | 0805      | 1        | LED   | -           | $0.0148
R1         | 0603      | 1        | 47    | -           | $0.0015
U1         | NXP_SOT902-3_XQFN-8_1.6x1.6mm_P0.5mm | 1 | NT3H2111W0FHKH | C710403 | $0.5497


**Price when ordered from JLCPCB:** $18.97
