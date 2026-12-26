# 6-way blade fuse box, 12 V DC, with Wago holder

A 3D-printable box for six standard ATO/ATC blade fuses in a row. One shared 12 V input feeds six fused, numbered outputs. A tray on the end holds a 5-way lever connector for the shared negative.

- Snap-on lid with no screws, opened with a flat screwdriver
- Two mounting ears for 4 mm countersunk screws
- Uses ordinary 6.3 mm female blade terminals
- No supports needed
- Needs a print bed of at least 150 x 150 mm (larger beds work too)

**Rating: 12 V DC, 10 A maximum in total. Not for mains voltage.**

![3D model of the fuse box, closed and open](images/00-3d-model.png)

*3D model, closed and with the lid off*

## Size

137 x 56 x 56 mm with the ears, connector tray and bracket.

## Printed parts

| File | Quantity | Notes |
|---|---|---|
| fuse-box-6-way-base.stl | 1 | Open side up |
| fuse-box-6-way-deck.stl | 1 | Holds the fuses and terminals |
| fuse-box-6-way-lid.stl | 1 | Snap-on lid |
| fuse-box-6-way-bracket.stl | 1 | Clips over the connector |

The 3MF file holds all the parts, already laid out. The STEP files are for editing in CAD.

## Other parts

| Part | Quantity |
|---|---|
| Standard ATO/ATC blade fuse | up to 6 |
| Female blade terminal, 6.3 mm, uninsulated | 12 |
| Self-tapping countersunk screw, 3 x 12 mm (holds the deck) | 2 |
| Countersunk screw, 4 mm (mounting) | 2 |
| 5-way lever connector: Wago 221-415, or another brand or generic one of the same size (30 x 18.8 x 8.6 mm) | 1 |
| Cable ties, 2.5 mm wide | 7 or more |
| Heat shrink tube, to suit the wires and joints | as needed |
| Copper wire, 2.5 mm², for the input and the shared bar | as needed |
| Wire for the outputs, up to 3.5 mm over the insulation | as needed |
| 10 A fuse and holder for the input wire | 1 |

## Print settings

- Layer height: 0.2 mm
- Walls: 4
- Infill: 40%, and 60% for the bracket
- Supports: none
- Brim: 5 mm on the base. It is long and flat, so its corners can lift.
- Material: PETG, ABS, ASA or nylon, preferably flame retardant, and always one of these for a vehicle or any warm place. PLA only indoors and at light load, because it softens near 55 °C.

Do not print the base in flexible filament, because it can warp.

## Material notes from the first builds

| Part | First print | Final print | Result | More suitable |
|---|---|---|---|---|
| Base | Flex PLA | Hard PLA | The flex PLA base warped. Hard PLA suits it better. | ABS, ASA, PETG or another engineering plastic. Nylon is better still. |
| Lid | Flex PLA, shorter version | PETG, transparent | Flex PLA snapped on perfectly, but that lid was too short. The taller PETG lid has better detail. Its snap is less crisp, but good enough. | PETG |
| Deck (terminal holder) | Flex PLA | Flex PLA | Works perfectly. | Nylon |
| Bracket | Flex PLA | Flex PLA | Not a critical part. | Any material |

**Final build: hard PLA base, transparent PETG lid, flex PLA deck and bracket.** It is used in an electrical box, for 12 V LED strips.

Finish: the grey parts are black flex PLA, painted utility grey only to make them matt. The PETG lid is lightly sanded. The red base is unpainted.

Both kinds of PLA soften in heat, so use this build only indoors and at light load. Nylon takes heat well, but it warps easily, must be dried before printing and often needs a hotter nozzle.

## Photos

| | |
|---|---|
| ![Open box installed](images/02-installed-open.jpg) Installed, lid off | ![Closed box installed](images/03-installed-closed.jpg) Installed, PETG lid on |
|  ![Base](images/04-base-hard-pla.jpg) Base, hard PLA | ![Deck in the base](images/05-deck-in-base.jpg) Deck with terminals, screwed into the base |
| ![Fuse box with six fuses fitted](images/01-box-with-fuses.jpg) Six fuses fitted | ![Deck and bracket](images/06-deck-and-bracket-flex-pla.jpg) Deck and bracket, painted flex PLA |
| ![Final lid](images/08-final-lid-petg.jpg) Final lid, PETG, lightly sanded | ![Final lid from the side](images/09-final-lid-petg-side.jpg) Final lid from the side |  
| ![First lid](images/07-first-lid-flex-pla.jpg) First lid, painted flex PLA, too short | |

The wiring in the photos is specific to that installation. For your own box, follow the assembly steps below, not the photos.

## Before printing everything

1. Measure one of your terminals. The deck is drawn for a wide part 7.6 mm wide, 3.3 mm thick and 8 mm long.
2. Measure your lever connector. The tray is drawn for 30 x 18.8 x 8.6 mm. Lookalikes can differ.
3. Print the deck first and try one terminal and one fuse.

## Assembly

1. Pass the wires through the holes in the box.
2. Crimp or solder a terminal to each output wire.
3. Solder the six input terminals to one bare 2.5 mm² copper wire, and join the input wire to it.
4. Cover exposed solder joints and bare wire with heat shrink tube as needed. Slide it on before you solder. Keep it off the part of each terminal that goes into the deck, or the terminal will not fit.
5. Push the terminals into the deck from below, with their flat backs facing the arrow engraved underneath. The input row goes on the side marked "+12 V INPUT SIDE".
6. Put a cable tie on each wire just inside the wall, so a pull does not reach the joints.
7. Screw the deck down with the two 3 x 12 mm screws.
8. Mount the box before bending the output wires.
9. Press the lever connector into its tray, connect the negative wires, close the levers and clip on the bracket.
10. Fit the fuses and snap the lid on.

One 5-way connector takes the negative supply and four loads. Use a second connector if you need more.

## Electrical notes

- Fit a 10 A fuse in the input wire, close to the battery or power supply. The six fuses in the box do not protect that wire.
- Choose each output fuse to suit the thinnest wire after it.
- Keep the total at 10 A or less, whatever the fuse sizes add up to.
- Disconnect the supply before you change a fuse or open the box.

## What has not been tested

The current limit is an estimate, not a measured rating. The snap force of the lid and the bracket, and the hold on the wires, have not been measured. After assembly, run the box at full load for an hour and check that the terminals and the plastic stay cool.

**THE BOX IS NOT WATERPROOF, NOT FLAME-RATED AND NOT CERTIFIED. BUILD AND USE IT AT YOUR OWN RISK.**

**SUGGESTED MATERIAL: A PLASTIC SUITED TO ELECTRICAL ENCLOSURES, SUCH AS ABS OR PETG, PREFERABLY A FLAME-RETARDANT GRADE (UL 94 V-0).**

## Credits

Design by Stefan Grozdanowski, made with the help of Claude Opus 5.6 (Anthropic).

Wago is a trademark of its owner. This project is not connected with or approved by Wago.

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/

You may use, change, share and sell it, as long as you credit the author.
