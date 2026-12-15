<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/logo-chiaro.svg">
  <img src="docs/logo-scuro.svg" alt="Logo di Ti conosco già: un telefono con un occhio rosso" width="96">
</picture>

# Ti conosco già

**Il tuo telefono sa chi sei. Tu sai cosa sa?**

Un sito interattivo su intelligenza artificiale, privacy e dati personali.
Guardi un video di un minuto, poi vivi una giornata su un telefono mentre un dossier registra ogni tua scelta.

[![Sito online](https://img.shields.io/badge/sito-online-d92a1f?style=for-the-badge)](https://ti-conosco-gia.pages.dev/)
[![Licenza MIT](https://img.shields.io/badge/licenza-MIT-111214?style=for-the-badge)](LICENSE)
[![HTML CSS JS](https://img.shields.io/badge/HTML%20·%20CSS%20·%20JS-senza%20framework-111214?style=for-the-badge)](index.html)
[![Educazione Civica](https://img.shields.io/badge/Educazione%20Civica-Gruppo%209-111214?style=for-the-badge)](#autori)

### [ti-conosco-gia.pages.dev](https://ti-conosco-gia.pages.dev/)

<img src="docs/screenshots/hero.jpg" alt="La pagina iniziale del sito: titolo «Il tuo telefono sa chi sei. Tu sai cosa sa?» su un video di un incrocio affollato, con un telefono che riceve notifiche" width="100%">

</div>

## Indice

- [Il progetto](#il-progetto)
- [Come funziona](#come-funziona)
- [Screenshot](#screenshot)
- [Tecnologie](#tecnologie)
- [Avviarlo sul tuo computer](#avviarlo-sul-tuo-computer)
- [Struttura dei file](#struttura-dei-file)
- [Pubblicazione](#pubblicazione)
- [Accessibilità e privacy](#accessibilità-e-privacy)
- [Fonti](#fonti)
- [Crediti e licenza](#crediti-e-licenza)
- [Autori](#autori)

## Il progetto

Progetto di **Educazione Civica** sul tema *intelligenza artificiale ed etica*.
La consegna chiedeva un prodotto multimediale online, il più interattivo possibile, che sensibilizzasse su un tema legato all'IA e contenesse uno spunto etico.

Abbiamo scelto **privacy e dati**: ogni giorno lasciamo tracce (sonno, posizione, tempo passato su un video, acquisti fatti di fretta) e un algoritmo le mette insieme per decidere cosa mostrarci, quanto farci pagare e chi siamo.
Il sito non dice «l'IA è cattiva»: mostra anche che cosa fa di buono e chiude con tre domande aperte.

## Come funziona

**1. Il video (60 secondi).** Un'infografica conta i dati che lasci in un giorno, li trasforma in un profilo e presenta cinque fatti con le fonti: GPS, voci clonate, AI Act, deepfake, consenso a 14 anni. Poi il lato buono dell'IA (+20% di tumori trovati, il Nobel ad AlphaFold) e la domanda vera: chi decide cosa fare dei tuoi dati?

**2. Il gioco (circa 3 minuti).** Sei momenti di una giornata su un telefono, da usare con gesti veri:

| Ora | Scena | Gesto | Cosa viene registrato |
|---|---|---|---|
| 07:10 | Sveglia | trascina per rimandare | ore di sonno, quante volte rimandi |
| 07:35 | Feed | scorri i video | quanti secondi resti su ogni video, interesse dedotto |
| 07:55 | Posizione | scegli un pulsante | se concedi il GPS (con un *dark pattern*) |
| 13:10 | Chat | tocca e tieni premuto | se inoltri un audio falso senza verificarlo |
| 18:05 | Negozio | compra o aspetta | quanto paghi sotto un timer finto |
| 23:40 | Notte | guardi shitpost uno dopo l'altro: «Ancora uno» o tieni premuto per smettere | a che ora smetti, quanto sei vulnerabile |

Accanto al telefono, **il dossier** si riempie in tempo reale.

**3. La fine.** Il sito mostra:

- l'etichetta che l'algoritmo ti ha dato («Nottambulo. Impulsivo. Facile da tracciare.»);
- cosa potrebbero farne tra 3 anni;
- **i dati veri** che il sito ha letto davvero dal tuo browser senza chiedere (dispositivo, lingua, schermo, fuso orario): si chiama *fingerprinting*;
- cosa dice la legge (GDPR, AI Act);
- tre domande per discutere in classe.

## Screenshot

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/gioco.jpg" alt="Il gioco: il telefono mostra il feed con un video, accanto il dossier con i dati raccolti"></td>
    <td width="50%"><img src="docs/screenshots/profilo.jpg" alt="Il profilo finale: «Nottambulo. Fragile. Impulsivo.» con gli indicatori e le conseguenze"></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/dati-veri.jpg" alt="La sezione rossa «Questi dati sono veri» con i dati letti dal browser"></td>
    <td><img src="docs/social-preview.jpg" alt="Anteprima del sito per i social"></td>
  </tr>
</table>

<img src="docs/screenshots/telefono.jpg" alt="Cinque schermate del telefono: schermata iniziale, feed, chat, negozio e notte" width="100%">

## Tecnologie

- **Un solo file HTML** con CSS e JavaScript scritti a mano, senza framework né librerie.
- **Video** realizzato in React con [Remotion](https://www.remotion.dev/), musica ed effetti mixati con [FFmpeg](https://ffmpeg.org/).
- **Sfondi** con filmati veri, caricati solo quando sono visibili sullo schermo.
- **Pubblicato** su [Cloudflare Pages](https://pages.cloudflare.com/); c'è anche un workflow per GitHub Pages.

## Avviarlo sul tuo computer

Serve solo un server statico. Con Python:

```bash
git clone https://github.com/EliseyRotar/ti-conosco-gia.git
```

```bash
cd ti-conosco-gia && python3 -m http.server 8000
```

Poi apri <http://localhost:8000>. Aprire `index.html` con un doppio clic funziona, ma alcuni browser bloccano i video locali.

## Struttura dei file

```text
ti-conosco-gia/
├── index.html                  il sito: pagina, stile e gioco
├── og.jpg                      anteprima per i link condivisi
├── favicon.svg, favicon.ico     icona della scheda del browser
├── apple-touch-icon.png        icona per la schermata Home
├── video/
│   ├── infografica.mp4         il video di 60 secondi
│   └── infografica.jpg         copertina del video
├── media/
│   ├── bg/                     video in cima alla pagina e due foto di sfondo
│   ├── ph/                     sfondi e video dentro il telefono (f_*: meme del feed, sp01–sp20 tranne sp05, sp06 e sp17: shitpost)
│   └── sfx/                    suoneria della sveglia
├── docs/
│   ├── screenshots/            immagini di questo README
│   ├── logo-chiaro.svg         logo per fondi scuri
│   ├── logo-scuro.svg          logo per fondi chiari
│   └── social-preview.jpg      immagine per l'anteprima su GitHub
├── .github/workflows/pages.yml pubblicazione su GitHub Pages
├── CREDITS.md                  fonti di musica, effetti e filmati
└── LICENSE
```

## Pubblicazione

- **Cloudflare Pages:** il sito è online su [ti-conosco-gia.pages.dev](https://ti-conosco-gia.pages.dev/).
- **GitHub Pages:** il workflow [`pages.yml`](.github/workflows/pages.yml) pubblica il sito a ogni push su `main`. Va attivato una volta in *Settings → Pages → Source → GitHub Actions*.

## Accessibilità e privacy

- **Nessun dato inviato:** i dati del gioco e quelli letti dal browser restano nella pagina e spariscono quando la chiudi.
- **Tastiera:** ogni gesto ha un'alternativa (Invio sulla sveglia, sulla chat e sul pulsante per smettere).
- **Movimento ridotto:** con *riduci movimento* attivo le animazioni si fermano; i video invece partono comunque, e il bottone ⏸ nella barra in alto li ferma tutti (la scelta viene ricordata).
- **Leggibilità:** contrasti controllati con [axe](https://github.com/dequelabs/axe-core), nessuna violazione su desktop e mobile.

## Fonti

- [Regolamento (UE) 2024/1689, AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- [Regolamento (UE) 2016/679, GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [Orizzonte Scuola: AI Act e obblighi di trasparenza](https://www.orizzontescuola.it/ai-act-ue-scattano-gli-obblighi-di-trasparenza-deepfake-etichettati-chatbot-smascherati-e-divieto-sui-contenuti-sessuali-non-consensuali/)
- [Lång et al., studio MASAI, Lancet Oncology 2023](https://doi.org/10.1016/S1470-2045%2823%2900298-X)
- [Premio Nobel per la Chimica 2024](https://www.nobelprize.org/prizes/chemistry/2024/summary/)
- [Reuters 2018: lo strumento di selezione di Amazon](https://www.reuters.com/article/us-amazon-com-jobs-automation-insight-idUSKCN1MK08G)
- [New York Times 2019: One Nation, Tracked](https://www.nytimes.com/interactive/2019/12/19/opinion/location-tracking-cell-phone.html)
- [The Guardian 2017: Facebook e gli adolescenti «insicuri»](https://www.theguardian.com/technology/2017/may/01/facebook-advertising-data-insecure-teens)
- [Garante privacy: provvedimenti su ChatGPT (2023, 2024)](https://www.garanteprivacy.it/)
- [Commissione europea 2024: procedimento DSA contro TikTok](https://ec.europa.eu/commission/presscorner/detail/en/ip_24_926)
- [Commissione europea 2024: procedimento DSA contro Meta sui minori](https://ec.europa.eu/commission/presscorner/detail/en/ip_24_2664)

Storia, personaggi e prezzi del gioco sono inventati. Fatti e numeri vengono dalle fonti qui sopra.

## Crediti e licenza

- **Codice:** licenza [MIT](LICENSE).
- **Logo:** disegnato per questo progetto.
- **Musica, effetti sonori e filmati:** di terzi, sotto la licenza dei loro autori. L'elenco completo è in [CREDITS.md](CREDITS.md).

## Autori

**Gruppo 9**: Elisey Rotar e Ouertani Mabrouk.
