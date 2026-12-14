# Valutazione critica: "Cantiere in Tasca"

*14 dicembre 2026. Valutazione indipendente, divisa per punti di vista: mercato, prodotto, tecnologia, legale, finanza, marketing.*

**Come leggere questo documento**
- Il materiale è organizzato in sei punti di vista. Dove portano a conclusioni diverse, il disaccordo è mostrato e non risolto a forza.
- **[verificato]**: dato preso da una fonte citata in fondo.
- **[da verificare]**: dato trovato solo su fonti secondarie (blog, directory, comparatori).
- **[stima]**: ragionamento mio, non un dato.
- Questo documento non è un parere legale né fiscale.

---

## In breve

| Punto di vista | Verdetto | Voto |
| --- | --- | --- |
| Mercato | VAI CON MODIFICHE (solo caldaisti) | 5 |
| Prodotto | VAI CON MODIFICHE | 6 |
| Tecnologia | VAI CON MODIFICHE (versione molto ridotta) | 5 |
| Legale | VAI CON MODIFICHE (DiCo fuori dalla prima versione) | 5 |
| Finanza | LASCIA PERDERE come business su cui vivere; VAI solo come esperimento a basso costo | 4 |
| Marketing | VAI CON MODIFICHE | 5 |

**Verdetto comune: VAI CON MODIFICHE, ma solo come esperimento di 3 settimane senza scrivere codice. Voto medio 5/10.**

In questa forma, cioè tre mestieri diversi, DiCo con l'AI e abbonamento venduto con la pubblicità, oggi non meriterebbe soldi. Una versione più stretta potrebbe meritarli. Questa versione si rivolge solo a manutentori di caldaie, tra Bergamo e Lombardia, e parte dai promemoria di manutenzione che portano lavoro pagato. Va provata prima a mano, senza codice.

---

## 1. Verdetto per punto di vista

**Mercato: 5/10, VAI CON MODIFICHE.**
Il mercato delle caldaie in Lombardia è grande e ha un obbligo che si ripete: circa 3,5 milioni di impianti termici, quasi tutti autonomi a gas sotto i 35 kW, con controllo di efficienza energetica ogni due anni **[verificato]**. Ma "idraulici + caldaisti + elettricisti" sono tre mercati diversi con documenti diversi. L'elettricista domestico non ha manutenzioni periodiche da ricordare: per lui il pezzo dei promemoria vale poco.

**Prodotto: 6/10, VAI CON MODIFICHE.**
L'idea "detto un vocale, esce il rapportino" è giusta ed è la direzione in cui va il settore. In Germania ToolTime ha lanciato a novembre 2026 un'app che trasforma vocali e foto in rapporti di lavoro firmati dal cliente **[verificato tramite stampa di settore]**. La parte che fa guadagnare l'artigiano non è il rapportino, è il **richiamo per la manutenzione**. Il prodotto dovrebbe partire da lì.

**Tecnologia: 5/10, VAI CON MODIFICHE.**
Un prototipo di rapportino vocale con PDF e firma è fattibile con strumenti AI anche per un non programmatore. Più difficili: il funzionamento senza rete (cantine, centrali termiche), l'invio automatico su WhatsApp e la sicurezza dei dati dei clienti. La bozza di DiCo è la parte più rischiosa e va tolta dalla prima versione.

**Legale: 5/10, VAI CON MODIFICHE.**
Niente di proibito, ma tre punti da sistemare prima di avere clienti paganti:
- la responsabilità sulla DiCo, che resta comunque dell'installatore;
- il contratto GDPR con ogni artigiano: tu tratti i dati dei suoi clienti per conto suo;
- i messaggi ai clienti finali.

**Finanza: 4/10, LASCIA PERDERE come business principale.**
L'obiettivo di 100 clienti in 12 mesi vale circa 2.500 € al mese di incassi lordi. Togliendo pubblicità, strumenti, commissioni e tasse, resta un reddito da attività secondaria, non uno stipendio. Questo vale anche se l'obiettivo viene raggiunto, e nel software per artigiani raggiungerlo non è scontato. Ha senso solo se il costo per provarlo resta basso: sotto 1.000–2.000 € e qualche settimana di lavoro **[stima]**.

**Marketing: 5/10, VAI CON MODIFICHE.**
Il canale più forte che hai scritto non è la pubblicità sui social, sono i **grossisti di materiale idraulico**. Vendere software ad artigiani con Facebook e TikTok è possibile ma costoso e lento. La tua esperienza su Amazon ed eBay aiuta nel marketing online, ma vendere a privati su un marketplace è un mestiere diverso dal vendere un abbonamento a imprese.

### Dove i punti di vista non sono d'accordo

- **Finanza contro Prodotto.** Per Finanza, anche se riesce, il risultato è piccolo per il tempo che chiede: meglio fermarsi presto. Per Prodotto, un risultato piccolo ma sicuro su un nicchia (caldaisti lombardi) è una base da cui crescere: altre regioni, aziende di manutenzione più grandi, servizi aggiuntivi. **Non è risolto**: lo decidono i numeri della validazione (punto 10).
- **Rapportino o promemoria come cuore dell'offerta.** Tecnologia preferisce partire dal rapportino, più semplice da costruire. Prodotto, Marketing e Finanza preferiscono i promemoria, perché portano soldi misurabili all'artigiano. **Raccomandazione prevalente: promemoria.**

---

## 2. Il problema è reale e abbastanza doloroso da far pagare?

**Reale sì, doloroso dipende da chi lo sente.**

**Prove che è reale:**
- La DiCo è obbligatoria a fine lavori per gli impianti coperti dal D.M. 37/08, con allegati (progetto o schema, relazione con i materiali) **[verificato]**.
- Ci sono lamentele pubbliche di clienti che non ricevono DiCo o libretto: reclami su Altroconsumo, discussioni su forum di condominio e di settore **[verificato, ma sono casi singoli, non statistiche]**.
- In Germania un sondaggio citato dalla stampa di settore (agosto 2026) dice che il 42% degli artigiani passa più di metà del tempo in lavoro d'ufficio **[da verificare: dato tedesco, non italiano]**.
- Esistono già molti software a pagamento per impiantisti (sezione 3): una parte del mercato paga per risolvere questo problema.

**Il punto debole:** chi soffre di più per la DiCo in ritardo è **il cliente**, non l'artigiano. L'artigiano la rimanda perché è noiosa, ma non perde soldi subito. Le persone pagano per guadagnare o per non perdere soldi, molto meno per noia. Ne seguono due cose:
- **Rapportini e DiCo:** dolore medio. Utile, ma è "una cosa in più da imparare".
- **Promemoria di manutenzione:** guadagno diretto. Un controllo vale circa 100–120 € secondo il brief. Se l'app recupera anche solo 2–3 manutenzioni dimenticate al mese, si ripaga da sola, e questo si può dimostrare con un conto.

**Cosa manca:** nessuna prova diretta, finora, che gli artigiani di Bergamo pagherebbero. Le 10 interviste del piano devono misurare quanti soldi perdono oggi, non se "l'idea gli piace".

**Una domanda decisiva da verificare:** in Lombardia i manutentori registrano i controlli nel catasto regionale CURIT **[verificato]**, e molti usano già un gestionale per farlo. Se il loro gestionale o il CURIT segnano già le scadenze, il tuo promemoria vale meno. Va chiesto in ogni intervista: "come sai oggi quando scade il controllo di un cliente?"

---

## 3. Concorrenza: chi ti è sfuggito

**Nessuno, da quanto ho trovato, fa esattamente il tuo pacchetto completo in Italia**: vocale più AI più rapportino più DiCo più promemoria su WhatsApp. Ma ogni pezzo esiste già, e all'estero il pezzo centrale (vocale → rapportino) è già sul mercato.

**In Italia (oltre a quelli che conoscevi):**

| Prodotto | Cosa fa | Rilevanza |
| --- | --- | --- |
| TecnicoNow / AssistenzaNow | Chiamate, chiusura interventi, rapporti PDF. Gratis la base, a pagamento la versione con contratti e pianificazione | Diretto sui rapportini |
| mInterventi | Rapportini in cloud per elettricisti, idraulici e caldaisti, inviati ai clienti | Diretto |
| Rapportini Interventi, Electric Rapportini, Rapporti 4.0 PRO | App per rapportini e verbali | Diretti, semplici |
| TrueScreen | Rapportini e DiCo compilati sul campo con data certa e valore legale (eIDAS) | Diretto sulla parte "documento con valore legale" |
| Gestify (Tecnos) | Gestionale per impiantisti con app per i tecnici: rapportini con firma, foto, funzionamento senza rete. Prezzo dichiarato da terzi a partire da 99 €/mese | Diretto, più completo e più caro |
| TermoGest | Gestionale in cloud per termoidraulici: manutenzioni caldaie e appuntamenti | **Diretto sui promemoria caldaie** |
| TeamSystem BPM Service | Gestionale per imprese impiantistiche, da telefono e tablet | Indiretto (imprese più grandi), ma TeamSystem può aggiungere l'AI vocale in poco tempo |
| AdOpera (Genetrix), App Termo (Namirial) | Compilazione del rapporto di controllo caldaie collegata ai catasti regionali | Diretto per i caldaisti in alcune regioni |
| ElettroSmart | App per elettricisti su iPad, circa 450 €/anno | Diretto per elettricisti |

**In Europa e nel mondo:**

| Prodotto | Paese | Cosa fa |
| --- | --- | --- |
| **ToolTime Echo** | Germania | **Vocale e foto diventano un rapporto di lavoro strutturato, in oltre 30 lingue, firmato dal cliente.** Lanciato a novembre 2026. È la cosa più vicina alla tua idea |
| STREIT Monteur+ | Germania | L'AI scrive i testi dei rapporti partendo dalle note del tecnico |
| Compa | Austria | Rapporti di cantiere creati dall'AI a partire da messaggi WhatsApp, senza installare un'app |
| Benetics AI | Germania/Svizzera | Assistente vocale per il cantiere |
| ServiceM8 | Australia (internazionale) | Gestione lavori con assistente vocale AI. Da circa 29 $/mese per 50 lavori |
| Fergus, Tradify | Nuova Zelanda (internazionali) | Gestione lavori. Fergus aggiorna i lavori anche a voce. Prezzi per utente, circa 34–61 al mese a seconda del piano e della valuta |

**Non ho trovato informazioni su CertiBlok e PraticheAI**: non posso confermare cosa fanno né quanto costano. Verificali tu.

**Il concorrente invisibile:** WhatsApp più ChatGPT, gratis. Un artigiano un po' digitale già oggi detta un vocale e si fa scrivere il testo. Il tuo prodotto deve essere molto più comodo di così, non solo un po'.

**Rischio principale:** che un attore già presente (TeamSystem, Namirial, un gestionale di settore) o una società estera come ToolTime aggiunga o porti in Italia la stessa funzione. Loro hanno già i clienti. La tua difesa possibile è stare molto vicino a una nicchia locale (caldaisti lombardi, CURIT, grossisti di zona), non la tecnologia.

---

## 4. Mercato: quanti potenziali clienti

**Dati verificati:**
- **3,5 milioni di impianti termici attivi in Lombardia** (3.522.070 secondo il CURIT), per il 90% a gas di rete, quasi tutti autonomi e sotto i 35 kW **[verificato, fonte Assolombarda su dati CURIT/Regione Lombardia]**.
- Per caldaie a gas sotto i 35 kW il controllo di efficienza energetica è **ogni 2 anni**, sopra i 35 kW ogni anno. Il rapporto va registrato nel CURIT **[verificato, FAQ CURIT: controllare la versione in vigore]**.

**Dati da verificare:**
- Circa **112.000 imprese** nel settore idraulico/termoidraulico in Italia, per il 79% artigiane, secondo un blog di settore che cita Unioncamere-InfoCamere e CGIA di Mestre. Non ho trovato il rapporto originale **[da verificare]**.
- Circa **82.000 imprese di installazione di impianti elettrici** secondo una directory commerciale privata **[da verificare]**.

**Stime mie:**
- Lombardia: se segue il suo peso sul totale delle imprese italiane (circa un sesto), parliamo di **qualche decina di migliaia di imprese impiantistiche** e di **alcune migliaia di manutentori di caldaie** **[stima]**. Il numero esatto si ottiene gratis o con poca spesa dal Registro Imprese della Camera di Commercio (codici ATECO 43.21 e 43.22, imprese artigiane, provincia di Bergamo e Lombardia). È il primo dato da comprare o chiedere.
- Per arrivare a 100 clienti ti serve una quota piccolissima del mercato lombardo. **Il limite non è la dimensione del mercato, è il costo e il tempo per convincere ogni singolo artigiano.**

---

## 5. Prezzi: 19–39 €/mese sono realistici?

**Il livello sì, il modello va rivisto.**

Confronti (prezzi presi da comparatori e app store, da verificare sui siti ufficiali):

| Prodotto | Prezzo |
| --- | --- |
| ServiceM8 | da circa 29 $/mese (50 lavori, utenti illimitati) |
| Tradify (UK) | circa 34–44 £/mese per utente |
| ElettroSmart | circa 450 €/anno (≈ 37 €/mese) |
| Gestify Power | da 99 €/mese secondo un comparatore italiano |
| TecnicoNow | base gratuita |

**Cosa ne pensano i punti di vista:**
- **19 € per il piano Base** è in linea, ma rischia di sembrare "un'altra app da pagare" se il valore non è chiaro.
- **39 € per il Pro** è difendibile solo se si vede in soldi recuperati. Esempio: "nel mese scorso Cantiere in Tasca ti ha riportato 4 manutenzioni = 440 €".
- **Consiglio:** proponi soprattutto il **piano annuale** (per esempio 190 €/anno invece di 19 €/mese), da pagare all'inizio. Riduce gli abbandoni, che sono il problema principale degli abbonamenti mensili tra le piccole imprese, e ti dà subito la cassa. È una **[stima]** di buon senso, da provare nella validazione.
- **Disaccordo:** Finanza propone un prezzo più alto (49–59 €) con meno clienti e un servizio "fatto con te" (importazione dei clienti, configurazione). Marketing teme che sopra 39 € l'artigiano piccolo non entri nemmeno nella prova. **Si decide con i prezzi provati nella settimana 3.**

---

## 6. Fattibilità tecnica per un non programmatore

**Cosa si può fare con strumenti AI senza un programmatore [stima]:**
- Registrare il vocale, trascriverlo e far compilare all'AI un modulo strutturato (lavori, materiali, ore): **fattibile**.
- Generare il PDF e far firmare il cliente col dito: **fattibile**. Attenzione: è una "firma grafica", non una firma elettronica avanzata o qualificata. Vale come prova del ricevuto, non come firma con pieno valore legale.
- La scheda impianto con l'archivio dei documenti: **fattibile**.

**Punti difficili:**

| Punto | Perché è difficile | Cosa fare |
| --- | --- | --- |
| **Voce in cantiere** | Rumore, eco nelle centrali termiche, termini tecnici e marchi ("scambiatore", "Vaillant ecoTEC") | La trascrizione moderna in italiano è buona. L'errore vero è nei dati (numeri, quantità, modelli): l'artigiano deve **sempre rivedere** prima dell'invio |
| **Dialetti** | Il bergamasco stretto viene capito male | Di solito il tecnico, dettando un rapportino, parla italiano. Da provare con vocali veri nella validazione, non da presumere |
| **Senza rete** | Cantine e centrali termiche spesso non hanno segnale. Un'app web senza rete è difficile da costruire bene | Prima versione: si registra senza rete e si invia appena torna il segnale. È la parte più delicata da far costruire all'AI |
| **WhatsApp automatico** | Per inviare messaggi automatici serve la piattaforma WhatsApp Business ufficiale tramite un fornitore, con modelli di messaggio approvati da Meta e costo per messaggio | **Prima versione senza automatismi:** l'app prepara il testo e l'artigiano preme "invia" sul proprio WhatsApp (un link precompilato). Costo zero, nessuna approvazione |
| **Sicurezza dei dati** | Indirizzi, telefoni e foto delle case dei clienti finali. Un errore di configurazione fatto da uno strumento AI può esporli a chiunque | Usare piattaforme che gestiscono accessi e permessi, e far controllare la configurazione da uno sviluppatore esperto prima di avere clienti veri (qualche centinaio di euro **[stima]**) |
| **Bozza di DiCo** | Modulo ufficiale, allegati obbligatori, dati dell'impresa, requisiti tecnico-professionali | Fuori dalla prima versione |

**Costi mensili stimati con 100 clienti [stima, da verificare sui listini]:**

| Voce | Costo indicativo |
| --- | --- |
| Hosting e database | 0–50 €/mese |
| Trascrizione e AI | pochi centesimi per rapportino. Con 100 clienti e 30 rapportini/mese ciascuno: indicativamente 30–150 €/mese |
| WhatsApp automatico (solo se lo usi) | Tariffe per l'Italia secondo fonti di terze parti, discordanti: circa 0,01–0,03 € per messaggio di servizio e 0,02–0,06 € per messaggio di marketing, più il fornitore (spesso 15–50 €/mese). Meta ha cambiato più volte le regole: verifica il listino ufficiale |
| Email, dominio, firma, archivio | 10–30 €/mese |
| Strumenti AI per costruire l'app | 20–100 €/mese |
| Commissioni di pagamento | circa 1,5–3% degli incassi |
| **Totale tecnico** | **circa 100–400 €/mese**, senza pubblicità e senza il tuo tempo |

---

## 7. Rischi legali: cosa far verificare a un professionista

1. **Responsabilità sulla DiCo.** La dichiarazione la rilascia e la firma l'impresa installatrice, che ne risponde (D.M. 37/08). Se l'AI sbaglia un dato e l'artigiano firma senza controllare, il primo responsabile resta lui. Lui però potrebbe rivalersi su di te, soprattutto se il marketing prometteva "la DiCo la fa l'app".
   - **Cosa fare:** DiCo solo come bozza, con controllo obbligatorio campo per campo. Mai dire "fa la DiCo per te". Condizioni d'uso con limiti di responsabilità. Valutare un'assicurazione di responsabilità professionale per software.
   - **Chi verifica:** un avvocato, più un confronto con un'associazione di categoria (CNA o Confartigianato impianti) sul modello e sugli allegati.
2. **GDPR.** L'artigiano è il titolare dei dati dei suoi clienti, tu sei il "responsabile del trattamento". Servono:
   - un **contratto di trattamento dati (art. 28)** con ogni artigiano;
   - un registro dei trattamenti;
   - l'elenco dei fornitori che toccano i dati (hosting, AI, WhatsApp);
   - dati possibilmente in Europa.
   Mandare vocali e foto a un servizio di AI fuori dall'UE va valutato con attenzione.
   - **Chi verifica:** un consulente privacy o DPO.
3. **Messaggi ai clienti finali.** Il promemoria lo manda l'artigiano a un suo cliente. Un promemoria di **servizio** su una scadenza di legge è diverso da un messaggio **promozionale**. Il confine va chiarito, insieme al consenso e alla possibilità di non ricevere più messaggi.
   - **Chi verifica:** lo stesso consulente privacy. Anche Meta ha regole proprie sui messaggi di marketing su WhatsApp.
4. **AI Act.** Un sistema che trascrive e compila un documento poi controllato da una persona dovrebbe rientrare nel rischio basso o limitato. Dal 2 agosto 2026 valgono gli obblighi di trasparenza dell'art. 50: dire chiaramente che il contenuto è generato dall'AI e va verificato **[verificato su stampa specializzata; classificazione da confermare]**. Non sembra un ostacolo, ma va scritto nelle condizioni e nell'interfaccia.
   - **Chi verifica:** lo stesso avvocato, in un'unica consulenza.
5. **Valore della firma col dito.** È una firma grafica, utile come prova della consegna. Per documenti che richiedono firma digitale servono altri strumenti.
   - **Chi verifica:** l'avvocato.

**Budget consigliato:** una consulenza unica avvocato più privacy per condizioni d'uso, contratto art. 28, informative e AI Act. Indicativamente qualche centinaio fino a 1.000–1.500 € **[stima]**. Da fare **dopo** la validazione e **prima** del primo cliente pagante.

---

## 8. I 5 motivi principali per cui potrebbe fallire

| # | Motivo | Come ridurlo |
| --- | --- | --- |
| 1 | **Gli artigiani non cambiano abitudini.** Provano 2 giorni e tornano a carta e WhatsApp | Prodotto che richiede meno di 1 minuto per intervento. Importazione dei clienti fatta da te. Misurare l'uso reale nella validazione, non le promesse |
| 2 | **Trovare clienti costa troppo.** La pubblicità ad artigiani è cara e lenta, e ognuno va seguito di persona | Partire da grossisti e associazioni. Un cliente soddisfatto ne porta altri del suo giro. Misurare il costo per contatto con un piccolo test pubblicitario prima di investire |
| 3 | **Concorrenza.** Gestionali esistenti, ToolTime o simili in Italia, o "ChatGPT + WhatsApp" gratis | Stretta nicchia: caldaisti lombardi, CURIT, scadenze. Vendere il risultato in euro recuperati, non "l'app con l'AI" |
| 4 | **Qualità tecnica.** Errori di trascrizione, problemi senza rete, dati persi o esposti, e tutto l'assistenza ricade su di te | Prima versione minima, revisione obbligatoria, controllo di sicurezza da uno sviluppatore esperto, pochi clienti seguiti bene prima della pubblicità |
| 5 | **Numeri piccoli.** Anche col successo, 2.500 €/mese lordi dopo un anno di lavoro. Possibile abbandono per stanchezza | Decidere oggi soglie e scadenze (punto 10). Piano annuale anticipato. Valutare un prezzo più alto con servizio incluso |

---

## 9. Cosa cambierei per aumentare le probabilità di successo

1. **Un solo cliente: il manutentore di caldaie** (1–5 persone), Bergamo e Lombardia. Elettricisti e idraulici solo installatori dopo.
2. **Partire dai promemoria, non dalla DiCo.** Prima versione: importazione clienti e caldaie, scadenze di manutenzione e controllo, messaggio pronto per il cliente, rapportino vocale. La DiCo al massimo in una versione successiva, dopo il parere legale.
3. **Vendere un risultato misurabile.** "Ti riporta X manutenzioni al mese" e un cruscotto con gli euro recuperati.
4. **Partenza "fatta a mano"**, senza codice (vedi punto 10). Capisci se serve prima di costruire.
5. **Grossisti come canale principale.** Il grossista ha interesse a far fare più manutenzioni ai suoi clienti, perché vende più ricambi. Proponigli una demo al banco o un accordo di presentazione.
6. **Piano annuale come offerta principale**, con prezzo fondatori per i primi 20.
7. **WhatsApp senza automatismi** nella prima versione: link precompilato, l'artigiano preme invia.
8. **Collegamento al CURIT:** prima di costruire, capisci se i manutentori vogliono che il rapportino finisca anche nel catasto, o se lo fanno già col loro gestionale. Se sì, potrebbe essere il motivo per cui ti scelgono, ma anche un lavoro tecnico importante.

---

## 10. Piano di validazione di 3 settimane, senza codice

**Obiettivo:** capire se i manutentori di caldaie **usano** il servizio e **pagano**, prima di costruire l'app.
**Budget:** circa 200–400 € (pubblicità di prova, strumenti gratuiti o base) **[stima]**.

### Settimana 1: interviste (capire il problema, non vendere)

- **15 interviste** a manutentori di caldaie e idraulici di Bergamo e dintorni. Contatti tramite 2–3 grossisti, il passaparola e le associazioni.
- Fai domande sul passato, non sul futuro. Esempi:
  - "Come sai oggi quando scade la manutenzione di un cliente?"
  - "Quante ne hai perse l'anno scorso, più o meno?"
  - "Quando hai scritto l'ultimo rapportino? Quanto ci hai messo?"
  - "Quale software paghi oggi, e quanto?"
  - "Usi il CURIT da solo o tramite il gestionale?"
- Segna i numeri in un foglio.

**Soglie per passare alla settimana 2:**
- almeno **8 su 15** dicono di perdere manutenzioni o di non avere un sistema per le scadenze;
- **e** almeno **5 su 15** pagano già qualche software, oppure dicono una cifra mensile di almeno 19 € senza che tu la suggerisca.

Se non le raggiungi: **fermati o cambia cliente**, per esempio aziende di manutenzione con 5–20 tecnici.

### Settimana 2: servizio fatto a mano (concierge)

- Scegli **5 artigiani** tra gli intervistati più interessati.
- Loro ti mandano il vocale e le foto su WhatsApp dopo ogni intervento. Tu, con ChatGPT e un modello di Word o Google Docs, rimandi il **rapportino PDF entro 1 ora**.
- Con la loro lista clienti (anche un quaderno fotografato) prepari in un Google Sheet le **scadenze** e i **messaggi pronti** per i promemoria.
- Intanto fai una pagina web semplice (Carrd, Google Sites o simili) con prezzo e pulsante "voglio provarlo". Spendi **150–200 €** in pubblicità Facebook e Instagram rivolta ad artigiani di Bergamo e Brescia, per misurare quanto costa ogni contatto.

**Soglie:**
- almeno **3 su 5** artigiani ti mandano **almeno 5 vocali** nella settimana, senza che tu li solleciti ogni giorno;
- almeno **1 artigiano** fissa almeno una manutenzione grazie ai promemoria;
- costo per contatto della pubblicità **sotto i 30 €** **[soglia stimata]**. Se è molto più alto, la pubblicità non sarà il tuo canale principale.

### Settimana 3: chiedere soldi

- Ai 5 del concierge e agli intervistati interessati proponi un **pre-acquisto**, per esempio "piano annuale fondatori a 190 €, servizio garantito anche durante la costruzione dell'app, rimborso se non parte entro 3 mesi".
- Prova **due prezzi** su gruppi diversi, per esempio 190 €/anno e 390 €/anno con importazione clienti inclusa.

**Soglie per la decisione finale:**
- **almeno 5 artigiani pagano**, o firmano con un acconto: **VAI**, costruisci la prima versione minima.
- **2–4 pagano:** **cambia qualcosa** (cliente, prezzo o offerta) e ripeti la settimana 3 una sola volta.
- **0–1 paga:** **LASCIA PERDERE**. Hai speso poco e hai imparato molto.

---

## Sintesi comune

**Verdetto finale: VAI CON MODIFICHE, 5/10.** Solo come esperimento di 3 settimane, senza codice, con le soglie del punto 10. Non investire in sviluppo, pubblicità o consulenze legali prima.

**3 punti di forza**
1. Un obbligo di legge che si ripete su un parco enorme: circa 3,5 milioni di impianti termici in Lombardia con controlli periodici.
2. Un beneficio misurabile in euro per l'artigiano: le manutenzioni recuperate.
3. Costo di prova basso: si valida a mano in 3 settimane, e la tecnologia di base (trascrizione e AI) oggi costa poco.

**3 punti deboli**
1. Concorrenza: molti gestionali italiani, e all'estero il "vocale → rapportino" esiste già (ToolTime Echo, Compa, STREIT). Un concorrente con clienti può copiarlo in fretta.
2. Acquisizione dei clienti: artigiani poco propensi a cambiare abitudini, venduti uno a uno, con pubblicità costosa.
3. Rischio tecnico e legale per un fondatore non programmatore: dati sensibili dei clienti, funzionamento senza rete, responsabilità sulla DiCo.

**Le 3 domande a cui rispondere per cambiare il giudizio**
1. **Quanti manutentori ti pagano in anticipo dopo aver provato il servizio fatto a mano?** Con 5 o più, il voto sale a 7.
2. **Quanti euro di manutenzioni perde davvero un caldaista medio ogni anno, e il suo gestionale o il CURIT glielo segnalano già?** Se perde poco o è già coperto, il cuore dell'idea cade.
3. **Hai un canale che ti porta artigiani a basso costo** (un grossista partner, un'associazione, conoscenze dirette nel settore)? Senza, i costi di acquisizione rischiano di mangiarsi i 19–39 € al mese.

---

## Fonti

**Normativa e mercato**
- [Assolombarda: la normativa sugli impianti termici in Lombardia](https://www.assolombarda.it/servizi/energia/informazioni/la-normativa-sugli-impianti-termici-in-lombardia), dato di 3,5 milioni di impianti termici
- [Regione Lombardia: CURIT, catasto unico regionale impianti termici](https://www.regione.lombardia.it/ambiente-e-territorio/energia/impianti-termici-edilizia-sostenibile-e-certificazione-energeti/curit-catasto-unico-regionale-degli-impianti-termici-1)
- [CURIT: FAQ cittadini](https://www.curit.it/documents/22402/451766/FAQ+Cittadini.pdf/1f2f61fe-ec02-4dbf-aff0-596bea4ed376)
- [CURIT: documento di raccordo con il catasto](https://www.curit.it/documents/22402/468265/Documento+di+raccordo+degli+aspetti+operativi+pi%C3%B9+rilevanti+di+interazione+con+il+Catasto+CURIT/7c5a8f36-4dcf-48f3-baa8-cccde8cffd10)
- [Comune di Milano: dichiarazioni di conformità D.M. 37/2008](https://www.comune.milano.it/en/servizi/dichiarazioni-di-conformita-impianti-ai-sensi-del-dm-n-37-2008)
- [Certifico: dichiarazione di rispondenza D.M. 37/2008](https://certifico.com/id/4774)
- [Camera di Commercio di Milano: vademecum per il consumatore sugli impiantisti](https://www.mi.camcom.it/documents/d/guest/vademecum-per-il-consumatore-impiantisti)
- [Altroconsumo: reclamo su fattura e certificato di conformità](https://www.altroconsumo.it/reclamare/bacheca-dei-reclami/fattura-e-certificato-di-confo/c5fd11967a106492b6)
- [Condominioweb: forum, problemi caldaia](https://www.condominioweb.com/forum/quesito/problemi-caldaia-172490/)
- [Forum Edilclima: libretto di impianto non rilasciato](https://forum.edilclima.it/viewtopic.php?p=286324)
- [Cannafumaria Sicura: sempre meno idraulici e spazzacamini](https://www.cannafumariasicura.it/2026/09/23/perche-e-sempre-piu-difficile-trovare-un-idraulico-e-uno-spazzacamino/), dato di 112.000 imprese **da verificare**
- [Informazione-aziende: installazione impianti elettrici](https://www.informazione-aziende.it/43-21_INSTALLAZIONE-DI-IMPIANTI-ELETTRICI), directory privata **da verificare**
- [ANCE: report edilizia 2024](https://ance.it/wp-content/uploads/allegati/report_Edilizia_2024_4.pdf)

**Concorrenti in Italia**
- [TecnicoNow, App Store](https://apps.apple.com/it/app/tecniconow/id1410110482)
- [mInterventi, App Store](https://apps.apple.com/it/app/minterventi/id6444219074)
- [Rapportini Interventi, App Store](https://apps.apple.com/us/app/id1665590621)
- [Electric Rapportini, App Store](https://apps.apple.com/it/app/electric-rapportini/id1536965006)
- [Rapporti 4.0 PRO, App Store](https://apps.apple.com/us/app/id1414890035)
- [TrueScreen: installazione e manutenzione certificata](https://truescreen.io/it/casi-di-utilizzo/installazione-manutenzione-certificata/)
- [Gestify su Capterra](https://www.capterra.it/software/1039800/gestify)
- [Hackceleration: i migliori gestionali per elettricisti](https://hackceleration.com/it/labs/migliori/gestionale-elettricista), prezzo Gestify da 99 €/mese
- [TermoGest su Capterra](https://www.capterra.it/software/1058281/termogest)
- [TeamSystem BPM Service](https://www.teamsystem.com/construction/bpm-service/)
- [Genetrix AdOpera e SIERT](https://www.genetrix.it/en/siert)
- [App Termo, App Store](https://apps.apple.com/ao/app/app-termo/id1291831085)
- [ElettroSmart, App Store](https://apps.apple.com/us/app/elettrosmart/id1618812444)

**Concorrenti all'estero**
- [Baulinks: ToolTime Echo](https://www.baulinks.de/webplugin/2026/1638.php4)
- [STREIT Software: funzioni AI](https://www.streit-software.de/handwerkersoftware/desktop/ki-und-automation)
- [WKO: documentazione con l'AI in cantiere (Compa)](https://www.wko.at/gewerbe-handwerk/dokumentationshilfe-durch-ki-weniger-zettel-auf-baustelle)
- [Benetics AI, App Store](https://apps.apple.com/de/app/benetics/id1622611171)
- [Dr. Web: AI per l'artigianato](https://www.drweb.de/ki-handwerk/)
- [ServiceM8: prezzi](https://www.servicem8.com/pricing)
- [ServiceM8: software AI per gestione lavori](https://www.servicem8.com/ai-job-management-software-for-trade-contractors)
- [Confronto app per artigiani con AI](https://sagnikbhattacharya.com/blog/tradie-apps-quote-schedule-invoice-ai-compared)
- [Fergus contro ServiceM8](https://fergus.com/servicem8-vs-fergus/)

**WhatsApp e AI Act**
- [Meta: prezzi della piattaforma WhatsApp Business](https://developers.facebook.com/docs/whatsapp/pricing)
- [Useinvent: prezzi dei modelli WhatsApp per l'Italia](https://www.useinvent.com/it/whatsapp-pricing/italy)
- [Whautomate: tariffe API WhatsApp in Italia](https://whautomate.com/whatsapp-business-api-pricing-italy)
- [SendPulse: prezzi dei messaggi di servizio WhatsApp](https://sendpulse.com/it/blog/prezzi-messaggi-servizio-whatsapp)
- [PMI.it: AI Act a regime dal 2 agosto 2026](https://www.pmi.it/impresa/normativa/475371/intelligenza-artificiale-dal-2-agosto-nuove-regole-ue.html)
- [Agenda Digitale: obblighi di trasparenza dell'AI Act dal 2 agosto 2026](https://www.agendadigitale.eu/sicurezza/obblighi-di-trasparenza-ai-act-cosa-devono-fare-le-aziende-dal-2-agosto-2026-)
- [Fiscal Focus: Omnibus e AI Act per PMI e professionisti](https://www.fiscal-focus.it/quotidiano/il-quotidiano/articoli-lavoro/regolamento-omnibus-e-ai-act-obblighi-dal-2-agosto-2026-per-pmi-e-professionisti,3,187274)
