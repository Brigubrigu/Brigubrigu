# Valutazione critica: "Banchina"

*15 dicembre 2026. Stesso metodo usato per Cantiere in Tasca: sei punti di vista, scritti tutti da me e tenuti separati. Dove portano a conclusioni diverse, il disaccordo è mostrato.*

**Come leggere i dati**
- **[verificato]**: dato da una fonte citata in fondo.
- **[da verificare]**: dato trovato solo su fonti secondarie.
- **[stima]**: ragionamento mio, non un dato.
- Non è un parere legale.

---

## In breve

| Punto di vista | Verdetto | Voto |
| --- | --- | --- |
| Mercato | VAI CON MODIFICHE | 6 |
| Prodotto | VAI CON MODIFICHE (troppe funzioni, una promessa sbagliata) | 5 |
| Tecnologia | VAI CON MODIFICHE, ma non da costruire da solo con l'AI | 4 |
| Legale | VAI CON MODIFICHE (firma e prova del buono da chiarire prima di tutto) | 5 |
| Finanza | VAI CON MODIFICHE | 5 |
| Marketing | VAI CON MODIFICHE | 5 |

**Verdetto comune: VAI CON MODIFICHE, 5/10.** Meglio di Cantiere in Tasca su un punto decisivo: **c'è una scadenza di legge che obbliga tutti a cambiare.** Dopo 24 mesi dall'entrata in vigore della L. 182/2025 resta valido solo il buono pallet digitale **[verificato]**. Per il mio calcolo la data cade intorno a dicembre 2027 **[stima, da verificare]**.

Peggio su altri punti:
1. **Per il magazzino che riceve, il "recupero soldi" sui pallet è in gran parte una promessa sbagliata.** Chi emette il buono deve restituire pallet, non incassarli.
2. **EPAL**, il consorzio stesso dei pallet EPAL, offre già un'app gratuita con dashboard e registrazione allo scarico.
3. La parte tecnica è più difficile di quanto sembri, soprattutto il valore di prova dei documenti.

---

## 1. Verdetto per punto di vista

**Mercato: 6/10.**
La scadenza del buono solo digitale crea una finestra precisa per vendere. Tutti quelli che emettono buoni dovranno cambiare strumento, comprese le piccole aziende. Il problema è economico e misurato: uno studio ECR Italia del 2015 stimava 120 milioni di euro l'anno per l'interscambio dei pallet EPAL nella filiera del largo consumo, e un'analisi LIUC successiva arriva a circa 182 milioni **[verificato]**. Ma quei costi pesano soprattutto su **produttori e grande distribuzione**, non sul piccolo magazzino.

**Prodotto: 5/10.**
Il principio "dichiarato" contro "rilevato" è eccellente, e così il "un buono incompleto non si può emettere". Ma la prima versione fa quattro cose (DDT, buono, riserva, cruscotto) per due tipi di clienti con interessi opposti:
- chi riceve la merce **deve** pallet;
- chi spedisce o trasporta **è in credito** di pallet.

La frase "recupera soldi che oggi perde" vale per i danni e per i buoni **ricevuti**. Per i buoni **emessi** il magazzino non recupera nulla: al massimo evita di dover pagare subito i pallet perché il buono era incompleto.

**Tecnologia: 4/10.**
Lettura del DDT con l'AI, PDF e QR sono fattibili. Le parti difficili sono altre:
- funzionare senza rete su telefoni Android economici;
- tenere un registro di azioni che nessuno possa modificare;
- gestire più aziende con ruoli diversi;
- dare data certa e valore di prova a firme e foto.

Sono esattamente le cose che, se fatte male, tolgono valore legale al prodotto. Per un non programmatore che lavora solo con l'AI il rischio è alto. Serve almeno uno sviluppatore esperto per l'architettura e la revisione.

**Legale: 5/10.**
Le basi normative citate esistono e reggono, ma tre punti vanno chiariti prima di scrivere codice (sezione 7). Il più importante: **la legge chiede che il buono sia sottoscritto dall'obbligato alla restituzione** **[verificato]**. Nella descrizione firma invece l'autista.

**Finanza: 5/10.**
Un prezzo di 19–49 € per banchina è credibile per chi ha un obbligo di legge da rispettare. Ma un concorrente gratuito (l'app EPAL) e le piattaforme spinte da GDO e vettori possono azzerare la disponibilità a pagare per la sola parte del buono. Il valore da vendere diventa: **danni recuperati + ore d'ufficio risparmiate + conformità senza pensieri**.

**Marketing: 5/10.**
La scadenza è un ottimo messaggio ("dal [data] il buono di carta non vale più"). Ma chi decide che strumento usare per il buono spesso **non è** il magazzino che riceve. È il proprietario dei pallet, il committente o il vettore, che può arrivare con la sua app. Bisogna capire chi comanda in ogni rapporto.

### Dove i punti di vista non sono d'accordo

- **Lato chi riceve o lato chi è in credito.** Prodotto e Finanza dicono che il dolore economico dei pallet sta da chi è in credito: produttori, piccoli autotrasportatori, chi spedisce su pallet propri. Meglio partire da loro. Marketing dice che l'obbligo del digitale colpisce chi **emette** il buono, cioè chi riceve, e che quindi la vendita di conformità è lì. **Non risolto:** decidono le interviste (punto 10).
- **Quanto pesa la riserva guidata.** Prodotto la vede come la funzione che porta soldi veri al magazzino. Legale avverte che il recupero dipende da contratto e resa: spesso il danno si contesta al **fornitore**, non al vettore. Il valore va misurato, non dato per scontato.

---

## 2. Il problema è reale e abbastanza doloroso da far pagare?

**Reale sì.** Doloroso dipende dal lato.

**Prove:**
- **Legge.** La L. 182/2025 (art. 2) ha riscritto le regole dell'interscambio:
  - buono contestuale se lo scambio non avviene subito;
  - dati minimi obbligatori;
  - 6 mesi per restituire, poi si deve il valore di mercato dei pallet;
  - almeno una richiesta di recupero entro 6 mesi, altrimenti si perde il diritto al pagamento;
  - dopo 24 mesi vale solo il buono digitale.

  **[verificato sul testo pubblicato; controllare la versione consolidata su Normattiva]**
- **Costi.** 120 milioni l'anno (ECR 2015) e circa 182 milioni (LIUC 2021) di costo dell'interscambio nel largo consumo **[verificato]**. Il dato del 40% dei buoni con più di 12 mesi, citato nella descrizione, non l'ho ritrovato **[da verificare]**.
- **Danni.** L'art. 1698 c.c. fa perdere le azioni contro il vettore a chi riceve senza riserve e paga quanto dovuto. I danni non visibili vanno denunciati entro 8 giorni **[verificato su fonti secondarie]**.

**Il punto debole:**
- Per chi **emette** buoni (il magazzino che riceve), la legge è un **obbligo**, non un'occasione di guadagno. Paga per non sbagliare, non per incassare. Funziona, ma il prezzo va giustificato con tempo e rischio evitati.
- Per chi **riceve** buoni (chi è in credito), la scadenza dei 6 mesi con perdita del diritto è un **dolore in euro**. È lì che "recupera soldi" è vero.
- Per i danni, il dolore c'è solo se il magazzino riceve spesso merce rovinata e oggi ci rinuncia. Va misurato nelle interviste: quante contestazioni al mese, quanti euro.

---

## 3. Concorrenza: chi ti è sfuggito

| Prodotto | Paese | Cosa fa | Perché conta |
| --- | --- | --- | --- |
| **EPAL Pallet App** | Europa (EPAL) | App web per il telefono più dashboard per l'ufficio: registrazione dei pallet allo scarico, prenotazione dei vuoti, collegamento ai gestionali. **Gratuita fino a nuovo avviso**, presentata ad aprile 2025 | **È il concorrente più pericoloso**: fatto dal consorzio dei pallet stessi, gratis. Verifica se è disponibile e pensata per il buono italiano |
| Friipak (Pickupabox) | Italia | Piattaforma digitale per buoni e saldi dei pallet. Tra gli utenti citati Logistica Uno e Megamark (oltre 500 punti vendita) | Lavora con GDO e grandi operatori: possono imporre la piattaforma ai fornitori |
| SavePal (BIM Service) | Italia | App gratuita per autisti e magazzini: pallet consegnati e ritirati per cliente, contestazioni con foto | Gratis, stesso pubblico dei piccoli |
| TrueScreen | Italia | DDT e consegne certificate, foto con valore di prova | Copre la parte "prova" della riserva |
| COSYS Lademittelverwaltung, Paki (con Lidl), e-Palettenschein (Fraunhofer IML) | Germania | Gestione dei pallet e buono digitale | In Germania il problema è già affrontato: modelli da studiare, possibili entrate in Italia |
| Gestionali di magazzino (WMS) e software dei vettori | Italia | Ricevimento merci, a volte firma su tablet e archivio dei DDT | Per le aziende medie è "una funzione in più" del software che hanno già |

**Qualcuno fa esattamente Banchina?** Non ho trovato un prodotto italiano che metta insieme, per piccoli magazzini, DDT con "dichiarato e rilevato", buono, riserva guidata e scadenze. L'unione delle quattro cose è originale. Ma ogni pezzo esiste già, e il pezzo più legato alla legge (il buono) ha un concorrente gratuito molto autorevole.

**Una tendenza da considerare:** il regolamento UE eFTI obbliga le autorità ad accettare le informazioni di trasporto in formato elettronico dal luglio 2027. Gli operatori invece non sono obbligati a usarle **[verificato su fonti di settore]**. Nel tempo arriveranno più DDT digitali dai mittenti. La lettura della foto del DDT resta utile per anni con i piccoli, ma non è un vantaggio duraturo.

---

## 4. Mercato

**Dati verificati:**
- Costo dell'interscambio pallet nel largo consumo: circa 120 milioni €/anno (ECR 2015, su circa 60 milioni di pallet) e circa 182 milioni €/anno (LIUC 2021, su circa 80 milioni di pallet, circa 2,28 € a pallet).
- L'obbligo del buono digitale vale per **tutti** gli scambi di pallet interscambiabili in Italia, con le deroghe previste dalle linee guida.

**Non trovato:**
- Il numero di piccole imprese con magazzino che ricevono pallet. Non esiste un dato pronto.

**Stime mie:**
- Il pubblico potenziale in Italia è fatto di **decine di migliaia** di magazzini tra grossisti, distributori, piccoli produttori e logistica, più i piccoli autotrasportatori **[stima]**.
- Come per Cantiere in Tasca, **il limite non è la dimensione del mercato, ma il costo per raggiungere ciascun cliente** e la presenza di piattaforme imposte dai partner più grandi.
- **Da chiedere:** alla Camera di Commercio (codici ATECO del commercio all'ingrosso e del magazzinaggio) e alle associazioni di categoria (Confcommercio, Confartigianato Trasporti, Assolombarda).

---

## 5. Prezzi: 19–49 € per banchina

- **Livello plausibile** per un'azienda con un obbligo di legge e un ufficio che oggi ricopia DDT a mano **[stima]**.
- **Problema:** se l'app EPAL o SavePal risolvono il buono gratis, il prezzo deve poggiare su DDT, riserva e cruscotto, non sul buono.
- **Suggerimenti:**
  - **prezzo per azienda**, non per banchina: i piccoli hanno una sola banchina, e "per banchina" complica la vendita;
  - un **piano annuale** pagato in anticipo;
  - un **piano gratuito** limitato al buono conforme, così l'app entra in azienda per l'obbligo, e la parte a pagamento su DDT, riserva e cruscotto.
- **Disaccordo:** Finanza preferisce niente gratis e un prezzo pieno legato al recupero dei danni. Marketing vuole il piano gratuito per competere con EPAL. Decide la settimana 3 della validazione.

---

## 6. Fattibilità tecnica

| Parte | Difficoltà | Nota |
| --- | --- | --- |
| Foto del DDT e lettura con l'AI | Media | Oggi l'AI legge bene documenti diversi tra loro, anche con scritte a mano. Errori sui numeri possibili: la conferma dell'operatore resta obbligatoria, come già previsto |
| PDF del buono, QR e pagina di verifica | Bassa | |
| Funzionamento senza rete, sincronizzazione | **Alta** | Su Android economici, con foto pesanti, senza perdere dati né duplicarli. È la parte dove i progetti fatti senza esperienza si rompono |
| Registro non modificabile con data e ora | **Alta** | Serve un registro progettato come tale. Per avere **data certa** opponibile a terzi serve una marca temporale o un servizio equivalente, che ha un costo |
| Più aziende, ruoli, permessi | Media-alta | Un errore qui mostra i dati di un'azienda a un'altra |
| Firma sullo schermo | Bassa da fare, **alta da rendere valida** | Vedi la sezione legale |
| Email, WhatsApp con link, PEC | Media | La PEC si invia tramite un fornitore oppure, più semplice, la prepara l'app e la manda l'utente |

**Costi mensili stimati con 100 aziende clienti [stima]:**
- hosting e database 50–150 €;
- lettura dei documenti con l'AI pochi centesimi a DDT, cioè 50–200 €;
- email transazionali 10–30 €;
- marche temporali, se usate, da qualche centesimo a qualche decina di centesimi l'una;
- archiviazione delle foto 20–80 €.

**Totale: circa 150–500 €/mese**, più il costo di uno sviluppatore esperto per l'architettura (una tantum) e la manutenzione.

---

## 7. Rischi legali: cosa far verificare

1. **Chi firma il buono.** La legge chiede che il buono sia sottoscritto dal **soggetto obbligato alla restituzione**, o da un terzo per suo conto **[verificato]**. Nell'esempio firma l'**autista**, che di solito non è l'obbligato.
   - **Da chiarire:** chi è l'obbligato in ogni caso tipico (destinatario, vettore, committente); che tipo di firma elettronica serve per il buono digitale (semplice, avanzata, qualificata); come si firma in banchina in 60 secondi.
   - **Chi:** un avvocato esperto di trasporti. Controlla anche le linee guida previste dall'art. 17-ter e la versione consolidata su Normattiva.
2. **Valore di prova del registro e delle foto.** Se in una contestazione si può sostenere che il dato è stato modificato, il prodotto perde il suo valore. Servono un registro tecnicamente non modificabile e data certa.
   - **Chi:** l'avvocato, più un tecnico per il disegno.
3. **Riserva e art. 1698.** L'estinzione delle azioni scatta con il ricevimento **senza riserva e il pagamento** di quanto dovuto al vettore. Nelle forniture con trasporto pagato dal fornitore il rapporto è diverso, e spesso la contestazione va fatta al fornitore. I testi della riserva e della denuncia devono essere validati.
   - **Chi:** l'avvocato.
4. **GDPR.** Dati degli autisti (nome, firma, telefono), foto con posizione, dati delle controparti. Tu sei responsabile del trattamento per conto dei clienti. Servono contratto art. 28, informativa per l'autista mostrata prima della firma, conservazione definita e dati in UE.
   - **Chi:** consulente privacy.
5. **Responsabilità per errori.** Se un buono parte con un dato sbagliato e il cliente perde il diritto ai pallet, ti chiede i danni. Servono condizioni d'uso con limiti di responsabilità ed eventualmente un'assicurazione.
6. **AI Act.** La lettura del DDT con l'AI e la conferma umana dovrebbero rientrare nel rischio minimo o limitato: basta dire che i dati sono letti in automatico e vanno confermati **[stima]**.

**Budget:** una consulenza unica avvocato trasporti più privacy, circa 1.000–2.500 € **[stima]**. **La prima domanda, su chi firma e con quale firma, va fatta prima di scrivere codice**: cambia il disegno del prodotto.

---

## 8. I 5 motivi principali per cui potrebbe fallire

| # | Motivo | Come ridurlo |
| --- | --- | --- |
| 1 | **Strumento imposto da altri.** GDO, proprietari dei pallet o vettori arrivano con la loro piattaforma (Friipak, EPAL, la propria) e il magazzino non sceglie | Chiedere in ogni intervista chi decide. Puntare su chi oggi non ha nessuno che gli impone uno strumento. Valutare se convenga **collegarsi** a quelle piattaforme invece di sfidarle |
| 2 | **Concorrente gratuito** (EPAL Pallet App, SavePal) | Non vendere "il buono": vendere DDT, danni, scadenze e ufficio. Il buono è il cavallo di Troia gratuito o quasi |
| 3 | **Promessa di valore sbagliata.** "Recuperi soldi sui pallet" non vale per chi emette i buoni | Messaggi diversi per lato: conformità e zero ricopiature per chi riceve, recupero crediti di pallet per chi è in credito |
| 4 | **Qualità tecnica e valore di prova.** Senza rete, dati persi, registro contestabile | Architettura fatta o rivista da uno sviluppatore esperto. Prima versione minima ma solida. Prove con 3 magazzini veri prima della vendita |
| 5 | **Troppo prodotto per la prima versione.** Quattro funzioni, due lati, ruoli, più aziende | Una sola funzione portante per i primi 10 clienti, scelta dalla validazione |

---

## 9. Cosa cambierei

1. **Scegliere un lato e una funzione portante.** Due strade, da decidere con le interviste:
   - **A. "Buono digitale conforme + saldi"** per piccoli magazzini e piccoli autotrasportatori, venduta sulla scadenza di legge, con promemoria di recupero automatici per chi è in credito.
   - **B. "Scarico in 60 secondi"**: DDT con "dichiarato e rilevato" più riserva guidata, venduta sui danni recuperati e sulle ore d'ufficio. Il buono in questa strada è una funzione in più.
2. **Correggere la firma:** il buono lo firma chi è obbligato a restituire. L'autista conferma la consegna e i vuoti resi.
3. **Studiare l'app EPAL in Italia** prima di tutto: cosa fa, se produce un buono conforme alla legge italiana, se è usata dai tuoi clienti potenziali.
4. **Prezzo per azienda**, piano annuale, eventualmente gratuito sul solo buono.
5. **Canali:** associazioni di categoria (Confartigianato Trasporti, Confcommercio, Assolombarda), consulenti dei trasporti, commercialisti dei piccoli autotrasportatori, fiere della logistica. La scadenza è un ottimo motivo per un incontro o un webinar con un'associazione.
6. **Niente collegamenti a gestionali nella prima versione** (come già previsto), ma esportazione semplice per l'ufficio.

---

## 10. Piano di validazione di 3 settimane, senza codice

### Settimana 1: 20 interviste

- **12 magazzini che ricevono** (grossisti, distributori, piccoli produttori) e **8 piccoli autotrasportatori o aziende che spediscono su pallet**.
- Domande sul passato:
  - "Quanti buoni pallet avete emesso o ricevuto il mese scorso?"
  - "Quanti pallet avete perso l'anno scorso, e quanto valevano?"
  - "Quante consegne danneggiate al mese? Quante contestate? Quanto avete recuperato?"
  - "Chi vi dice come fare il buono: voi, il fornitore, il vettore, la GDO?"
  - "Conoscete la scadenza del buono solo digitale? Usate già un'app (EPAL, Friipak, SavePal)?"
  - "Quanto tempo passa l'ufficio a ricopiare DDT?"

**Soglie per continuare:**
- almeno **10 su 20** hanno un dolore in euro misurabile (pallet persi o danni non recuperati);
- **e** almeno **8 su 20** scelgono da soli lo strumento per il buono, cioè nessuno glielo impone;
- **e** meno della metà usa già un'app gratuita che li soddisfa.

**Scegli il lato** (strada A o B) in base a dove il dolore in euro è più alto.

### Settimana 2: prova fatta a mano

- Con **3–5 aziende**, sostituisci l'app con strumenti semplici:
  - un modulo su telefono (Google Forms o simili) con foto del DDT;
  - un modello di buono in PDF, conforme ai dati minimi di legge;
  - un foglio di calcolo per saldi e scadenze;
  - i messaggi di recupero mandati da te.
- Cronometra il tempo per camion e segna gli errori.

**Soglie:**
- almeno **3 aziende** usano il sistema per **almeno 10 scarichi** nella settimana;
- tempo medio **sotto 2 minuti** a camion;
- almeno **1 caso concreto** di soldi recuperati o salvati: un buono che non sarebbe stato emesso correttamente, una riserva fatta, un recupero inviato in tempo.

### Settimana 3: soldi e parere legale

- Proponi un **pre-acquisto annuale** a prezzo fondatori (per esempio 290 €/anno per azienda) a tutti gli intervistati interessati.
- In parallelo, **una consulenza legale breve** solo su chi firma il buono e con quale firma.

**Soglie finali:**
- **almeno 5 aziende pagano** e il parere legale non cambia il disegno in modo radicale: **VAI**, prima versione minima sul lato scelto;
- **2–4 pagano**, oppure il parere legale cambia il disegno: **modifica e ripeti** la settimana 3 una volta;
- **0–1 paga**, oppure emerge che lo strumento è quasi sempre imposto da altri: **LASCIA PERDERE**, o valuta di diventare un servizio collegato alle piattaforme esistenti.

---

## Sintesi comune

**Verdetto finale: VAI CON MODIFICHE, 5/10.** Più promettente di Cantiere in Tasca per via della scadenza di legge, ma da restringere e da correggere su firma e valore di prova prima di costruire.

**3 punti di forza**
1. **Una scadenza di legge vera:** dopo 24 mesi dall'entrata in vigore resta valido solo il buono digitale, intorno a dicembre 2027 secondo il mio calcolo. Questo crea una finestra di vendita.
2. **Un problema economico documentato:** 120–180 milioni l'anno di costi dell'interscambio, termini di 6 mesi e 8 giorni che fanno perdere diritti.
3. **Idee di prodotto forti:** "dichiarato e rilevato", nessun buono incompleto, autista che non installa niente, uso in banchina con i guanti.

**3 punti deboli**
1. **Concorrenza gratuita e piattaforme imposte:** EPAL Pallet App, SavePal, Friipak con la GDO.
2. **Promessa di valore confusa:** chi riceve la merce emette buoni e non recupera soldi sui pallet. Il guadagno è da altri lati.
3. **Parte tecnica e legale difficile:** registro non modificabile, data certa, firma valida dell'obbligato, funzionamento senza rete. Rischiosa per un fondatore non programmatore.

**Le 3 domande a cui rispondere per cambiare il giudizio**
1. **Chi decide oggi lo strumento per il buono** nei rapporti dei tuoi clienti potenziali? Se lo scelgono loro, il voto sale. Se lo impongono GDO e vettori, scende.
2. **Quanti euro all'anno perde** un piccolo magazzino o un piccolo autotrasportatore tra pallet non recuperati e danni non contestati? Sopra qualche migliaio di euro il prezzo si giustifica da solo.
3. **Con che firma e con che prova** il buono digitale è valido per legge, e lo si può fare in 60 secondi in banchina? Se sì, hai un vantaggio. Se serve una firma qualificata, il disegno cambia.

---

## Fonti

**Normativa**
- [L. 182/2025, art. 2: interscambio pallet (Unionalimentari)](https://www.unionalimentari.com/wp-content/uploads/2025/12/LEGGE-182.2025-art-2-interscambio-pallet.pdf)
- [Gazzetta Ufficiale n. 281 del 3 dicembre 2025](https://www.gazzettaufficiale.it/eli/gu/2025/12/03/281/sg/pdf)
- [L. 182/2025, testo (Confartigianato Trasporti)](https://confartigianatotrasporti.it/wp-content/uploads/2026/01/Legge_182_2025_Pallet.pdf)
- [L. 182/2025, versione aggiornata al 27/12/2025](https://eso.it/wp-content/uploads/2026/08/Legge-2-dicembre-2025-n.-182.pdf)
- [Certifico: testo aggiornato degli artt. 17-bis e 17-ter](https://certifico.com/id/25846)
- [Certifico: linee guida sui pallet interscambiabili](https://certifico.com/trasporto/trasporto-strada/linee-guida-pallet-interscambiabili)
- [Assolombarda: disciplina dei pallet interscambiabili](https://www.assolombarda.it/servizi/mobilita-e-trasporti/logistica-merci-disciplina-pallet-interscambiabili)
- [Informa Impresa: autotrasporto merci e interscambio pallet](https://www.informaimpresa.it/autotrasporto-merci-interscambio-pallet/)
- [Brocardi: art. 1698 del codice civile](https://brocardi.it/codice-civile/libro-quarto/titolo-iii/capo-viii/sezione-iii/art1698.html)
- [TrueScreen: danni alla merce nel trasporto](https://truescreen.io/it/articoli/danni-merce-trasporto-documentare-stato-carico/)
- [Commissione europea: regolamento eFTI](https://transport.ec.europa.eu/transport-themes/logistics-and-multimodal-transport/efti-regulation_en)
- [Trans.info: cosa devono sapere le aziende sull'eFTI](https://trans.info/it/comprendere-l-efti-cosa-devono-sapere-le-aziende-oggi-451476)
- [ANIA: la transizione digitale nel trasporto merci](https://www.matinsurance.ania.it/upload/news/48/file-36/2026.05.26_la-transizione-digitale-nel-trasporto-merci_davide-magnolia.pdf)

**Costi dell'interscambio**
- [GS1 Italia / ECR: comunicato sull'interscambio pallet, 2015](https://gs1it.org/files/sharing/1463592457/296/08-2015-cs-interscambio-pallet.pdf)
- [LIUC: webinar Conlegno 2021](https://www.liuc.it/wp-content/uploads/Webinar-Conlegno-2021-Dallari.pdf)
- [GS1 Italia: processi e costi dell'interscambio nella filiera del largo consumo](https://gs1it.org/content/public/b7/ea/b7ea7dec-46da-4815-838c-1ef85f1ea85e/1_marchet-dallari_processi_costi_interfaccia_filiera_largo_consumo.pdf)

**Concorrenti**
- [EPAL: The Pallet App](https://www.epal-pallets.org/eu-uk/jevropiddon-epal-qr-1/epal-the-pallet-app)
- [VerkehrsRundschau: presentazione della EPAL Pallet App](https://www.verkehrsrundschau.de/nachrichten/lager-umschlag/palettenmanagement-epal-pallet-app-vorgestellt-3658040)
- [Eurotransport: EPAL digitalizza lo scambio dei pallet](https://www.eurotransport.de/logistik/it-und-telematik/epal-digitalisiert-den-paletten-tausch-ladungstraeger-und-ware-immer-im-blick/)
- [Mentelocale: Friipak](https://www.mentelocale.it/magazine/109151-friipak-la-piattaforma-digitale-per-la-gestione-dei-voucher-logistici.htm)
- [SavePal, App Store](https://apps.apple.com/it/app/savepal/id1566323605)
- [TrueScreen: documento di trasporto certificato](https://truescreen.io/it/casi-di-utilizzo/documento-trasporto-certificato/)
- [COSYS Lademittelverwaltung, App Store](https://apps.apple.com/us/app/id1536933998)
- [Lebensmittel Zeitung: Lidl e Paki digitalizzano il buono pallet](https://www.lebensmittelzeitung.net/tech-logistik/nachrichten/Ladungstraeger-Lidl-und-Paki-digitalisieren-Palettenschein-140307)
- [Logistik Heute: il buono pallet digitale di Silicon Economy](https://logistik-heute.de/news/silicon-economy-start-entwickelt-digitalen-palettenschein-32444.html)
- [Parseur: elaborazione documentale per la logistica](https://parseur.com/it/blog/migliori-soluzioni-elaborazione-documentale-logistica)
