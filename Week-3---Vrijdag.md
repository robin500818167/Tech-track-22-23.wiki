# Lesstof
## Events
We kregen vrijdag voornamelijk uitleg over de tooltip. Dit is een soort van hover over je barchart heen dat je nog wat extra informatie kunt weergeven. Dit kan handig zijn in mijn project om te laten zien welke vissen er welk uur zijn.

## Filtering
De naam zegt het al filteren. Je kunt je data uit elkaar halen door bijvoorbeeld te filteren op week etc. Ook dit heb ik nodig in mijn project omdat ik straks wil filteren op maand.

## Count, sum en mean
Dit zijn functies om met je data te rekenen. 
* Count → tellen
* Sum → een som uitrekenen
* Mean → gemiddelde van je data berekenen

## Rollups
Dit vond ik wat ingewikkelder, maar heeft ook met berekenen van je data te maken, maar dan kun je bijvoorbeeld zien hoe vaak maandag in je dataset terugkomt.

## Enter, update, exit
Dit zijn functies die tegenwoordig join voor je uit handen neemt. Voordeel van het oude is dat je het makkelijk kan animeren en zien welke data er bij komt of weggaat. 

# Hulp bij D3
Ik heb een tijdje bij vincent gezeten om mijn probleem van gister proberen op te lossen. We zijn lang bezig geweest voor iets wat blijkbaar al in mijn API zat maar ik geen idee van had. Uiteindelijk zijn we er met deze code uit gekomen

```
var hourCount = [];
newdata.forEach(d => {
    d.availability["time-array"].forEach(h => {
        if  (hourCount.hasOwnProperty(h))  {
            hourCount[h]++
        } else {
            hourCount[h] = 1;
        }
     } )
})
console.log('hourCount', hourCount)
```
