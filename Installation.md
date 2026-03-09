<html>
<body>
<!--StartFragment--><html><head></head><body><p>Below is a <strong>GitHub-wiki style documentation page</strong> with diagrams and visuals explaining the <strong>parts, assembly, and installation of an Electric Rollerblade</strong>. You can copy this directly into a <strong>GitHub Wiki or README</strong>.</p><hr><h1>Electric Rollerblade — Components &amp; Assembly Guide</h1><p>An <strong>Electric Rollerblade</strong> is a powered inline skate that integrates a <strong>brushless hub motor, battery pack, and motor controller</strong> into a standard rollerblade frame. The system converts stored electrical energy into mechanical rotation to propel the skater forward.</p><p>Typical performance targets:</p>
Spec | Value
-- | --
Motor Power | 250–500W
Battery | 24–36V Lithium-ion
Top Speed | 20–30 km/h
Range | 8–15 km
Wheel Size | 90–110mm

<hr><h1>10. Testing Procedure</h1><p>Before riding:</p><h3>Electrical Test</h3><ul><li><p>Verify battery voltage</p></li><li><p>Confirm correct phase wiring</p></li><li><p>Test throttle response</p></li></ul><h3>Mechanical Test</h3><ul><li><p>Check wheel alignment</p></li><li><p>Ensure axle tightness</p></li><li><p>Verify motor clearance</p></li></ul><h3>Ride Test</h3><p>Start at <strong>low power mode</strong> and gradually increase speed.</p><hr><h1>11. Future Improvements</h1><p>Possible upgrades:</p><ul><li><p>Regenerative braking</p></li><li><p>Swappable batteries</p></li><li><p>Smartphone control app</p></li><li><p>GPS tracking</p></li><li><p>Integrated lighting</p></li></ul><hr><p>✅ <strong>Result:</strong><br>A portable electric personal mobility device capable of commuting speeds while maintaining the maneuverability of inline skates.</p><hr><p>If you'd like, I can also create:</p><ul><li><p><strong>3D CAD design diagrams for the rollerblade frame</strong></p></li><li><p><strong>Animated assembly GIFs for each step</strong></p></li><li><p><strong>A full GitHub project structure (README + docs + hardware folder)</strong></p></li><li><p><strong>A realistic DIY build using off-the-shelf parts (~$350)</strong>.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>Below is a **GitHub-wiki style documentation page** with diagrams and visuals explaining the **parts, assembly, and installation of an Electric Rollerblade**. You can copy this directly into a **GitHub Wiki or README**.

---

# Electric Rollerblade — Components & Assembly Guide

An **Electric Rollerblade** is a powered inline skate that integrates a **brushless hub motor, battery pack, and motor controller** into a standard rollerblade frame. The system converts stored electrical energy into mechanical rotation to propel the skater forward.

Typical performance targets:

| Spec        | Value              |
| ----------- | ------------------ |
| Motor Power | 250–500W           |
| Battery     | 24–36V Lithium-ion |
| Top Speed   | 20–30 km/h         |
| Range       | 8–15 km            |
| Wheel Size  | 90–110mm           |

The system is composed of **four major subsystems**:

1. Mechanical skate structure
2. Motor drive system
3. Battery & power electronics
4. Control interface

---

# 1. Anatomy of a Rollerblade

A standard inline skate consists of the following parts:

| Part      | Function                                       |
| --------- | ---------------------------------------------- |
| Boot      | Holds the foot and provides ankle support      |
| Frame     | Aluminum or composite structure holding wheels |
| Wheels    | Polyurethane wheels used for rolling           |
| Bearings  | Allow wheels to rotate smoothly                |
| Axles     | Connect wheels to the frame                    |
| Brake pad | Rear mechanical braking system                 |

For electric conversion, one of the wheels is replaced with a **motorized wheel**.

---

# 2. Electric Rollerblade System Overview

The electric drive system includes:

* Brushless hub motor
* Motor controller (ESC)
* Lithium battery pack
* Wireless throttle
* Wiring harness

These components work together to convert battery power into motion. The battery sends power to the controller, which regulates current delivered to the motor. ([[jsr.org](https://www.jsr.org/hs/index.php/path/article/download/3580/1537?utm_source=chatgpt.com)][1])

---

# 3. Hub Motor Structure

![Image](https://www.portescap.com/-/media/project/automation-specialty/portescap/portescap/whitepapers/hub-motor-design-considerations-for-electric-bicycles/fig4_en.jpg?h=1068\&hash=BE4A79D7D2E15792F1FB50DF62196AB2\&iar=0\&rev=3caad4e7be4e4ab59667447fdb90a475\&w=1968)

![Image](https://cdn4.explainthatstuff.com/razor-hub-motor-huang-patent1.png)

A **hub motor** is installed inside the wheel itself.

Main components:

| Component         | Function                                   |
| ----------------- | ------------------------------------------ |
| Rotor             | Rotating outer shell attached to the wheel |
| Stator            | Stationary coil windings                   |
| Permanent magnets | Produce magnetic field                     |
| Bearings          | Allow smooth rotation                      |
| Motor shaft       | Mounts to frame                            |

When current flows through the stator coils, magnetic forces cause the rotor to spin, turning the wheel. ([[obrieneskate.com](https://obrieneskate.com/electric-skateboard-terms-explained/?utm_source=chatgpt.com)][2])

---

# 4. Electrical Wiring System

![Image](https://cdn.shopify.com/s/files/1/0587/4388/1779/files/wiring_harness_600x600.png?v=1748487391)

![Image](https://cdn.shopify.com/s/files/1/0714/3581/3182/files/1_eb53fa85-f559-4fb4-a4cb-eb600176b03f_600x600.png?v=1749108224)

The wiring architecture is similar to electric bikes or skateboards.

Basic wiring layout:

```
Battery
   │
   │
Controller (ESC)
   │
   ├── Hall Sensor Wires
   └── 3 Phase Motor Wires
            │
         Hub Motor
```

Key wiring components:

| Wire                  | Purpose                 |
| --------------------- | ----------------------- |
| Red / Black           | Battery power           |
| Yellow / Green / Blue | Motor phase wires       |
| Hall sensor wires     | Rotor position feedback |
| Throttle signal       | Speed control           |

Proper wiring ensures efficient motor control and prevents overheating or motor jitter. ([[wiringtrust.com](https://www.wiringtrust.com/brushless-hub-motor-wiring-diagram/?utm_source=chatgpt.com)][3])

---

# 5. Battery Pack Construction

Lithium-ion batteries (usually **18650 cells**) power the system.

Typical configuration:

```
10S battery pack
(36V nominal)
```

### Required Components

* 18650 lithium cells
* Battery Management System (BMS)
* Nickel strips
* Spot welder
* Heat shrink

### Assembly Steps

1. Arrange cells into a **10-series configuration**.
2. Spot weld nickel strips connecting the cells.
3. Attach the **BMS board**.
4. Add insulation and heat-shrink wrapping.
5. Install battery enclosure.

Typical capacity:

```
36V
6–10Ah
≈ 200–350Wh
```

---

# 6. Mechanical Installation

## Step 1 — Remove Existing Wheel

Tools required:

* Allen key
* Skate axle wrench

Procedure:

1. Remove the axle bolt.
2. Pull the wheel from the frame.
3. Keep the bearings and spacers.

---

## Step 2 — Install Hub Motor Wheel

1. Align the **motor axle** with the skate frame.
2. Route the motor cable through the frame.
3. Insert the axle bolt.
4. Tighten securely.

The motor should spin freely when powered.

---

## Step 3 — Install Battery Pack

Battery placement options:

| Location         | Advantage       |
| ---------------- | --------------- |
| Heel of boot     | Balanced weight |
| Frame mounted    | Easier cooling  |
| Backpack battery | Lightest skates |

Attach battery using:

* Aluminum enclosure
* 3D printed mount
* Rubber vibration dampers

---

## Step 4 — Install Motor Controller

The ESC (Electronic Speed Controller) regulates motor power.

Mounting steps:

1. Attach ESC inside a **sealed enclosure**
2. Connect motor wires
3. Connect battery leads
4. Install throttle receiver

Ensure airflow for cooling.

---

# 7. Control System

Two control methods are common.

### Wireless Hand Remote

Similar to electric skateboards.

Controls:

* Throttle
* Brake
* Speed mode

Uses:

```
2.4 GHz receiver
```

---

### Foot Pressure Sensor (Advanced)

Uses:

* Pressure sensors
* Microcontroller
* IMU

The controller adjusts motor torque based on rider weight shifts.

---

# 8. Manufacturing Process

If producing electric rollerblades commercially, the following manufacturing workflow is recommended.

### Frame Production

Methods:

| Method                 | Use               |
| ---------------------- | ----------------- |
| CNC aluminum machining | Strong prototypes |
| Die casting            | Medium production |
| Injection molding      | Mass production   |

---

### Motor Manufacturing

Hub motor production requires:

* CNC motor housing
* Neodymium magnets
* Copper stator windings
* Precision bearings

These are typically outsourced to **motor manufacturers** due to complexity.

---

### Electronics Assembly

Steps:

1. Build battery packs
2. Assemble ESC board
3. Install waterproof connectors
4. Perform load testing

---

# 9. Safety Features

Essential protections:

| Safety Feature   | Purpose                    |
| ---------------- | -------------------------- |
| BMS protection   | Prevent battery overcharge |
| Thermal cutoff   | Prevent motor overheating  |
| Current limiting | Avoid controller damage    |
| Mechanical brake | Emergency stopping         |

---

# 10. Testing Procedure

Before riding:

### Electrical Test

* Verify battery voltage
* Confirm correct phase wiring
* Test throttle response

### Mechanical Test

* Check wheel alignment
* Ensure axle tightness
* Verify motor clearance

### Ride Test

Start at **low power mode** and gradually increase speed.

---

# 11. Future Improvements

Possible upgrades:

* Regenerative braking
* Swappable batteries
* Smartphone control app
* GPS tracking
* Integrated lighting

---

✅ **Result:**
A portable electric personal mobility device capable of commuting speeds while maintaining the maneuverability of inline skates.

---

If you'd like, I can also create:

* **3D CAD design diagrams for the rollerblade frame**
* **Animated assembly GIFs for each step**
* **A full GitHub project structure (README + docs + hardware folder)**
* **A realistic DIY build using off-the-shelf parts (~$350)**.

[1]: https://www.jsr.org/hs/index.php/path/article/download/3580/1537?utm_source=chatgpt.com "Volume 11 Issue 3 (2022)"
[2]: https://obrieneskate.com/electric-skateboard-terms-explained/?utm_source=chatgpt.com "Electric Skateboard Parts Explained (Motors, ESCs, Wheels & More) - O'Brien eSkate"
[3]: https://www.wiringtrust.com/brushless-hub-motor-wiring-diagram/?utm_source=chatgpt.com "Brushless Hub Motor Wiring Diagram » Wiring Diagram"