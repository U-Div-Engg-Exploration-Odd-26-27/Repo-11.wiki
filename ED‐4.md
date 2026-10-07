## Activity 2.1: Functional Clustering

**Compost Making Machine**

Function clustering regrouped from the 5-unit function tree (22 sub-functions).
<img width="2750" height="1746" alt="image" src="https://github.com/user-attachments/assets/cf7115b3-360d-47ae-be8b-567702efedfb" />

### 1. Intake and Feeding
*Material flow · units 1, 2*
- Accept waste
- Hold / release waste
- Load / dispense waste
- Grip waste
- Feed chamber
- Drive auger

### 2. Shred and Mix
*Mechanical energy · unit 2*
- Rotate shredder
- Cut / chop waste
- Mix waste

### 3. Decomposition
*Thermal, moisture · unit 3*
- Heat chamber
- Aerate chamber
- Retain moisture
- Control temperature

### 4. Monitoring and Interface
*Signals · units 1, 4*
- Detect waste level
- Display status
- Accept user input
- Indicate completion
- Alert fault

### 5. Casing and Structure
*Structure · unit 5 · encloses all clusters*
- Enclose components
- Support structure
- Vent odour
- Allow access (lid / tray)

## Activity 2.2: Subsystem List

| SL. No. | Subsystem |
|---|---|
| 1 | Material intake and volume reduction |
| 2 | Decomposition and environmental control |
| 3 | Product harvest and telemetry |

## Activity 3: Interaction Details

### Subsystem 1 — Interactions

| Type | With Subsystem 2 | With Subsystem 3 |
|---|---|---|
| Spatial | Cutting assembly is situated upstream of the agitation vat | Sensing probes are mounted adjacent to the digestion compartment |
| Data | Pulverizer status signal is transmitted to the master controller | Diagnostic metrics are communicated to the centralized console |
| Material | Chopped bio-waste is conveyed into the blending vessel | Bio-degradable matter enters the unit and undergoes transformation into soil condition |

### Subsystem 2 — Interactions

| Type | With Subsystem 1 | With Subsystem 3 |
|---|---|---|
| Spatial | Agitation compartment is positioned downstream from the shredding machine | Receptacle is placed following the blending tank |
| Data | Blending operation are managed via the central control module | Thermal and humidity reading are relayed from internal probes to the processing unit |
| Material | Shredded refuse moves into the agitation vessel | Matured product are stored in the compost container |

### Subsystem 3 — Interactions

| Type | With Subsystem 1 | With Subsystem 2 |
|---|---|---|
| Spatial | Tracking hardware is integrated alongside the intake hopper | Diagnostic sensors are installed in close proximity to the agitation tanks |
| Data | Monitored parameter are governed by the primary circuit | Heat levels and moisture content are measured using embedded detectors |
| Material | Raw organic matter is fed toward the main processing assembly | Yielded compost advances from the mixing chamber into the retrieval area |