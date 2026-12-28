# iPod Dual Flash Card Brackets

3D-printable brackets for generic dual microSD to 40-pin ZIF iPod adapters.

Designed as a drop-in bracket for generic dual microSD to 40-pin ZIF adapter boards used in iPod flash storage upgrades. It securely holds the PCB in place using the notches in the midframe originally used to secure the hard drive. This prevents the board from rattling or shifting, reducing the risk of short circuits. It also keeps the HDD ribbon cable neatly bent without creasing it.

The bracket fills the gaps beneath and around the board, with cutouts on the underside to clear the ICs. This adds no extra thickness, keeping the assembled board at 3.7 mm and sitting flush with the midframe. The design also clears the threaded midframe holes, allowing longer screws to be used without contacting or damaging the adapter.

## Files

| Part | File |
|---|---|
| Standard bracket for conventional flash mods | `Flash_Card_Bracket.stl` |
| Bracket for USB-C modded backplates | `Flash_Card_Bracket_USBC_Passthrough.stl` |

The standard bracket is intended for conventional flash storage upgrades, while the USB-C passthrough version is designed for use with my USB-C modded backplates. It includes an additional channel underneath for routing wires from the 30-pin connector.

An editable STEP file is also provided: `iPod_Dual_Flash_Card_Brackets.step`.

## Assembly

Angle the PCB so that its bottom edge hooks underneath the two small clips, one at each end of the bracket. Fold the top edge inward and press firmly until it clicks past the top clip. The chamfer in the middle helps guide the board into position.

## Removing the Adapter

To access the microSD cards, gently flex the top clip outward while pressing upwards on the board through the large IC clearance opening on the underside.

## Fit Notes

I sanded and rounded the edges of my adapter boards before modelling the bracket, so I haven't personally confirmed the fit with boards that have sharp, untouched edges. You may need to smooth the PCB edges slightly to achieve a proper fit.

The boards I tested had no traces near the edges, but take care not to sand too far.
