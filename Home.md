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