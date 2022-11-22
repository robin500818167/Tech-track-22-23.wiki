# Oplossing API
Na het weekend lag de hosting van mijn API er nog steeds uit. Maar ik moet natuurlijk wel verder met mijn opdracht. Dus ik vroeg aan Vincent wat ik hiermee moest doen. Hij vond een GitHub repositorie van mijn API waar gewone JSON-bestanden in stonden van de data die ik gebruikte. Dat was een kleine wijziging in mijn code en toen deed mijn project het weer! 

# Barchart
Ik zat ook al lang te kloten met mijn barchart. Alle voorbeelden die ik opzocht waren met objecten in arrays en ik had alleen een gewone array en wist dus niet zo goed hoe ik bij de data kon komen die ik nodig had. Na de hulp van Vincent bleek het ook helemaal niet zo simpel te zijn als ik gedacht had. Allereerst moest er een extra parameter aan gegeven worden om de array op te kunnen halen. `.attr("y", (d, i) => y(hourCount[i]))`

Ook de x as was ingewikkelder dan ik dacht. Vincent gaf de tip om, maar gewoon alle getallen er in te zetten, want een oplossing zoeken zou langer duren dan het er gewoon hard in zetten. De reden dat het er hard in kan is omdat elke dag bestaat uit 24 uur. Dat wordt nooit meer of minder. Daarnaast is er in de game op alle momenten van de dag wel een vis te vangen, dus zal de grafiek ook nooit 0 zijn. `  .domain([ 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23])`

Eindelijk werkt de barchart naar behoren en kan ik verder met mijn plannen. Ik ben zowel met die API-problemen als het gekut met de barchart hoop kostbare tijd verloren. Ik ga nu stapje voor stapje mijn project uitbreiden en kijken hoever ik kom. 