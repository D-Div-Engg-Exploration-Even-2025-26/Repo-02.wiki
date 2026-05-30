### TORQUE CALCULATION
### Plastic Ball 
Typical Plastic Ball Mass: m=0.005kg

 Diameter of ball: r= 1.5cm

Force of plastic ball :  F=mg =0.005×9.81 =0.049N

### Servo Flipper
Flipper Length : L=5cm=0.05m

Torque of flipper : T=F×L =0.049×0.05 =0.00245N.m 

Safety Factor = 5   torque of flipper becomes T=0.012N.m = 0.012×10.2 =0.12kg−cm

### Slider-Crank Motor Torque
Crank Radius: r=2cm=0.02m

Required Push Force: F=1N

Torque T=Fr =1×0.02 =0.02N.m

Safety Factor = 3  T=0.06N.m  = 0.06×10.2   =0.61kg−cm

### Rotating Wheel

Wheel Radius: R=3cm

Force: F=0.5N

Torque: T=0.5×0.03=0.015N.m

Safety Factor = 2 T=0.03N.m =0.31kg−cm



# MOTOR SIZING CALCULATIONS
### Given Data

Total Board Size:  40×30 cm

Plastic Ball Diameter: d=1.5 cm

Approximate Ball Mass: m=0.005 kg

Gravitational Acceleration: g=9.81m/s^2

Flipper Length: L=5 cm =0.05m

Slider Crank Radius: r=2 cm =0.02m

Wheel Radius: R=3 cm =0.03m

Servo Motors Used = 2

DC Motors Used = 2

Motor Speed = 100 RPM

### Step 1: Calculation of Ball Force

The force acting on the plastic ball is given by: F= m×g =0.005×9.81 =0.04905N

F=0.049N

### Step 2: Calculation of Servo Motor Torque

Torque required to flip the ball: T=F×L =0.049×0.05 =0.00245N.m

Applying Safety Factor = 5   T= 0.00245×5 =0.01225N.m

Convert into kg-cm:  1N.m=10.2kg−cm T =0.01225×10.2 =0.125kg−cm
	​

### Step 3: Calculation of Slider Crank Motor Torque

Required pushing force: F=1N

Torque is given by: T=F×r= 1×0.02 =0.02N.m

Applying Safety Factor = 3  T =0.02×3 =0.06N.m

Convert into kg-cm: T =0.06×10.2 =0.612kg−cm

### Step 4: Calculation of Rotating Wheel Torque

Force acting on wheel: F=0.5N

Torque is given by: T=F×R =0.5×0.03 =0.015N.m

Applying Safety Factor = 2 T =0.015×2 =0.03N.m

Convert into kg-cm: T =0.03×10.2 =0.306kg−cm

### Step 5: Motor Selection

### Flipper motor selection

Selected Servo Motor: SG90 Servo Motor

Available Torque: 1.8kg−cm

Required Torque: 0.13kg−cm

Since: 1.8>0.13

Servo Motor is Suitable

### Slider Crank Motor Selection

Selected Motor: 100 RPM DC Gear Motor

Available Torque: 2kg−cm

Required Torque: 0.61kg−cm

Since: 2>0.61

DC Motor is Suitable

### Rotating Wheel Motor Selection

Selected Motor: 100 RPM DC Gear Motor

Available Torque: 2kg−cm

Required Torque: 0.31kg−cm

Since: 2>0.31
DC Motor is Suitable 

## ADAPTER SELECTION CALCULATION

ESP32 : 250mA

2 Servo Motors: 2×650mA =1300mA

2 DC Motors: 2×500mA =1000mA

2 IR Sensors: 40mA

3 LEDs: 60mA

Buzzer: 30mA

Total Current: I=250+1300+1000+40+60+30 =2680mA

I=2.68A

Apply 30% Safety Margin

I=2.68×1.3 =3.48A ≈3.5A

Adapter Power: P=VI=5×3.5 =17.5W

BASED ON THE POWER VALUE CALCULATIONS A 20W ADAPTER IS SUITABLE TO RUN THE MOTORS.
	​



