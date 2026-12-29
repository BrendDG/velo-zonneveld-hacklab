# Werkafspraken voor deze repository

## Commits

Elke commit in deze repository krijgt onderaan het bericht de twee co-authors
hieronder. Ze staan na één lege regel, direct onder elkaar, zonder lege regels
ertussen, als laatste regels van het bericht:

```
Co-authored-by: jarno-js <jarno.janssens@student.ehb.be>
Co-authored-by: MarwanMakouh <marwan.makouh@student.ehb.be>
```

Dit geldt voor elke commit, ook voor kleine wijzigingen zoals een typfout.

## Wie wordt vermeld

Alleen de drie groepsleden worden als auteur of co-author vermeld: Brend De
Greef als auteur, Jarno Janssens en Marwan Makouh als co-authors. Voeg nooit
Claude, Anthropic of een ander hulpmiddel toe aan een commitbericht, in welke
vorm dan ook — geen co-author, geen regel "Generated with", geen verwijzing in
de tekst.

Controleer dat `user.name` en `user.email` op een van de groepsleden staan
voordat je commit. De standaardinstelling van de omgeving is niet goed.

## Controle na elke commit

Voer na elke commit uit:

```
git log -1 --format=full
```

Kijk na of de auteur een groepslid is en of beide co-authors er correct onder
staan. Klopt er iets niet en is de commit nog niet gepusht, herstel het dan met
`git commit --amend`.

## Niets herschrijven wat al gepusht is

Commits die al naar GitHub gepusht zijn, worden niet herschreven. Geen
`--amend`, geen `rebase`, geen `push --force` op gepushte geschiedenis. Een
fout in een gepushte commit los je op met een nieuwe commit erbovenop.

## Over deze repository

Dit is de oefenomgeving voor de IT-workshop "Hoe veilig is een website?" voor
middelbare scholen. De site hoort bij fietsenwinkel Velo Zonneveld, die niet
bestaat. Elke pagina bevat met opzet een beveiligingsfout die leerlingen met de
ontwikkelaarstools van hun browser moeten vinden.

De site draait op GitHub Pages en wordt vanuit Canvas gelinkt. `index.html`
moet in de hoofdmap blijven staan, anders breken de links tussen de levels.
`level-8.html` heeft een draaiende webserver nodig en werkt niet wanneer je het
bestand rechtstreeks opent.

De oplossingen staan niet in deze repository, want leerlingen kunnen hier
komen. Ze staan in de docentenhandleiding.
