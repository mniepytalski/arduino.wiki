# Welcome to the arduino wiki!

This is simple arduino system based on classical Leonardo ETH board.
Goal of this project is automate watering plants.

Logic is very simple.  
1. Pumps work every day about 8:00am. 
2. Two first days are skipped.
3. Time of working pumps depends from environment temperature.
4. There are two keyboard buttons, each per pump. Pressing button launch pump.
5. We have status screen that show us important status information
a. code version 
b. date and time 
c. work days counter 
d. work hours counter 
e. actual temperature 
f. avg temperature 
g. pumps and keyboard statuses 

Components:
1. Arduino Leonardo ETH board
2. RTC board with communication I2C
3. Liquid crystal display, interface I2C
3. Relay board, two line
4. Battery 5Ah 12V
5. Two small pumps 12V

