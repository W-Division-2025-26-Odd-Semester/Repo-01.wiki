# Motion and Adaption Selection  
Bubble Machine Prototype – Computation Sheet  
Author: Srujan A M P  

---

## 1. Mass Calculations

### 1.1 Mass of Gear (10 Teeth Gear)
Diameter = 4 cm  
Height = 1 cm  
Radius = 2 cm  
Density = 1.7 g/cm³  

Volume:
V = π r² h  
V = 3.142 × 2² × 1 = 12.568 cm³

Mass:
m = 12.568 × 1.7 = 21.365 g

---

### 1.2 Mass of Gear (20 Teeth)
Diameter = 8 cm  
Height = 1 cm  
Radius = 4 cm  
Density = 1.7 g/cm³  

Volume:
V = 3.142 × 4² × 1 = 50.272 cm³

Mass:
m = 50.272 × 1.7 = 85.4624 g

---

### 1.3 Mass of Shaft
Diameter = 0.6 cm  
Height = 4 cm  
Radius = 0.3 cm  
Density (PVC) = 1.38 g/cm³  

Volume:
V = 3.142 × 0.3² × 4 = 1.1311 cm³

Mass:
m = 1.1311 × 1.38 = 1.80 g

---

### 1.4 Mass of Detergent Container
Length = 10 cm  
Width = 20 cm  
Height = 10 cm  
Density (Acrylic) = 1.185 g/cm³  

Volume:
V = 10 × 20 × 10 = 2000 cm³

Mass:
m = 2000 × 1.185 = 2360 g

---

### 1.5 Mass of Wand
Rectangular portion (6 units):
Single rectangle volume:
V = 1 × 7 × 0.3 = 2.1 cm³  
Total rectangle volume = 2.1 × 6 = 12.6 cm³  

Circular section:
V_circle = 3.142 × 6 = 18.852 cm³  

Total wand volume:
V_total = 12.6 + 18.852 = 31.452 cm³  

Mass:
m = 31.452 × 1.7 = 53.468 g

---

## 2. Force Calculation
Total mass considered = 321.365 g = 0.321365 kg  

Force:
F = m × g  
F = 0.321365 × 9.8 = 3.149 N

---

## 3. Torque Calculations

Gear radius = 2 cm = 0.02 m  

Basic Torque:
T = F × r  
T = 3.149 × 0.02 = 0.06298 N·m  
T = 6.2987 N·cm  

Safety Torque (1.5×):
T_safe = 6.2987 × 1.5 = 9.447 N·cm  

Convert to kg·cm:
T = 9.447 ÷ 9.8 = 0.963 kg·cm  

---

## 4. Motor Selection

Required RPM = 100 rpm  
Required torque > 0.963 kg·cm  

Motor running current = 300 mA  
Safety factor = 1.2  

Required current:
I = 300 × 1.2 = 360 mA  

Recommended Adapter:
12V 1A or 12V 2A Adapter  
(or 5V depending on motor)

---

## Summary Table

| Component             | Volume (cm³) | Mass (g)     |
|----------------------|----------------|--------------|
| Gear (10T)           | 12.568         | 21.365       |
| Gear (20T)           | 50.272         | 85.462       |
| Shaft                | 1.1311         | 1.80         |
| Wand                 | 31.452         | 53.468       |
| Detergent Container  | 2000           | 2360         |

---

# End of Computation Sheet


# BILL OF MATERIALS – AUTOMATIC BUBBLE BLOWING MACHINE (SPECIFICATION STYLE)

| Sl.No | Part Name | Specifications | Qty |
|-------|-----------|----------------|-----|
| 1 | ESP32 DevKit V1 | Operating voltage: 3.3V • Clock speed: 80~240 MHz • Flash memory: 4 MB• SRam 520 KB • WiFi:802.11 b/g/n  + Bluetooth • USB powered | 1 |
| 2 | 2-Channel Relay Module (5V) | Coil voltage: 5V • Trigger current: 20 mA • Max load: 10A at 250VAC / 10A at 30VDC  | 2 |
| 3 | DC Gear Motor – Fan/Blower | Rated voltage: 12V • Speed: 200–300 RPM • Shaft diameter: 5 mm • Torque: >1 kg·cm • Current: 300–600 mA | 1 |
| 4 | DC Gear Motor – Wand Rotation | Rated voltage: 12V • Speed: 10–60 RPM • Shaft diameter: 6 mm • Torque: >2 kg·cm • Current: 300–700 mA | 1 |
| 5 | Sound Sensor (KY-038 / LM393) | Supply voltage: 3.3–5V • Digital + Analog output • Sensitivity adjustable • Microphone diameter: 9.7 mm | 1 |
| 6 | PIR Motion Sensor (HC-SR501) | Supply voltage: 5V • Detection range: 3–7 m • Delay time: 0.3–200 s adjustable • Output: HIGH/LOW digital | 1 |
| 7 | Breadboard | 830 tie points • ABS body • Power rails included | 1 |
| 8 | Jumper Wires | Male–Male • 20 cm length • PVC insulation | 20–40 |
| 9 | Power Adapter | 12V DC • 2A output • Barrel jack connector | 1 |
| 10 | Motor Wires | Copper core • 1–2 mm thickness • For 12V load connection | As required |
| 11 | Custom Bubble Wand | Acrylic/Plastic • Diameter as per design • Mounted on rotating shaft | 1 |
| 12 | Gear Set (Custom) | Wand gear diameter: as per design • Motor pinion: small gear • Material: PLA/Acrylic | 1 set |
| 13 | Fan Blade / Blower Impeller | Diameter: 5–7 cm • Fits 5 mm motor shaft | 1 |
| 14 | Bubble Solution Container | Acrylic/Plastic • Capacity: 200–300 ml • Leak-proof | 1 |
| 15 | LED Indicator (Optional) | 5 mm LED • Forward voltage: 2–3V • Forward current: 20 mA | 1–2 |
| 16 | LED Resistor (Optional) | 220Ω–330Ω • ¼ Watt | 1–2 |

