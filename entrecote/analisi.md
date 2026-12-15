# Ristorante entrecôte a Bergamo: analisi

*15 dicembre 2026. Nome provvisorio, da scegliere.*

**Come leggere i numeri**
- **[fonte]**: prezzo trovato online, link in fondo.
- **[stima]**: mio ragionamento, da sostituire con prezzi veri.
- **I listini Metro non sono pubblici online**: si vedono solo con la tessera cliente. Tutti i costi della spesa sono quindi stime basate su prezzi all'ingrosso e di mercato trovati online. La sezione 3 è la lista da compilare al Metro: con i prezzi veri ricalcolo tutto in pochi minuti.
- I conti sono fatti con lo strumento del CFO del pacchetto founder. I file di dettaglio sono `cfo.md` (scenario base) e `cfo-prudente.md` (carne più cara).
- Non è consulenza fiscale: IVA, contratti di lavoro e pratiche vanno verificati con il commercialista.

---

## In breve

- **Prezzo consigliato del menù: 28 €**, con un intervallo ragionevole tra 26 e 30 €. Include pane e insalatina d'ingresso, entrecôte con salsa servita in due giri e patate al forno. Dolci a parte, intorno ai 6 €.
- **Scontrino medio stimato: circa 40 € a persona**, IVA inclusa, contando dolce e bevande.
- **Ogni coperto lascia circa 24,50 €** per pagare affitto, personale e tutto il resto.
- **Pareggio: circa 36 coperti al giorno** su 26 giorni al mese. Sotto questa soglia si perde.
- **Con 55 coperti al giorno** il margine prima delle tasse sul reddito è circa il **24%**, e il primo anno chiude con circa **85.000 €** di utile operativo. L'investimento iniziale però **non si ripaga entro il primo anno**.
- **Investimento iniziale stimato: circa 130.000–140.000 €.** Varia molto in base al locale: rilevare un ristorante già attrezzato può dimezzare i lavori.
- **Il punto critico è il volume, non il costo della carne.** Con il 30% di clienti in meno, il primo anno va in perdita. Con la carne più cara (28 €/kg invece di 22) l'utile scende ma resta positivo.

---

## 1. Il locale

**Lo stile che descrivi:** legno scuro, fiori alle finestre, tovaglie a quadretti, luci soffuse e candele. È coerente con l'idea "carne e patate": una trattoria calda dove si sta bene, non un locale di design.

**Ispirarsi va bene, copiare no:** l'atmosfera di un locale come quello che citi di Milano si può riprendere, ma nome, logo, insegna e grafiche devono essere tuoi.

**Dimensioni ipotizzate nei conti [stima]:**
- circa 120–150 mq, 60 coperti;
- cena tutte le sere tranne il giorno di chiusura, pranzo nel weekend;
- capienza pratica di circa 110 coperti al giorno: un turno e mezzo a cena più qualche pranzo.

**Zona:** l'idea che il pubblico delle trattorie tipiche bergamasche (dal ragazzo all'industriale) apprezzi "carne e patate" è sensata. Va però verificata guardando chi c'è già. Prima di firmare un affitto, posso mappare con `/founder-competitors` trattorie, steakhouse e braserie di Bergamo, con prezzi e recensioni.

---

## 2. Il menù e il foglio d'ordine

**Il menù (poca scelta, per scelta):**

| Voce | Cosa c'è | Prezzo [stima] |
| --- | --- | --- |
| **Menù completo** | Pane e insalatina d'ingresso, entrecôte con la salsa al burro della casa servita in due giri, patate al forno | **28 €** |
| Variante: senza salsa | Stessa carne, con burro alle erbe o solo sale e olio | 28 € |
| Variante: insalata al posto delle patate | | 28 € |
| Dolci della casa | 2–3 dolci fissi, uno che cambia ogni mese | 6 € |
| Coperto | Meglio **non** metterlo: è più chiaro un prezzo tutto compreso | 0 € |

**Il servizio in due giri:** metà della carne arriva subito, l'altra metà calda dopo qualche minuto. È tipico di questo formato: la carne arriva sempre calda e dà la sensazione di abbondanza senza aumentare la porzione.

**Il foglio d'ordine compilato dai clienti** (un foglio per tavolo, da stampare su carta spessa, con una matita):

```
TAVOLO N. ____            PERSONE ____

MENÙ COMPLETO (carne, salsa, patate)       n. ____
  senza salsa                              n. ____
  insalata al posto delle patate           n. ____

COTTURA         al sangue ____   media ____   ben cotta ____

DOLCI           tiramisù ____   torta della casa ____   dolce del mese ____

DA BERE         acqua naturale ____   frizzante ____
                vino della casa ¼ ____  ½ ____  1 L ____
                bottiglia n° (dalla carta) ________
                caffè ____

Allergie o intolleranze: ______________________________
```

**Perché funziona:**
- il cameriere non prende ordini, porta i fogli in cucina: serve meno personale in sala;
- i tavoli girano più in fretta;
- meno errori, e il foglio ti dice ogni sera quante varianti escono.

**Attenzione:** il riquadro sulle **allergie** è obbligatorio di fatto (per legge devi informare sugli allergeni). La salsa al burro contiene latte e spesso senape. Il cameriere deve comunque passare a chiedere conferma.

---

## 3. Costo dei piatti e lista della spesa da verificare al Metro

**Costo per coperto [stima]:**

| Voce | Quantità | Prezzo usato | Costo |
| --- | --- | --- | --- |
| Entrecôte (controfiletto) | 250 g a crudo, +10% scarto di pulizia | 22 €/kg IVA esclusa **[stima]** | **6,11 €** |
| Salsa al burro | ~30 g di burro + erbe, senape, ecc. | burro ~8–10 €/kg **[stima]** | 0,60 € |
| Patate al forno | 300 g + olio, rosmarino, sale | patate ~1–1,30 €/kg **[stima]** | 0,60 € |
| Pane e insalatina | | **[stima]** | 0,50 € |
| Spreco e scarti cucina | | **[stima]** | 0,40 € |
| **Totale menù** | | | **~8,20 €** |
| Dolce fatto in casa | 1 porzione | **[stima]** | 1,20 € |

Il menù a 28 € (25,45 € senza IVA al 10%) ha un **costo del cibo di circa il 32%**. È nella norma per un ristorante, ma tutto dipende dal prezzo della carne.

**Il prezzo della carne è la voce che conta:**

| Prezzo entrecôte | Costo carne a porzione | Costo totale del menù | % sul prezzo netto (25,45 €) |
| --- | --- | --- | --- |
| 18 €/kg | 5,00 € | 7,10 € | 28% |
| **22 €/kg (base)** | **6,11 €** | **8,20 €** | **32%** |
| 28 €/kg | 7,78 € | 9,90 € | 39% |
| 35 €/kg | 9,72 € | 11,80 € | 46% (troppo alto) |

Online ho trovato entrecôte intera da grossisti a circa 18,50 €/kg, controfiletto al dettaglio intorno a 27 €/kg, e carni di razza o frollate tra 55 e 60 €/kg **[fonte]**. Per questo formato servono qualità costante e prezzo sotto i 25–28 €/kg: tipicamente controfiletto sottovuoto intero, da tagliare in casa.

**Lista da compilare al Metro** (prezzi IVA esclusa, prendi foto delle etichette):

| Prodotto | Cosa annotare |
| --- | --- |
| Controfiletto / entrecôte sottovuoto intero | €/kg per ogni origine disponibile (Italia, Irlanda, Polonia, Uruguay, Argentina...), peso del pezzo, razza |
| Burro (blocco da 1 kg o più) | €/kg |
| Patate (sacco 10–25 kg) | €/kg, varietà adatta al forno |
| Insalata, erbe aromatiche, senape, scalogno, aglio | €/kg o €/confezione |
| Olio extravergine e olio di semi (latta) | €/litro |
| Pane (o farina, se lo fai in casa) | €/kg |
| Ingredienti per i dolci | €/kg |
| Acqua (bottiglie in vetro), caffè | €/bottiglia, €/kg |
| Vini e vino sfuso, se Metro li ha | €/bottiglia |

**Consiglio:** confronta il Metro con un fornitore di carni per la ristorazione della zona. Spesso un fornitore dedicato dà un prezzo simile con qualità più costante, consegna e la possibilità di bloccare il prezzo per qualche mese. Per un locale con un solo piatto, la regolarità della carne vale più di qualche euro al kg.

---

## 4. La carta dei vini

Ho scelto cantine lombarde e italiane con nomi semplici, da 20 a 50 € in carta, più una fascia alta fino a 60–70 €. I prezzi di acquisto sono ricavati dai prezzi online al pubblico, togliendo l'IVA. Comprando dal distributore o direttamente dalla cantina di solito si paga meno, quindi i margini reali dovrebbero essere migliori. Il ricarico è "a scalare": più alto sui vini economici, più basso su quelli cari. È la pratica comune nei ristoranti, dove il ricarico va tipicamente da 2 a 3 volte il costo **[fonte]**.

| # | Vino | Zona | Prezzo online al pubblico | Costo stimato IVA esclusa | **Prezzo in carta [stima]** |
| --- | --- | --- | --- | --- | --- |
| 1 | **Vino rosso della casa** (Bonarda o Valcalepio, sfuso o bag-in-box da una cantina sociale) | Lombardia | da chiedere alla cantina | ~3,50 €/litro **[stima]** | ¼ 5 € · ½ 9 € · 1 L 16 € |
| 2 | Bonarda dell'Oltrepò Pavese DOC (es. Monterucco) | Oltrepò Pavese | 7,91 € | ~6,50 € | **20 €** |
| 3 | Oltrepò Pavese Bonarda "Sabion" (Bertè Cordini) | Oltrepò Pavese | 11,90 € | ~9,75 € | **25 €** |
| 4 | Rosso di Valtellina DOC (Nino Negri) | Valtellina | 10,70–15,06 € | ~10 € | **26 €** |
| 5 | Valcalepio Rosso DOC (Castello di Grumello) | Bergamo | 13,10 € | ~10,70 € | **28 €** |
| 6 | Rosso di Valtellina "Nettare" (Tenuta Scerscé) | Valtellina | 16,20 € | ~13,30 € | **33 €** |
| 7 | Valcalepio Rosso "Rosso di Luna" (Monzio Compagnoni) | Bergamo | 19,30 € | ~15,80 € | **38 €** |
| 8 | Franciacorta Brut (una cantina della zona, da scegliere) | Franciacorta | prezzo medio ~24,45 € (dato del Consorzio) | ~20 € | **45 €** |
| 9 | Rosso di Valtellina DOC (Ar.Pe.Pe.) | Valtellina | 25,90 € | ~21,20 € | **49 €** |
| 10 | Valtellina Superiore DOCG, Grumello o Inferno (es. Rainoldi) | Valtellina | non trovato | da quotare: per stare a 60–70 € in carta, acquisto massimo ~27–30 € | **60–70 €** |
| 11 | Un bianco (Lugana o Valcalepio Bianco) | Lombardia | non trovato | da quotare | **22–28 €** |

**Note:**
- **Il Moscato di Scanzo** è il vino simbolo di Bergamo e starebbe benissimo coi dolci. È però molto caro, intorno ai 74 € per una bottiglia da 50 cl al pubblico **[fonte]**. Al calice rende poco: tienilo solo come chicca.
- **Il vino della casa** sarà probabilmente il più venduto: è lì che si fa il margine. Assaggia quelli di due o tre cantine sociali della zona prima di scegliere.
- 10–12 etichette bastano. Una carta corta, con una riga di descrizione semplice per vino ("rosso morbido, va con tutto"), è più adatta a un locale con un solo piatto.
- Nei conti ho stimato **9 € a persona di bevande** (vino, acqua, caffè), con un costo del 30% **[stima]**.

---

## 5. I conti

**Ipotesi principali [stima]:**
- Scontrino medio **40 € a persona IVA inclusa**: menù 28 €, mezzo dolce in media (3 €), bevande 9 €. Senza IVA: 36,36 €.
- Costi variabili per coperto: circa 11,90 € (cibo, dolce, bevande, commissioni della carta).
- **Costi fissi: circa 22.400 € al mese:**
  - personale 13.000 € (cuoco, aiuto cuoco, lavapiatti, 2 camerieri, a circa 2.600 € al mese di costo aziendale ciascuno; il minimo contrattuale per cameriere e cuoco nel 2026 è circa 1.695 € lordi al mese **[fonte]**);
  - affitto 3.000 €;
  - utenze 1.800 €;
  - compenso del titolare 2.500 €;
  - commercialista, assicurazione, tasse varie, software, marketing, manutenzioni e lavanderia: 2.100 €.
- 26 giorni di apertura al mese. A regime 55 coperti al giorno, con una partenza graduale da 25.

**Risultato (scenario base):**

| | |
| --- | --- |
| Margine per coperto | **24,50 €** (67% dello scontrino netto) |
| Pareggio | **36 coperti al giorno** |
| Margine a regime (55 coperti) | **24%** |
| Fatturato anno 1 | circa 525.000 € |
| Utile operativo anno 1 | circa **85.000 €** |
| Primi due mesi | in perdita (circa -6.500 € e -2.000 €) |
| Investimento recuperato | **non entro il primo anno** (a fine anno mancano circa 43.000 €) |
| Liquidità necessaria prima che il locale si sostenga | circa **137.000 €** |

**Cosa succede se cambia qualcosa:**

| Scenario | Pareggio (coperti/giorno) | Margine a regime | Utile anno 1 |
| --- | --- | --- | --- |
| **Base: menù 28 €, carne 22 €/kg** | 36 | 24% | ~85.000 € |
| Carne a 28 €/kg | 38 | 20% | ~61.000 € |
| Menù 30 € (scontrino 42 €) | 33 | 28% | ~112.000 € |
| Menù 25 € (scontrino 37 €) | 40 | 18% | ~46.000 € |
| Menù 23 € (scontrino 35 €) | 44 | 13% | ~20.000 € |
| **30% di clienti in meno** (circa 38 al giorno) | 36 | 6% | **circa -21.000 €** |

**Cosa dicono questi numeri:**
- **Il prezzo giusto è tra 28 e 30 €.** Sotto i 25 € il locale regge solo se è sempre pieno.
- **La cosa che può far chiudere il locale è avere pochi clienti**, non il costo della carne. Sotto i 36 coperti al giorno si perde ogni mese. Per questo la posizione e il passaparola dei primi mesi sono decisivi.
- Questi conti **non includono** le imposte sul reddito, gli interessi di un eventuale finanziamento e il rinnovo delle attrezzature. L'utile reale in tasca sarà più basso.

---

## 6. Investimento iniziale [stima]

| Voce | Costo |
| --- | --- |
| Lavori e arredo (legno scuro, tavoli, sedie, luci, fioriere) | 60.000 € |
| Cucina e attrezzature (forni, piastra, frigoriferi, lavastoviglie) | 35.000 € |
| Cauzione dell'affitto (3 mesi) | 7.500 € |
| Prima scorta di cibo e vini | 8.000 € |
| Stoviglie, tovaglie, cassa, piccola attrezzatura | 6.000 € |
| Pratiche (SCIA, HACCP, progettista, allacci) | 5.000 € |
| Nome, logo, insegna, sito | 4.000 € |
| Marketing di apertura | 3.000 € |
| **Totale** | **~128.500 €** |

Più circa 8.500 € per coprire le perdite dei primi due mesi: **circa 137.000 € in tutto**.

**Il modo più semplice per abbassarlo:** rilevare un ristorante che chiude, già a norma, con cucina e canna fumaria. I lavori si riducono all'arredo e allo stile, e i 95.000 € di lavori e attrezzature potrebbero scendere molto. In compenso si paga l'avviamento. Da valutare caso per caso con il commercialista.

---

## 7. Rischi principali

1. **Pochi clienti nei primi mesi.** È il rischio numero uno. Rimedio: serate di prova prima di aprire, prenotazioni, passaparola, e una posizione con passaggio vero.
2. **Il cliente non torna.** Con un solo piatto, la prima visita è facile, la quinta no. Rimedio: salsa davvero memorabile, dolce del mese, carne sempre uguale, servizio caldo e veloce.
3. **Il prezzo della carne sale.** Rimedio: due fornitori, prezzo bloccato per qualche mese, e la scelta del prezzo del menù già pensata con un margine di sicurezza.
4. **Il gruppo con un vegetariano va altrove.** Rimedio: un piatto alternativo fisso (per esempio un piatto vegetariano con le stesse patate), senza rovinare il concetto.
5. **Personale.** Trovare un cuoco affidabile a Bergamo non è facile. Il vantaggio del piatto unico è che la cucina si può standardizzare: ricetta scritta, grammature fisse, cottura controllata.

---

## 8. Prossimi passi

1. **Vai al Metro con la lista della sezione 3**, e chiedi un listino a un fornitore di carni per ristoranti. Mandami i prezzi e aggiorno i conti.
2. **Prova la ricetta** della salsa e delle patate al forno, con le grammature della tabella, e cronometra quanto ci metti per 20 porzioni.
3. **Assaggia 3–4 vini della casa** da cantine sociali della zona e chiedi i prezzi a un distributore per le etichette della carta.
4. **Mappa la concorrenza** (`/founder-competitors`): trattorie, steakhouse, braserie, prezzi e recensioni.
5. **Organizza 2–3 serate di prova** in un locale esistente o come cena privata, a prezzo pieno, con il foglio d'ordine. Se le persone prenotano di nuovo, l'idea funziona.
6. **Solo dopo, cerca il locale**, partendo da ristoranti già attrezzati da rilevare.

---

## Fonti

**Carne e ingredienti**
- [Monticelli: entrecôte da 18,50 €/kg](https://www.monticellisrl.com/product/entrecote/)
- [Macelleria Bacci: entrecôte o controfiletto di vitellone nazionale](https://www.macelleriabacci.com/shop/carne-manzo/entrecote-controfiletto-vitellone-nazionale)
- [Cultura Carnica: entrecôte intero, 59,90 €/kg](https://www.culturacarnica.it/en/products/entrecote)
- [Timanzo: controfiletto Aubrac, 55 €/kg](https://www.timanzo.it/prodotto/controfiletto-aubrac/)
- [E-circles: controfiletto da 400 g](https://e-circles.org/products/tcontrofiletto-gr-400)
- [Unioncamere: indice dei prezzi all'ingrosso, maggio 2026 (calo del burro)](https://www.unioncamere.gov.it/sites/default/files/articoli/2026-07/nota%20indice%20ingrosso%20mag26.pdf)

**Vini**
- [Monterucco: Bonarda dell'Oltrepò Pavese DOC](https://uritalianwines.com/bonarda-delloltrepo-pavese-doc-P259.htm)
- [Tannico: Bertè Cordini, Bonarda "Sabion"](https://www.tannico.it/en/oltrepo-pavese-doc-bonarda-sabion-2020-berte-cordini.html)
- [Bottle of Italy: Nino Negri, Rosso di Valtellina](https://bottleofitaly.com/en/products/rosso-di-valtellina-doc-nino-negri)
- [Tannico: Castello di Grumello, Valcalepio Rosso](https://www.tannico.it/en/valcalepio-rosso-doc-2018-castello-di-grumello.html)
- [Vino.com: Tenuta Scerscé, Rosso di Valtellina "Nettare"](https://www.vino.com/dettaglio/rosso-di-valtellina-doc-nettare-tenuta-scersce-2023.html)
- [Spaghetti & Mandolino: Monzio Compagnoni, "Rosso di Luna"](https://www.spaghettiemandolino.it/p1669-rosso-di-luna-valcalepio-doc-750ml)
- [Vino.com: Ar.Pe.Pe., Rosso di Valtellina](https://www.vino.com/dettaglio/rosso-di-valtellina-doc-arpepe-2024.html)
- [Gambero Rosso: i migliori Franciacorta sotto i 20 euro](https://www.gamberorosso.it/notizie/vino/degustazioni/migliori-franciacorta-sotto-20-euro-2026/)
- [Gambero Rosso: Franciacorta, bilancio e prezzo medio](https://www.gamberorosso.it/vino/tre-bicchieri/franciacorta-docg-bilancio-2024/)
- [Callmewine: Moscato di Scanzo Biava](https://us.callmewine.com/moscato-scanzo-biava-2018-P54290.htm)
- [FIPE: scelta dei prezzi nella carta dei vini](https://fipe.it/wp-content/uploads/2025/02/SCELTA-DEI-PREZZI-INIZIALI-NELLA-WINE-LIST-PIU-CHE-UN-CALCOLO-UNA-TRATTATIVA.pdf)
- [Il Fatto Alimentare: quanto costa il vino al ristorante](https://ilfattoalimentare.it/quanto-costa-vino-ristorante-ricarichi.html)

**Affitti e personale**
- [Immobiliare.it: annuncio a Bergamo](https://www.immobiliare.it/annunci/100402792/)
- [Trovacasa: annunci di locali commerciali a Bergamo](https://www.trovacasa.it/annunci/bg-tc-49132-69553105)
- [Wikicasa: locali commerciali in affitto a Bergamo](https://www.wikicasa.it/en/rent-commercial-properties/bergamo/)
- [Leggeinchiaro: CCNL Pubblici Esercizi, tabelle retributive 2026](https://leggeinchiaro.it/ccnl-pubblici-esercizi-tabelle-retributive-2026/)
- [Skello: guida al CCNL Pubblici Esercizi 2026](https://www.skello.io/it/blog/ccnl-pubblici-esercizi-2026-guida-completa-al-contratto-della-ristorazione)
- [Fiscoinvestimenti: CCNL Turismo 2026, stipendi e livelli](https://fiscoinvestimenti.it/ccnl-turismo-2026-stipendi-livelli/)
