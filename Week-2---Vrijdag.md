De reden dat ik gekozen heb voor een SVG-achtergrond is omdat ik per categorie een eigen achtergrond kleur wilde. Bij vissen blauw, insecten groen en fossielen bruin. Ik dacht dat het mogelijk was om de kleur nog aan te passen als de SVG als achtergrond stond in de CSS, maar las online dat dat dus niet kan. Dit is erg jammer want er staat nu een vrij groot SVG blok in mijn HTML met de nodige CSS er bij om het als een achtergrond te laten functioneren. Om de kleur te laten veranderen kun je een button klikken per categorie en aan de hand daarvan veranderd de achtergrond en later dus ook de grafiek. 

```
document.getElementById('fish').onclick = () => {
    document.getElementById("svg").style.backgroundColor = "#7DC9C3";
    document.getElementById("svg").style.fill = "#72B5B0";
};
```