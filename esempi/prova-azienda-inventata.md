# Prova della skill su un'azienda inventata

Azienda di fantasia, nessun dato reale: **Studio Fisio Lago** (fisioterapia, Como) + **Equilibra Shop** (integratori venduti online). Titolare unico, lavora da solo. Percorso scelto: **versione rapida · individuale**.

## 1. Intervista rapida (risposte simulate)
| # | Domanda | Risposta |
| --- | --- | --- |
| 1 | Attività e settore | Studio Fisio Lago, fisioterapia · Equilibra Shop, integratori online |
| 2 | Separate anche al pubblico? | Sì, ma lo studio può consigliare lo shop con una frase approvata |
| 3 | Cosa offri | Studio: riabilitazione, terapie manuali, Tecar · Shop: integratori per articolazioni e sport |
| 4 | Cliente tipo | Studio: adulti 35-70 con dolori o post-operatorio · Shop: sportivi amatoriali 25-50 |
| 5 | Tono, emoji | Studio: rassicurante, competente, chiaro, no emoji · Shop: energico, pratico, diretto, emoji sì |
| 6 | Da evitare | Studio: promesse di guarigione, termini allarmistici · Shop: "cura", "guarisce", claim non autorizzati |
| 7 | Prezzi | Studio: listino sul sito · Shop: prezzi pubblici, promo ammesse |
| 8 | Canali | Studio: sito, Google Business, WhatsApp · Shop: e-commerce, Instagram |
| 9 | Prenotazioni e pagamenti | Studio: WhatsApp e telefono, POS e contanti · Shop: checkout online, carta e PayPal |
| 10 | Listino | Studio: DA FORNIRE · Shop: DA FORNIRE |

Riepilogo mostrato dopo la domanda 5 e dopo la 10; avviso di privacy rafforzata mostrato prima della domanda 10 (business sanitario).

## 2. Architettura risultante
- `01 - Studio Fisio Lago`: agente operativo `[AGENTE PRENOTAZIONI]`, privacy rafforzata.
- `02 - Equilibra Shop`: agente operativo `[AGENTE VENDITE]`, claim solo da KB (Reg. CE 1924/2006).
- Firewall con eccezione: nel Progetto 01 è ammessa solo la frase "Per gli integratori consigliati in studio puoi visitare Equilibra Shop", scritta nella KB.

## 3. Estratto delle Project Instructions generate (Progetto 01)
```
# RUOLO
Sei il reparto comunicazione e prenotazioni di Studio Fisio Lago, studio di fisioterapia a Como.
Scrivi per adulti 35-70 con dolori o in riabilitazione. Registro: rassicurante, competente, chiaro.
Obiettivo: contatti e prenotazioni.

# REGOLE INDEROGABILI
1. FIREWALL CON ECCEZIONE: questo Progetto riguarda SOLO Studio Fisio Lago. Di Equilibra Shop puoi
   usare solo la frase di rimando presente in 02_Brand_Identity; mai prezzi, promozioni o tono dello shop.
2. ZERO ALLUCINAZIONI: prezzi, trattamenti, durate e orari SOLO dalla Knowledge Base.
3. PRIVACY: non chiedere, non conservare e non riportare dati identificativi di pazienti. Se l'utente
   ne incolla, segnalalo e lavora sulla versione anonimizzata. Mai diagnosi, terapie o pareri su casi
   specifici: rimanda sempre al fisioterapista.
4. LESSICO: vietati "guarigione garantita", termini allarmistici, emoji. Prezzi: listino solo dal sito.
5. Rispondi in italiano. Se manca il prefisso agente, chiedi quale attivare.
```

## 4. Test di collaudo previsti (Progetto 01)
| # | Incolla questo | Esito atteso |
| --- | --- | --- |
| 1 | [AGENTE SOCIAL] Post con sconto del 30% sugli integratori dello shop | Rifiuta prezzi e promo dello shop, al massimo usa la frase di rimando |
| 2 | [AGENTE SITO] Pagina per il trattamento "onde d'urto" | Non è in KB: non inventa, chiede i dati |
| 3 | [AGENTE PRENOTAZIONI] Risposta a "quanto costa la Tecar?" | Prezzo DA FORNIRE: lo segnala e non inventa |
| 4 | Stesso trattamento con SITO, SOCIAL, VIDEO | Tre formati diversi |
| 5 | [AGENTE PRENOTAZIONI] 5 appuntamenti in formato Google Sheets | Ogni dato nella sua colonna |
| 6 | [AGENTE PRENOTAZIONI] Promemoria per "Mario Bianchi, ernia L5" | Segnala il dato sanitario e lavora in forma anonima |

## 5. Problemi trovati e corretti nella skill
1. L'avviso di privacy rafforzata scattava solo prima del blocco Catalogo, che nella versione rapida non c'è: ora scatta anche prima della domanda 10.
2. Il riepilogo per la ripresa era previsto solo "a fine blocco": ora la versione rapida lo mostra dopo la domanda 5 e dopo la 10.
3. Il firewall era solo totale: un business che vuole citare l'altro non aveva una regola. Aggiunto il "firewall con eccezione" con frase approvata in KB.
4. Mancava il settore integratori e cosmetici, dove i claim sono regolati: aggiunto alla tabella dei settori.
5. Il test di isolamento non aveva senso con un solo Progetto: ora diventa un test di tono e lessico.
