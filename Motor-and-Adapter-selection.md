# 7.1 MOTOR SIZING CALCULATIONS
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

##  MOTOR SELECTION CALCULATION
### Servo Motors

Torque=1.8kg−cm

Required Torque= 0.12kg−cm

Factor of Safety FOS= 0.12\1.8= 15
	​
### Slider-Crank DC Motor
100 RPM Gear Motor

Available Torque: 2kg−cm

Required: 0.61kg−cm

### Rotating Wheel Motor
100 RPM Gear Motor

Available Torque: 2kg−cm

Required: 0.31kg−cm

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



