# Welcome to the ESP32 Lightsaber Blade Electronics Building chapter

[Back to Home](./Home)
[Back to Blade](./Blade)

Building a Lightsaber Blade

This guide explains the electrical assembly of an illuminated lightsaber blade. It covers preparing the LED strips, soldering the LED strips, preparing and soldering the blade connector, and gluing both LED strips together.

## Materials and Components

**Required components**
|Component                  |	Purpose                                     |
| ------------------------- | --------------------------------------------- |
|LED strips (2x)	        |Blade illumination                             |
|Blade connector	        |Electrical connection between blade and hilt   |
|Electrical wire	        |Connects LED strips to the blade connector     |
|Heat-shrink tubing	        |Insulates solder connections                   |
|Suitable adhesive	        |Glues both LED strips together                 |
|LED controller	            |Controls LED operation                         |
|Compatible power supply	|Powers the LED system                          |

**Required tools**
- Soldering iron
- Electronics solder
- Wire stripper
- Side cutters

**Optional tools**
- Heat gun
- Multimeter
- Tweezers
- Helping hands or PCB holder

## Preparing LED Strips

Before soldering, both LED strips need to be prepared.

1. Identify the type and model of both LED strips.
1. Verify that both strips have compatible electrical specifications.
1. Identify the positive, negative, and data connections (if applicable).
1. Determine the required strip orientation.
1. Identify the designated solder pads.
1. Check that both LED strips are undamaged.
1. Verify that the LED strips are compatible with the controller.

**Important considerations**
1. Check the operating voltage of both strips.
1. Identify the correct signal direction for addressable LEDs.
1. Make sure the LED strips have compatible data protocols.
1. Keep track of the positive and negative connections.
1. Never assume that similarly positioned solder pads have the same function.

## Soldering LED Strips

The LED strips need reliable electrical connections.

1. Identify the corresponding solder pads on both LED strips.
1. Prepare the required connecting wires.
1. Strip the wire insulation.
1. Prepare the solder pads and wire ends.
1. Solder the connections according to the LED manufacturer's wiring diagram.
1. Inspect the solder joints for unwanted bridges or loose connections.
1. Insulate exposed connections using heat-shrink tubing where appropriate.

For addressable LED strips, make sure the data connections are also correctly identified.

**Electrical checks**

Before connecting the strips to the controller:

1. Check continuity of the intended connections.
1. Check for unintended shorts between power and ground.
1. Verify the polarity.
1. Confirm that the data connections are correctly identified.

## Preparing the Blade Connector

The blade connector provides the electrical interface between the blade and the lightsaber hilt.

Before soldering, identify all electrical terminals.

1. Obtain the connector pinout or wiring documentation.
1. Identify the positive terminal.
1. Identify the ground terminal.
1. Identify data or signal terminals, if applicable.
1. Identify any additional terminals required by the electronics.
1. Verify that the connector is compatible with the lightsaber controller.
1. Important considerations

The connector pinout must match the electronics on both sides.

Do not rely solely on physical pin positions or wire colors. Always verify the actual electrical function of each terminal.

## Soldering the Blade Connector

Once the connector terminals have been identified, the electrical wiring can be connected.

1. Prepare the required connecting wires.
1. Identify which wires correspond to each connector terminal.
1. Solder the wires according to the verified wiring diagram.
1. Insulate exposed connections.
1. Inspect the solder joints.
1. Verify electrical continuity.
1. Check for unintended shorts.
1. Electrical checks

Before connecting the blade connector to the controller:

1. Verify positive and ground connections.
1. Check all signal connections.
1. Confirm that there are no short circuits.
1. Verify that the connector pinout matches the controller.
1. Check that the wiring is consistent with the LED strip specifications.

## Gluing Both LED Strips Together

Once both LED strips have been electrically prepared and tested, they can be glued together.

1. Identify the correct orientation of both LED strips.
1. Align the strips so that their intended sides face each other.
1. Check that the LED positions are aligned.
1. Verify that the electrical connections are not under tension.
1. Apply an adhesive compatible with the LED strip materials.
1. Glue both LED strips together.
1. Allow the adhesive to cure according to the manufacturer's instructions.

Important considerations

1. Do not cover LEDs with excessive adhesive.
1. Keep solder pads and electrical contacts free from glue.
1. Avoid excessive pressure on the LED components.
1. Ensure that the adhesive does not damage the LED strip insulation.
1. Make sure the strips remain correctly aligned while curing.

## Electrical Testing

After completing the electrical assembly, perform a complete electrical inspection.

**Before powering on**

- [ ] Verify LED strip polarity.
- [ ] Check all solder joints.
- [ ] Verify the blade connector pinout.
- [ ] Check continuity of electrical connections.
- [ ] Check for shorts between positive and ground.
- [ ] Verify data connections.
- [ ] Confirm controller compatibility.
- [ ] Confirm power supply voltage compatibility.

**Power-on test**

- [ ] Connect the assembly to a compatible current-limited power supply.
- [ ] Verify that the controller recognizes the LED strips.
- [ ] Test LED illumination.
- [ ] Verify that both strips operate correctly.
- [ ] Test the supported LED effects.
- [ ] Monitor for excessive heat or abnormal current consumption.

Disconnect power immediately if you detect unexpected heating, smoke, or abnormal electrical behavior.

## Troubleshooting
| Problem	                        | Possible cause                                            |
| --------------------------------- | --------------------------------------------------------- |
| LEDs do not turn on	            | Incorrect polarity or missing power                       |
| Only one strip works	            | Incorrect wiring or damaged connection                    |
| LEDs flicker	                    | Poor solder joint or unstable power                       |
| Incorrect LED colors	            | Incorrect data configuration or signal wiring             |
| LED effects do not work	        | Incorrect data direction or controller configuration      |
| Controller does not detect LEDs	| Incorrect signal connection or incompatible LED protocol  |
| Excessive heat	                | Electrical overload or incorrect power configuration      |

Always disconnect the power before inspecting or changing electrical connections.

## Safety Notes
- Use electronics-rated solder and suitable soldering equipment.
- Work in a well-ventilated area.
- Use a heat-resistant soldering surface.
- Avoid touching hot soldering iron components.
- Never exceed the LED manufacturer's voltage specifications.
- Ensure the power supply can safely support the LED load.
- Disconnect power before modifying wiring.
- Never operate damaged batteries or electrical components.

May the Force be with you!