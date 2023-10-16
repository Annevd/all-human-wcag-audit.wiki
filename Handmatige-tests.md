# Handmatige tests

## Keyboard

Om te testen hoe toegankelijk de website is voor alleen een keyboard, ben ik begonnen met het tabben door de website.
Over het algemeen is dit erg goed te doen. De meeste elementen worden goed aangeduid met een outline of een andere kleur, en headings zijn niet focusable.
Wat goed is is dat je bij de eerste tab al kan kiezen om de navigatie over te slaan en direct naar de content te gaan.

![Schermafbeelding 2023-10-16 121325](https://github.com/Annevd/all-human-wcag-audit/assets/144004647/3430db03-3f19-478b-b854-dc3336670161)

Als je door te tabben door de navigatie heen gaat hij ook langs elke link in elk dropdown menu. Een puntje van kritiek is dat de kleur van de tekst dan grijs wordt, waardoor het contrast omlaag gaat en het moeilijker leesbaar is. Dit zou niet nodig hoeven zijn omdat het element al een outline krijgt.

![Schermafbeelding 2023-10-16 121346](https://github.com/Annevd/all-human-wcag-audit/assets/144004647/2ae426e0-4da3-47eb-aeec-1573d4551f36)

In onderstaande screenshots is te zien hoe de "meer informatie" knop eruit ziet als hij door tab gefocust word. Zoals je kan zien wordt de achtergrond iets donkerder maar heeft hij geen outline. Het is hier heel onduidelijk te zien of hij nou wél of niet gefocust wordt.

![Schermafbeelding 2023-10-16 121007](https://github.com/Annevd/all-human-wcag-audit/assets/144004647/debe039e-b3b8-4eb5-b9e2-c832fd22482c)
![Schermafbeelding 2023-10-16 121027](https://github.com/Annevd/all-human-wcag-audit/assets/144004647/5666aeb3-c331-475b-ad62-22906189f696)

## Screenreader




## Interactive elements

Alle links behalve de links op de navigatie hebben een underline om aan te geven dat deze klikbaar zijn. Om bij de navigatie nog steeds duidelijk te maken dat de links klikbaar zijn is er wel een hover aanwezig, zoals te zien in de screenshot bij het keyboard onderzoek. Zoals toen al beschreven kan deze wat beter uitgevoerd worden zodat het beter leesbaar is. Bijvoorbeeld door de tekst en achtergrond-kleur om te wisselen.

## Headings & landmarks

screenreader**
De pagina heeft een goede h1-h6 structuur. Er is één h1 element en daarna opvolgend meerdere h2 elementen. Er wordt gebruik gemaakt van semantische HTML bijvoorbeeld door een <nav, <main en <footer.