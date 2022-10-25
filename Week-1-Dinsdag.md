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
```
const data = [
	{
		name: "robert",
		age: "29",
		residence: "Amsterdam",
		work: {
			title: "Lecturer",
			employer: "Hogeschool van Amsterdam"
		}
	},
	{
		name: "berend",
		age: "32",
		residence: "Rotterdam",
		work: {
			title: "Front-end Developer",
			employer: "DEPT"
		}
	},
	{
		name: "ubaida",
		age: "26",
		residence: "Amersfoort",
		work: {
			title: "Project Manager",
			employer: "Clarify"
		}
	}
];
function transformArrOfObj() {
  //Loop door alles in de array
	data.forEach(function (element) {
    //Werk wordt bij allemaal verwijderd
     var del = "work";
     delete element[del];
    //eerste letter wordt een hoofdletter de rest niet
    element.name = element.name.charAt(0).toUpperCase() + element.name.slice(1).toLowerCase();
    //van alle leeftijden strings maken
    element.age = parseInt(element.age, 10);
    });
// sorteren op leeftijd  
data.sort((a, b) =>  a.age - b.age);  
console.log(data)
}
transformArrOfObj() //Uitkomst:
[
        {
		name: "Ubaida",
		age: "26",
		residence: "Amersfoort"
	},
	{
		name: "Robert",
		age: "29",
		residence: "Amsterdam"
	},
	{
		name: "Berend",
		age: "32",
		residence: "Rotterdam"
	}
	
];
```