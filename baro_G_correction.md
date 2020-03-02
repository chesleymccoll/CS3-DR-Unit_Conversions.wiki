The **baro_G_correction** function calculates the barometric correction for gravity for a single variable. It is important to note that the correction value is dependent upon the latitude of the observation, and there is no conversion of units involved in the specific task that this routine performs. 

#     adopt gmode=1 for 1955-forward, and gmode=2 for data prior to 1955):
#           g1 (equation 1)   g2 (equation 2)   Comment
#           ---------------   ---------------   -----------------------------
#     1 =          g45               g0         yields List (1966), Table 47B
#     2 =          g0                g0         follows GRAVCOR (pre-1955)
#     3 =          g45               g45        (of unknown utility)
#     Conventions: g45 is a "best" estimate of acceleration of gravity at 45
#     deg latitude and sea level, and g0 is the value of standard (normal)
#     gravity "to which reported barometric data in mm or inches of mercury
#     shall refer, but it does not represent the value of gravity at latitude
#     45 deg, at sea level"


* **input(barometric pressure,latitude,gmode)**
* **output(Gravity Correction)**

***