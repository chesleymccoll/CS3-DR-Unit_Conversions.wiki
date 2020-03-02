### C3S Data Rescue Service - Unit Conversion Tools

This is a library containing collection of routines that have been developed to assist climate data rescuers in historical units conversions.

Getting started

Python is required. The original fortran format for these routines can be found here.  And a perl implementation can be found here.

Install the package

git clone git://github.com/C3S-Data-Rescue-Lot1-WP3/CS3-DR-Unit_Conversions

In this wiki you will find one page for each function (see panel on the right). You can also download all the documentation as a pdf. There is also a example use of the library.


## Typical workflow

Climate data are often typed into a spreadsheet that closely resembles the structure of the source (e.g., a weather log-book). Since the data structure is different for each source, it is usually not possible to work with large amounts of data until they are converted into a common machine-readable format (such as the SEF or IMMA).

As an example we have used the Jamestown 1886 from oldweather3 the logbook data was stored in two separate files one for ship positions at midnight/noon and the other for hourly observations:

**Transcribed Data** (that has been quality controlled for date/location and Observation accuracy)
	positions.qc.out.revised - ascii fixed field format of ship locations at noon.
        obs.qc.out.revised       - ascii fixed file field format of hourly ship observations (temp,pressure)

**Conversion Scrip**t
	to_imma.py 
          - apply conversions if necessary using lmrlib.py (time/barometric/temperature/wind)
          - add position only obs (filling in gaps)
          - convert dates to UTC (extra caution at dateline boundary oldweather3 data assumes that the 
                                  ships logs reflect correct hemisphere)
**Converted Observations**
	imma.jamestown 


