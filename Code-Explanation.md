AdsOffline.py - database script

AdsOnline.py - database script

DatabaseAdmin.py - database script

dbtest.py - database script

gps.py - contains code for navigation

SmartCarCapstone.kv - kivy file

smart_carGUI.py - kivy launch file (or smart_car_testing_____.py)

smarcarOBD.py - contains functions for reading data from the engine, and reading engine error codes

writing.py - records all data on the CAN bus, to be analyzed later when discovering undocumented CAN actions. e.g. if you want to discover what CAN message means "Volume +" on the center console, you would press "Volume +" 10x while recording all CAN bus activity, then analyze the recording to see what message was sent ~10x