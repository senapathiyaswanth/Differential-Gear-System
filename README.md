<h1 align="center">Differential Gear System</h1>

<p align="center">
  <b>Design, analysis and fabrication of a straight bevel gear differential</b><br>
  21MHC302J – Design and Analysis of Machine Elements<br>
  Department of Mechatronics Engineering, SRM Institute of Science and Technology, Kattankulathur
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Gears-Straight%20Bevel-1f6feb" alt="Straight bevel gears">
  <img src="https://img.shields.io/badge/Module-1.5%20mm-1f6feb" alt="Module 1.5 mm">
  <img src="https://img.shields.io/badge/Reduction-5%20%3A%201-1f6feb" alt="Reduction 5:1">
  <img src="https://img.shields.io/badge/Design%20Standard-PSG%20Design%20Data%20Book-2ea44f" alt="PSG Design Data Book">
  <img src="https://img.shields.io/badge/Material-PLA%20(3D%20printed)-6e7781" alt="PLA">
</p>

<p align="center">
  <img src="Images/00_Printed_Model_Photo.jpg" width="49%" alt="Fabricated 3D-printed differential">
  <img src="Images/01_Assembly_Render.png" width="41%" alt="CAD assembly">
</p>

<p align="center">
  <img src="Images/assembly_preview.gif" width="82%" alt="Assembly sequence">
</p>

<p align="center">
  <a href="Video/Assembly_Animation.mp4"><b>Assembly animation (1080p)</b></a> &nbsp;·&nbsp;
  <a href="Video/Working_Demo_Real_Model.mp4"><b>Fabricated model in operation</b></a> &nbsp;·&nbsp;
  <a href="Report/Differential_Gear_System_Report.pdf"><b>Full design report (PDF)</b></a>
</p>

---

## Contents

1. [Project Overview](#1-project-overview)
2. [The Engineering Problem](#2-the-engineering-problem)
3. [System Architecture](#3-system-architecture)
4. [Working Principle](#4-working-principle)
5. [Design Data and Assumptions](#5-design-data-and-assumptions)
6. [Design Calculations](#6-design-calculations)
7. [Gear Parameter Summary](#7-gear-parameter-summary)
8. [Strength Verification](#8-strength-verification)
9. [Results and Observations](#9-results-and-observations)
10. [CAD Model and Fabrication](#10-cad-model-and-fabrication)
11. [Repository Structure](#11-repository-structure)
12. [Conclusion](#12-conclusion)
13. [References](#13-references)
14. [Team](#14-team)

---

## 1. Project Overview

This project takes the differential, one of the most important mechanisms in an automotive drivetrain, from first principles to a working physical model. The complete gear train was designed using the bevel gear relations of the **PSG Design Data Book (Chapter 8)**, every gear was verified for bending strength with the **Lewis equation**, and the full assembly was modelled in CAD and fabricated by **3D printing in PLA**.

The result is a compact two-stage drive: a **10-tooth pinion** drives a **50-tooth bevel gear** for a **5 : 1 speed reduction**, and a set of four **20-tooth bevel gears** inside the differential cage divides the output equally between two wheels while allowing them to rotate at different speeds.

| Key figure | Value |
|---|---|
| Overall reduction (input : cage) | 5 : 1 |
| Gear standard | Straight bevel, module 1.5 mm, pressure angle 20°, shaft angle 90° |
| Output speed at 60 rpm input | 12 rpm per wheel (straight-line motion) |
| Torque per wheel at 0.1 N·m input | 0.2375 N·m |
| Minimum safety ratio (Fs / Ft) | 2.01 (pinion) |
| Maximum permissible input torque | 0.201 N·m (1.265 W at 60 rpm) |
| Printed parts | 12 unique parts, 17 components in the assembly |

---

## 2. The Engineering Problem

When a vehicle takes a corner, its two driven wheels travel along arcs of different radii. The outer wheel covers a longer distance than the inner wheel in the same time, so it must rotate faster. If both wheels were locked to a single axle, one of them would be forced to slip against the ground, causing tyre wear, loss of traction and poor handling.

A **differential** solves this. It transmits power from a single input shaft to two output shafts, divides the torque equally between them, and still allows the two outputs to rotate at different speeds whenever the path demands it. The objective of this project was to:

1. Determine the gear ratio, pitch diameters, module, circular pitch and outside diameters of the bevel gears.
2. Determine the cone distance, face width and tooth proportions as per the PSG Design Data Book.
3. Determine the speed, torque and power at each stage of the drive, with and without losses.
4. Verify the tooth strength of every gear with the Lewis equation and establish the safe input torque.
5. Demonstrate how the differential allows the two wheels to rotate at different speeds.

---

## 3. System Architecture

The drive is arranged in two stages.

**Stage 1 – Right-angle reduction.** The input shaft carries a 10-tooth straight bevel pinion that meshes at 90° with a 50-tooth bevel gear. This stage reduces the speed five times and multiplies the torque accordingly.

**Stage 2 – Differential.** The 50-tooth bevel gear is integral with the differential cage. Two pins pass through the cage and carry two 20-tooth planet gears. The planet gears mesh with two 20-tooth side gears, one fixed to each wheel shaft.

<p align="center">
  <img src="Images/02_Colour_Coded_Assembly.png" width="32%" alt="Colour-coded assembly">
  <img src="Images/03_Exploded_View.png" width="32%" alt="Exploded view">
  <img src="Images/04_Top_View.png" width="32%" alt="Top view">
</p>
<p align="center"><sub>Colour key: red – input shaft and pinion · blue – 50T bevel gear and cage · yellow – planet gears · orange – side gear · black – wheels · grey – frame and bearing caps</sub></p>

| Component | Specification | Part file |
|---|---|---|
| Pinion gear | Straight bevel, 10 teeth, on the input shaft | `Drive Axle` |
| Bevel gear | Straight bevel, 50 teeth, integral with the differential cage | `Big Gear` |
| Planet gears | 2 × straight bevel, 20 teeth, on pins in the cage | `Gear_Print_2` |
| Side gears | 2 × straight bevel, 20 teeth, one on each wheel shaft | `Small Gear`, `Left Wheel` |
| Gear system | Module 1.5 mm, pressure angle 20°, shaft angle 90° | – |
| Planet pins and retainers | 2 pins, 4 C-clips | `Rod_Print_2`, `C Clip_Print_4` |
| Wheels | 2 × Ø50 mm | `Left Wheel`, `Right Wheel` |
| Frame | Base with three bearing caps | `Base`, `Base Cap 1/2/3` |
| Material | PLA, fused deposition 3D printing | – |

---

## 4. Working Principle

**Straight-line motion.** When the input shaft rotates, the pinion drives the bevel gear and the cage at one fifth of the input speed. If both wheels meet the same resistance, the planet gears do not rotate on their pins. They act as a rigid link, carrying both side gears around with the cage, and both wheels rotate at the cage speed.

**Cornering.** When one wheel is slowed, the planet gears begin to rotate on their pins. As they roll around the slower side gear, they drive the opposite side gear faster by exactly the same amount. The fundamental kinematic relation of the differential is:

$$n_L + n_R = 2\,n_2$$

where $n_2$ is the cage speed and $n_L$, $n_R$ are the wheel speeds. Because the four differential gears are identical, the torque is always divided equally between the two wheels:

$$T_L = T_R = \frac{T_2}{2}$$

---

## 5. Design Data and Assumptions

| Parameter | Symbol | Value |
|---|---|---|
| Teeth on pinion / bevel gear | $z_1$ / $z_2$ | 10 / 50 |
| Teeth on side / planet gears | $z_3$ = $z_4$ | 20 |
| Module | $m$ | 1.5 mm |
| Pressure angle | $\alpha$ | 20° |
| Shaft angle | $\Sigma$ | 90° |
| Face width, pinion and bevel gear | $b_{12}$ | 5 mm |
| Face width, side and planet gears | $b_{34}$ | 6 mm |
| Input speed | $n_1$ | 60 rpm (assumed) |
| Input torque | $T_1$ | 0.1 N·m (assumed, manual input) |
| Mesh efficiency | $\eta$ | 0.95 (assumed) |
| Allowable bending stress, printed PLA | $[\sigma_b]$ | 20 N/mm² (assumed; PLA is not listed in the data book) |

All formulae are taken from the PSG Design Data Book, Chapter 8 (bevel gears: pages 8.38, 8.39 and 8.52; form factor: Table 40, page 8.53).

---

## 6. Design Calculations

### 6.1 Gear ratio

$$i_1 = \frac{z_2}{z_1} = \frac{50}{10} = 5 \qquad\qquad i_2 = \frac{z_4}{z_3} = \frac{20}{20} = 1$$

### 6.2 Pitch cone angles (PSG 8.39)

$$\delta_1 = \tan^{-1}\left(\frac{1}{i_1}\right) = \tan^{-1}\left(\frac{1}{5}\right) = 11.31^\circ \qquad \delta_2 = 90^\circ - 11.31^\circ = 78.69^\circ$$

$$\delta_3 = \tan^{-1}\left(\frac{z_3}{z_4}\right) = \tan^{-1}(1) = 45^\circ$$

### 6.3 Pitch diameters (PSG 8.38)

$$d_1 = m z_1 = 1.5 \times 10 = 15.0\ \text{mm} \qquad d_2 = 1.5 \times 50 = 75.0\ \text{mm} \qquad d_3 = d_4 = 1.5 \times 20 = 30.0\ \text{mm}$$

The pitch ratio $d_2 / d_1 = 75 / 15 = 5$ confirms the gear ratio $i_1$.

### 6.4 Module verification from the measured outside diameter (PSG 8.38)

$$m = \frac{d_{a2}}{z_2 + 2\cos\delta_2} = \frac{75.59}{50 + 2\cos 78.69^\circ} = 1.500\ \text{mm} \approx 1.5\ \text{mm (standard)}$$

### 6.5 Circular pitch and tooth thickness

$$p = \pi m = \pi \times 1.5 = 4.712\ \text{mm} \qquad s = \frac{p}{2} = 2.356\ \text{mm}$$

### 6.6 Cone distance (PSG 8.38)

The shafts intersect at 90°, so the cone distance replaces the centre distance used for parallel-axis gears.

$$R_{12} = 0.5\,m\sqrt{z_1^2 + z_2^2} = 0.5 \times 1.5 \times \sqrt{10^2 + 50^2} = 38.24\ \text{mm}$$

$$R_{34} = 0.5 \times 1.5 \times \sqrt{20^2 + 20^2} = 21.21\ \text{mm}$$

### 6.7 Face width (PSG 8.38: b ≈ 0.3 R or 10 m, whichever is smaller)

$$b_{max,12} = 0.3\,R_{12} = 0.3 \times 38.24 = 11.47\ \text{mm} \quad (10m = 15\ \text{mm, so } 0.3R \text{ governs})$$

Used $b_{12}$ = 5 mm ≤ 11.47 mm – **acceptable**.

$$b_{max,34} = 0.3 \times 21.21 = 6.36\ \text{mm}$$

Used $b_{34}$ = 6 mm ≤ 6.36 mm – **acceptable**.

### 6.8 Tooth proportions (PSG 8.39, straight bevel: f₀ = 1, c = 0.2 m)

| Quantity | Formula | Value |
|---|---|---|
| Addendum | $h_a = m$ | 1.50 mm |
| Dedendum | $h_f = 1.2\,m$ | 1.80 mm |
| Whole depth | $h = h_a + h_f$ | 3.30 mm |
| Working depth | $h_w = 2\,m$ | 3.00 mm |
| Addendum angle | $\tan\theta_a = m f_0 / R = 1.5 / 38.24$ | 2.25° |
| Dedendum angle | $\tan\theta_f = m(f_0 + c) / R = 1.8 / 38.24$ | 2.69° |

### 6.9 Outside and root diameters

$$d_{a} = m\,(z + 2\cos\delta) \qquad\qquad d_f = d - 2\,h_f\cos\delta$$

| Gear | Outside diameter $d_a$ | Root diameter $d_f$ |
|---|---|---|
| Pinion | 1.5 (10 + 2 cos 11.31°) = **17.94 mm** | 15 − 2 × 1.8 × cos 11.31° = **11.47 mm** |
| Bevel gear | 1.5 (50 + 2 cos 78.69°) = **75.59 mm** | 75 − 2 × 1.8 × cos 78.69° = **74.29 mm** |
| Side / planet gear | 1.5 (20 + 2 cos 45°) = **32.12 mm** | 30 − 2 × 1.8 × cos 45° = **27.45 mm** |

### 6.10 Virtual number of teeth and undercut check (PSG 8.38, 8.39)

$$z_{v1} = \frac{z_1}{\cos\delta_1} = \frac{10}{\cos 11.31^\circ} = 10.20 \qquad z_{v2} = \frac{50}{\cos 78.69^\circ} = 255.0 \qquad z_{v3} = \frac{20}{\cos 45^\circ} = 28.28$$

$$Z_u = \frac{2\,X\cos\delta_1}{\sin^2\alpha} = \frac{2 \times 1 \times \cos 11.31^\circ}{\sin^2 20^\circ} = 16.77 \qquad z_{v,min} = 18$$

The pinion has 10 teeth, fewer than $Z_u$ = 16.8, so a full-height standard tooth would be undercut. The pinion in the model is therefore **tip-shortened** (measured $d_{a1}$ = 16.36 mm against 17.94 mm for a standard tooth). The side and planet gears ($z_v$ = 28.3 > 18) are free of undercut.

### 6.11 Speed

$$n_2 = \frac{n_1}{i_1} = \frac{60}{5} = 12\ \text{rpm} \qquad \omega_1 = \frac{2\pi n_1}{60} = 6.283\ \text{rad/s} \qquad v = \frac{\pi d_1 n_1}{60\,000} = 0.0471\ \text{m/s}$$

### 6.12 Torque and power

| Quantity | Calculation | Value |
|---|---|---|
| Input power | $P_1 = T_1\,\omega_1 = 0.1 \times 6.283$ | 0.628 W |
| Output torque, ideal | $T_{2,ideal} = T_1\,i_1 = 0.1 \times 5$ | 0.500 N·m |
| Output torque, with losses | $T_2 = T_1\,i_1\,\eta = 0.1 \times 5 \times 0.95$ | 0.475 N·m |
| Output power | $P_2 = P_1\,\eta = 0.628 \times 0.95$ | 0.597 W |

### 6.13 Differential torque split and cornering

$$T_L = T_R = \frac{T_2}{2} = \frac{0.475}{2} = 0.2375\ \text{N·m}$$

For a speed difference of Δn = 4 rpm during a turn:

$$n_L = n_2 + \frac{\Delta n}{2} = 14\ \text{rpm} \qquad n_R = n_2 - \frac{\Delta n}{2} = 10\ \text{rpm}$$

The sum $n_L + n_R$ = 24 rpm = $2\,n_2$, as required by the differential relation.

---

## 7. Gear Parameter Summary

| Parameter | Pinion | Bevel gear | Side / planet gear |
|---|---|---|---|
| Number of teeth, z | 10 | 50 | 20 |
| Module, m (mm) | 1.5 | 1.5 | 1.5 |
| Pitch cone angle, δ (°) | 11.31 | 78.69 | 45.00 |
| Pitch diameter, d (mm) | 15.00 | 75.00 | 30.00 |
| Circular pitch, p (mm) | 4.712 | 4.712 | 4.712 |
| Outside diameter, dₐ (mm) | 17.94 | 75.59 | 32.12 |
| Root diameter, d_f (mm) | 11.47 | 74.29 | 27.45 |
| Cone distance, R (mm) | 38.24 | 38.24 | 21.21 |
| Face width, b (mm) | 5 | 5 | 6 |
| Virtual number of teeth, z_v | 10.20 | 254.95 | 28.28 |
| Speed (rpm) | 60 | 12 | 12 (straight-line) |
| Torque (N·m) | 0.100 | 0.475 | 0.2375 per wheel |

---

## 8. Strength Verification

The beam strength of each gear is calculated with the **Lewis equation for bevel gears** (PSG 8.52) and compared with the tangential load transmitted by the teeth. The form factor $Y$ is read from Table 40 (PSG 8.53) at the virtual number of teeth. A gear is safe when its beam strength $F_s$ is not less than the transmitted load $F_t$.

$$F_s = [\sigma_b]\; b\; Y\; m \left(1 - \frac{b}{R}\right) \qquad\qquad F_t = \frac{2T}{d}$$

### 8.1 Form factors (Table 40, linear interpolation)

$$Y_1 = 0.201 + (0.226 - 0.201)\frac{10.20 - 10}{11 - 10} = 0.206$$

$$Y_3 = 0.352 + (0.355 - 0.352)\frac{28.28 - 28}{29 - 28} = 0.353$$

$$Y_2 = 0.463 + (0.471 - 0.463)\frac{254.95 - 200}{300 - 200} = 0.467$$

### 8.2 Pinion (critical gear)

$$F_s = 20 \times 5 \times 0.206 \times 1.5 \times \left(1 - \frac{5}{38.24}\right) = 26.85\ \text{N}$$

$$F_t = \frac{2T_1}{d_1} = \frac{2 \times 100}{15} = 13.33\ \text{N}$$

$F_s$ = 26.85 N ≥ $F_t$ = 13.33 N, so the pinion is **safe**.

### 8.3 All gears

| Gear | z_v | Y | F_t (N) | F_s (N) | F_s / F_t | Result |
|---|---|---|---|---|---|---|
| Pinion | 10.2 | 0.206 | 13.33 | 26.85 | **2.01** | Safe |
| Bevel gear | 255.0 | 0.467 | 12.67 | 60.94 | 4.81 | Safe |
| Side gear | 28.3 | 0.353 | 7.92 | 45.55 | 5.75 | Safe |
| Planet gear | 28.3 | 0.353 | 7.92 | 45.55 | 5.75 | Safe |

For the side and planet gears, the torque on each side gear is shared by the two planet gears, so $F_t = 2T_L / (d_3 \times 2)$.

### 8.4 Maximum permissible input torque and power

Setting $F_t = F_s$ for the weakest gear (the pinion):

$$T_{1,max} = \frac{F_s\,d_1}{2} = \frac{26.85 \times 15}{2} = 201.4\ \text{N·mm} = 0.201\ \text{N·m}$$

$$P_{max} = T_{1,max}\,\omega_1 = 0.201 \times 6.283 = 1.265\ \text{W at 60 rpm}$$

| Load case | Input torque (N·m) | Pinion F_t (N) | Pinion F_s (N) | Status |
|---|---|---|---|---|
| Normal operation (assumed) | 0.100 | 13.33 | 26.85 | Safe |
| Maximum permissible | 0.201 | 26.85 | 26.85 | Limit |

---

## 9. Results and Observations

| Parameter | Result |
|---|---|
| Gear ratio (pinion : bevel gear) | 5 : 1 |
| Gear ratio (side gear : planet gear) | 1 : 1 |
| Module / pressure angle | 1.5 mm / 20° |
| Pitch diameters d₁ / d₂ / d₃ | 15.0 / 75.0 / 30.0 mm |
| Outside diameters dₐ₁ / dₐ₂ / dₐ₃ | 17.94 / 75.59 / 32.12 mm |
| Root diameters d_f1 / d_f2 / d_f3 | 11.47 / 74.29 / 27.45 mm |
| Circular pitch | 4.712 mm |
| Cone distance R₁₂ / R₃₄ | 38.24 / 21.21 mm |
| Wheel speed at 60 rpm input | 12 rpm |
| Output torque at 0.1 N·m input (with losses) | 0.475 N·m |
| Torque per wheel | 0.2375 N·m |
| Lowest strength ratio F_s / F_t | 2.01 (pinion) |
| Maximum permissible input torque / power | 0.201 N·m / 1.265 W |

**Key observations**

- **Measured dimensions agree with the standard.** The outside diameters of the bevel gear (75.59 mm) and the side and planet gears (32.12 mm) match the calculated values, confirming the standard module of 1.5 mm.
- **The pinion teeth are deliberately shortened.** The pinion tip diameter is 16.36 mm against 17.94 mm for a standard tooth. With only 10 teeth (below $Z_u$ = 16.8), a full-height tooth would be undercut.
- **Face widths are within the recommended limit.** b = 5 mm and 6 mm are below 0.3 R (11.47 mm and 6.36 mm respectively).
- **The pinion is the critical gear.** It has the smallest form factor and carries the highest tooth load, so it alone sets the maximum input torque of 0.201 N·m.

---

## 10. CAD Model and Fabrication

All parts were modelled in CAD, assembled to verify meshing and clearances, and printed in PLA. The assembly comprises 12 unique printed parts and 17 components in total.

<p align="center">
  <img src="Images/Parts/00_All_Parts_Overview.png" width="96%" alt="All printed parts">
</p>

| # | Part file | Qty | Function | Envelope (mm) |
|---|---|---|---|---|
| 01 | `Base.stl` | 1 | Frame supporting the input and wheel shafts | 88.6 × 84.0 × 45.0 |
| 02 | `Base Cap 1.stl` | 1 | Bearing cap, wheel shaft | 22.0 × 9.0 × 9.9 |
| 03 | `Base Cap 2.stl` | 1 | Bearing cap, wheel shaft | 22.0 × 9.0 × 9.9 |
| 04 | `Base Cap 3.stl` | 1 | Bearing cap, input shaft | 30.0 × 22.0 × 9.9 |
| 05 | `Big Gear.stl` | 1 | 50T bevel gear with integral differential cage | 75.6 × 41.1 × 75.5 |
| 06 | `Small Gear.stl` | 1 | 20T side gear | 32.1 × 15.6 × 32.1 |
| 07 | `Gear_Print_2.stl` | 2 | 20T planet gear | 32.1 × 32.1 × 7.0 |
| 08 | `Left Wheel.stl` | 1 | Wheel with integral 20T side gear | 50.0 × 53.5 × 50.0 |
| 09 | `Right Wheel.stl` | 1 | Wheel with shaft | 50.0 × 42.9 × 50.0 |
| 10 | `Drive Axle.stl` | 1 | Input shaft with 10T pinion | 72.6 × 15.8 × 30.2 |
| 11 | `Rod_Print_2.stl` | 2 | Planet gear pin | 10.0 × 10.0 × 20.4 |
| 12 | `C Clip_Print_4.stl` | 4 | Retaining clip for the planet pins | 12.9 × 14.8 × 3.7 |

Individual part images are available in [Images/Parts](Images/Parts).

**Assembly sequence**

1. Place the base frame.
2. Fit the two planet gears into the cage of the 50T bevel gear and insert the two planet pins.
3. Secure each pin with two C-clips.
4. Place the side gear inside the cage and insert the right wheel shaft through the bevel gear hub into the side gear.
5. Insert the left wheel, with its integral side gear, from the opposite side.
6. Lower the differential sub-assembly into the base and install the input shaft so that the pinion meshes with the bevel gear.
7. Fit the three bearing caps.

<p align="center">
  <img src="Images/05_Front_View.png" width="40%" alt="Front view">
  <img src="Images/06_Print_Plates.jpg" width="56%" alt="Parts arranged on the print plates">
</p>

---

## 11. Repository Structure

```
Differential-Gear-System/
├── Report/
│   └── Differential_Gear_System_Report.pdf     Complete design report
├── STL/                                        12 printable part files
├── STEP/                                       12 part models + full assembly (17 components)
│   └── Differential_Gear_System_Assembly.step
├── Images/
│   ├── 00_Printed_Model_Photo.jpg              Fabricated model
│   ├── 01 … 05                                 CAD renders (assembly, colour-coded, exploded, top, front)
│   ├── 06_Print_Plates.jpg                     Parts arranged for printing
│   ├── assembly_preview.gif                    Animated assembly preview
│   └── Parts/                                  One image per part + overview sheet
└── Video/
    ├── Assembly_Animation.mp4                  Assembly and operation animation
    └── Working_Demo_Real_Model.mp4             Fabricated model in operation
```

The STEP files open in any CAD package (SolidWorks, Fusion 360, CATIA, Onshape, FreeCAD).

---

## 12. Conclusion

A 10-tooth pinion driving a 50-tooth bevel gear provides a 5 : 1 reduction, and the four 20-tooth side and planet gears divide the output torque equally between the wheels while allowing them to rotate at different speeds. All gears use the standard module of 1.5 mm with a 20° pressure angle, and the calculated outside diameters agree with the fabricated model. By the PSG Design Data Book method, every gear is safe under the design load; the pinion is the critical member and limits the input torque to 0.201 N·m (1.27 W at 60 rpm).

The project applied the following programme outcomes:

- **PO-1 Engineering Knowledge** – gear ratio, bevel gear geometry and Lewis strength relations.
- **PO-2 Problem Analysis** – verification of the measured gear dimensions and tooth strength against the PSG Design Data Book.
- **PO-3 Design / Development of Solutions** – design of the gear train of a working differential and determination of its safe input torque.
- **PO-8 Individual and Collaborative Teamwork** – design, fabrication and documentation completed as a two-member team.

---

## 13. References

1. PSG College of Technology, *Design Data: Data Book of Engineers*, Chapter 8 – Gears (bevel gears: pp. 8.38, 8.39, 8.52; form factor: Table 40, p. 8.53).
2. Complete design report: [Report/Differential_Gear_System_Report.pdf](Report/Differential_Gear_System_Report.pdf).

---

## 14. Team

| Name | Register number |
|---|---|
| Senapathi Yaswanth | RA2411018010017 |
| P V Raghavesh | RA2411018010004 |

Department of Mechatronics Engineering, SRM Institute of Science and Technology, Kattankulathur – 603 203.<br>
Course: 21MHC302J – Design and Analysis of Machine Elements · November 2026.
