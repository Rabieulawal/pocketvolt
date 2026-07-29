# Pocket Volt

pocket volt is a portable small desk power supply which can be powered by USB-C. it uses an STM32 as the brain and has 3 rotary encoders and 2 displays which can be programmed acording to the needs

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/d06e8ea3-cae8-4f1c-8c55-d0273e48630e" />

<img width="606" height="555" alt="image" src="https://github.com/user-attachments/assets/2ee4668d-e8c8-4c75-a31d-e5bf7164eda1" />

## specs 

this uses usb-c PPS which allows it to adjust its voltage without needing internal DC to DC converters.  

MAX OUTPUT = 21v
MAX CURRENT= 5A

but these stats depend on the charger powering this too 

MAX 3.3v CURRENT= 1.5A

you can modify the PCB to use the 3.3v rail used to power the MCU that buck supports 2A but loads should be limited to 1.5A so the MCU and orther 3.3v components have enough power

## BOM

the bom is present in the CSV files you can see in the repo nammed BOM.

## ai usage

AI was used to help with selection of parts and their pinouts.


