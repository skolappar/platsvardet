# Platsvärdet

Platsvärdet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://platsvardet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/platsvardet

> Bygg tal i en talmaskin med hundrablock, tiostavar och ettor – och läs av vad maskinen visar. Tränar positionssystemet i åk 4–6.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Bygg tal i en talmaskin med hundrablock, tiostavar och ettor – och läs av vad maskinen visar. Tränar positionssystemet i åk 4–6.

![Platsvärdet](public/kort.png)

**Spela:** https://platsvardet.skolappar.org · **På Skolappar:** [skolappar.org/app/platsvardet](https://www.skolappar.org/app/platsvardet) · öppen källkod (MIT)

## Om appen

Platsvärdet är en talmaskin för positionssystemet. Barnet bygger talet som står i frågan genom att lägga hundrablock, tiostavar, ettor och tiondelsremsor i rätt kolumn, och trycker sedan på Klar. Maskinen visar direkt vad bygget blev (520, inte 52 och inte 502) och Kotten säger vad som blev rätt.

Tre nivåer, fem uppgifter var:
1. Bygg talet – barnet lägger blocken själv, och nollfällan prövas medvetet (407 kräver fyra hundrablock, NOLL tiostavar och sju ettor).
2. Läs maskinen – blocken ligger redan i maskinen och barnet väljer vilket tal de visar bland tre kort; här sitter fällan i lika siffror i olika kolumner (209, 29, 290).
3. Decimaler – samma maskin med en tiondelskolumn, så barnet ser att 1,4 är en etta och fyra tiondelar, inte fjorton.

15 uppgifter på ungefär fem minuter. Stjärna får man när uppgiften är rätt på första försöket; ett fel kostar ingenting, Kotten uppmuntrar och efter två fel pulserar rätt svar. Alla repliker är förinspelade mp3-filer (röst: omni) och det finns en tydlig ljudknapp – appen fungerar också helt tyst, eftersom allt som sägs också står som text.

Lgr22, matematik åk 4–6, centralt innehåll: "Positionssystemet och hur det används för att beskriva hela tal och tal i decimalform." Appen tränar alltså inte bara att läsa av ett tal, utan att koppla ihop siffrans plats med dess värde – och att nollan i ett tal betyder att den kolumnen är tom.

Kotten är appens maskot och ritas i appens egen kod (SVG), aldrig som tredjepartsbild. Inga konton, inga annonser, inga länkar ut, inga uppgifter om barnet.

## Läroplanen

Platsvärdet följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 4–6 – Taluppfattning och tals användning:** Positionssystemet och hur det används för att beskriva hela tal och tal i decimalform. (MA.4-6.1.2)

## Om Skolappar

Platsvärdet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Platsvärdet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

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

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
