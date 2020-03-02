The **baro_temp_correction** performs the temperature correction for a generalized temperature value, regardless of whether the units associated with the temperature value are given in degrees Fahrenheit or degrees Celsius. It is important to note that there is no conversion of units involved in the specific task that this routine performs.   

#          u  bp          t           of scale (ts)  of mercury (th)
#          -  ----------  ----------  -------------  -------------------
#          0  mm or mb    Celsius      0C             0C
#          1  Eng. in.    Fahrenheit  62F (16.667C)  32F (0C) (pre-1955)    
#          2  Eng. in.    Fahrenheit  32F (0C)       32F (0C) (1955-)
#          3  French in.  Reaumur     13R (16.25C)    0R (0C)

* **input(Barometric Pressure, Temperature, u )**
* **output(Correction value of Barometric Pressure)**

***