## De opdracht
> Maak een demo op basis van een user story. Zorg dat alle gebruikers, met alle browsers, in iedere context minimaal de core functionaliteit te zien/horen/voelen krijgen en maximaal een hele goede user experience.
> 
> **Gebruikte User Story** <br>
>Ik wil een enquête kunnen invullen over de minor Web Development, met verschillende antwoordmogelijkheden. Als ik de enquête niet afkrijg, wil ik later  weer verder gaan met waar ik ben gebleven.

### Opdelen in de 3 lagen van PE
![IMG_0098](https://user-images.githubusercontent.com/70577898/162171706-1955eaee-bb69-4762-a031-3cdb502d9e7f.jpg)


Om de ervaring zo goed mogelijk te maken is het belangrijk om na te denken over:
* De vragen die je aan de gebruiker stelt (Welke vragen zijn echt relevant en welke kan ik er beter uitlaten?)
* Hoe stel je de vragen? (Welke tone of voice gebruik je?)
* Hoe wordt het antwoord ingevuld? (Welke HTML etc.)
* Zijn er foute antwoorden?

## 💻 Test verslag
**Fonts** <br>
Ik gebruik Arial als font. Ik ging er vanuit dat op bijna iedere computer dit font wel zou staan. Op het device waarop ik ging testen was dat dus niet zo. Ik heb dit opgelost door gebruik te maken van @font-face met meegeleverde font folder. Op deze manier weet ik zeker dat de font bij iedere browser te zien zal zijn.<br>

**Brede tabellen** <br>
In het begin krimpte de tabel met de pagina mee. Dit was niet wenselijk, omdat de tekst hierdoor heel klein werd. Toen ik dat had aangepast groeide de tabel op mobiel natuurlijk groter dan zijn parent-element. Door een div om de tabel te zetten en overflow-x auto gaat de pagina niet stuk en kan de gebruiker toch de hele tabel zien.<br>

**Confirm voor versturen** <br>
Als extra functionaliteit heb ik dat de gebruiker moet bevestigen dat hij de enquête wil versturen. Niet op iedere browser werkt dat. Aangezien de website ook gewoon goed werkt zonder de bevestiging, heb ik hier geen echte oplossing voor gezocht. De pagina werkt nog steeds zo goed als het zou kunnen werken en maakt verder niks stuk. <br>

**Gegevens opslaan in sessionStorage** <br>
Om later verder te kunnen gaan, moet de ingevulde data ergens opgeslagen kunnen worden. Dit heb ik gedaan met sessionStorage. SessionStorage is sowieso bruikbaar op alle nieuwere versies van browsers. Op oudere browser van 2006 of ouder is het niet bruikbaar. Toch gebruik ik deze feature wel, omdat het de pagina niet stuk maakt als er een oudere browser gebruikt wordt.

### Gebruikte test-browsers
* Chrome Desktop
* Safari Desktop
* Chrome mobiel
* Samsung internet mobiel
* IE op de microsoft surface

### Gebruikte tools & bronnen
* [Caniuse](https://caniuse.com/)
  * Basic dingen als: padding, margin, flexbox, font-weight, text-transform
  * Maar ook minder gebruikelijk dingen als: Confirm, border-collapse, eventlistener, sessionStorage & querySelector
* JavaScript uitzetten in de browser
* CSS uitzetten in de browser
* [Gegevens opslaan in sessionstorage](https://webscraping.pro/save-input-value-on-page-refresh-using-sessionstorage/)
* [Contrast checker](https://coolors.co/contrast-checker/)
* Docenten
* Mede studenten
