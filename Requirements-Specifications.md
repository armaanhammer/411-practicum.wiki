# Wearable UV Light Exposure Monitor
## Team Members:
Armaan Roshani  
David Yakovlev  
Dylan Zodrow  
Stanislav Pivovari  

## Project Overview:
Most people are aware that exposure to ultraviolet light can be dangerous and can increase the risk of developing certain types of cancer. That said, most people also have no idea how much UV light they are exposed to, nor what activities lead to increased exposure. The purpose of this project is to create a wearable UV monitor that will log a person’s exposure to UV light throughout the day.

## Requirements:
### Functionality
* Display both current UV levels and cumulative exposure.
* Log and store all data with time stamps.
* Data can be exported from the device to a computer in CSV format and will contain both a total exposure level and the individual measurements with correlated time stamps.  
### Performance
* Self-calibrating to ensure an accuracy of readings within +/-10%.
* Able to operate (data collection/storage) for a period of at least 1 week.
* Durable enough to operate continuously for at least 6 months.  
### Economic
* Total cost of development to not exceed $800.
* Total cost to manufacture each unit to not exceed $50.
* Yearly cost of ownership to be less than $10.  
### Energy
* The device will be able to operate for at least 6 months with a 9v battery as power supply.  
### Operational
* Be smaller than 40mm (length and width) and weigh less than 100g.
* Will be wearable, meaning it can be attached to a person’s attire without damaging said attire.  
### Usability
* The device will be self-regulating and need no user input during data collection.
* Data uploading to a computer will be achievable by a novice user in less than 10min. 

## Required Components:
* UV sensor
* Microprocessor (STM32?)
* Calibration method, Automatic (Hardware?)
* Memory
* Clock (real world)
* Data output (usb?)
* Power Supply (9v Batt.?)


