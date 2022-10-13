# Welcome to the STAT422-Group-Project wiki!

# STAT422-Group-Project


## 2022-09-22 Project Launch 
We came up with several topics including bus utilization, cycleway use frequency and traffic accidents by location.
After discussion we decided to work on traffic accidents by location in Christchurch. One useful dataset we found
at NZTA website is the Crash Analysis System which contains crash data from 2000 to 2022 with details. The information
about this dataset can be found at https://www.nzta.govt.nz/safety/partners/crash-analysis-system/. We are planning to 
do some wrangling with this dataset or a subset of it to provide some insights on different factors such as weather, 
car model/age and time of the day might have on the cause of accidents.

## 2022-09-29 Project Prototype

Column description  https://opendata-nzta.opendata.arcgis.com/pages/cas-data-field-descriptions
target audience: city council
redundant columns: TBD
topic: frequency vs location/streetlight/traffic control/speed/stray animal/number of lanes(?)/road lane/slip or flood

Kyle: frequency count of location;identify redundant columns; coordinates conversion

Kenneth: road lane/number of lanes

Miguel: speed/traffic control

Xiaoshi: street light/stray animal/slip or flood

R graph gallery for interactive map: https://r-graph-gallery.com/interactive-charts.html

NZMG to lat lon converter: https://www.geodesy.linz.govt.nz/concord/

## 2022-10-13 Column selection
advisorySpeed
bicycle
cliffBank
flatHill
guardRail
light
motorcycle
NumberOfLanes
roadLane
speedLimit
streetLight
trafficControl
trafficIsland
weatherA
weatherB

## Collating All Accidents

Hi,

The 'top' 25 locations for traffic collisions follow. At about line 290 the incidence has 
declined to 10 over 10 years which, it seems to me, kinda isn't worth reporting an average 
of one per year which, statistically could occur anywhere.

The question is: "what ought to be the minumum number of prangs (accidents) to be recorded
over 10 years. I'm included to consider 35 (3.5 per year at the same location to warrant
attention) but I realise that the number 35 is a bit arbitary. If we agree on 30 prangs
over 10 years (3 per year) then the lenght of the file is 132 rows.  

Also, I think we can remove locations such as SH (state highways) because they are not
a Christchurch Council responsibility.

Thanks to Xiaoshi there, is a working version of the conversion from WGS84 to GPS. The code
is a bit of a hack because the string is quite sensitive. I've tweaked it a bit from the 
original and have 'unnamed' the named vector which could have been removed by either grep
or gsub() in R. The function also requires a package called (proj4) to be installed (which
is a minor pain; had to install a C library on my kick-about machine. 

I guess the next tasks for me are to:
1. compare the locations of major incidence for general characteristics and remove "obvious"
fields that I identified yesterday (Thu. evening)

1. convert the WGS84 cords to GPS by adding two additional columns

*     1	SH 1S, 614 			## my comment SH State Highway 1 south; SH 76;
*     2	SH 76, 506 
*     3	RICCARTON ROAD, 475 
*     4	SH 74, 463 
*     5	MOORHOUSE AVENUE, 461 
*     6	BLENHEIM ROAD, 413 
*     7	FERRY ROAD, 358 
*     8	SH 73, 348 
*     9	MAIN SOUTH ROAD, 325 
*    10	SH 75, 307 
*    11	MARSHLAND ROAD, 305 
*    12	MAIN NORTH ROAD, 305 
*    13	BEALEY AVENUE, 279 
*    14	FITZGERALD AVENUE, 250 
*    15	DYERS PASS ROAD, 231 
*    16	PAPANUI ROAD, 225 
*    17	LINWOOD AVENUE, 225 
*    18	MEMORIAL AVENUE, 214 
*    19	HAREWOOD ROAD, 187 
*    20	COLOMBO ST, 184 
*    21	GREERS ROAD, 179 
*    22	LINCOLN ROAD, 178 
*    23	WAIRAKEI ROAD, 161 
*    24	PAGES ROAD, 158 
*    25	HILLS ROAD, 148 
## ---------------------
## Proposed 'nod' to ethical undertakings.
### To be included as part of the introduction to the project which also ought to include a
* purpose
* intended audience
* methodology
* results
* conclusion
* possibly : an executive summary

**About 100 words**, identifying the foregoing, ought to be incorporated into the conclusion

For some decades, indeed from the inception of computer usage by 'industry' in the largest sense of the word,
there has been a tacit distinction between behaviour in regard to computers and that of filing cabinets or office
draws. In general the law prevents intrusions of filing cabinets etc via trespass but specific legalisation has been
enacted in all countries with with regard to 'computer hacking'.

Garczarek and Steuer (2019, p. 2) observe that "There is currently no generally agreed definition of data science" 
[concurring with the RSS p. 2] but the authors do cite an reference noting that (1) data science should become a profession
in the sense of a "grounding" in science, and a responsibility to society in the context that (2) exploratory statistics 
is a historical predecessor of data science.

There is also the philosophical distinction between ethics and morality. Ultimately ethics is concerned with the conduct
in question itself, in terms of free will of individuals and morality is concerned with the principles of right and wrong
often defined, if not enforced, in a cultural setting. The former Trade Practices Act, largely superseded by the Fair 
Trading Act (1986 NZ), is an example where ethical duties are imposed upon producers. 

The principal ethical dilemma is concerned with the balance between individual privacy and the right of access to reliable
information about the country and the location in which one resides. The principles that the Royal Statistical Society
(RSS) advocates are as follows

1. Seek to enhance the value of data science for society : recognise a professional responsibility
2. Avoid harm : (of any form; financial or reputation) to others and self
3. Apply and maintain professional competence : relates to 1 but emphasises 'best practice'
4. Seek to preserve or increase trustworthiness : relates to 1. and 2. 
5. Maintain accountability and oversight : relates to operating constraints with respect to (e.g.) algorithmic profiling

Garczarek and Steuer (p. 14) conclude with the observations that:
 
1. there is an obligation on the part of data scientists to consider the consequences of one’s actions and that
2. the responsibility for the consequences grows with the increasing reliance on information and data.

It is with these principles in mind that the study has been undertaken. 

**Conclusion**
To this end the project has ...(describe the ethical attributes of the project)

**References**

Garczarek, U. Steuer, D.	2019	Approaching Ethical Guidelines for Data Scientists	Research gate
									https://www.researchgate.net/publication/330410013

Floridi1, L. Taddeo1, M. 	2016	What is data ethics?	Oxford Institute, University of Oxford,
									http://dx.doi.org/10.1098/rsta.2016.0360

				2019	A Guide for Ethical Data Science	Royal Statistical Society (RSS)

-------------------------------------
Links for API
https://www.nzta.govt.nz/traffic-and-travel-information/use-our-data/about-the-apis/christchurchy-traffic-api/
===================
##	The story so far

The file **Filter2012.R** does the lifting; at least for the moment. The file contains the code
to 
1.	transform wg to gps
2. 	create a frequency count of location of streets.
3.	select serious and fatal accidents and
4.	remove non-useful information from location 1 (the main location)

The original idea was to create a table and monkey with the table (see the end of the file). However,
dplyr count was used instead because although I could convert 'toy' tables to arrays of df I could
not convert the table of street names to a df (and neither could the tutors).

For comparison I have uploaded **freqBangs.txt** as a comparison to what **Filter2012.R** creates.
There are a few differences but the serious accident count has declined to ones and twos. Overall,
both files are probably representative over the two decades. 

Only what is necessary to produce a freq count of data is active in **Filter2012.R**; the remainder
has been tested but is commented out.

*The next step (I believe) is to plot or record rankings by year. However are all serious instances to be
reported or the major instances to about 3 and then group the ones and twos*. There are pros & cons.

**The script using Linux** (same on a MAC with the unix stuff installed)

Rscript LocFreq.R | tr -s ' ' | sed -e 's/^ //' | awk FNR-1 |./a.out |sort -r -t, -n -k2 | awk -F, '{print $2, $1}' > freqBangs.txt

The command takes the output from the script file **and** 

i reduces multiple spaces [chr(32)] to a single space

ii. deletes the leading space 

iii.  deletes the first (actually blank) line

iv. a 'c' program combines the street and the count, that appears on a subsequent line, into a single line

v. sort descends '-r'; the delimiter is a ',' n = numeric on the 2nd field k = '2'

vi. pipe to awk (comma as field delimiter) and reverse the columns (qty first then location)

vii.  freqBangs.txt is a file to receive the output (that can be renamed)

-----------------------------------------------------------------------------------

## The next stage (at least for me)

As per the discussion undertaken at our recent meeting,  as I understand the matter, we require a: 
1. frequency of locations for serious and fatal injury and 
2. total for such events

As for recording fields or columns, I suggest as a temporary measure (final decisions may be made later), that
we include:

* GPS Lat/Long, location1, 
* crashSeverity (will be either serious or fatal), 
* light, 
* speedLimit, and 
* weatherA
* WGS84 (X & Y) can be included too. 

Selecting these fields requires one line so it isn't a big deal as a temporary measure. It is not the final product.
It seems to be that years 2012 .. 2021 should be placed into a 'for loop' and processed as follows:

for (y in years)\
  {\
  obtain frequency count of locations for the year\
  write to a file (.csv or .xlsx) for further analysis\
  obtain total frequency count for the year\
  }

plot the freq_count array against year (simple bar)\
then function coffee()

What does everyone think? In particular, if there is a more efficient method do let me know. I'll experiment
with group by and summary as Xiaoshi has suggested.

----------------------------------------------------------------------------------------------------------------

<div align="center"> 
<h2 align="center">  Project: Determining the frequency of location of serious and fatal accidents in the vicinity of Christchurch City.
</h2> </div>

Contributors: (surnames and email id to be added)\
	Xiaoshi\
	Miguel Montalla\
	Kennith\
	Kyle Hargraves		(kha166)\
	[square brackets imply footnotes or other references]

<h3 align="center">  Introduction to the Project </h3> </div>

**Purpose**

The purpose of the project is to create a mock report to the Christchurch City Council which identifies 
the location of serious accidents [defined by ..] and fatal accidents within or about Christchurch city. The report
may motivate some additional research by the Council with the objective of developing initiatives to reduce the
incidence of collisions at the locations identified. 

**Intended audience**

The project ought to be of interest to anyone who is in an  administrative local government position within Canterbury or anyone associated with the transport industry or indeed any member of the public concerned with reducing the incidence of fatal or serious traffic collisions.

**Methodology**

The question that confronts any data scientist is how best to present the data to obtain 

i the maximum information from the dataset and 

ii to present the data (tables, graphs, descriptions) in a comprehensive and comprehendible  manner.

The question does not lend itself to an uniform answer but is contingent upon the nature or completeness
or integrity of the data and, to a large extent, the intended audience. The technical specifics are often
omitted for a general audience. 

This project is obliged to address the forgoing question also. One approach may well be to consider
the location with the least number of missing values and from that location collate the instances
by street name as a group and count the instances. A second approach, which is the adopted approach for
the project, is to consider the two locations provided [referred to in the data file] as 'location1' and
'location2' and undertake a frequency of collisions upon that basis. The former approach is likely to provide
a greater number of incidents of collission but it is deemed by the group that the serious collusions identified
will be represenative of serious collussions in general. 

The information obtained from this approach is presented in summary as a table and also graphically as a heat 
map {or interactive map}

The data source for the project is a .csv spreadsheet, namely, 'Crash_data_chch.csv' which contains almost 
52,000 rows and 72 columns recording official traffic accidents over the last 21 years. The data for 2022,
at the writing of the report, is incomplete.  

Although the data source spans two decades collisions over the last decade were deemed more relevant upon
the assumption that corrections with regard to policy may have been implemented over the period 2000-2011
and that data that spans a decade is the more useful, contemporary, data.

**Ethical Considerations**

For some decades, indeed from the inception of computer usage by 'industry' in the largest sense of the word,
there has been a tacit distinction between behaviour in regard to computers and that of filing cabinets or office
draws. In general the law prevents intrusions of filing cabinets etc via trespass but specific legalisation has
been enacted in all countries with with regard to 'computer hacking'. It would appear, from a legal point of view,
that the latter activity is deemed more detremental than the former.

Nevertheless, Garczarek and Steuer (2019, p. 2) observe that "There is currently no generally agreed definition
of data science" 
[concurring with the Royal Statistical Society (RSS) p. 2] but the authors do cite an reference noting that 
1. data science
should become a profession in the sense of a "grounding" in science, and a responsibility to society in the context that
2. exploratory statistics is a historical predecessor of data science.

The principal ethical dilemma for data science is concerned with the balance between individual privacy and the right of
access to reliable information about the country and the location in which one resides. The Royal Statistical Society advocates five principles but the two main principles are to: 

i seek to enhance the value of data science for society : i.e. recognise a professional responsibility and

ii avoid harm : (of any form; financial or reputation) to others and, by implication, self

**results**

**conclusion**

