# roboArm PCB for LimpSquid's roboArm

A controller board for LimpSquid's 3D printed robotic arm. It runs six MG995 servos and one NEMA 17 stepper motor from a NodeMCU (ESP8266), and it is the same size as an Arduino Uno, with matching mounting holes.

> **⚠️ Untested prototype.** This board passes KiCad's checks, but nobody has built or powered one yet. Build it at your own risk, and follow the first power-up steps below. If you build one, please open an issue and say how it went.

![Board](images/render.png)

| Front | Back |
|---|---|
| ![Front](images/front.png) | ![Back](images/back.png) |

## What it does

- Six servo outputs: two for the shoulder, plus elbow, wrist pitch, wrist roll and gripper
- One NEMA 17 output for the turning base, driven by an A4988 module
- Separate 5 V (servos and NodeMCU) and 12 V (stepper) inputs
- A 3 pin UART header, so an Arduino can send it commands
- All parts are through-hole, and both modules plug into sockets
- Arduino Uno size and mounting holes with rounded corners, 68.6 x 53.3 mm, 2 layers

## Files

| Path | What it is |
|---|---|
| `hardware/` | KiCad 10 project, footprints and 3D models |
| `hardware/schematic.pdf` | Schematic |
| `gerbers/roboArm-gerbers.zip` | Files to upload to a PCB manufacturer |
| `parts-list.csv` | Parts to buy |
| `images/` | Pictures |

## Ordering the board

Upload `gerbers/roboArm-gerbers.zip` to a PCB manufacturer. The board was designed for these settings:

- 2 layers, 1.6 mm thick, 1 oz copper
- Black solder mask, white silkscreen
- Lead-free HASL finish
- No assembly and no stencil

JLCPCB's online check of an earlier version showed two red "tht to smd" warnings. This board has no surface-mount parts, so these appear to be false alarms. The white border runs right to the board edge, so expect a silkscreen warning there too. The factory may trim it slightly.

## Buy the right modules

- **NodeMCU:** the narrow **Amica** version, about 22.8 mm between the two pin rows. The wide LoLin V3 does **not** fit.
- **A4988:** the common 16 pin module, 12.7 mm between the two pin rows.
- **Small capacitors:** under 7 mm tall, because three of the nine sit underneath the modules.

## Pinout

| Label | Moves | NodeMCU pin | GPIO |
|---|---|---|---|
| SHL1 | Shoulder 1 | D7 | 13 |
| SHL2 | Shoulder 2 | D0 | 16 |
| ELBW | Elbow | D6 | 12 |
| PTCH | Wrist pitch | D5 | 14 |
| ROLL | Wrist roll | D2 | 4 |
| GRIP | Gripper | D1 | 5 |
| STEP | Stepper step | D3 | 0 |
| DIR | Stepper direction | D8 | 15 |

Servo plugs go in with `-` (brown or black), `+` (red) and `S` (orange, yellow or white) matching the labels on the board.

The A4988 is wired for **full steps**. It is always enabled, so the motor holds its position, and gets warm, whenever 12 V is on.

### Stepper motor plug

The board pins are `2B 2A 1A 1B`. One motor coil goes on 2B and 2A, the other on 1A and 1B. Motor cables vary, so find the coil pairs with a multimeter first: the two wires of one coil show a few ohms between them.

**Never plug in or unplug the motor while 12 V is on.** It can destroy the A4988.

### UART header

| Board | Arduino |
|---|---|
| `-` | GND |
| `TX` | RX |
| `RX` | TX |

The RX pin is protected so a 5 V Arduino can be connected. These are the same pins the NodeMCU uses for USB, so **unplug the header while uploading code**. On an Arduino Uno, use SoftwareSerial at 9600 baud. This is UART, not I2C.

## Power

| Input | Supply |
|---|---|
| 5 V screw terminal | 10 A minimum, 15 A recommended |
| 12 V barrel jack | 2 A or more, **centre pin positive** |

There is **no reverse polarity protection and no fuse**. Check the polarity with a multimeter before you connect anything. Check that your screw terminal and wires are rated for the current your servos draw, and consider adding a fuse in the 5 V wire.

Do not run servos from USB power alone. Unplug them if only the USB cable is connected.

## Building it

![Parts under the NodeMCU](images/under-nodemcu.png)

1. Solder the parts that sit under the modules first: one small capacitor, two resistors and the diode under the NodeMCU, and two small capacitors under the A4988.
2. Then add the six small capacitors below the servo pins, the sockets, pin headers, connectors and the big capacitors.
3. Check the direction of these parts:
   - **Big capacitors:** the white half printed on the board is the **minus** side.
   - **Diode:** its stripe matches the printed line, next to the square pad.
   - **LED:** the short leg goes in the square pad.
4. Make sure both modules face the way shown in the pictures. The NodeMCU's USB port goes at the end marked `USB`.

## First power-up

1. Before plugging in any module, use a multimeter to check for shorts between 5 V and GND, and between 12 V and GND.
2. Plug in the NodeMCU only, connect USB, and upload a simple test program.
3. Disconnect USB. Connect the 5 V supply and check that the power LED lights up.
4. Add **one** servo and test it. Then add the others one at a time.
5. Turn everything off and plug in the A4988, with the motor **unplugged**. Turn on 5 V and 12 V, then set the current limit on the A4988 to 1 A or less. The method depends on your module, so follow its instructions.
6. Turn everything off, plug in the motor, turn it back on and test it slowly.

The two shoulder servos push the same joint. Test them separately, off the arm, before joining them. If they are out of step they will fight each other and overheat.

## Credits

- Board by **siddhupant**
- The robot arm artwork on the back was made with an AI image tool
- Robotic arm by **LimpSquid** on Thingiverse, licensed CC BY-NC. Refer to these pages for the files and the robotic arm this PCB was designed for (all done by **LimpSquid**):
  [gripper](https://www.thingiverse.com/thing:1748596),
  [turntable](https://www.thingiverse.com/thing:1750025),
  [arm](https://www.thingiverse.com/thing:1838120)
- Some symbols, footprints and 3D models come from or are based on the [KiCad libraries](https://www.kicad.org/libraries/license/) (CC BY-SA 4.0 with KiCad's design exception)

This is an independent project. It is not made or endorsed by LimpSquid.

## Licence

The board design is licensed under the **CERN Open Hardware Licence Version 2 - Permissive** (CERN-OHL-P-2.0). See `LICENSE`. You can use, change and sell it, as long as you keep the credits and notices.
