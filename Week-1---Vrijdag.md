Tijdens deze les hebben we het gehad over Import & export, functional programming en .map(), .filter(), .reduce(). 
## Import & export
Door verschillende JavaScript bestanden te gebruiken maak je een grotere applicatie overzichtelijker, schoner en beter te debuggen. Om de bestanden wel met elkaar te laten interacten gebruik je import en export.
### Import
### Export
## Functional programming
## .map(), .filter(), .reduce() 
### .map()
Map is eigenlijk een foreach die je de mogelijkheid geeft om te chainen met bv filter of reduse. 

```
const newArray = data.map(item => {
	let lowerCase = item.name.toLowerCase();
	
	console.log(item.name === "Robert")
	
	return {
		id: parseInt(item.id),
		name: lowerCase.charAt(0).toUpperCase() + lowerCase.slice(1),
		kaas: Boolean(item.kaas)
	}
})
```

### .filter()
Filter is een boolean die dus alleen een True of false teruggeeft, net als bijvoorbeeld een if else statement.

```
.filter(item => {
	return item.name !== "Robert" //
})
```

### .reduce()