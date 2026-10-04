## Functions — User Perspective vs Designer Perspective

### User Perspective (what the user experiences/needs)
1. Should turn kitchen and garden waste into usable compost much faster.
2. Should accept a variety of waste.
3. Should shred the waste automatically.
4. Should mix or turn the waste automatically.
5. Should be budget friendly.
6. Should control temperature and moisture.
7. Machine should operate/run quietly.
8. Expects simple operation.
9. Easy loading of waste and easy removal of finished compost.
10. Partially manual operation should be provided.
11. Should be sealed, leak-proof, compact, and durable in design.
12. Indicators to know the operating status of the machine.
13. Minimal power consumption.
14. Minimize odor and keep pests and insects away.
15. Prevent overheating or damage.
16. Hold sufficient kitchen waste (3-4 kg).
17. Provision to collect liquid leachate/byproduct.
18. Should be easy to clean and maintain.
19. Automatic shut-off when the lid is open.

### Designer Perspective (technical functions to deliver the above)
1. Provide a waste inlet (top lid or hopper).
2. Use a shredder/cutting mechanism (blade or crusher).
3. Provide a rotating mixing drum/blades.
4. Provide a heating plate/heater inside the chamber.
5. Use a temperature sensor and controller to regulate heat.
6. Provide a moisture removal/ventilation system.
7. Provide a condensate collector/drain outlet.
8. Use an odor-control system (activated carbon filter/cover).
9. Provide air vents/ventilation fans.
10. Use a microcontroller (e.g., Arduino/ESP32) with sensors.
11. Provide ON/OFF controls (switch/button).
12. Provide indicator lights/display (temperature, power, etc.).
13. Use a motor-driven mechanism (motor + gears).
14. Provide a protective cover and a closed enclosure.
15. Add a temperature limit/safety control (automatic shut-off).
16. Provide a 3-4 kg capacity container/drum.
17. Provide a compost collection outlet/container (bottom).
18. Provide removable parts/easy-access panels.
19. Provide a stable, compact, and enclosed structure with proper wiring and safety features.

## Morphological Chart

| Function | Option 1 | Option 2 | Option 3 | Option 4 |
|---|---|---|---|---|
| Waste input | Kitchen waste inlet | Hopper | Feeding tray | Manual loading |
| Waste size reduction | Shredder blades | Rotary cutter | Grinding drum | Crushing plate |
| Mixing/composting | Rotating mixer | Stirring blades | Agitator shaft | Drum mixer |
| Heating/drying | Heating plate | Heating coil | Hot-air blower | Solar heater |
| Moisture/air control | Ventilation fan | Air vents | Exhaust blower | Natural ventilation |
| Compost collection | Collection container | Removable bin | Drawer-type tray | Compost bag |
| Power supply | Battery | AC supply | Solar panel | Battery + solar panel |

## Concept Design

| Subfunctions | Concept 1 | Concept 2 | Concept 3 | Concept 4 |
|---|---|---|---|---|
| Waste breakdown | Motorised chopper blades | Manual turning/mixing | No shredding | Motorised chopper blades |
| Decomposition method | Active aerobic, heat-assisted | Passive aerobic (tumbled) | Passive aerobic | Heat-and-dry |
| Heating | Electric heating element | None | None | Electric heating element |
| Aeration | Fan-forced air jets | Manual rotation | Passive vents | Passive vent + fan |
| Moisture control | Sensor + solenoid valve | None/manual | None/manual | None/manual |
| Temperature monitoring | Sensor + auto fan/heater | None | None (optional solar) | Digital sensor + display |
| Power source | AC supply | Manual | Battery + solar panel | AC supply |

## Function Tree

**Compost Making Project**

**Main Function:** Turn kitchen and garden waste into nutrient-rich compost.

### 1. Shred & Mix
*Reduce size and mix for better decomposition.*
- Shred blades (fragments the waste into smaller pieces)
- Rotate blades (mixes the material completely)
- Ensure uniform mixing (even particle size)

### 2. Control Heat
*Control temperature for optimal decomposition.*
- Sensor-based heat monitoring
- Regulated heating or cooling as needed

### 3. Manage Moisture
*Keep the right moisture level for decomposition.*
- Collect excess liquid separately
- Drainage mechanism prevents moisture accumulation

### 4. Collect Compost
*Store the final product for use.*
- Processed solid material is collected in a removable tray for easy extraction