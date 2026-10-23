# Profile Card maken met SvelteKit

## 1. De opdracht

Voor deze opdracht heb ik een Profile Card gemaakt voor de squadpage van *Your Tribe for Life*. Het doel was om een digitale visitekaart te maken waarop informatie over mijzelf duidelijk en overzichtelijk wordt weergegeven.

Op de Profile Card staan mijn naam, rol, introductie, vaardigheden, kwaliteiten, droom en hobby's. Ik heb de kaart vormgegeven met HTML, CSS en SvelteKit.

## 2. SvelteKit voor het eerst gebruiken

Ik ben begonnen met het opzetten van een nieuw SvelteKit-project. SvelteKit is een framework waarmee je websites kunt bouwen met Svelte. Het helpt om pagina's en componenten overzichtelijk op te bouwen.

Ik heb hiervoor de terminal in mijn projectomgeving gebruikt en het project aangemaakt met de Svelte CLI. Ik koos voor de minimale template, zonder TypeScript, en gebruikte npm om de benodigde packages te installeren.

Daarna ben ik naar de map van het SvelteKit-project gegaan. In deze map staat het bestand `package.json`. Dit bestand bevat onder andere de scripts die nodig zijn om de website te starten en te bouwen.

Om de website lokaal te starten, gebruikte ik:

```bash
npm run dev -- --open
```

Met dit commando startte de ontwikkelserver en kon ik de website in de browser bekijken. Wanneer ik mijn code aanpaste, kon ik het resultaat direct controleren.

## 3. De structuur van het project

Vervolgens heb ik gekeken naar de mappenstructuur van SvelteKit. Ik heb vooral gewerkt met de volgende bestanden en mappen:

- `src/routes/+page.svelte`: de hoofdpagina van mijn website.
- `src/lib/ProfileCard.svelte`: de component waarin ik mijn Profile Card heb gemaakt.
- `static/assets/`: de map waarin ik mijn profielfoto en andere statische bestanden kan plaatsen.

Door de Profile Card in een aparte component te zetten, houd ik de code overzichtelijk. De component kan vervolgens op de hoofdpagina worden gebruikt.

In `src/routes/+page.svelte` heb ik de component geïmporteerd:

```svelte
<script>
    import ProfileCard from '$lib/ProfileCard.svelte';
</script>

<main>
    <ProfileCard />
</main>
```

Hiermee laat ik de Profile Card op de hoofdpagina zien.

## 4. De Profile Card opbouwen

In `src/lib/ProfileCard.svelte` heb ik de inhoud en de vormgeving van de kaart gemaakt.

Eerst heb ik met een `<script>`-blok een object met profielgegevens aangemaakt. Hierin staan onder andere mijn naam, rol, introductie, droom, passie en vaardigheden.

```svelte
<script>
    const profile = {
        name: 'Kurollos Yaakoub',
        role: 'Frontend Student',
        introduction: 'Ik ben een 22-jarige Developer.',
        skills: [
            'Frontend Design',
            'Samenwerking',
            'Oplettend',
            'Rustig'
        ]
    };
</script>
```

Door de gegevens in een object te zetten, kan ik ze op verschillende plekken in de component gebruiken. Dit voorkomt dat ik dezelfde informatie steeds opnieuw hoef te typen.

Daarna heb ik HTML gebruikt om de structuur van de kaart op te bouwen. Met elementen zoals `<article>`, `<h2>`, `<p>`, `<img>` en `<ul>` heb ik de inhoud ingedeeld.

Voor de vaardigheden heb ik een Svelte `{#each}`-blok gebruikt. Hiermee kan ik alle vaardigheden uit de array weergeven zonder voor elke vaardigheid dezelfde HTML handmatig te schrijven.

```svelte
<ul>
    {#each profile.skills as skill}
        <li>{skill}</li>
    {/each}
</ul>
```

## 5. De vormgeving met CSS

Vervolgens heb ik CSS toegevoegd om de Profile Card vorm te geven. Ik heb gekozen voor een donkerblauwe achtergrond met witte tekst en lichtblauwe accenten.

Met CSS heb ik onder andere het volgende aangepast:

- De achtergrondkleur en tekstkleur.
- De breedte en binnenruimte van de kaart.
- De schaduw en rand van de kaart.
- De grootte en uitsnede van de profielfoto.
- De afstand tussen de foto en de tekst.
- De vormgeving van de vaardigheden.

Ik heb ook Flexbox gebruikt om de profielfoto en de tekst naast elkaar te plaatsen.

## 6. Responsive design

Ik heb een media query gebruikt om de kaart aan te passen voor kleinere schermen.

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

Wanneer het scherm maximaal 600 pixels breed is, komen de foto en de tekst onder elkaar te staan. Ook wordt de profielfoto kleiner. Hierdoor past de kaart beter op een mobiel scherm.

## 7. Testen en controleren

Tijdens het maken heb ik de website lokaal geopend en gecontroleerd of de Profile Card correct werd weergegeven. Ik heb wijzigingen aangebracht en het resultaat opnieuw bekeken.

Daarnaast heb ik Lighthouse gebruikt om de website te testen op onder andere performance, toegankelijkheid, best practices en SEO.

Bij een eerdere meting waren de scores voor performance en toegankelijkheid aandachtspunten. Ik heb daarom onder andere de paginatitel, alternatieve tekst voor de profielfoto en de productieversie van de website gecontroleerd.

Ik heb ook de productieversie getest met:

```bash
npm run build
npm run preview
```

Hiermee kon ik controleren of het project correct werd gebouwd en hoe de website presteerde buiten de ontwikkelserver.

## 8. Wat heb ik geleerd?

Door deze opdracht heb ik voor het eerst met SvelteKit gewerkt. Ik heb geleerd hoe ik een project opzet, een component maak en die component op een pagina gebruik.

Ook heb ik geleerd hoe ik gegevens in een JavaScript-object kan opslaan, hoe ik met `{#each}` meerdere elementen kan weergeven en hoe ik met CSS een responsive ontwerp maak.

Tot slot heb ik ervaring opgedaan met het testen van mijn website en het bekijken van Lighthouse-resultaten. Hierdoor begrijp ik beter dat het maken van een website niet alleen gaat om de vormgeving, maar ook om de structuur, toegankelijkheid, performance en werking op verschillende schermformaten.
