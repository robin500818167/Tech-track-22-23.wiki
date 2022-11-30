Tijdens de les heb ik gevraagd om hulp bij het updaten van mijn api na het klikken op een button. Uiteindelijk dacht ik geholpen te zijn maar zat ik eigenlijk nog steeds met dezelfde vraag. De code die ik had staan hebben we wel verbeterd want het was niet de bedoeling om een variabele echt in de url te zetten dus dat hebben we uit elkaar gehaald. 

Dus van dit:
```
const CONFIG = {
	url: `http://acnhapi.com/v1/${sort}`
}
```

Naar dit:

```
const CONFIG = {
	url: `http://acnhapi.com/v1/`
}
```

```
return request(`${CONFIG.url}${sort}`);
```