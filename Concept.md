## Debrief

I am currently working for a dutch news institution called the "Volkskrant". We as students have been given the task of cleaning and transforming data pertaining to cars in dutch cities. This data will then be visualized in charts or maps so it can be used in articles by journalists.

# functional-programming

 ### Guiding question :
 Does the relative/Absolute distance between parking garages have an impact on the individual price of these garages?
 
 #### Required Data:
 
 AreaID : Identifying code of a parking area or facility.
 
 AreaManagerID : Identifying code of an owner/manager or parking-facilitator
 
 AreaDesc : Name of area
 
 UsageID : Description of the area.
 
 Location : Location in Longitude/Latitude
 
 FareCalculationCode : Code of a certain price calculation
 
 FareCalculationDesc : The description of a certain price calculation

### Expectations : 



My expectations are that areas that contain a high amount of parking garages, will have more competitive prices, while areas with few parking garages will try to monopolize on that fact.

I also expect densely populated areas to have higher prizes due to the high demand for parking spots.

### Required API's :

https://opendata.rdw.nl/resource/t5pc-eb34.json - GEO Parkeer Garages

https://opendata.rdw.nl/resource/nfzq-8g7y.json - Open Data Parkeren: TARIEFBEREKENING


