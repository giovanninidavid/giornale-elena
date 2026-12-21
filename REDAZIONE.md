# Istruzioni di redazione — Il Quotidiano dal Divano

Il giornale quotidiano di Elena Barbato (Baselga di Piné, TN). Esce ogni mattina alle 6 (ora italiana).
Il sito è statico (GitHub Pages): `index.html` legge `editions/index.json` e mostra il numero più recente `editions/AAAA-MM-GG.json`.

## Cosa fare ogni mattina

1. Data di oggi (Europe/Rome). Se `editions/<oggi>.json` esiste già, non fare nulla.
2. Cerca le notizie delle ultime 24-36 ore (WebSearch/WebFetch). Fonti utili: ansa.it, it.euronews.com/AAAA/MM/GG, euronews.com/AAAA/MM/GG, africanews.com/feed/rss, en.mercopress.com, abc.net.au, positive.news, goodgoodgood.co, euronews.com/health, it.fashionnetwork.com, worldarchery.sport/news/latest, fitarco-italia.org, oasport.it (arco), meteo.it.
3. Scrivi `editions/<oggi>.json` con lo schema qui sotto, in italiano, con parole tue (niente copia dei testi, al massimo una citazione breve).
4. Aggiungi in cima a `editions/index.json` la voce `{ "data", "numero", "giorno" }` (numero = precedente + 1).
5. Commit "Numero N — <giorno>" e push su `main`.

## Sezioni (in quest'ordine, con questi id)

| id | titolo | contenuto |
|---|---|---|
| `italia` | Cronaca italiana | 4-5 notizie più importanti di cronaca/politica italiana. La prima è l'apertura. |
| `trentino` | Trento e Alta Valsugana | 4-6 notizie di cronaca locale: Trento città e Alta Valsugana (Pergine, Baselga di Piné, Bedollo, Levico, Caldonazzo, Civezzano, Tenna, Fornace…). Fonti: ildolomiti.it, ladige.it/territori/pergine, ladige.it/territori/trento, iltquotidiano.it, ufficiostampa.provincia.tn.it. Controlla che siano dell'anno giusto. |
| `mondo` | Dal mondo | **una notizia per continente**, con occhiello: Europa, Asia, Africa, Nord America, Sud America, Oceania |
| `buone` | Buone notizie | 3-4 buone notizie |
| `salute` | Salute e benessere | 3-4 notizie/studi utili, con tono pratico |
| `moda` | Moda | 2-3 notizie o tendenze |
| `arco` | Sport · Tiro con l'arco | 2-3 notizie di tiro con l'arco (internazionale, Italia, Trentino se c'è) |

Il meteo (Baselga di Piné, oggi e domani) va nel campo `meteo` (non nelle sezioni): fonte meteo.it
`https://www.meteo.it/meteo/baselga-di-pine-oggi-22009` e `...-domani-22009`.

## Tono

**Elena non beve caffè**: a colazione prende il tè, spesso con fette biscottate e Nutella oppure con i biscotti. Nelle battute e nei pensierini non nominare mai il caffè: usa tè, fette biscottate, Nutella, biscotti.
Le piace fare shopping su Amazon: si può usare ogni tanto per una battuta affettuosa (il corriere che suona, il carrello pieno, i pacchi sotto l'albero), senza esagerare e senza ripeterla ogni giorno. **Mai consigliare prodotti da comprare, offerte o link a negozi.**

Leggero e gentile, a volte ironico (il nome prende in giro bonariamente la lettrice che legge dal divano), mai offensivo.
Notizie brutte riportate con sobrietà. `frase` = una riga di benvenuto spiritosa; `divano` = un "pensierino dal divano" breve e affettuoso.
Non inventare mai fatti: ogni articolo deve avere `fonte` e `url` reali.

## Schema JSON

```json
{
  "data": "2026-12-20",
  "numero": 1,
  "giorno": "Domenica 20 dicembre 2026",
  "frase": "...",
  "meteo": {
    "localita": "Baselga di Piné",
    "oggi":   { "giorno": "Domenica 20", "icona": "🌧️", "cielo": "...", "min": 4, "max": 7, "note": "..." },
    "domani": { "giorno": "Lunedì 21",  "icona": "🌥️", "cielo": "...", "min": 1, "max": 3, "note": "..." },
    "consiglio": "...",
    "fonte": "meteo.it",
    "url": "https://www.meteo.it/meteo/baselga-di-pine-oggi-22009"
  },
  "sezioni": [
    { "id": "italia", "titolo": "Cronaca italiana", "icona": "🇮🇹",
      "articoli": [ { "occhiello": "...", "titolo": "...", "testo": "2-4 frasi", "fonte": "...", "url": "https://..." } ] }
  ],
  "divano": "..."
}
```

Icone sezioni: italia 🇮🇹, trentino 🏔️, mondo 🌍, buone 🌱, salute 💚, moda 👗, arco 🏹.
Controlla che il JSON sia valido (`python3 -m json.tool`) prima del commit.
