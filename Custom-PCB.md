# Custom PCB

Design files are in the [`PCB`](https://github.com/PetervanderBurgt/ESP32_Lightsaber/tree/main/PCB) folder.

## Ordering

The custom PCB is manufactured by [JLCPCB](https://jlcpcb.com/).

### 1. Prepare the Gerber files

The PCB design must first be exported as a Gerber ZIP file.

The ZIP file contains the manufacturing data required by JLCPCB, including:
- Copper layers
- Solder mask layers
- Silkscreen layers
- Board outline
- Drill files

**Files to upload:**

`ESP32_Lightsaber_Gerber.zip`

Do not extract the ZIP file before uploading it. JLCPCB accepts the complete Gerber ZIP directly.

### 2. Upload the Gerber files

1. Go to [JLCPCB](https://jlcpcb.com/).
2. Select **Order Now** or **PCB Instant Quote**.
3. Upload the Gerber ZIP file.
4. Wait for JLCPCB to process the files.
5. Check the generated PCB preview carefully.

Make sure that:
- The board outline is detected correctly.
- All holes and drill positions are present.
- Component footprints and silkscreen markings are visible.
- The copper layers look correct.
- The board dimensions match the intended design.

### 3. Select the PCB settings

Use the following settings unless the design specifies otherwise:

| Setting | Value |
| ------- | ----- |
| Manufacturer | JLCPCB |
| PCB type | Standard PCB (FR-4) |
| Layers | As defined by the Gerber files |
| Dimensions | Automatically detected |
| PCB color | Green (or preferred color) |
| Silkscreen | White |
| Surface finish | Default |
| Outer copper weight | Default (1 oz) |
| Quantity | 5 (or preferred amount) |
| Other options | Default |

The final settings should match the PCB design and component requirements.

### 4. Review and place the order

1. Review the PCB preview and manufacturing settings.
2. Check the estimated production and shipping costs.
3. Add the PCBs to your cart.
4. Complete the shipping and payment details.
5. Place the order.

Once the PCBs arrive, inspect them for manufacturing defects before soldering the components.

## Schematic and board layout

The schematic and PCB layout were designed specifically for the ESP32 Lightsaber project.

![SchematicFunctions](Media/PCB/ESP32%20Lightsaber%20Functions.png)
![SchematicPower](Media/PCB/ESP32%20Lightsaber%20Power.png)
![PCBTop](Media/PCB/PCB_PCB_ESP32-Lightsaber-With-Power_Top_Silk.png)
![PCBBottom](Media/PCB/PCB_PCB_ESP32-Lightsaber-With-Power_Bottom_Silk.png)


## Assembly notes

This will be described more in detail in the [Hilt Electrical](Hilt-Electrical) section.
But for people who wnat to know what is smart:

Before soldering, check the component markings and orientation against the schematic and PCB silkscreen.

Recommended assembly order:

1. **Small passive components:** Solder resistors, capacitors and other small components first.
2. **Connectors:** Install the connectors and headers.
3. **Modules:** Solder the ESP32, DFPlayer Mini and other modules into their respective positions.
4. **Power components:** Install the battery charging and voltage conversion components.
5. **Inspection:** Check all solder joints for shorts, bridges and poor connections.

**Important assembly checks:**

- Verify the orientation of polarized components.
- Double-check the ESP32 and DFPlayer Mini pin alignment.
- Check the polarity of the battery connections.
- Make sure the power supply connections are correct before connecting the battery.
- Check for shorts between power and ground before powering up the board.

After assembly, test the PCB and its individual components before installing it inside the lightsaber hilt.