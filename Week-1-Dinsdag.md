## Opdrachten
### Opdracht 1
```
const data = [
	1,
	2,
	"3",
	"4",
	5
]

function convertArrayStringsToNumbers() {
	let newData = data.map(i=>Number(i));
	

	console.log(newData);
}

convertArrayStringsToNumbers(); // Uitkomst: [1,2,3,4,5]
```
### Opdracht 2

```
const data = [
	"robert",
	"vincent",
	"lAuRa",
	"Cas",
	"wIMER",
	"rOOs"
];

function convertArrayStringsToNumbers() {
const lowercased = data.map(name => name.toLowerCase());
      for(var i = 0 ; i < lowercased.length ; i++){
        lowercased[i] = lowercased[i].charAt(0).toUpperCase()+ lowercased[i].substr(1);
    } 
console.log(lowercased)
}

convertArrayStringsToNumbers(); // Uitkomst: ["Robert","Vincent","Laura","Cas","Wimer","Roos"]
```

### Opdracht 3