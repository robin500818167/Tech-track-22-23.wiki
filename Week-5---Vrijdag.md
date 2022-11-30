# Documentatie en Vercel
Tijdens deze les kregen we informatie over hoe we dit project moeten documenteren. Gelukkig had ik elke week al aardig bij gehouden wat ik gedaan had en wat de lessen in hielden, dus daar had ik nog weinig werk aan. Ik moest nog wel mijn readme vullen en aan het einde een conclusie schrijven. 

## Vercel
Vercel ging in het begin minder soepel met het uploaden er op. Ik kreeg vrij snel al een foutmelding. Uiteindelijk moest er een scriptje in mijn project bij die het probleem oplost met vite en vercel.

```
import { defineConfig } from 'vite'

export default defineConfig({

  base: "./"

})
```