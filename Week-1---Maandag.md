## Belangrijke delen voor schoonmaken code

### Zonder witruimtes + Eerste een hoofdletter
Belangrijk dat .trim() eerst komt voordat je die tweede regel uitvoert, anders is [0] misschien een witruimte in plaats van een letter.
```
color = color.trim();
color = color[0].toUpperCase() + color.slice(1);
```
### Meerdere antwoorden los in de array zetten
.split zorgt er in dit geval voor dat de komma's er uit worden gehaald en .flat haalt alle dubbele arrays er uit en maakt er een array van.
```
let editedArray = newArray.map(item => item.split(','));				 
console.log(editedArray.flat())
```

## Gehele code

```
const seconds = 10;

function getData() {
	console.log('Grabbing new userdata...');
	fetch('https://opensheet.elk.sh/1tO9SS1f9RQZ0Ay0BmkczJVkCxWcAhzGtcSDpzheKTZI/responses')
		.then(res => res.json())
		.then(data => {		
			const newArray = [];
			data.forEach(item => {
				newArray.push(item["Wat is je favoriete soort huisdier?"])
			})		
			let editedArray = newArray.map(item => item.split(','));				 
			console.log(editedArray.flat())
		
			let clothes = {};
		
			editedArray.flat().forEach(color => {
				color = color.trim();
				color = color[0].toUpperCase() + color.slice(1);
				
				if(!clothes[color]) {
					clothes[color] = 0;
				}
				
				clothes[color] = clothes[color] + 1;
			})
		
			console.log(clothes);

getData();
```