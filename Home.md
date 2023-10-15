Welcome to the arduino wiki!

This is simple arduino system based on classical Leonardo ETH board.
Goal of this project is automate watering plants.

Logic is very simple.  
* a. Pumps work every day about 8:00am. 
* b. Two first days are skipped.
* c. Time of working pumps depends from environment temperature.
* d. There are two keyboard buttons, each per pump. Pressing button launch pump.
* e. We have status screen that show us important status information
 .code version
 .date and time
 .work days counter
 .work hours counter
 .actual temperature
 .avg temperature
 .pumps and keyboard statuses

Components:
1. Arduino Leonardo ETH board
2. RTC board with communication I2C
3. Liquid crystal display, interface I2C
3. Relay board, two line
4. Battery 5Ah 12V
5. Two small pumps 12V

