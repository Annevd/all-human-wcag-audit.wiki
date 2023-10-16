# Lighthouse Audit

Lighthouse is een geautomatiserde test die je in een Chrome browser kan uitvoeren.
De lighthouse audit ga ik uitvoeren op de website van mijn [lokale atletiek club](https://www.acwaterland.nl/).

## Resultaat:

![Schermafbeelding 2023-10-16 113103](https://github.com/Annevd/all-human-wcag-audit/assets/144004647/e0e890b3-cd34-4281-b478-d5016359293d)

## Problemen:

Uit deze test is eigenlijk maar 1 probleem gekomen die op meerdere elementen van toepassing is:
* **Background and foreground colors do not have a sufficient contrast ratio.**

Dit betekent dat op al die elementen de achtergrondkleur en de voorgrondkleur niet genoeg contrast hebben.
In dit geval gaat dat over de kleuren rood en wit. Zorg ervoor dat het kleurcontrast minimaal 4.5:1 voor kleine tekst en 3:1 voor grote tekst.

![Schermafbeelding 2023-10-16 114451](https://github.com/Annevd/all-human-wcag-audit/assets/144004647/6a7435fa-b9d4-42dd-963e-fc55232527ea)

Ik heb de gebruikte kleuren in een color contrast analyzer gestopt waar bovenstaande resultaat uitkwam.
Zoals te zien voldoet het niet aan de meerderheid van de tests. Vooral bij kleine tekst is het moeilijk te lezen.

## Oplossing:

Dit zou je kunnen oplossen door een donkerdere rood te gebruiken als achtergrond voor witte tekst of als tekst kleur op een witte achtergrond zoals:
```CSS
background-color: #AB1313;
/*of*/
color: #AB1313;
```
Omdat de huidige rode kleur wel dé kleur van het logo is, kan je er ook voor kiezen om de rode achtergronden en teksten helemaal weg te halen en gebruik te maken van zwarte en witte kleuren. Voor de navigatie bijvoorbeeld:
```CSS
background-color: white; color: black;
```

## Goede uitkomsten

Hieronder de passed audits

* `[aria-*]` attributes match their roles
* `[aria-hidden="true"]` is not present on the document `<body>`
* `[role]s` have all required `[aria-*]` attributes
* `[aria-*]` attributes have valid values
* `[aria-*]` attributes are valid and not misspelled
* ARIA IDs are unique
* Image elements have `[alt]` attributes
* Input buttons have discernible text
* `[user-scalable="no"]` is not used in the `<meta name="viewport">` element and the `[maximum-scale]` attribute is not less than 5.
* Form elements have associated labels
* `<frame>` or `<iframe>` elements have a title
* `[id]` attributes on active, focusable elements are unique
* `button, link,` and `menuitem` elements have accessible names
* `[aria-hidden="true"]` elements do not contain focusable descendents
* `[role]` values are valid
* Document has a `<title>` element
* `<html>` element has a `[lang]` attribute
* `<html>` element has a valid value for its `[lang]` attribute
* Skip links are focusable
* Heading elements appear in a sequentially-descending order
* No element has a `[tabindex]` value greater than 0
* Links are distinguishable without relying on color
* Links have a discernible name
* Lists contain only `<li>` elements and script supporting elements (`<script>` and `<template>`)
* List items (`<li>`) are contained within `<ul>`, `<ol>` or `<menu>` parent elements
* Values assigned to `role=""` are valid ARIA roles
* Image elements do not have `[alt]` attributes that are redundant text.
