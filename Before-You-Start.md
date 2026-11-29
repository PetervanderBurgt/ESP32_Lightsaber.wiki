# Before You Start

## What you will build

![Demo](Media/Lightsaber%20Working.gif)

| Feature | Description |
|---|---|
<!-- TODO add the proper features like blaster, lockup, tip melt, config menu and web page -->
| LED Blade | Controls a 100-LED lightsaber blade |
| Sound Effects | Boot, ignition, shutdown, humming, swing and clash sounds |
| Motion Detection | Uses an MPU6050 accelerometer/gyroscope to detect movement |
| Motion-Based Sounds | Plays swing and clash sounds based on movement |
| Dual Button Control | Two physical buttons for lightsaber control |
| Blade Colors | Supports color switching and rainbow effects |
| Persistent Configuration | Saves settings across power cycles |
| LED Effects | Supports flickering and additional blade effects |
| Task-Based Architecture | Uses ESP32 FreeRTOS tasks for handling functionality |
| Custom Hardware | Custom PCB and 3D-printed lightsaber components |

## Skills needed

- Soldering (through-hole and wires)
- Basic Arduino IDE usage
- 3D printing (or access to a printing service)

## Tools needed

- [ ] Soldering iron and solder
- [ ] Wire cutters / strippers
- [ ] 3D printer
- [ ] USB cable for the ESP32
- [ ] Multimeter
- [ ] <!-- TODO: others -->

## Time and cost

- Original estimated cost: about EUR 67 (see [Bill of Materials](Bill-of-Materials))
- Current estimated cost: about EUR 120 (see [Bill of Materials](Bill-of-Materials))
- Estimated build time: Depending on the skill 4 to 8 hours.

## Safety

This project uses a lithium-ion 18650 cell.

- Use a **protected cell** (recommended) or a protection circuit.
- Check polarity before connecting anything.
- Never leave a charging battery unattended.

## Next step

[Bill of Materials](Bill-of-Materials)
