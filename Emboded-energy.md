"""
Embodied Energy Calculation — Automatic Bubble Blowing Machine
Author: Srujan (Engineering Exploration)
Units:
- Length: meters (m)
- Mass: kg
- Energy: MJ
"""

import math

# -----------------------------
# 1) MATERIAL PROPERTIES
# -----------------------------
DENSITY_ACRYLIC = 1180        # kg/m^3
EE_ACRYLIC = 100              # MJ/kg

DENSITY_STEEL = 7850          # kg/m^3
EE_STEEL = 25                 # MJ/kg

DENSITY_FOAM = 250            # kg/m^3 (assumed)
EE_FOAM = 90                  # MJ/kg

DENSITY_PLA = 1250            # kg/m^3
EE_PLA = 55                   # MJ/kg

DENSITY_AL = 2700             # kg/m^3
EE_AL = 200                   # MJ/kg

EE_MOTOR = 70                 # MJ/kg (assumed for DC motors)
EE_ADAPTER = 100              # MJ/kg (assumed for adapters)


# -----------------------------
# Helper function for printing
# -----------------------------
def print_component(name, mass, ee, energy):
    print(f"{name:<35} | mass = {mass:>7.4f} kg | EE = {ee:>6} MJ/kg | Energy = {energy:>7.3f} MJ")


# -----------------------------
# 2) ACRYLIC CONTAINER
# -----------------------------
# Thickness t = 4 mm
t_acrylic = 0.004

# Base: 4 cm x 20 cm x 4mm
V_base = 0.04 * 0.20 * t_acrylic

# Left & right walls: each 10 cm x 4 cm x 4mm (2 walls)
V_LR = 2 * (0.10 * 0.04 * t_acrylic)

# Front & back walls: each 20 cm x 10 cm x 4mm (2 walls)
V_FB = 2 * (0.20 * 0.10 * t_acrylic)

V_container_total = V_base + V_LR + V_FB
m_container = DENSITY_ACRYLIC * V_container_total
E_container = m_container * EE_ACRYLIC


# -----------------------------
# 3) L-CLAMPS + NUTS + BOLTS (Steel)
# -----------------------------
# Clamp assumptions:
# Steel strip width = 20 mm, thickness = 4 mm
w_strip = 0.02
t_strip = 0.004

# 1-inch L clamps (4 pcs): each has 2 legs of 1 inch
leg_1in = 0.0254
length_1in = 2 * leg_1in
V_1in_one = length_1in * w_strip * t_strip
m_1in_total = 4 * (V_1in_one * DENSITY_STEEL)
E_1in_total = m_1in_total * EE_STEEL

# 2-inch L clamps (2 pcs): each has 2 legs of 2 inch
leg_2in = 0.0508
length_2in = 2 * leg_2in
V_2in_one = length_2in * w_strip * t_strip
m_2in_total = 2 * (V_2in_one * DENSITY_STEEL)
E_2in_total = m_2in_total * EE_STEEL

# Bolts (24 bolts): assume 2 g each
m_bolts = 24 * 0.002
E_bolts = m_bolts * EE_STEEL

# Nuts (24 nuts): assume 0.5 g each
m_nuts = 24 * 0.0005
E_nuts = m_nuts * EE_STEEL

m_clamps_total = m_1in_total + m_2in_total + m_bolts + m_nuts
E_clamps_total = E_1in_total + E_2in_total + E_bolts + E_nuts


# -----------------------------
# 4) FOAM BOARD BASE + FRAME + STANDS
# -----------------------------
# Base: 30cm x 35cm x 8mm
V_foam_base = 0.30 * 0.35 * 0.008
m_foam_base = DENSITY_FOAM * V_foam_base
E_foam_base = m_foam_base * EE_FOAM

# Frame: length 32cm, breadth 10cm, thickness 8mm
# Assume strip width = 8cm (0.08m) [as discussed]
frame_w = 0.08
frame_t = 0.008
L_frame = 0.32
B_frame = 0.10
P_frame = 2 * (L_frame + B_frame)  # perimeter
A_frame = frame_w * frame_t
V_foam_frame = A_frame * P_frame
m_foam_frame = DENSITY_FOAM * V_foam_frame
E_foam_frame = m_foam_frame * EE_FOAM

# Two stands: each 11cm x 8cm x 8mm
V_one_stand = 0.11 * 0.08 * 0.008
V_two_stands = 2 * V_one_stand
m_two_stands = DENSITY_FOAM * V_two_stands
E_two_stands = m_two_stands * EE_FOAM

m_foam_total = m_foam_base + m_foam_frame + m_two_stands
E_foam_total = E_foam_base + E_foam_frame + E_two_stands


# -----------------------------
# 5) GEARS (PLA) — from photo estimates
# -----------------------------
# Assume thickness = 5mm
t_gear = 0.005

# Small gear dia = 8cm; Big gear dia = 11.8cm
D_small = 0.08
D_big = 0.1176

# hole correction: 70% solid
solid_factor = 0.7

V_small = math.pi * (D_small / 2)**2 * t_gear
V_small_eff = solid_factor * V_small
m_small = DENSITY_PLA * V_small_eff
E_small = m_small * EE_PLA

V_big = math.pi * (D_big / 2)**2 * t_gear
V_big_eff = solid_factor * V_big
m_big = DENSITY_PLA * V_big_eff
E_big = m_big * EE_PLA

m_gears_total = m_small + m_big
E_gears_total = E_small + E_big


# -----------------------------
# 6) WAND (PLA) — from drawing
# -----------------------------
# Drawing: 6 arms, arm length 70mm, ring radius 20mm
arms = 6
L_arm = 0.07
w_arm = 0.01          # assumed arm width 10mm
t_wand = 0.005        # assumed thickness 5mm

# Arms volume
V_arm_one = L_arm * w_arm * t_wand
V_arms = arms * V_arm_one

# Rings
r_ring = 0.02
band_width = 0.003    # assumed 3mm
C_ring = 2 * math.pi * r_ring
A_ring = band_width * t_wand
V_ring_one = C_ring * A_ring
V_rings = arms * V_ring_one

V_wand = V_arms + V_rings
m_wand = DENSITY_PLA * V_wand
E_wand = m_wand * EE_PLA


# -----------------------------
# 7) MOTORS
# -----------------------------
# Wand motor (100 RPM gear motor): assumed 0.20 kg
m_motor_wand = 0.20
E_motor_wand = m_motor_wand * EE_MOTOR

# Fan motor (non-geared): assumed 0.06 kg
m_motor_fan = 0.06
E_motor_fan = m_motor_fan * EE_MOTOR

m_motors_total = m_motor_wand + m_motor_fan
E_motors_total = E_motor_wand + E_motor_fan


# -----------------------------
# 8) ADAPTERS
# -----------------------------
# 5V 2A adapter: assumed 0.12 kg
m_adapter_5V = 0.12
E_adapter_5V = m_adapter_5V * EE_ADAPTER

# 12V 2A adapter: assumed 0.18 kg
m_adapter_12V = 0.18
E_adapter_12V = m_adapter_12V * EE_ADAPTER

m_adapters_total = m_adapter_5V + m_adapter_12V
E_adapters_total = E_adapter_5V + E_adapter_12V


# -----------------------------
# 9) ALUMINIUM SHAFT
# -----------------------------
L_shaft = 0.07
d_shaft = 0.008
r_shaft = d_shaft / 2

V_shaft = math.pi * r_shaft**2 * L_shaft
m_shaft = DENSITY_AL * V_shaft
E_shaft = m_shaft * EE_AL


# -----------------------------
# 10) TOTAL ENERGY
# -----------------------------
TOTAL_ENERGY = (
    E_container +
    E_clamps_total +
    E_foam_total +
    E_gears_total +
    E_wand +
    E_motors_total +
    E_adapters_total +
    E_shaft
)

# -----------------------------
# PRINT RESULTS
# -----------------------------
print("\n========== EMBODIED ENERGY REPORT ==========\n")

print_component("Acrylic container", m_container, EE_ACRYLIC, E_container)

print_component("L-clamps + nuts + bolts (total)", m_clamps_total, EE_STEEL, E_clamps_total)

print_component("Foam board base", m_foam_base, EE_FOAM, E_foam_base)
print_component("Foam frame", m_foam_frame, EE_FOAM, E_foam_frame)
print_component("Foam stands (2)", m_two_stands, EE_FOAM, E_two_stands)
print_component("Foam total", m_foam_total, EE_FOAM, E_foam_total)

print_component("Small gear (PLA)", m_small, EE_PLA, E_small)
print_component("Big gear (PLA)", m_big, EE_PLA, E_big)
print_component("Gears total", m_gears_total, EE_PLA, E_gears_total)

print_component("Wand (PLA)", m_wand, EE_PLA, E_wand)

print_component("Motor wand (100RPM gear)", m_motor_wand, EE_MOTOR, E_motor_wand)
print_component("Motor fan (non-geared)", m_motor_fan, EE_MOTOR, E_motor_fan)
print_component("Motors total", m_motors_total, EE_MOTOR, E_motors_total)

print_component("5V 2A adapter", m_adapter_5V, EE_ADAPTER, E_adapter_5V)
print_component("12V 2A adapter", m_adapter_12V, EE_ADAPTER, E_adapter_12V)
print_component("Adapters total", m_adapters_total, EE_ADAPTER, E_adapters_total)

print_component("Aluminium shaft", m_shaft, EE_AL, E_shaft)

print("\n--------------------------------------------")
print(f"TOTAL EMBODIED ENERGY = {TOTAL_ENERGY:.3f} MJ")
print("--------------------------------------------\n")
