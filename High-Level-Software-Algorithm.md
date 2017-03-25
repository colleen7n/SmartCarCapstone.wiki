**# A. GPS.py**
1. Set the serial connection and confirm.
2. Flush buffer input
3. read buffer
4. Check if there is a fix on satellite otherwise raise a flag.
5. Parse fix and coordinates from raw string.

**Output: Latitude,longitude**     

**## B. OBD.py**
1. Set serial connection and confirm
2. Initialize  or reset OBD adapter
3. turn command echo off
4. clear buffers
5. Send command for up to 6 data points
6. read raw strings
7. confirm data makes sense otherwise raise error
8. Parse data and store.    

**### Database.py**

Firebase
The high-level software algorithm for the raspberry pi 3 database consists of establishing a connection to the database, gathering data from the database, and manipulating that data within the raspberry pi to produce a desired output.