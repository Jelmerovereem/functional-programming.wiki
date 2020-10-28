1. Are the city parking spots payment methods more modern than outside the city?
   1. I need the [_Open Data Parkeren: BETAALMETHODE GEBIED_](https://opendata.rdw.nl/en/Parkeren/Open-Data-Parkeren-BETAALMETHODE-GEBIED/r3rs-ibz5) dataset for this.
   1. The variables I need are:
      1. AreaManagerId
      1. AreaId
      1. PaymentMethod

***

2. Do more expensive cars have other colors than cheaper cars?
   1. I need the [_Open Data RDW: Gekentekende_voertuigen_](https://opendata.rdw.nl/Voertuigen/Open-Data-RDW-Gekentekende_voertuigen/m9d7-ebf2/) dataset for this question.
   1. Variables:
      1. Merk
      1. Handelsbenaming
      1. Eerste kleur

***

3. Do residents have more nuisance because of parking spots?
   1. I need multiple datasets for this:
      1. _A dataset with the nuisance that residents experience, maybe at [CBS Open data](https://www.cbs.nl/nl-nl/onze-diensten/open-data)_
         1. _Location (GeoData)_
         1. _Nuisance grade_
      1. [_Open Data Parkeren: GEOMETRIE GEBIED_](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEOMETRIE-GEBIED/nsk3-v9n7) for the location of the parking spots
         1. AreaId
         1. GeoDataAsText

***

4. Are parking spots with a bigger capacity more expensive or paid?
   1. I need multiple datasets for this question:
      1. [_Open Data Parkeren: SPECIFICATIES PARKEERGEBIED_](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s) for the capacity
         1. AreaId
         1. Capacity
      1. [_Open Data Parkeren: GEBIED_](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBIED/adw6-9hsg) for if the spot is paid
         1. AreaId
         1. UsageId

***

5. Where is the cheapest parking spot especially for your car?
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
      1. _A dataset with cars and their height_
         1. _Car height_

***

6. Do residents have more nuisance because of busy (car)roads?
   1. I need multiple datasets:
      1. _A dataset with the nuisance that residents experience, maybe at [CBS Open data](https://www.cbs.nl/nl-nl/onze-diensten/open-data)_
         1. _Location / name_
         1. _GeoData_
         1. _Nuisance grade_
      1. _A dataset with (busy) roads, maybe at [data.overheid.nl](https://data.overheid.nl/) or at [Rijkswaterstaat open data](https://www.rijkswaterstaat.nl/zakelijk/open-data)_
         1. _Road id/name_
         1. _Business_
         1. _GeoData_