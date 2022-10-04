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
