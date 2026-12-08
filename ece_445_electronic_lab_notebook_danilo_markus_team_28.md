# ECE 445 Electronic Lab Notebook — Fall 2026

**Author:** Danilo Markus (`dmarkus2`)

**Team:** Team 28 (Matia Choi, Danilo Markus, Nikola Plavsic)

**Project:** Live Camera and Time-of-Flight Telemetry for an Ant-Weight Combat Robot

**TA:** Shengkun Cui

## Entry 1 — September 18, 2026

### Objectives

* Define project scope, competition constraints, and initial mechanical architecture for the Design Document.

* Establish high-level mass budget and subsystem split across the team.

### Record of Work

* Reviewed the Fall 2026 ECE 445 Ant-Weight Battlebots competition rules \[1\] and National Robotics Challenge (NRC) ant-weight guidelines \[2\].

* **Initial System Constraints:**

  * Arena: $10\text{ ft} \times 10\text{ ft}$ plexiglass arena in the ECEB atrium.

  * Initial weight class limit: $< 2\text{ lb}$ ($908\text{ g}$). *(Note: later tightened to* $< 1\text{ lb}$ */* $453.592\text{ g}$ *for final verification.)*

  * Match duration: $120\text{ s}$ ($2\text{ min}$) continuous operation.

  * Telemetry & control: live $640 \times 480$ JPEG video at $\ge 20\text{ frames/s}$, four VL53L1X Time-of-Flight (ToF) sensors, and hardware link-loss motor cutoff within $500\text{ ms}$.

* **Team Role Split:**

  * **Danilo Markus:** Mechanical drivetrain, weapon assembly (rotor, shaft, bearings, forks), and load-bearing chassis structure.

  * **Nikola Plavsic:** Shared CAD, electronics packaging, cable routing, and system integration.

  * **Matia Choi:** Custom ESP32-S3 PCB, power electronics, camera/ToF interfacing, and driver station firmware/UI.

* **Initial Weapon Concept:** Proposed a horizontal $90\text{ mm}$ diameter, $8\text{ mm}$ thick PA-CF (carbon-fiber-reinforced nylon) spinning disk ($m = 60\text{ g}$) mounted $25\text{ mm}$ above the arena floor, driven by a brushless DC (BLDC) outrunner underneath.

* **Initial Energy Estimate (Horizontal Disk):**
  

  $$
  I = \frac{1}{2}mr^2 = \frac{1}{2}(0.060\text{ kg})(0.045\text{ m})^2 = 6.1 \times 10^{-5}\text{ kg}\cdot\text{m}^2
  $$

  $$
  E = \frac{1}{2}I\omega^2 \approx 48\text{ J} \quad \text{at } 12{,}000\text{ r/min}
  $$

* **Initial Mass Budget Estimate:** $581\text{ g}$ total (including $250\text{ g}$ PETG chassis/shell, $70\text{ g}$ for two N20 gearmotors, $20\text{ g}$ wheels, $32\text{ g}$ BLDC motor, $60\text{ g}$ weapon disk, $50\text{ g}$ 2S LiPo battery, and $99\text{ g}$ for PCB, sensors, ESC, and hardware).

## Entry 2 — September 22, 2026

### Objectives

* Finalize early mechanical concept sketches and drivetrain layout trade-offs.

### Record of Work

* Met with Matia and Nikola to align on component footprints before starting detailed CAD.

* Sketched early 2-wheel disk-bot layout (top and side elevation) showing rear-mounted camera mast, side-mounted drive wheels, and front-mounted weapon.

* **Two Wheels vs. Four Wheels Decision:** Selected a two-wheel differential drive layout with N20 gearmotors over a four-wheel drive to save mass, reduce H-bridge channel count (two channels instead of four), and simplify chassis packaging.

## Entry 3 — October 28, 2026

### Objectives

* Re-evaluate weapon orientation (horizontal vs. vertical spinner) and update mechanical architecture.

### Record of Work

* Researched lightweight combat robotics strategies (RioBotz Combot Tutorial \[3\]) and reviewed reference designs from the National Robotics Challenge (NRC) competition with Nikola—specifically a compact, "Batmobile"-style two-wheel vertical spinner with the weapon recessed between structural front guards.

* **Design Change — Horizontal Disk to Vertical Spinner:**

  * *Problem:* In lightweight, 3D-printed combat robotics, a horizontal disk relies on raw kinetic energy to shatter parts, which risks damaging our own 3D-printed frame and requires very high speed ($12{,}000\text{ r/min}$).

  * *Solution:* Inspired by the NRC reference layout, switched to a **vertical two-tooth spinning disk** positioned between two forward-facing **forks**, with the leading edge spinning upward.

  * *Justification:* Driving an opponent onto the forks and engaging the upward-spinning teeth lifts the opponent, breaks its traction, and flips it upside down—the most reliable victory mechanism in this weight class. The forks also shield the weapon assembly from side impacts.

## Entry 4 — November 6, 2026

### Objectives

* Perform engineering calculations for rotor inertia, bite, imbalance force, operating speed, floor clearance, and drivetrain speed for the Individual Progress Report.

* Verify initial camera streaming milestone on the bench.

### Record of Work

* **Camera Bench Milestone:** Verified first live benchtop video stream from the OV2640 camera module, achieving **$26.0\text{ FPS}$**—comfortably exceeding the $20\text{ FPS}$ project requirement.

* **Rotor Inertia & Stored Energy (**$m = 53\text{ g}$**,** $r = 45\text{ mm}$**):**
  

  $$
  I = \frac{1}{2}mr^2 = \frac{1}{2}(0.053\text{ kg})(0.045\text{ m})^2 = 5.37 \times 10^{-5}\text{ kg}\cdot\text{m}^2
  $$

  $$
  \omega = \frac{2\pi n}{60} = \frac{2\pi (6000\text{ r/min})}{60} = 628.3\text{ rad/s}
  $$

  $$
  E = \frac{1}{2}I\omega^2 = \frac{1}{2}(5.37 \times 10^{-5}\text{ kg}\cdot\text{m}^2)(628.3\text{ rad/s})^2 = 10.6\text{ J}
  $$

* **Drivetrain Top Speed:**

  * Selected Pololu 50:1 High-Power 6 V micro-metal N20 gearmotors (no-load speed $590\text{ r/min}$ at $6\text{ V}$) \[4\] with $D_w = 38\text{ mm}$ wheels.
    

    $$
    v = \frac{\pi D_w n}{60} = \frac{\pi (0.038\text{ m})(590\text{ r/min})}{60} = 1.17\text{ m/s}
    $$

  * At $1.17\text{ m/s}$, the robot crosses the $3.05\text{ m}$ ($10\text{ ft}$) arena in $2.6\text{ s}$, which is controllable over a live video feed.

* **Tooth Bite Analysis (**$N = 2$ **teeth,** $v_a = 1.17\text{ m/s}$**):**
  

  $$
  b = \frac{v_a \cdot 60}{n N} = \frac{(1.17\text{ m/s})(60)}{(6000\text{ r/min})(2)} = 5.9\text{ mm}
  $$

  * Set tooth height to $6\text{ mm}$ above a $39\text{ mm}$ body radius ($90\text{ mm}$ outer diameter). At $12{,}000\text{ r/min}$, bite drops to $2.9\text{ mm}$ (less than half the tooth height, causing scraping instead of hooking).

* **Rotor Imbalance Analysis (**$m_u = 0.1\text{ g}$ **at rim):**
  

  $$
  F_u = m_u r \omega^2 = (1 \times 10^{-4}\text{ kg})(0.045\text{ m})(628.3\text{ rad/s})^2 = 1.78\text{ N}
  $$

  * At $12{,}000\text{ r/min}$, $F_u$ rises to $7.11\text{ N}$, exceeding the robot's weight and causing violent hopping. Set $6000\text{ r/min}$ as the baseline safe operating speed and $0.1\text{ g}$ at the rim ($4.5\text{ g}\cdot\text{mm}$) as the balance target.

* **Floor Clearance Stack-up:**

  * Target floor gap $c = 2\text{ mm}$ sets shaft height $h = D/2 + c = 45\text{ mm} + 2\text{ mm} = 47\text{ mm}$.

  * Estimated tolerance stack-up: floor unevenness ($0.5\text{ mm}$), tire compression ($0.3\text{ mm}$), bearing-seat error ($0.2\text{ mm}$), rotor runout ($0.2\text{ mm}$) $\rightarrow$ worst-case loss $1.2\text{ mm}$ (leaving $0.8\text{ mm}$ clearance).

* **Weapon Motor & Spin-Up Estimate:**

  * Minimum motor $K_V$ on a 2S pack ($7.4\text{ V}$) at 80% loaded speed: $K_V \ge \frac{6000}{0.8 \times 7.4} = 1014\text{ r/min/V}$.

  * Spin-up time at $7.4\text{ V}$, $15\text{ A}$, and $\eta = 0.60$: $t = \frac{10.6\text{ J}}{(0.60)(7.4\text{ V})(15\text{ A})} = 0.16\text{ s} \ll 1.5\text{ s}$ requirement.

## Entry 5 — November 13, 2026

### Objectives

* Print and assemble Version 1.0 of the vertical-disk chassis on the Bambu Lab P1S.

* Evaluate mechanical fitment, wiring access, and weapon performance.

### Record of Work

* **Fabrication (Print 1 — White ABS Prototype):**

  * Printer: Enclosed Bambu Lab P1S on a smooth PEI build plate with tree supports.

  * Material: Switched from PETG to **white ABS** for the initial chassis/frame prototype due to availability, lower density, and better impact toughness than PLA.

  * Slicer settings: 4 outer perimeter walls, 30% rectilinear infill.

* **Architecture Simplification:** Ditched the belt-drive assembly from the earlier schematic in favor of direct-coupling the 2207 1800 KV BLDC outrunner to the vertical weapon axle to simplify alignment and reduce part count.

* **Debugging & Issues Identified in Print 1:**

  1. **Weapon teeth & forks:** Weapon teeth were too small and forward-facing forks were too short to reliably scoop and flip an opponent.

  2. **Fitment tolerances:** Wheel/gearmotor screw-clip tolerances did not align; temporarily secured with Gorilla Glue during bench testing.

  3. **Electronics protection & access:** Perimeter walls were too low to protect the PCB, sensor mounts were poorly positioned, and the battery was difficult to access.

  4. **Weight & infill:** 30% rectilinear infill added unnecessary mass and is prone to shear under impact.

## Entry 6 — November 20, 2026

### Objectives

* Redesign and fabricate Version 2.0 of the chassis and weapon to resolve all V1.0 shortcomings.

* Perform preliminary weight check prior to the Mock Presentation.

### Record of Work

* **Three-Print Chassis Evolution:**

  * **Print 1 (White ABS):** Initial functional prototype; revealed short forks, small weapon teeth, and low perimeter walls.

  * **Print 2 (Failed Intermediate Print):** Started printing the revised V2.0 geometry in white ABS, but the white ABS spool ran out halfway through and the printer switched to black PLA mid-print. Because ABS and PLA do not bond reliably at the layer interface and PLA is too brittle for structural impacts, this print was scrapped.

  * **Print 3 (Final Black ABS Chassis):** Successfully printed the complete V2.0 chassis in **black ABS** with **4 outer perimeter walls** and **20% triangular infill** (replacing 30% rectilinear infill to distribute impact forces evenly and improve stiffness-to-weight ratio). Inspected the bare chassis—verifying the raised perimeter walls, integrated ToF sensor pockets, lengthened forks, and side weapon-motor housing—before test-fitting the old white lid and transferring electronics.

* **Final Weapon & Lid Fabrication:**

  * Printed the enlarged two-tooth vertical spinner and updated top electronics lid in **orange PETG** (4 outer perimeter walls, 20% triangular infill) for higher impact resilience on the weapon and high visual contrast on the lid, along with orange decorative accents on the chassis and motor housing.

* **Pre-Mock Presentation Weight Check:**

  * Weighed the assembled prototype prior to the Mock Presentation using the mechanical Taylor dial scale at the UIUC ECEB Daily Byte Cafe. The scale read approximately **$14\text{ oz}$** ($\approx 397\text{ g}$), confirming we were safely below the $1\text{ lb}$ ($16\text{ oz}$ / $453.592\text{ g}$) weight limit before final calibration.

* **System-Level Hardware Changes Coordinated with Team:**

  * Upgraded battery from 2S LiPo to **3S LiPo** ($11.1\text{ V}$ nominal, $12.6\text{ V}$ full charge) for weapon speed headroom; updated drive drivers to dual DRV8874 H-bridges (`U701`/`U702`).

  * Documented PCB bring-up challenges for Mock Presentation (small solder pads bridging during reflow, initial wrong camera connector, and initial ESP32-S3 variant lacking sufficient memory).

## Entry 7 — December 2, 2026

### Objectives

* Conduct Final Demo and full-system verification of the completed V2.0 robot.

* Record final mass, telemetry, and safety verification results.

### Record of Work

* Completed Final Demo at 9:00 AM. *(Note: The Fall 2026 ECE 445 competition did not occur due to low enrollment, so verification was performed via controlled benchtop and closed-containment testing.)*

* **Verified Results (Mechanical, Power, & Safety):**

  * **Total Assembled Mass:** Measured **$413.903\text{ g}$** on a calibrated scale — **PASS** ($39.689\text{ g}$ margin below the $1\text{ lb}$ / $453.592\text{ g}$ limit).

  * **3D-Printed Frame & Chassis:** Visually inspected black ABS chassis/frame and orange PETG lid/weapon — **PASS**.

  * **Axle-Secured Weapon:** Verified orange PETG vertical spinner is mechanically secured to the axle and spins freely without rubbing — **PASS**.

  * **Battery-Powered PCB & Voltage:** Verified standalone operation on 3S LiPo without USB-C; UI telemetry confirmed battery voltage at **$12.15\text{ V}$** (well below the $16\text{ V}$ maximum) — **PASS**.

  * **Visible Power Indicator:** Verified on-board power LED is clearly visible when powered — **PASS**.

  * **Manual Safety Kill Switch:** Verified physical kill switch cuts motor rail power — **PASS**.

* **Driver Station & Telemetry Verification:**

  * Verified live $640 \times 480$ video stream ($21.8\text{ FPS}$ observed in UI capture), color-coded ToF proximity overlay (accuracy within $\pm 20\text{ mm}$), link latency ($18\text{ ms}$ observed in UI capture, well below $150\text{ ms}$ target), and wired gamepad (Nintendo controller) + keyboard control.

  * Verified hardware link-loss cutoff removes motor power within the $500\text{ ms}$ requirement when the Wi-Fi connection is dropped.

## Entry 8 — December 7, 2026

### Objectives

* Deliver Final Presentation and finalize sections of the Final Report.

### Record of Work

* Delivered Final Presentation at 9:00 AM covering overview, block diagram, PCB, UI, mechanical design/operation, and commercialization pitch (scaling the 1 lb impact-hardened platform into an agile sub-5 lb search-and-rescue micro-rover using carbon-fiber polymers and ultra-wide bandgap semiconductors).

* Cross-checked Final Report Section 1.2 (High-Level Requirements), Table 4 (Verification Summary), and Appendix A (R&V Table) against the Final Presentation Overview slide to ensure all 10 requirements match consistently.

* Drafted and updated Final Report sections:

  * **2.1.4 Weapon** (vertical spinner vs. horizontal disk; PETG vs. PA-CF).

  * **2.1.6 Mechanical** (Bambu Lab P1S, ABS/PETG, 4 walls, 20% triangular infill).

  * **2.1.7 Driver Station** (browser-based justification, wired Nintendo gamepad, quick-disarm, bandwidth controls).

  * **3.6–3.7 Verification & Competition Performance**.

  * **5.1 Accomplishments, 5.3 Future Work, and 5.6 Broader Impacts**.

## References

\[1\] V. Gruev, "Ant-weight, 3D printed Battlebots competition," ECE 445 course materials, Univ. of Illinois Urbana-Champaign, Fall 2026.

\[2\] National Robotics Challenge, "Robot combat: Ant weight class rules." \[Online\]. Available: https://www.thenrc.org/. Accessed: Sep. 18, 2026.

\[3\] M. A. Meggiolaro, "RioBotz combot tutorial," version 2.0, Pontifical Catholic Univ. of Rio de Janeiro, 2009.

\[4\] Pololu, "50:1 Micro Metal Gearmotor HP 6V," product specifications and FAQs. \[Online\]. Available: https://www.pololu.com/product/998/specs. Accessed: Nov. 6, 2026.

\[5\] IEEE, "IEEE Code of Ethics," IEEE Policies, sec. 7.8, Jun. 2020. \[Online\]. Available: https://www.ieee.org/about/corporate/governance/p7-8.html.