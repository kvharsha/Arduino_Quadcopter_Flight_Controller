# System Architecture Diagrams
## Arduino Quadcopter Flight Controller

---

## 🔧 **System Block Diagram**

```
┌─────────────────────────────────────────────────────────────────┐
│                    Arduino Quadcopter Flight Controller          │
└─────────────────────────────────────────────────────────────────┘

                        ┌──────────────┐
                        │  RC RECEIVER │
                        │  (4 Channel) │
                        └──────┬───────┘
                               │ PPM Signals (D8-D11)
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                                                                  │
│                        ARDUINO UNO                               │
│                    (ATmega328P @ 16MHz)                          │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │               MAIN CONTROL LOOP (250Hz)                   │  │
│  │                                                            │  │
│  │  1. Read Sensors (I2C) ──────────► MPU-6050              │  │
│  │  2. Sensor Fusion      ──────────► Complementary Filter  │  │
│  │  3. Calculate Angles   ──────────► Roll/Pitch/Yaw        │  │
│  │  4. Read Receiver      ──────────► Interrupt Service     │  │
│  │  5. PID Controllers    ──────────► 3-Axis Stabilization │  │
│  │  6. Motor Mixing       ──────────► ESC Calculations      │  │
│  │  7. PWM Output         ──────────► Digital Pins 4-7      │  │
│  │  8. Loop Timing        ──────────► 4000µs Enforcement    │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└───────┬────────────────────────────────────────────────────┬────┘
        │                                                    │
        │ I2C (A4/A5)                                       │ PWM (D4-D7)
        ▼                                                    ▼
┌──────────────┐                                    ┌────────────────┐
│  MPU-6050    │                                    │  4× ESCs       │
│  (IMU)       │                                    │  (30A each)    │
│              │                                    └───────┬────────┘
│ • Gyroscope  │                                            │
│ • Accel.     │                                            │
└──────────────┘                                            ▼
                                                    ┌────────────────┐
                                                    │ 4× Motors      │
                                                    │ (Brushless)    │
                                                    └────────────────┘
```

---

## 🚁 **Motor Configuration (X-Layout)**

```
                        FRONT
                          ↑
                          
          4 (CW)                    1 (CCW)
             ⟲                        ⟳
              \                      /
               \        🎯          /
                \      (IMU)      /
                 \               /
                  \             /
                   \           /
                    \         /
                     \       /
                      \     /
                       \   /
                        \ /
              LEFT  ◄────┼────►  RIGHT
                        / \
                       /   \
                      /     \
                     /       \
                    /         \
                   /           \
                  /             \
                 /      (⚡)     \
                /    Battery     \
               /                  \
              /                    \
             ⟳                      ⟲
          3 (CCW)                 2 (CW)

                          ↓
                        REAR

Legend:
⟳ = Counter-Clockwise rotation
⟲ = Clockwise rotation
🎯 = Arduino + MPU-6050
⚡ = 3S LiPo Battery
```

---

## 📊 **Control Flow Diagram**

```
START
  │
  ├─► SETUP
  │    │
  │    ├─► Initialize I2C (400kHz)
  │    ├─► Configure Digital Pins
  │    ├─► Setup Interrupts (Receiver)
  │    ├─► Read EEPROM Configuration
  │    ├─► Initialize MPU-6050
  │    ├─► Calibrate Gyroscope (2000 samples)
  │    ├─► Wait for Receiver Active
  │    └─► Initialize Loop Timer
  │
  ▼
MAIN LOOP (250Hz)
  │
  ├─► [1] READ SENSORS
  │     │
  │     ├─► I2C Read MPU-6050
  │     ├─► Extract Gyro Data (X, Y, Z)
  │     ├─► Extract Accel Data (X, Y, Z)
  │     └─► Apply Calibration Offsets
  │
  ├─► [2] SENSOR FUSION
  │     │
  │     ├─► Integrate Gyro → Angle
  │     ├─► Compensate Yaw Coupling
  │     ├─► Calculate Accel Angle
  │     ├─► Validate Input (NaN Prevention)
  │     └─► Complementary Filter (99.96% / 0.04%)
  │
  ├─► [3] READ RECEIVER
  │     │
  │     ├─► Interrupt-Driven Capture
  │     ├─► Convert to Standard Range
  │     └─► Extract Control Inputs
  │
  ├─► [4] CHECK ARMING
  │     │
  │     ├─► If Throttle Low + Yaw Left → ARM
  │     ├─► If Throttle Low + Yaw Right → DISARM
  │     └─► Update Arm State
  │
  ├─► [5] CALCULATE PID
  │     │
  │     ├─► Roll PID
  │     │    ├─► P: Proportional Error
  │     │    ├─► I: Integral (with anti-windup)
  │     │    └─► D: Derivative
  │     │
  │     ├─► Pitch PID
  │     │    ├─► P: Proportional Error
  │     │    ├─► I: Integral (with anti-windup)
  │     │    └─► D: Derivative
  │     │
  │     └─► Yaw PID
  │          ├─► P: Proportional Error
  │          ├─► I: Integral (with anti-windup)
  │          └─► D: Derivative
  │
  ├─► [6] MOTOR MIXING
  │     │
  │     ├─► ESC1 = Throttle - Pitch + Roll - Yaw
  │     ├─► ESC2 = Throttle + Pitch + Roll + Yaw
  │     ├─► ESC3 = Throttle + Pitch - Roll - Yaw
  │     ├─► ESC4 = Throttle - Pitch - Roll + Yaw
  │     │
  │     ├─► Apply Battery Compensation
  │     ├─► Limit to 1100-2000µs Range
  │     └─► If Disarmed → All ESCs = 1000µs
  │
  ├─► [7] PWM OUTPUT
  │     │
  │     ├─► Set All Pins HIGH
  │     ├─► Wait for Individual Timeouts
  │     └─► Set Each Pin LOW at Correct Time
  │
  ├─► [8] TIMING ENFORCEMENT
  │     │
  │     ├─► Check Loop Time
  │     ├─► If > 4050µs → LED Warning
  │     ├─► Wait Until 4000µs Complete
  │     └─► Reset Loop Timer
  │
  └─► REPEAT ────────┘
```

---

## 🔄 **PID Control Loop Detail**

```
                    ┌────────────────┐
    SETPOINT ──────►│                │
    (Desired)       │   COMPARATOR   │──► ERROR
                    │                │
    CURRENT ───────►│                │
    (Measured)      └────────────────┘
                            │
                            ▼
              ┌─────────────────────────┐
              │    PID CONTROLLER       │
              │                         │
              │  ┌──────────────────┐  │
              │  │ Proportional (P) │  │
              │  │ Output = Kp × E  │  │
              │  └──────────────────┘  │
              │           │             │
              │  ┌──────────────────┐  │
              │  │ Integral (I)     │  │
              │  │ Output = Ki×∫E   │  │
              │  └──────────────────┘  │
              │           │             │
              │  ┌──────────────────┐  │
              │  │ Derivative (D)   │  │
              │  │ Output = Kd×dE/dt│  │
              │  └──────────────────┘  │
              │           │             │
              │           ▼             │
              │  ┌──────────────────┐  │
              │  │   SUM + LIMIT    │  │
              │  └──────────────────┘  │
              └─────────┬───────────────┘
                        │
                        ▼
                  CONTROL OUTPUT
                (Motor Adjustment)
```

---

## 📡 **Sensor Fusion Algorithm**

```
GYROSCOPE                    ACCELEROMETER
(Angular Rate)              (Gravity Vector)
    │                            │
    ├─► Integrate              ├─► Calculate
    │   (angle += gyro×dt)      │   Tilt Angle
    │                            │   (asin/atan)
    │   PROS:                    │   PROS:
    │   • Fast response          │   • No drift
    │   • Smooth                 │   • Absolute
    │   CONS:                    │   CONS:
    │   • Drifts over time      │   • Noisy
    │   • Needs calibration     │   • Affected by motion
    │                            │
    └────────────┬───────────────┘
                 │
                 ▼
        ┌────────────────────┐
        │ COMPLEMENTARY      │
        │ FILTER             │
        │                    │
        │ angle = 0.9996×G   │
        │       + 0.0004×A   │
        │                    │
        │ (99.96% gyro,      │
        │  0.04% accel)      │
        └─────────┬──────────┘
                  │
                  ▼
            FUSED ANGLE
        (Best of both worlds)
        • Responsive
        • No drift
        • Smooth
        • Accurate
```

---

## 🔌 **Wiring Diagram (Simplified)**

```
         ┌─────────────────────────────────────┐
         │         ARDUINO UNO                 │
         │                                     │
         │  [D4]──────────────────► ESC 1     │
         │  [D5]──────────────────► ESC 2     │
         │  [D6]──────────────────► ESC 3     │
         │  [D7]──────────────────► ESC 4     │
         │                                     │
         │  [D8]◄──────────────────┐          │
         │  [D9]◄──────────────────┤          │
         │  [D10]◄─────────────────┤ Receiver │
         │  [D11]◄─────────────────┘          │
         │                                     │
         │  [D12]─────────────────► LED       │
         │                                     │
         │  [A0]◄──────────────────┐          │
         │                          │ Battery  │
         │  [GND]◄─────────────────┤ Voltage  │
         │                          │ Divider  │
         │  [A4/SDA]◄──────┐       │          │
         │  [A5/SCL]◄──────┤       │          │
         │                  │       │          │
         │  [5V]───────────►├───────┘          │
         │  [GND]──────────►│                  │
         └──────────────────┼──────────────────┘
                            │
                      ┌─────┴─────┐
                      │ MPU-6050  │
                      │           │
                      │ VCC  SDA  │
                      │ GND  SCL  │
                      └───────────┘
```

---

## ⚙️ **Timing Diagram (4ms Control Loop)**

```
Time (µs)  │ 0      500    1000   1500   2000   2500   3000   3500   4000
───────────┼────────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┤
           │        │      │      │      │      │      │      │      │
I2C Read   │████████│      │      │      │      │      │      │      │ 300µs
           │        │      │      │      │      │      │      │      │
Sensor     │        │██████│      │      │      │      │      │      │ 200µs
Fusion     │        │      │      │      │      │      │      │      │
           │        │      │      │      │      │      │      │      │
PID Calc   │        │      │██████████████│      │      │      │      │ 600µs
           │        │      │      │      │      │      │      │      │
Motor Mix  │        │      │      │      │██│   │      │      │      │ 50µs
           │        │      │      │      │      │      │      │      │
PWM Out    │        │      │      │      │  │███████████████████│    │ 2000µs
           │        │      │      │      │      │      │      │      │
Spare      │        │      │      │      │      │      │      │██████│ 700µs
Time       │        │      │      │      │      │      │      │      │
───────────┼────────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┤
           │◄──────────────── 4000 µs (250 Hz) ─────────────────────►│
           │                                                          │
           └──► Loop repeats ◄───────────────────────────────────────┘
```

---

## 🧮 **Data Flow Architecture**

```
┌─────────────────────────────────────────────────────────────────┐
│                        INPUT LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  MPU-6050 (I2C)          RC Receiver (Interrupts)               │
│      ↓                          ↓                                │
│  • Gyro X,Y,Z            • Roll (Ch1)                           │
│  • Accel X,Y,Z           • Pitch (Ch2)                          │
│  • Temperature           • Throttle (Ch3)                       │
│                          • Yaw (Ch4)                             │
│                                                                  │
└───────────────────────────┬──────────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                    PROCESSING LAYER                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │ SENSOR FUSION                                          │    │
│  │  • Gyro Integration                                    │    │
│  │  • Accelerometer Angle Calculation                     │    │
│  │  • Complementary Filter                                │    │
│  │  • Yaw Coupling Compensation                           │    │
│  └──────────────────────┬─────────────────────────────────┘    │
│                         ▼                                        │
│  ┌────────────────────────────────────────────────────────┐    │
│  │ CURRENT STATE                                          │    │
│  │  • Roll Angle         • Pitch Angle     • Yaw Rate    │    │
│  │  • Roll Rate          • Pitch Rate                     │    │
│  └──────────────────────┬─────────────────────────────────┘    │
│                         ▼                                        │
│  ┌────────────────────────────────────────────────────────┐    │
│  │ PID CONTROLLERS                                        │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐            │    │
│  │  │  ROLL    │  │  PITCH   │  │   YAW    │            │    │
│  │  │   PID    │  │   PID    │  │   PID    │            │    │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘            │    │
│  │       └─────────────┬─────────────┘                   │    │
│  └────────────────────┬────────────────────────────────────┘    │
│                       ▼                                          │
│  ┌────────────────────────────────────────────────────────┐    │
│  │ MOTOR MIXING                                           │    │
│  │  • Combine Throttle, Roll, Pitch, Yaw                 │    │
│  │  • Battery Voltage Compensation                        │    │
│  │  • Limit to Safe Range (1100-2000µs)                  │    │
│  └─────────────────────┬──────────────────────────────────┘    │
│                        │                                         │
└────────────────────────┼─────────────────────────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                       OUTPUT LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  PWM Signals (Digital Pins 4-7)                                 │
│      ↓                                                           │
│  • ESC 1 (1000-2000µs)    • ESC 3 (1000-2000µs)                │
│  • ESC 2 (1000-2000µs)    • ESC 4 (1000-2000µs)                │
│      ↓                                                           │
│  Motors → Thrust → Flight Control                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📂 **Software Module Hierarchy**

```
main()
  │
  ├─► setup()
  │     ├─► Initialize I2C
  │     ├─► Configure Pins
  │     ├─► Setup Interrupts
  │     ├─► Read EEPROM
  │     ├─► set_gyro_registers()
  │     ├─► Calibrate Gyro (2000 loops)
  │     │     └─► gyro_signalen()
  │     └─► Wait for Receiver
  │
  └─► loop()  ← 250Hz ───┐
        │                │
        ├─► gyro_signalen()           │
        │     └─► I2C Communication   │
        │                              │
        ├─► Sensor Fusion             │
        │     ├─► Gyro Integration    │
        │     ├─► Accel Angle         │
        │     └─► Complementary Filter│
        │                              │
        ├─► convert_receiver_channel()│
        │     └─► (Called 4×)         │
        │                              │
        ├─► Arming Logic              │
        │                              │
        ├─► calculate_pid()           │
        │     ├─► Roll PID            │
        │     ├─► Pitch PID           │
        │     └─► Yaw PID             │
        │                              │
        ├─► Motor Mixing              │
        │                              │
        ├─► Battery Compensation      │
        │                              │
        ├─► ESC Output                │
        │     └─► Direct Port Write   │
        │                              │
        ├─► Loop Timing Check         │
        │                              │
        └─► Wait 4000µs ──────────────┘

ISR(PCINT0_vect)  ← Interrupt Handler
  │
  └─► Capture Receiver Pulses
        ├─► Channel 1
        ├─► Channel 2
        ├─► Channel 3
        └─► Channel 4
```

---

**These diagrams provide visual understanding of the system architecture, control flow, and data processing pipeline.**

*For more details, see README.md and TECHNICAL_SPECS.md*

