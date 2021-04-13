# Welcome to the **BMW_Econometer_Mod** wiki!

All we know the "_econometer_" gauge in the old BMWs, but... how it works?

 ![Example](https://i.ibb.co/YL25z7Z/imagen.png)

I don't know very well but I think that two signals are involved here: the duty cycle (Pulses) of one injector and the speed signal from the rear diff.

From the injector pulses we can obtain the litres per minute (hour, or what you want), with the speed we can convert that to litres in 100km (or whatever unit you use, like; MPG, Gallon per coup of tea, or miles per donuts)  

![](https://i.ibb.co/jbjJr0T/imagen.png)
![](https://i.ibb.co/FD1pPLC/imagen.png)

![Explain](https://i.ibb.co/KKcydbC/imagen.png)![Explain2](https://i.ibb.co/pd4YBLk/imagen.png)

With an Arduino, we can generate this pulses to the injector signal to the dash. This allow to us to control the econometer gauge.
But wait... And the speed?
We have to know the speed to compensate this, because internally, the dashboard calculates the duty cycle signal plus the speed signal to show us in the econometer gauge.
We compensate the speed signal changing the duty cycle signal to can show whatever we want show in the econometer gauge.

***

## What is the purpose?
The main purpose is show the data that we want:
* Oil temperature
* Oil pressure
* Turbo pressure
* Exhaust gas temperature
* ...
* Or even connect with another custom ECU (MegaSquirt, Speeduino,...) to show whatever it can show.


## The main problem
The main problem is that when the speed is zero, if you put any signal in the injector line, it is infinite (∞).
When the speed is zero, we can't show anything if we don't touch the speed signal.

 