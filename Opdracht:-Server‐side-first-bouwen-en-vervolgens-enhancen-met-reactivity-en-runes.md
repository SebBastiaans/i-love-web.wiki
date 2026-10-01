[Instructie](https://github.com/fdnd-task/lose-your-head-the-client-case/wiki/Core-SvelteKit-Principles:-Runes-&-Reactivity#2-server-side-first-bouwen-en-vervolgens-enhancen-met-reactivity-en-runes)

## Component
Met de plusknop in de subheader voeg je een **partner** toe (op `/`) of een **url** (op `/[websiteUID]`). Het formulier opent als overlay boven de huidige pagina.

Betrokken bestanden:

| Bestand | Rol |
|---|---|
| `molecules/addButton.svelte` | Plusknop, een `<a href>` naar `?add` |
| `templates/formOverlay.svelte` | Overlay met `<dialog>`, titel en sluitknop |
| `organisms/addForm.svelte` | Eén formulier voor partner én url, met labels en `action` als props |
| `routes/+page.server.js` | Form action `addPartner` |
| `routes/[websiteUID]/+page.server.js` | Form action `addUrl` |

## Aanpak
1. Ik heb het component eerst server-side gebouwd met `export const csr = false`.
2. Ik heb getest door de pagina te herladen en met JavaScript uit.
3. Daarna heb ik `csr = false` weggehaald en het component stap voor stap verbeterd met `use:enhance`, runes en `$effect`.

## Stap 1: server-side first

### Van button naar link
De plusknop was eerst een `<button onclick>` die met JavaScript een dialog opende. Zonder JS deed die knop niets. Daarom is het nu een link:

```svelte
<a href="/?add" aria-label="Partner toevoegen">…</a>
```

### Overlay via een URL-parameter
Als `?add` in de URL staat, rendert de server dezelfde pagina mét de overlay erbovenop:

```svelte
let showAddForm = $derived(
	($page.url.searchParams.has('add') && !form?.success) || form?.success === false
);
```

De overlay is een `<dialog open>`. Het sluitkruisje en de achtergrond zijn links terug naar de pagina zonder `?add`. Het eerste veld heeft `autofocus`, zodat de focus ook zonder JS in het formulier begint.

### Formulier met een server action
```svelte
<form method="POST" action="?/addPartner">
	<label for="name">Partner naam</label>
	<input id="name" name="name" required type="text" autofocus />
	<label for="url">Website url</label>
	<input id="url" name="url" required type="url" />
	<button type="submit">Toevoegen</button>
</form>
```

De form action controleert de invoer, slaat de partner of url op en geeft `{ success, message }` terug. Die melding toont de pagina als toast met `role="status"`.

### Opgeloste problemen
- **Herbruikbaar:** `urlForm` en `partnerForm` zijn samengevoegd tot één `addForm` met props (`action`, `nameLabel`, `urlLabel`).
- **Losse routes weg:** `/addPartner` en `/[websiteUID]/addUrl` zijn verwijderd. Het formulier staat nu als overlay op de pagina zelf.
- **Ontbrekende import:** in de oude `addPartner`-action werd `normalizeHttpUrl` niet geïmporteerd. Daardoor mislukte toevoegen altijd.
- **Semantische HTML:** de slug was een `<input type="name">` die met CSS verborgen werd. Nu komt de slug uit `params` op de server.
- **Inlogcheck:** de form actions controleren nu of de gebruiker is ingelogd.
- **Styling:** de oude CSS-variabelen (`--c-pink`, `--c-container`) zijn vervangen door de huidige `--color-*`-tokens.

## Stap 2: enhancen met JavaScript

### `use:enhance` op het formulier
```js
let submitting = $state(false);

function handleSubmit() {
	submitting = true;
	return async ({ result, update }) => {
		const saved = result.type === 'success' && result.data?.success;
		await update({ reset: saved });
		submitting = false;
		if (saved) replaceState(closeHref, {});
	};
}
```
- Het formulier wordt verstuurd zonder dat de pagina herlaadt. De nieuwe kaart verschijnt meteen, omdat `update()` de data opnieuw ophaalt.
- `$state` (`submitting`) zet de knop op disabled en toont "Bezig met toevoegen...".
- Mislukt het opslaan, dan blijven de ingevulde velden staan.
- Lukt het, dan haalt `replaceState` `?add` uit de URL zonder nieuwe navigatie. De melding blijft dus zichtbaar.

### `$effect` voor een echte modal
```js
$effect(() => {
	if (dialog.open) dialog.close();
	dialog.showModal();
});
```
Hier is `$effect` echt nodig, omdat je een DOM-API moet aanroepen nadat het element bestaat. Met `showModal()` blijft de focus in de dialog en is de pagina erachter niet bereikbaar. Escape en klikken naast het venster sluiten de overlay.

### Scrollpositie
De plusknop en de sluitlinks hebben `data-sveltekit-noscroll`. Daardoor springt de pagina niet naar boven als je de overlay opent of sluit.

## Wat doet de server, wat voegt JavaScript toe?

| | Alleen server (zonder JS) | Met JS (enhanced) |
|---|---|---|
| Overlay openen | De link `?add` laadt de hele pagina opnieuw. De server rendert de overlay. | Navigatie aan de clientkant, de scrollpositie blijft staan. |
| Modal-gedrag | `<dialog open>`: Tab kan naar de pagina erachter, Escape doet niets. | `showModal()`: de focus blijft in de dialog, Escape en klikken op de achtergrond sluiten hem. |
| Versturen | Gewone POST, de pagina herlaadt. | `use:enhance`, geen herlaad, de knop toont een laadstatus. |
| Na opslaan | De URL wordt `?/addPartner`, waardoor de overlay dicht is. | `replaceState` haalt `?add` uit de URL, de melding blijft staan. |
| Fout bij opslaan | De overlay blijft open, maar de ingevulde velden zijn leeg. | De overlay blijft open en de velden blijven gevuld. |

## Conclusie
Het toevoegen van een partner of url werkt nu volledig zonder JavaScript. JavaScript is een laag erbovenop die de ervaring verbetert: geen herladen, een echte modal, een laadstatus en ingevulde velden die bewaard blijven bij een fout. Valt JavaScript weg, dan blijft alles werken.
