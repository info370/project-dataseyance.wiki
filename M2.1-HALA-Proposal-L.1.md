# Problem
In recent years, Seattle has seen rent and housing prices rise precipitously. This financial pressure has caused many people to move from Seattle or prevented new people from moving to Seattle. There have been a few social and political campaigns designed to better understand the growth Seattle is experiencing so that we might continue to allow all sorts of people to live in and around the city. The Housing Affordability and Livability Agenda was created by a committee at the city government's behest to investigate possible solutions to the housing market price-out.


# Proposal 
## HALA 
Hala is a collection of proposals to ensure affordable housing for those at risk while also improving the livability of houses across Seattle. While HALA contains 65 proposals, we will scope this study to just one. 

## HALA Proposal L.1: Prioritize Use of Public Property for Affordable Housing
The premise of this recommendation is summed up with the below quote.
> The City and other public entities own significant surplus and underutilized land that should be evaluated as resources that could be used for the development of affordable housing although Seattle Comprehensive Plan goals, such as open space, should also be considered.  

The complete text can be found [here](https://seattle.legistar.com/View.ashx?M=F&ID=3911592&GUID=CD12BA10-A79E-49CB-A01F-6815666ABD7E) on page 20.

The recommendations are: 
* To utilize public lands for affordable housing, by literally building on land that may have been acquired from other projects.
* To sell lands that are not suitable for building and put the money into affordable housing development.
* When developing public facilities like libraries, schools, and community centers- to also build some affordable housing.

# Uncertainties 
The city owns land that is un-utilized or under utilized. Our goal is to estimate the potential value of the land they own. We need to figure out the following: 
- How do we define under utilized? This is crucial to deciding whether the land should be put to better use or not?
- How big is the surplus of land? Is this initiative worth the effort?
- Where is the public land?
- Can we use a Zestimate-like service to estimate the value of the land?
- How much money/land do we need? How many people are at risk and need subsidized housing?
- When is the perfect time to sell this land to help the biggest number of people?
- Who will buy the land?

# Progress
We got the [list of publicly owned land](http://www.seattle.gov/Documents/Departments/FAS/RealEstateServices/Property/2017-real-property-report.pdf) owned by different government bodies in the city of Seattle. This data is difficult to parse because it's in a poorly formatted PDF. We made progress with cleaning the data set but for purposes of the pilot study we focused on only 10 randomly sampled rows.  
For each of these 10 lots, we calculated average price/acre for neighboring lots. We then proceeded to calculate the value of these 10 lots. This data can be found in the CSV file. 

# Next steps
We plan to clean the complete data set, and use the Zillow Search API or Zestimate API to estimate the value of of each plot of land. This would allow us to estimate the overall value of these land lots. 