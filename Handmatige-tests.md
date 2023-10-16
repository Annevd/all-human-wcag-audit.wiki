# Handmatige tests

## Keyboard

Om te testen hoe toegankelijk de website is voor alleen een keyboard, ben ik begonnen met het tabben door de website.
Over het algemeen is dit erg goed te doen. De meeste elementen worden goed aangeduid met een outline of een andere kleur, en headings zijn niet focusable.
Wat goed is is dat je bij de eerste tab al kan kiezen om de navigatie over te slaan en direct naar de content te gaan. Deze knop is normaal verborgen, maar door tab te gebruiken komt hij tevoorschijn.

![Schermafbeelding 2023-10-16 121325](https://github.com/Annevd/all-human-wcag-audit/assets/144004647/3430db03-3f19-478b-b854-dc3336670161)

Als je door te tabben door de navigatie heen gaat, gaat het ook langs elke link in elk dropdown menu. Een puntje van kritiek is dat de kleur van de tekst dan grijs wordt, waardoor het contrast omlaag gaat en het moeilijker leesbaar is. Dit zou niet nodig hoeven zijn omdat het element al een outline krijgt.

![Schermafbeelding 2023-10-16 121346](https://github.com/Annevd/all-human-wcag-audit/assets/144004647/2ae426e0-4da3-47eb-aeec-1573d4551f36)

In onderstaande screenshots is te zien hoe de "meer informatie" knop eruit ziet als hij door tab gefocust word. Zoals je kan zien wordt de achtergrond iets donkerder maar heeft hij geen outline. Het is hier heel onduidelijk te zien of hij nou wél of niet gefocust wordt.

![Schermafbeelding 2023-10-16 121007](https://github.com/Annevd/all-human-wcag-audit/assets/144004647/debe039e-b3b8-4eb5-b9e2-c832fd22482c)
![Schermafbeelding 2023-10-16 121027](https://github.com/Annevd/all-human-wcag-audit/assets/144004647/5666aeb3-c331-475b-ad62-22906189f696)

## Screenreader

Als eerste heb ik gecontroleerd of alle foto's een alt attribuut gebruikte. Op deze pagina hebben alle foto's een lege waarde omdat de foto's in dit geval er alleen zijn voor de sier en geen echte toevoeging hebben. Door de alt leeg te laten, ( ```alt=""```), leest de screenreader het niet voor.

Vervolgens heb ik een screenreader gebruikt om hem op de website uit te testen. 
De screenreader die ik heb gebruikt is de ingebouwde verteller van windows op de default settings.

![Schermafbeelding 2023-10-16 154526](https://github.com/Annevd/all-human-wcag-audit/assets/144004647/a66bd180-dc16-41fb-98c0-8cc73eb428b8)

Alles wordt voorgelezen in dezelfde volgorde als dat je tab gebruikt. Het duurt wel lang voordat je de navigatie voorbij bent omdat de screenreader door elk dropdown menu en elke link heengaat en alles voorleest. Om dit over te slaan wordt aan het begin ook weer dezelfde hidden knop "ga naar de inhoud" voorgelezen, maar het lukte mij niet om ook daadwerkelijk direct naar de content te gaan zonder dat de hele navigatie eerst voorgelezen werd.

Wat mij is opgevallen is dat het voor elke link duidelijk aangeeft dat het een link is door vooraf "koppeling" voor te lezen. Hetzelfde geldt voor headings, daar leest de screenreader bijvoorbeeld "kopniveau 1" voor, voordat het de heading zelf voorleest. Zoals ik eerder al geschreven heb leest de screenreader niet de foto's voor, omdat deze een lege value hebben en er alleen voor presentatie staan.

Iets wat niet zo duidelijk is zijn de data in de agenda.

![Schermafbeelding 2023-10-16 155408](https://github.com/Annevd/all-human-wcag-audit/assets/144004647/2e53844f-1212-4b92-8c80-d81beca09017)

De maanden worden nu letter voor letter gespeld en de data worden voorgelezen als twee aparte cijfers in plaats van een tiental. Er wordt bijvoorbeeld nu "oo kaa tee drie nul" voorgelezen, in plaats van dertig oktober. Dit is niet duidelijk genoeg voor iemand die afhankelijk is van een screenreader.

![Schermafbeelding 2023-10-16 160934](https://github.com/Annevd/all-human-wcag-audit/assets/144004647/35908314-2789-4e04-b744-0a36b87babb3)

Bij het inschrijven voor de ACW nieuwsbrief wordt het voorbeeld e-mailadres voorgelezen. Daarna wordt er gezegd dat het bewerken hiervan vereist is. In het geval dat er een voorgesteld e-mailadres staat, wordt deze ook voorgelezen.

## Interactive elements

Alle links behalve de links op de navigatie hebben een underline om aan te geven dat deze klikbaar zijn. Om bij de navigatie nog steeds duidelijk te maken dat de links klikbaar zijn is er wel een hover aanwezig, zoals te zien in de screenshot bij het keyboard onderzoek. Zoals toen al beschreven kan deze wat beter uitgevoerd worden zodat het beter leesbaar is. Bijvoorbeeld door de originele tekst en achtergrond-kleur om te wisselen.

Voor een touchscreen daarentegen heeft een hover geen zin. Het is dan niet duidelijk of een button of link klikbaar is of niet.

## Headings & landmarks

De pagina heeft een goede h1-h6 structuur. Er is één h1 element, daarna opvolgend meerdere h2 elementen en in de agenda h3 elementen. De screenreader leest deze ook voor voor elke heading die er staat d.m.v "kopniveau 1, 'heading'", "kopniveau 2, 'heading'", etc. Er wordt gebruik gemaakt van semantische HTML bijvoorbeeld door een `<nav>, <main>` en `<footer>.`