## Concept / research questions

### Concept
The concept/theme for this data visualization is **the car in the city**.  
![Car picture](https://user-images.githubusercontent.com/58043913/97427209-8c5ede80-1914-11eb-87e5-995beecd0171.jpg)  
<span>_Photo by <a href="https://unsplash.com/@ev25?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText">Evgeny Tchebotarev</a> on <a href="https://unsplash.com/s/photos/car?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText">Unsplash</a>_</span>

The stakeholders in this concept/theme are:
* automobilists
   * The main road users, the actual **cars in the city**
   * Want simple, cheap parking
* other road users (cyclists, scooter drivers, etc.)
   * In traffic you come in touch with multiple different people
   * Want safety
* parking managers
   * The owners of parking spots
   * They want as much revenue as possible
* township
   * Want minimal casualties and accidents
   * Want environmentally friendly infrastructure
* road workers

***
### Main theme question
_What is the easiest and cheapest way to park in the city throughout the Netherlands?_

### Subquestions
Down below I've written some research questions I can explore for creating a data visualization.  
To answer the main theme question I first need some subquestions, I need research questions [1](https://github.com/Jelmerovereem/functional-programming/wiki/Concept-research-questions#1-are-the-city-parking-spots-payment-methods-more-modern-than-outside-the-city), [4](https://github.com/Jelmerovereem/functional-programming/wiki/Concept-research-questions#4-are-parking-spots-with-a-bigger-capacity-more-expensive-or-paid) and [5](https://github.com/Jelmerovereem/functional-programming/wiki/Concept-research-questions#5-where-is-the-cheapest-parking-spot-especially-for-your-car) to get to translate this data into a data visualization which will answer my main question.
***


### 1. Are the city parking spots payment methods more modern than outside the city?
   1. I need the [_Open Data Parkeren: BETAALMETHODE GEBIED_](https://opendata.rdw.nl/en/Parkeren/Open-Data-Parkeren-BETAALMETHODE-GEBIED/r3rs-ibz5) dataset for this.
   1. The variables I need are:
      1. AreaManagerId
      1. AreaId
      1. PaymentMethod

***

### 2. Do more expensive cars have other colors than cheaper cars?
   1. I need multiple datasets:
      1. I need the [_Open Data RDW: Gekentekende_voertuigen_](https://opendata.rdw.nl/Voertuigen/Open-Data-RDW-Gekentekende_voertuigen/m9d7-ebf2/) dataset for this question.
         1. Merk
         1. Handelsbenaming
         1. Eerste kleur
      1. _Dataset with cars and their price_
         1. _Car price_
***

### 3. Do residents have more nuisance because of parking spots?
   1. I need multiple datasets for this:
      1. _Dataset with the nuisance that residents experience, maybe at [CBS Open data](https://www.cbs.nl/nl-nl/onze-diensten/open-data)_
         1. _Location (GeoData)_
         1. _Nuisance grade_
      1. [_Open Data Parkeren: GEOMETRIE GEBIED_](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEOMETRIE-GEBIED/nsk3-v9n7) for the location of the parking spots
         1. AreaId
         1. GeoDataAsText

***

### 4. Are parking spots with a bigger capacity more expensive or paid?
   1. I need multiple datasets for this question:
      1. [_Open Data Parkeren: SPECIFICATIES PARKEERGEBIED_](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s) for the capacity
         1. AreaId
         1. Capacity
      1. [_Open Data Parkeren: GEBIED_](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBIED/adw6-9hsg) for if the spot is paid
         1. AreaId
         1. UsageId

***

### 5. Where is the cheapest parking spot especially for your car?
   1. I need multiple datasets:
      1. [_Open Data Parkeren: TARIEFDEEL_](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TARIEFDEEL/534e-5vdg) for the prices
         1. AreaManagerId
         1. FareCalculationCode
         1. StartDateFarePart
         1. StartDurationFarePart
         1. EndDurationFarePart
         1. AmountFarePart
         1. StepSizeFarePart
      1. [_Open Data Parkeren: SPECIFICATIES PARKEERGEBIED_](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s) for the maximum height
         1. AreaManagerId
         1. AreaId
         1. MaximumVehicleHeight
      1. _Dataset with cars and their height_
         1. _Car height_

***

### 6. Do residents have more nuisance because of busy (car)roads?
   1. I need multiple datasets:
      1. _Dataset with the nuisance that residents experience, maybe at [CBS Open data](https://www.cbs.nl/nl-nl/onze-diensten/open-data)_
         1. _Location / name_
         1. _GeoData_
         1. _Nuisance grade_
      1. _Dataset with (busy) roads, maybe at [data.overheid.nl](https://data.overheid.nl/) or [Rijkswaterstaat open data](https://www.rijkswaterstaat.nl/zakelijk/open-data)_
         1. _Road id/name_
         1. _Business_
         1. _GeoData_

## Sources
1. [Car photo](https://github.com/Jelmerovereem/functional-programming/wiki/Concept-research-questions#concept): [https://unsplash.com/photos/aiwuLjLPFnU](https://unsplash.com/photos/aiwuLjLPFnU)