---
title: "PocketVolt"
author: "rabie ul awal"
description: "a small usb-c powered, adjustable voltage, adjustable current power supply "
created_at: "28-july-26"
---

# Juny 29th: made the schematic

well I was working on 28th but the lapse was uploaded on the 29 so technically this is for the 29th anyways this is a quick porject i am doing so that i can afford the expensive flight to arcana its 1100$ rn i started making this first i wanted to make a normal desk power supply but AC current stuff as dangerous so i though of using an adapter which will give it 48v and it will then use a buck to get the voltage i want i did look at usb c but figured out the power delivery only gives fixed voltages so i skiped it. until i stumbled upon PPS (programable power supply) feature with which you can change the voltage with fine control.
so I decided that I will use usb-c PPS so i started the schematic for the MCU I used an STM32 go series MCU which had just enough gpios and was cheap and simple enough for the project. then I used a usb negotiator chip which will talk to the charger and tell it to give the voltage we want the chip will tak to the MCU using I2c and then i added a Shant resistor which will drop the voltage according to the current and then another IC will measure the current difference and tel it to the mcu which will know the current and and then tell the nigocaotor chip to send voltage to one of its pin whoch is conected to a Mosfet which can limit the current and then and you will porgram the chip using a header and the ST degigger
after that i added 2x oled which also us I2c and 3 rotary encoders for input as well 

after that i converted everything to pcb and also added the banana plugs for output in the pcb and routed the Think tarces and auto routd th rest after checking if all the traces are corect i then exported all the files which include Source files of Sch and Pcb, BOM, gerbers, pick and place files, 3d modes and an image of the pcb and the schematic PDF 

the I arranged the files and uploaded then to github and now i am writing the journal for today.

<img width="1150" height="749" alt="image" src="https://github.com/user-attachments/assets/c38c33e2-50fc-4685-ab5a-29471a0e352c" />

<img width="961" height="222" alt="image" src="https://github.com/user-attachments/assets/eb372b60-b6fc-4338-bf1b-11562a35cf70" />

<img width="706" height="495" alt="image" src="https://github.com/user-attachments/assets/764878fc-9fa8-4c92-8cd2-a11b729ab181" />

<img width="624" height="537" alt="image" src="https://github.com/user-attachments/assets/93080457-3e29-4c8a-890a-444352c40d6f" />

<img width="729" height="573" alt="image" src="https://github.com/user-attachments/assets/a2b132ea-8b2f-4a36-8cd5-859ac1a1c94e" />

<img width="837" height="639" alt="image" src="https://github.com/user-attachments/assets/92799df7-d29a-471f-ab68-9c32ec118f53" />


Lapse links <a href="https://lapse.hackclub.com/timelapse/VgRdHrHr_IoX">here</a> and also here <a href="https://lapse.hackclub.com/timelapse/VgRdHrHr_IoX"> here </a>


**Total time spent: 2h**
