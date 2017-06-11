
# GPS.py
1. Set the serial connection and confirm.
2. Flush buffer input
3. read buffer
4. Check if there is a fix on satellite otherwise raise a flag.
5. Parse fix and coordinates from raw string.

**Output: Latitude,longitude**     

# OBD.py
**obd_data()**
1. Set serial connection and confirm
2. Initialize  or reset OBD adapter
3. turn command echo off
4. clear buffers
5. Send command for up to 6 data points
6. read raw strings
7. confirm data makes sense otherwise raise error
8. Parse data and store.

**error_codes()** 
1. Set serial connection and confirm
2. Initialize  or reset OBD adapter
3. turn command echo off
4. clear buffers  
5. Requests up to 3 error codes

**interpret_error_code(error_code)**
1. decodes raw error code data to the correct alphanumeric display

# Database.py

Firebase
The high-level software algorithm for the raspberry pi 3 database consists of establishing a connection to the database, gathering data from the database, and manipulating that data within the raspberry pi to produce a desired output. For this project, the desired output is an advertisement that is displayed as an image on the user's touch screen. The advertisements can be for anything, from local restaurant deals to nearby gas stations to interesting events happening near the user. The list of steps below show the process that the software goes through every time the Raspberry Pi wants to know of any advertisements near the user's location.