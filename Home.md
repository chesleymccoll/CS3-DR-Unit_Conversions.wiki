C3S Data Rescue Service - Unit Conversion Tools

This is a library containing collection of routines that have been developed to assist climate data rescuers in historical units conversions.

Getting started

Python is required. The original fortran format for these routines can be found here.  And a perl implementation can be found here.

Install the package

The easiest way to install dataresqc is by using the library devtools. After opening R, execute

devtools::install_github("c3s-data-rescue-service/dataresqc")
If you do not have devtools, install it with

install.packages("devtools")
After the installation is complete, you can load dataresqc with:

library(dataresqc)
At this point, several useful functions will be available to you to analyze and flag your data. In this wiki you will find one page for each function (see panel on the right). Moreover, each function has a built-in documentation that you can call from the R command line by writing ? followed by the name of the function. You can also download all the documentation as a pdf. There is also a tutorial on how to use the package.

A couple of functions will require an additional package: ggplot2. You can install it with:

install.packages("ggplot2")
Data format

The package dataresqc reads and writes the standard data format defined by the C3S Data Rescue Service, called the Station Exchange Format (SEF). You can use the function write_sef to convert your data into SEF. The main purpose of the SEF is to facilitate data and metadata exchange, therefore its use is strongly recommended if you plan to share your data with the scientific community.

If you do not want to use the SEF, all functions can also read R data frames with the structure described in the documentation of each function.

The tools in dataresqc are designed for sub-daily and daily observations of temperature, precipitation, pressure, wind, humidity, cloud cover, and snow. Some of the functions, however, can deal with pretty much any numeric climate variable. Monthly and annual data are currently not supported.

The only strict requirement on the data format is that the variable names should follow the C3S Data Rescue Guidelines for Metadata Inventories. A list of accepted variable codes is given in this table or in the R variable Variables provided with dataresqc. On the other hand, any commonly-used modern unit is accepted and will be converted automatically to metric units.

Output

Most functions produce either a table of suspicious values or a plot (or both). The table of suspicious values is a text file that looks like this:

Var	Year	Month	Day	Hour	Minute	Value	Test
ta	1804	4	13	12	0	8	wmo_time_consistency
ta	1804	4	13	13	30	15.5	wmo_time_consistency
ta	1808	3	30	12	0	-0.875	wmo_time_consistency
ta	1808	3	30	13	45	7.875	wmo_time_consistency
ta	1810	2	22	7	30	-19.625	climatic_outliers
ta	1810	7	26	13	0	18.75	duplicate_times;wmo_time_consistency
ta	1810	7	26	13	0	29	duplicate_times;wmo_time_consistency
ta	1813	6	15	22	0	17.125	duplicate_times;wmo_time_consistency
ta	1813	6	15	22	0	23.625	duplicate_times;wmo_time_consistency
ta	1816	2	1	7	45	-21	climatic_outliers
Each row represents a suspicious observation and the last column indicates which test(s) (semicolon-separated) flagged that observations. The table of suspicious values can be easily translated into quality flags in SEF files by using the function write_flags. Before doing that, false alarms should be removed manually from the table.

Typical workflow

Workflow

Climate data are often typed into a spreadsheet that closely resembles the structure of the source (e.g., a weather log-book). Since the data structure is different for each source, it is usually not possible to work with large amounts of data until they are converted into a common machine-readable format (such as the SEF).

After formatting, the next step is the quality control. The main goal is to detect and correct typos and similar errors made during the digitisation process (including errors in the formatting), and to flag the remaining suspicious values. The workflow should be the following:

Apply the quality tests
Check the suspicious values in the original source
Correct typos in the file where data were originally digitised (not in the formatted data!), and/or fix bugs in the formatting procedure
Convert again the data to the common format
Repeat the previous 4 points until no suspicious values are related to the digitisation process.
Remove false alarms from the output of the quality tests, or add new lines for suspicious values that were not detected by the tests (use a meaningful name in the Test column to explain the issue, such as 'spatially inconsistent'; use the name of a plotting function if that function allowed you to detect the problem)
Add the flags to the formatted data (if SEF, use write_flags).
It is possible to apply all tests at once (function qc), but this gives less flexibility on thresholds (which might need adjustments depending on the climatic zone).

It is good practice to correct only the errors made by you when digitising the data, and not those made by the observer in the original source (those should be only flagged). Some exceptions are allowed (for example, an obvious typo that would result in a physically impossible value), but they should be documented in the original digitisation format (e.g., spreadsheet).

Most importantly: never delete any data, no matter how bad you think they are. Somebody else might not share your same opinion and find them useful in ways you did not imagine. If you delete them, they are likely lost forever.