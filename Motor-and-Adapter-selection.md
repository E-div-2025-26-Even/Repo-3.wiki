# MOTOR AND ADAPTER SELECTION

## 7.1 MOTOR SIZING CALCULATIONS

### CONVEYOR MOTOR CALCULATION

Mass of Conveyor Belt = 0.224 kg

Mass of Rollers and Shafts = 0.222 kg

Mass of Foam Sheet Box = 0.047 kg

#### TOTAL MOVING MASS

m = 0.224 + 0.222 + 0.047

m = 0.493 kg

#### FORCE REQUIRED

F = μ × m × g

F = 0.25 × 0.493 × 9.81

F = 1.21 N

Roller Radius = 0.0125 m

#### TORQUE REQUIRED

T = F × r

T = 1.21 × 0.0125

T = 0.0151 N-m

#### INCLUDING FACTOR OF SAFETY (FOS = 1.5)

T = 0.0151 × 1.5

T = 0.0227 N-m

≈ 0.023 N-m

Therefore, the minimum torque required for conveyor movement is 0.023 N-m.

---

### STAMPING MOTOR CALCULATION

Mass of Cam Assembly = 0.05 kg

Mass of Stamping Assembly = 0.15 kg

#### TOTAL MOVING MASS

m = 0.05 + 0.15

m = 0.20 kg

#### FORCE REQUIRED

F = m × g

F = 0.20 × 9.81

F = 1.962 N

Cam Radius = 0.00675 m

#### TORQUE REQUIRED

T = F × r

T = 1.962 × 0.00675

T = 0.0132 N-m

#### INCLUDING FACTOR OF SAFETY (FOS = 1.5)

T = 0.0132 × 1.5

T = 0.0198 N-m

≈ 0.020 N-m

Therefore, the minimum torque required for stamping operation is 0.020 N-m.

---

### PUSHING MOTOR CALCULATION

Mass of Dispensing Mechanism = 0.10 kg

Mass of Foam Sheet Box = 0.047 kg

#### TOTAL MOVING MASS

m = 0.10 + 0.047

m = 0.147 kg

#### FORCE REQUIRED

F = m × g

F = 0.147 × 9.81

F = 1.44 N

Arm Radius = 0.03 m

#### TORQUE REQUIRED

T = F × r

T = 1.44 × 0.03

T = 0.0432 N-m

#### INCLUDING FACTOR OF SAFETY (FOS = 1.5)

T = 0.0432 × 1.5

T = 0.0648 N-m

≈ 0.065 N-m

Therefore, the minimum torque required for pushing operation is 0.065 N-m.

---

## 7.2 MOTOR SELECTION

### CONVEYOR MOTOR SELECTION

Required Torque = 0.023 N-m

Selected Motor = 12V DC Geared Motor (60 RPM)

Available Torque ≈ 0.353 N-m

Current Rating ≈ 600 mA

Since available torque is greater than required torque, the selected motor is suitable.

---

### STAMPING MOTOR SELECTION

Required Torque = 0.020 N-m

Selected Motor = 12V DC Geared Motor (30 RPM)

Available Torque ≈ 0.49 N-m

Current Rating ≈ 800 mA

Since available torque is greater than required torque, the selected motor is suitable.

---

### PUSHING MOTOR SELECTION

Required Torque = 0.065 N-m

Selected Motor = 12V DC Geared Motor (30 RPM)

Available Torque ≈ 0.49 N-m

Current Rating ≈ 800 mA

Since available torque is greater than required torque, the selected motor is suitable.

---

## 7.3 ADAPTER CALCULATIONS

Current Required by Conveyor Motor = 0.6 A

Current Required by Stamping Motor = 0.8 A

Current Required by Pushing Motor = 0.8 A

Current Required by ESP32 = 0.25 A

Current Required by IR Sensors = 0.04 A

Current Required by Miscellaneous Components = 0.10 A

#### TOTAL CURRENT REQUIRED

I = 2.59 A

#### POWER REQUIRED

P = V × I

P = 12 × 2.59

P = 31.08 W

#### APPLYING 30% SAFETY MARGIN

Required Current = 3.37 A

Required Power = 40.44 W

---

## ADAPTER SELECTION

Selected Adapter = 12V 5A DC Adapter

Available Power = 60 W

Since 60 W > 40.44 W, the selected adapter is suitable for powering the complete Semi-Automatic Box Dispensing and Stamping System.