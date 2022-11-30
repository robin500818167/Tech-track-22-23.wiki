# Filter
Tijdens de les heb ik eerst met Laura alle foutmeldingen gefixt. Maar toen deed de filter functie het nog steeds niet, dus er ging ergens nog iets mis. Samen met Vincent hebben we een uur mijn gehele code om gegooid en alles in functies gezet en de filter weten op te lossen. Ik licht hieronder even wat stukjes uit

Hier maakt hij in de variabele newdata een filter die controleert of d (het dier) de maand bevat in month-array-northern. month-array-northern bevat in mijn array per dier welke maanden ze op het eiland aanwezig zijn. 

```
  newdata = newdata.filter(d=> {
  return  d.availability["month-array-northern"].includes(month)
```

Hier pakt hij alle buttons in id filter en als daar op geklikt is dan voert hij updatechart (zie in code hierna) uit. Door Value haalt hij op, op welke button geklikt is. 1 = januari, 2 = februari etc. Initchart is alle statische data binnen de grafiek (die dus niet wijzigen).
```
window.addEventListener('DOMContentLoaded', (e) => {
  d3.selectAll("#filter button").on("click", (e) => {
    updateChart(e.target.value)
  });
  initChart();
  updateChart(1);
```

Hier komt een hoop samen. Elke keer als er dus op een andere filterknop gedrukt wordt dan voert hij deze opnieuw uit met de desbetreffende naam. Hij pakt hier dan de data die hij nodig heeft en zet dat in const data en maakt vervolgens een nieuwe chart met de juiste data. 
```
async function updateChart(month) {
  month = Number(month);
  const data = await filterData(month);
  drawChart(data);
}
```