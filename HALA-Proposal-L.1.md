# Problem
In recent years, Seattle has seen rent and housing prices rise precipitously. This financial pressure has caused many people to move from Seattle or prevented new people from moving to Seattle. There have been a few social and political campaigns designed to better understand the growth Seattle is experiencing so that we might continue to allow all sorts of people to live in and around the city. The Housing Affordability and Livability Agenda was created by a committee at the city government's behest to investigate possible solutions to the housing market price-out.


# Proposal 
## HALA 
Hala is a collection of proposals to ensure affordable housing for those at risk while also improving the livability of houses across Seattle. While HALA contains 65 proposals, we will scope this study to just one. 

## HALA Proposal L.1: Prioritize Use of Public Property for Affordable Housing
> Quality infill sites for multifamily development are both limited and costly in Seattle, especially in areas
that are desirable for their location efficiency and access to amenities. The City and other public entities
own significant surplus and underutilized land that should be evaluated as resources that could be used
for the development of affordable housing although Seattle Comprehensive Plan goals, such as open
space, should also be considered.  

The City should work with other jurisdictions including the State of Washington, King County, Port of
Seattle, Seattle School District and Sound Transit, to create an inventory of public properties and
evaluate these to determine potential opportunities for affordable housing.  

For City owned property, the City should mandate that surplus and underutilized properties that are
suitable for housing development be prioritized for affordable housing. It should explicitly allow the sale
or lease of City-owned land at less than fair market value for affordable housing purposes, recognizing
that this comes at a cost to other city needs and general funds.  

When land is not suitable for housing development, the unrestricted proceeds from sale should be
dedicated to affordable housing development. The City should also create a mandate for the co-development
of affordable housing in conjunction with new public buildings and investments such as
community centers, libraries, public schools, and other institutions of learning.  

# Approach 
The city owns land that is un-utilized or under utilized. Our goal is to estimate the potential value of the land they own. We need to figure out the following: 
- How do we define under utilized? This is crucial to deciding whether the land should be put to better use or not?
- How big is the surplus of land? Is this initiative worth the effort?
- Where is the public land?
- Can we use a Zestimate-like service to estimate the value of the land?
- How much money/land do we need? How many people are at risk and need subsidized housing?
- When is the perfect time to sell this land to help the biggest number of people?
- Who will buy the land?

# Progress
We got the [list of publicly owned land](http://www.seattle.gov/Documents/Departments/FAS/RealEstateServices/2015-Annual-Property-Inventory-Report.pdf) owned by different government bodies in the city of Seattle. This data is difficult to parse because it's in a poorly formatted PDF. We made progress with cleaning the data set but for purposes of the pilot study we focused on only 10 of these.  
For each of these 10 lots, we calculated average price/acre for neighboring lots. We then proceeded to calculate the value of these 10 lots. 

# Next steps
We plan to completely clean our data set, and use the Zillow Search API or Zestimate API to estimate the value of of each plot of land. This would allow us to estimate the overall value of these land lots. 