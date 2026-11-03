# Persoonlijk visitekaartje herontwerpen met SvelteKit en Directus

## 1. De opdracht

Voor deze opdracht heb ik mijn persoonlijke visitekaartje opnieuw ontworpen en verder ontwikkeld met SvelteKit. Het doel is om een digitaal visitekaartje te maken waarop mijn persoonlijke informatie duidelijk en overzichtelijk wordt weergegeven.

Op mijn visitekaartje staan mijn naam, rol, introductie, vaardigheden, kwaliteiten, droom en hobby's. Ik wil met het ontwerp mijn persoonlijkheid laten zien door middel van kleuren, typografie, afbeeldingen en andere stijlelementen.

Naast het herontwerpen van mijn visitekaartje is het de bedoeling om te leren werken met een headless CMS. Hiervoor wordt Directus gebruikt om persoonlijke gegevens op te halen en binnen SvelteKit weer te geven.

Ook is het belangrijk om dynamische stijlelementen te gebruiken en rekening te houden met de RAPPE-principes. Uiteindelijk moet het visitekaartje gekoppeld zijn aan mijn GitHub-repository en gepubliceerd worden via Netlify voor het einde van sprint 13.

## 2. Werken met SvelteKit

Voor het bouwen van mijn visitekaartje gebruik ik SvelteKit. Dit is een framework waarmee ik websites kan ontwikkelen met behulp van Svelte-componenten.

Ik heb mijn bestaande SvelteKit-project gebruikt en mijn visitekaartje verder ontwikkeld.

Om de website lokaal te starten, gebruik ik het volgende commando:

```bash
npm run dev -- --open
```

Hiermee start ik de ontwikkelserver en kan ik mijn website direct in de browser bekijken.

Wanneer ik wijzigingen aanbreng in mijn code, kan ik het resultaat direct controleren.

## 3. De structuur van mijn visitekaartje

Ik heb mijn visitekaartje opgebouwd met Svelte en HTML.

De belangrijkste onderdelen zijn:

- Een titel met Visitekaartje 2026.
- Mijn profielfoto.
- Mijn naam en functie.
- Een persoonlijke introductie.
- Mijn vaardigheden en kwaliteiten.
- Mijn droom.
- Mijn interesses en hobby's.

Ik gebruik een JavaScript-object om mijn persoonlijke gegevens overzichtelijk bij elkaar te houden.

Bijvoorbeeld:

```javascript
const profile = {
    name: 'Kurollos Yaakoub',
    role: 'Frontend Student',
    introduction: 'Ik ben een 22-jarige Developer.',
    dream: 'Ik wil graag nieuwe dingen leren.',
    passion: 'Ik lees fantasyboeken, sport graag buiten en game graag.'
};
```

Door de gegevens in een object te plaatsen, kan ik ze op verschillende plekken in mijn component gebruiken.

## 4. De vormgeving van mijn visitekaartje

Voor het ontwerp heb ik gekozen voor een donkerblauwe achtergrond met witte tekst en lichtblauwe accenten.

Ik heb deze kleuren gekozen omdat ik een rustig en duidelijk ontwerp wil maken dat bij mijn persoonlijke voorkeuren past.

Met CSS heb ik verschillende onderdelen vormgegeven:

- De achtergrondkleur van de kaart.
- De tekstkleuren en accentkleuren.
- De breedte en binnenruimte van de kaart.
- De afgeronde hoeken en schaduw.
- De grootte en uitsnede van mijn profielfoto.
- De afstand tussen de verschillende onderdelen.

Ik gebruik Flexbox om de profielfoto en de tekst naast elkaar te plaatsen.

## 5. Directus als headless CMS

Voor deze opdracht moet ik leren hoe ik Directus kan combineren met SvelteKit.

Directus is een headless CMS waarmee gegevens centraal kunnen worden opgeslagen en beheerd. Via de API kan SvelteKit deze gegevens ophalen.

Binnen SvelteKit kan ik hiervoor het bestand `+page.server.js` gebruiken.

Een voorbeeld van het ophalen van gegevens:

```javascript
export async function load() {
    const response = await fetch(
        'https://fdnd.directus.app/items/person?limit=5'
    );

    if (!response.ok) {
        throw new Error('Directus gegevens ophalen mislukt');
    }

    const result = await response.json();

    return {
        persons: result.data
    };
}
```

De opgehaalde gegevens kunnen vervolgens via `data` in `+page.svelte` worden gebruikt.

Het is de bedoeling om mijn persoonlijke gegevens uiteindelijk vanuit Directus op te halen in plaats van deze rechtstreeks in mijn component te schrijven.

### Probleem met mijn persoonlijke gegevens

Tijdens het controleren van de Directus API heb ik ontdekt dat mijn persoonlijke profiel niet voorkomt in de collectie `person`.

Ik heb gecontroleerd of de API bereikbaar is en of er andere personen in de collectie staan. De API geeft gegevens terug, maar mijn eigen profiel ontbreekt.

Hierdoor kan ik mijn persoonlijke gegevens momenteel niet rechtstreeks vanuit deze collectie ophalen.

Ik moet dit probleem met mijn docent bespreken om te achterhalen of mijn profiel aan de collectie kan worden toegevoegd of dat ik een andere collectie moet gebruiken.

## 6. Dynamische stijlelementen

Een belangrijk onderdeel van deze opdracht is het dynamisch inzetten van stijlelementen.

Dit betekent dat niet alleen de persoonlijke informatie vanuit Directus kan worden opgehaald, maar dat ook bepaalde onderdelen van de vormgeving door gegevens uit Directus kunnen worden bepaald.

Denk bijvoorbeeld aan:

- De achtergrondkleur van mijn visitekaartje.
- De tekstkleur.
- De accentkleur.
- Andere visuele eigenschappen.

Een voorbeeld van dynamische styling in Svelte:

```svelte
<article
    class="rect-card"
    style:background-color={profile.background_color}
    style:color={profile.text_color}
>
    <!-- Inhoud van mijn visitekaartje -->
</article>
```

Hierbij worden de kleuren bepaald door de gegevens die in `profile` staan.

Deze gegevens moeten uiteindelijk vanuit Directus worden opgehaald.

## 7. Responsive design

Ik wil ervoor zorgen dat mijn visitekaartje goed werkt op verschillende schermformaten.

Daarom gebruik ik CSS-mediaqueries om de indeling aan te passen voor kleinere schermen.

Een voorbeeld:

```css
@media (max-width: 600px) {
    .card-content {
        flex-direction: column;
    }

    .card-content img {
        width: 120px;
        height: 120px;
    }
}
```

Wanneer het scherm maximaal 600 pixels breed is, worden de profielfoto en tekst onder elkaar geplaatst.

Hierdoor blijft mijn visitekaartje overzichtelijk op mobiele telefoons.

## 8. De RAPPE-principes

Tijdens het ontwikkelen houd ik rekening met de RAPPE-principes.

Ik gebruik deze principes om ervoor te zorgen dat mijn visitekaartje niet alleen visueel aantrekkelijk is, maar ook goed werkt.

- **Responsive:** mijn visitekaartje moet op mobiel, tablet en desktop goed worden weergegeven.
- **Accessible:** de inhoud moet toegankelijk en goed leesbaar zijn. Ik gebruik bijvoorbeeld alternatieve teksten voor afbeeldingen.
- **Progressive Enhancement:** de belangrijkste inhoud moet waar mogelijk ook zonder JavaScript beschikbaar blijven.
- **Performance:** ik let op de laadtijd en probeer onnodige code en grote afbeeldingen te vermijden.
- **Privacy:** ik ga zorgvuldig om met persoonlijke gegevens die op mijn visitekaartje worden weergegeven.

## 9. Testen en controleren

Tijdens het ontwikkelen controleer ik mijn website regelmatig in de browser.

Ik test onder andere:

- Of mijn visitekaartje correct wordt weergegeven.
- Of de profielfoto goed wordt geladen.
- Of de informatie goed leesbaar is.
- Of de kaart op mobiele schermen goed wordt weergegeven.
- Of de Directus-gegevens correct worden opgehaald zodra de koppeling beschikbaar is.

Daarnaast gebruik ik Lighthouse om mijn website te controleren op performance, toegankelijkheid, best practices en SEO.

Ik gebruik ook de volgende commando's om mijn project te controleren:

```bash
npm run build
npm run preview
```

Hiermee kan ik controleren of mijn project correct wordt gebouwd en hoe de productieversie werkt.

## 10. GitHub en Netlify

Tijdens deze opdracht gebruik ik GitHub om mijn code te beheren en mijn voortgang bij te houden.

Ik werk met GitHub Issues om mijn werkzaamheden op te delen in kleinere taken. Hierdoor kan ik mijn planning beter bewaken en laten zien welke onderdelen ik heb uitgevoerd.

Wanneer mijn visitekaartje klaar is, koppel ik mijn GitHub-repository aan Netlify.

Via Netlify publiceer ik mijn website online, zodat anderen mijn visitekaartje kunnen bekijken.

## 11. Wat heb ik geleerd?

Door deze opdracht leer ik hoe ik een persoonlijk visitekaartje kan herontwerpen en verder ontwikkelen met SvelteKit.

Ik heb gewerkt met componenten, JavaScript-objecten, HTML en CSS. Ook heb ik geleerd hoe ik een responsive ontwerp kan maken en hoe ik mijn code kan testen met Lighthouse.

Daarnaast leer ik hoe een headless CMS zoals Directus werkt en hoe ik gegevens via een API kan ophalen.

Een belangrijk aandachtspunt is dat mijn persoonlijke profiel momenteel niet in de gebruikte Directus-collectie staat. Dit moet ik met mijn docent bespreken voordat ik mijn eigen gegevens volledig dynamisch kan koppelen.

Uiteindelijk wil ik een persoonlijk visitekaartje opleveren waarin mijn persoonlijke gegevens en stijlelementen dynamisch worden gebruikt en dat gepubliceerd is via Netlify.