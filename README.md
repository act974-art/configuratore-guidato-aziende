# configuratore-guidato-aziende

Skill per Claude che configura l'intelligenza artificiale per un'azienda di qualsiasi settore, anche con più attività da tenere separate, facendo domande semplici.

## Cosa fa
1. **Intervista a blocchi**: attività, clienti, tono di voce, regole operative, catalogo. Si possono caricare listini, cataloghi o PDF: i dati vengono letti da lì.
2. **Genera un kit già compilato** per ogni attività:
   - Project Instructions pronte da incollare, con firewall tra attività, regola anti-invenzione dei dati e regole privacy;
   - Knowledge Base (catalogo, identità e tono, policy e FAQ, calendario);
   - prompt per 5 agenti a prefisso: `[AGENTE SITO]`, `[AGENTE SOCIAL]`, `[AGENTE VIDEO]`, un agente operativo adatto al settore, `[AGENTE REVISORE]`;
   - checklist di installazione numerata e test di collaudo.
3. **Accompagna l'installazione** un passo alla volta.

**Opzioni**
- **Versione rapida** (10 domande, circa 10 minuti) o **completa**.
- **Percorso individuale** (piano Pro/Max, una persona) o **Team** (più persone, permessi per Progetto).
- **Ripresa**: a ogni blocco la skill mostra un riepilogo; incollalo in una nuova chat con "riprendi" per continuare.
- **Privacy rafforzata** per salute, benessere e studi professionali: cosa non caricare mai e anonimizzazione obbligatoria.
- **Moduli aggiuntivi** da attivare secondo il settore: amministrazione e solleciti, preventivi con calcoli verificati, scadenzario adempimenti, import dal gestionale, risposte a recensioni e commenti, prospezione B2B, diario del progetto.
- **Revisore anti "testo da macchina"** e regole per la SEO locale nell'agente sito.
- **Modalità consulente** per chi configura Claude per un amico o un cliente, con documento di consegna al titolare.
- **Da compiti ricorrenti a skill aziendali** private, dopo qualche settimana d'uso.
- **Bozze da confermare**: dove serve, la skill propone FAQ, temi social, policy e calendario adatti al settore; chi risponde conferma o corregge. Prezzi, tempi e obblighi di legge si chiedono sempre.
- **Piano dei primi 30 giorni**, **scheda per i collaboratori** e **risposte in più lingue**.

Novità delle versioni in [CHANGELOG.md](CHANGELOG.md).

Una prova completa su un'azienda inventata è in [esempi/prova-azienda-inventata.md](esempi/prova-azienda-inventata.md).

Settori già previsti: lusso e gioielleria, retail ed e-commerce, ristorazione, studi professionali, salute e benessere, integratori e cosmetici, artigianato B2B, immobiliare e turismo. Gli altri vengono adattati.

Account, pagamento e creazione dei Progetti di Claude restano manuali: la skill li riduce a copia e incolla.

## Installazione
1. Scarica il file `configuratore-guidato-aziende.zip` da questo repository (aprilo e premi **Download raw file**).
2. In Claude: **Settings > Capabilities**, attiva **Code execution and file creation** (sui piani Team/Enterprise lo attiva un owner).
3. Vai su [claude.ai/plugins](https://claude.ai/plugins) > **Add** > **Upload plugin** e carica lo zip della cartella. Nelle versioni con **Customize > Skills**: **+** > **Create skill** > **Upload a skill**.
4. Apri una chat e scrivi: *"Configura Claude per la mia attività"*.

Guida ufficiale: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Skill collegata
Per chi ha già un brief completo e vuole solo il progetto architetturale, esiste un approccio complementare (blueprint da brief). Questa skill parte invece da zero con le domande.

## Licenza
MIT
