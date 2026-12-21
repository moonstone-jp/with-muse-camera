# With Muse Camera

Le altre lingue sono sotto `i18n/` alla radice del pacchetto; l'originale giapponese è il `README.md` della radice.

**Una fotocamera dove la tua Muse diventa una figuretta in acrilico e sta dentro la tua foto.**

Nell'immagine della fotocamera o in una foto scelta, la sua figura sta fustellata in una lastra trasparente, con una base ai suoi piedi. Trascina, pizzica o tocca per collocarla e scatta una foto o registra un video senza audio. La lastra mostra circa 0,3 millimetri di spessore, la base sta dietro i suoi piedi così che il suo bordo non attraversi mai gli stivali, e l'insieme si dondola dolcemente come un solo pezzo.

L'ingrandimento si mostra secondo l'apparecchio: un cursore sottile dove la capacità di zoom viene consegnata, e passaggio grandangolare/standard con ingrandimento digitale dove ci sono più fotocamere posteriori. Gli ingrandimenti che non si possono usare non si mostrano. L'orizzontale si cambia a mano con un pulsante, perché in alcuni ambienti non può essere rilevato automaticamente. Tutto lo schermo ruota; l'immagine della fotocamera no.

Gli abiti vengono da un guardaroba collegato. A ogni apertura la fotocamera controlla i nuovi abiti e li importa, finiti come figurette in acrilico, mentre la fotocamera resta utilizzabile. Se nessuno spazio contiene ancora abiti, la prima apertura chiede se creare un guardaroba.

Se non hai mai creato un guardaroba, chiedi nella chat: «Fai un nuovo abito e mettilo nel guardaroba». Ogni volta che lo chiedi, i vestiti nuovi continuano ad aumentare, e si uniscono alle scelte alla prossima apertura della fotocamera.

Nove lingue: giapponese, inglese, francese, cinese semplificato, cinese tradizionale, coreano, spagnolo, italiano e tedesco. La prima apertura comincia nella lingua del tuo dispositivo; le impostazioni mostrano la lingua e la versione, e la lingua si può cambiare lì in qualsiasi momento.

Il nome sullo schermo è il nome del tuo Muse. Il nome del Muse dell'autore non appare mai fisso sullo schermo, e finché il nome non arriva, lo schermo mostra «Muse».

Il tuo schermo è creato come uno spazio Muse: la tua fotocamera si aggiunge dentro la tua Muse abituale. Non serve un'altra applicazione.

Gestione: moonstone (progetto personale)

Licenza: Apache License 2.0 (il `LICENSE` incluso)

> Muse è un servizio di Meta. With Muse Camera è uno strumento non ufficiale fatto personalmente da moonstone e non è affiliato a Meta.

## Per installare

Leggi prima la guida per la persona che installa:

- **Guida all'installazione: [SKILL.md](SKILL.md)**
- I dettagli sono nella specifica, [docs/SPEC.md](docs/SPEC.md). Come si finisce la figuretta in acrilico è in `../../docs/ACRYLIC-STAND.md` con campioni reali in `../../assets/`. Le schermate di riferimento sono in `../../docs/reference/`.

L'installazione comincia quando dici alla tua Muse, con le tue parole, che lo vuoi. Per esempio:

> Vorrei usare questo strumento chiamato With Muse Camera. Puoi leggere l'indirizzo qui sotto e crearmi uno spazio? https://github.com/moonstone-jp/with-muse-camera

La tua Muse costruisce allora il tuo schermo come il tuo spazio, confermando con te a ogni passo.

## Importazione

Questo luogo è distribuito nella forma Agent Skills, un insieme con `SKILL.md` come ingresso. Metti l'intera cartella che contiene `SKILL.md` nel luogo delle competenze del tuo agente (il nome varia secondo l'agente), mantenendo `docs/`, `assets/` e `i18n/` nello stesso ordine.

Dove esiste un meccanismo di distribuzione di competenze, anche questa riga lo importa:

```
npx skills add moonstone-jp/with-muse-camera
```

## Contenuto

| Luogo | Contenuto |
| --- | --- |
| `SKILL.md` | L'ingresso per le persone: la guida e le regole |
| `docs/SPEC.md` | La specifica (la forma finita: schermo, ripresa, collegamento, lingue, versione e aggiornamenti) |
| `docs/ACRYLIC-STAND.md` | Come si fa la figuretta in acrilico (ritaglio, margine e spessore della lastra, la base, il movimento) |
| `assets/` | Campioni reali della figuretta (prima della finitura, finita, piedi buoni e cattivi) |
| `docs/reference/` | Schermate di riferimento |
| `docs/updates/` | Documenti di aggiornamento per versione (la forma completa attuale di ciò che è cambiato) |
| `i18n/` | Le altre lingue (ingresso e specifica) |
| `version.json` | La versione attuale |
| `CHANGELOG.md` | Il registro dei cambiamenti |

## Sulle versioni

La versione è pubblicata in `version.json`, con il registro dei cambiamenti in `CHANGELOG.md`. A ogni apertura la fotocamera legge il `version.json` di questo luogo per vedere se è uscita una versione più recente di quella installata.

Quando una nuova versione viene trovata per la prima volta, lo schermo chiede una sola volta il permesso di aggiornare automaticamente. Se lo permetti, quella versione si installa e ogni versione successiva si installa automaticamente senza chiedere. Se no, quella versione viene saltata e ti verrà chiesto di nuovo alla successiva. In entrambi i casi si può cambiare poi nelle impostazioni. Mentre un aggiornamento viene applicato, lo schermo mostra che è in corso. Se il controllo fallisce, la fotocamera funziona comunque e ricontrolla alla prossima apertura.
