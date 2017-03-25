CAN script:

1. error check ttyusb connections:

ser = serial.Serial(DEVICE,BAUD,timeout=1)
if(ser.isOpen() == False):
    ser.open()

2. optimize wait statements

https://stackoverflow.com/questions/29557353/how-can-i-improve-pyserial-read-speed

3. retrieve basic data in 2 batches of 6 for the GUI

Advanced CAN data:
1. try to control interior stuff like windshield wipers and lights. 

Other sensors:
1. tire pressure sensor
2. water sensor
3. cameras
4. break in detection
5. accident detection

*to call the function "hello" from file1.py located in same directory:

import file1

file1.hello()

