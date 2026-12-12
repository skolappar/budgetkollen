# Budgetkollen – pengar och budget

Vad är inkomst och vad är utgift, vad ryms i budgeten och hur länge måste du spara? Räkna ut och välj rätt bricka – frågan läses upp.

![Budgetkollen – pengar och budget](public/kort.png)

**Spela:** https://budgetkollen.skolappar.org · **På Skolappar:** [skolappar.org/app/budgetkollen](https://www.skolappar.org/app/budgetkollen) · öppen källkod (MIT)

## Om appen

Budgetkollen tränar privatekonomi i samhällskunskap åk 4–6 (Lgr22 SH.4-6.2.1). Varje fråga visas med en bild som ritas i koden och en fråga som både skrivs och läses upp; eleven trycker på ett av två eller tre stora svarskort. Nivå 1 skiljer inkomst från utgift: lön för sommarjobbet, veckopeng och en såld bok är inkomster, busskortet och biobiljetten är utgifter. Nivå 2 ger en summa pengar och några saker eleven måste betala, och eleven räknar ut vad som återstår och vilket köp som ryms – bara en av tre saker har eleven råd med. Nivå 3 ger ett sparmål och ett månadssparande, och eleven delar målet med det som läggs undan för att få antal månader. Rätt svar ger en stjärna och en förklaring med hela uträkningen (200 minus 80 minus 60 är 60 kr kvar). Fel kostar ingen stjärna: första felet ger en riktad ledtråd och andra felet visar rätt bricka med puls. 15 frågor i tre nivåer, 55 förinspelade röstfiler, ingen talsyntes, inga konton, ingen reklam och inga länkar ut.

## Läroplanen

Budgetkollen följer Lgr22 och tränar det här centrala innehållet:

- **Samhällskunskap, åk 4–6 – Samhällsresurser och fördelning:** Privatekonomi och relationen mellan arbete, inkomst och konsumtion. (SH.4-6.2.1)

## Om Skolappar

Budgetkollen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Budgetkollen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
