CAN script:

1. error check ttyusb connections:

ser = serial.Serial(DEVICE,BAUD,timeout=1)
if(ser.isOpen() == False):
    ser.open()

2. optimize wait statements

https://stackoverflow.com/questions/29557353/how-can-i-improve-pyserial-read-speed

3. retrieve basic data in 2 batches of 6 for the GUI

       RPM                    MPH                        Fuel Level
Engine Fuel Rate             Range                   Engine Coolant Temp

    Engine Load        Mass Airflow Rate        Relative Throttle Position
  Percent Torque        Intake Air Temp               Engine Oil Temp
  

Advanced CAN data:
1. Windshield Wipers
2. Lights
3. Radio
4. Windows

Other sensors:
1. tire pressure sensor
2. water sensor
3. cameras
4. break in detection
5. accident detection

Link GUI to CAN data:

import file1
file1.hello()

