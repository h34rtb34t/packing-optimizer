# Packing Optimizer — Manuale utente

Versione 2.4.1

Il programma aiuta a disporre i pezzi dentro le casse di legno. Lavora su questo computer: i dati non vengono inviati a nessuno. Internet serve solo per cercare gli aggiornamenti.
Misure sempre in **millimetri**, pesi in **chilogrammi**. L'elenco in alto cambia la lingua: italiano, inglese, francese, spagnolo o arabo. L'arabo si legge da destra; i disegni restano come sono. I nomi scritti da te non vengono tradotti.

## Modo semplice (magazzino)

Il programma si apre in modo semplice. Quattro passi:

1. **Colli**: con + e − si sceglie quanti pezzi spedire.
2. **Cassa**: **Best Fit** (la sceglie il programma), **Dalla libreria** o **Su misura**.
3. **Controlla**: si trascinano i pezzi nella vista dall'alto, di lato o in 3D. Sotto: Gira, Corica, Capovolgi, Blocca, Togli. **Sistema tu** rimette tutto in ordine.
4. **Stampa**: piano di carico in PDF.

**Blocca** tiene fermo il pezzo selezionato: non si trascina e **Sistema tu** non lo sposta. Sul pezzo compare un piccolo lucchetto, e il pulsante resta acceso con la scritta **Sblocca** finché non lo premi di nuovo.

La spedizione si salva da sola passando al passo 3. **AVANZATE** apre il programma completo, **SEMPLICE** torna indietro.

## La mia azienda

Si apre da sola al primo avvio; poi dal pulsante **La mia azienda** nella pagina iniziale. Scrivi nome, contatti, testo in alto, testo in fondo, valuta e colore, e scegli il logo. A destra vedi come verrà la pagina stampata.

Questi dati compaiono sullo schermo, nei PDF e negli Excel. Tutto è facoltativo: senza dati le pagine restano neutre. **Salva file azienda…** e **Apri file azienda…** portano gli stessi dati su un altro PC.

Il riquadro **Packing list** contiene ciò che serve solo ai packing list: un'immagine di intestazione e una di piè di pagina larghe quanto la pagina (PNG o JPG), il luogo scritto davanti alla data e il mittente. Senza le immagini il packing list stampa nome, contatti e il testo in fondo.

## Aggiungi dal fornitore

Porta in libreria molti oggetti insieme, dai file ufficiali scaricati dal sito del fornitore. Si apre dalla pagina iniziale o dalla Libreria Oggetti.

1. Scrivi il **nome del fornitore**. Puoi aggiungere un testo davanti ai codici e una categoria.
2. Scegli il file:
   - **Excel o CSV**: controlla sopra ogni colonna che cosa contiene, poi unità e segno dei decimali. La volta dopo è già pronto.
   - **Catalogo PDF**: cerca la pagina, trascina il mouse attorno alla tabella con le sue intestazioni, premi **Leggi tabella**. Se la tabella continua nello stesso punto scrivi le pagine, per esempio 12-15. Le pagine scannerizzate non si leggono.
   - **Cartella di file STEP**: misure e forma arrivano dai modelli, il peso lo scrivi tu.
3. **Controlla le righe**. Nuove e cambiate sono già spuntate. **Da controllare** vuol dire che una cifra sembra sbagliata: guardala prima di spuntarla. **Da completare** vuol dire che manca qualcosa: scrivilo nella riga.
4. **Salva le righe spuntate**. Prima viene fatto un backup.

Un oggetto già in libreria mantiene le sue regole (appoggio, rotazione); cambiano nome, misure, peso e note.

**Pacchetti di libreria**: una categoria in un solo file `.popack`, da aprire su un altro PC.

## Prezzi delle casse

**Prezzi casse** (pagina iniziale o passo Cassa): scrivi il prezzo di ogni cassa o pallet, senza IVA, nella valuta della pagina **La mia azienda**, e premi Invio. È già salvato, con la data. **Storico** mostra i prezzi precedenti. Un campo vuoto vuol dire "senza prezzo".

Se cambia il mercato scrivi la **Variazione %** (5 aumenta, -3 ribassa), premi **Calcola su tutte** o **Calcola sulle spuntate**, controlla i prezzi nuovi e poi **Salva nuovi prezzi**.

**Best Fit** prende la cassa più economica fra quelle che contengono tutto, ma solo se hanno tutte il prezzo. Se ne manca qualcuno prende la più piccola e dice quali prezzi mancano. Le casse si confrontano con le casse e i pallet con i pallet.

I prezzi restano nel programma: non compaiono nei PDF e nei file Excel.

## Spedizioni con camion ed Excel

**Partire dalla lista di carico**

1. **Carica da Excel**. La prima volta scegli il file; poi il programma lo ricorda. Il file viene solo letto, anche se è aperto in Excel.
2. Scegli il foglio (il primo è il più recente). Vedi i camion per colore, i colli, il pianale necessario e cosa manca.
3. **Carica questo foglio**.

**Partire da zero**: **Nuova spedizione camion**, poi **+ Camion** e **+ Collo**.

Una spedizione camion nuova si salva dopo la prima modifica: se la apri per sbaglio e la lasci com'è, non resta nell'elenco. In **Spedizioni recenti**, **Elimina** cancella una spedizione per sempre, dopo una domanda.

**1 Colli e camion**: controlla la misura di ogni camion. L'elenco ha furgoni, camion piccoli, camion grandi e container, ognuno sotto il suo titolo. Le cifre sono usuali o pubblicate: **vanno confermate con il trasportatore o sul mezzo**. Se il pianale non basta la riga diventa rossa.

- **Passaruota**: la larghezza del pianale tra i passaruota, in mm. Vuoto se non ci sono. Il programma dice quali colli sono troppo larghi per passarci e quali stanno contro una parete, dove i passaruota possono dare fastidio.
- **Portata kg**: quanto può portare il mezzo. Due misure, Daily 17,5 e 19,6 m³, non ce l'hanno: scrivila dal libretto. Fino ad allora il programma dice che manca e non controlla il peso.
- Le misure segnate **(tipica)** o **(tipico)** sono allestimenti comuni dei camion piccoli. La porta non è nota: il programma usa la misura interna e scrive **Porta non verificata** finché non scrivi la porta.

Per un camion diverso scegli **Personalizzata…** in fondo all'elenco delle misure, scrivi i numeri, dai un nome e premi **Salva misura**: resta nell'elenco per le prossime spedizioni. **Togli misura dall'elenco** la elimina; i camion che la usano tengono i loro numeri.

**2 Controlla**: una scheda per camion, cabina a sinistra e porte a destra. La sagoma del camion (o del container sul suo telaio) attorno al carico serve solo a orientarsi: è generica e non entra nei controlli. Trascina i colli, oppure **Sistema tu**. Con un collo selezionato:

- **Blocca**: tiene fermo il collo. Compare un piccolo lucchetto, e il pulsante resta acceso con la scritta **Sblocca**.
- **Regge altri colli**: solo così il programma può metterne altri sopra. All'inizio nessun collo ne regge altri.
- **Camion**: sposta il collo su un altro camion.
- **Togli**: lo lascia a terra.

Gli avvisi arancioni riguardano porte, passaruota, equilibrio, portata mancante e pesi mancanti. Se mancano pesi, peso totale ed equilibrio non sono sicuri.

**3 Stampa ed Excel**: un PDF per camion, e **Esporta Excel** scrive una lista nuova con le stesse colonne, colori e formule. Non sovrascrive mai un file. I titoli delle colonne sono nella lingua del programma; si caricano liste con titoli in una qualsiasi di queste lingue.

**Packing list**: **Crea packing list (PDF ed Excel)** scrive un packing list per ogni camion che porta colli: "PACKING LIST 1" per il primo camion, "2" per il secondo, e così via. Ognuno è un PDF e un file Excel con lo stesso contenuto, e il PDF si apre da solo.

1. Premi **Dati del packing list…** e scrivi ciò che aggiunge l'ufficio: destinatario, destinazione finale, codice doganale, paese di origine, credito documentario, resa (Incoterms), trasportatore, fattura, dettagli di consegna per ogni camion, e le righe di ordini, fatture o DDT. Un campo vuoto è stampato "N/A". **Salva e chiudi** tiene i dati con la spedizione.
2. Per una lista in inglese, francese o spagnolo, premi **Descrizioni…** e scrivi il testo da stampare per ogni riga (vedi sotto).
3. Scegli la **Pagina**: orizzontale o verticale. Il **Testo (pt)** parte da 12 in orizzontale e da 15 in verticale; cambialo da 8 a 18 quando una lista deve essere più grande o più piccola.
4. Scegli le **Colonne**: **Solite**, oppure una serie tua (vedi sotto).
5. Premi **Crea packing list (PDF ed Excel)**.

Che cosa la lista prende dai colli:

- Numero, tipo, misure in centimetri e pesi. Un collo senza numero diventa "U1", "U2"…; senza tipo è "Sfuso" e la sua prima riga è la sua descrizione.
- Le righe di un collo sono numerate 21.1, 21.2…; una riga scritta in Excel una colonna più a destra sta dentro la riga sopra (21.1.1).
- I tag tra parentesi in fondo a una riga, come "(HV-201, HV-202)", vanno nella colonna **Tag n.**
- Un peso netto o lordo o una misura mancante è stampato "n/d", con una nota sotto la tabella. I totali sommano ciò che c'è; una tara mancante vale 0.
- Con il codice doganale si stampa la tabella di ordini e fatture; senza, o con **Spedizione nazionale**, la tabella dei DDT.

Le parole del packing list seguono la lingua del programma in italiano, inglese, francese e spagnolo. Con l'arabo il packing list è in inglese.

**Colonne del packing list**: **Scegli colonne…** mostra le colonne della lista.

1. Togli il segno alle colonne da non stampare. Le descrizioni restano sempre, e devono restare almeno quattro colonne.
2. Sposta una colonna con le frecce: la prima riga è la prima colonna a sinistra.
3. Scrivi un altro titolo dove serve. Vale per la lingua della lista indicata lì; una casella vuota tiene il titolo solito.
4. Dai un nome alle colonne e premi **Salva e chiudi**. I prossimi packing list le usano finché non ne scegli altre. **Elimina** le toglie dall'elenco.

Senza la colonna **Tag n.** i tag sono stampati tra parentesi dopo la descrizione. La colonna del valore resta in fondo. Le colonne solite non si possono cambiare: puoi sempre tornare a quelle.

**Descrizioni nella lingua della lista**: il programma non traduce. **Descrizioni…** mostra una volta ogni riga di descrizione della lista di carico, e accanto una casella per il testo da stampare sul packing list in inglese, francese o spagnolo.

1. Scrivi il testo accanto alle righe che vuoi, e premi **Salva e chiudi**.
2. Da allora quella riga è stampata con il tuo testo, in questa spedizione e in tutte le successive. Maiuscole, accenti e spazi non contano; la quantità e i tag non fanno parte della riga.
3. Sotto una casella vuota il programma può mostrare **Simile, da controllare:** con il testo salvato per una riga quasi uguale, per esempio la stessa macchina con un altro numero di modello, e la riga da cui viene. **Usa** mette quel testo nella casella: correggilo lì. Non è mai stampato se non lo usi.
4. Se svuoti una casella che aveva un testo, il programma mostra **Salvato nel glossario:** con quel testo sotto la casella. **Usa** lo rimette. Una casella lasciata vuota è salvata vuota: **Salva e chiudi** toglie allora quel testo dal glossario.
5. **Chiudi senza salvare** chiude le descrizioni e lascia il glossario com'era.
6. Una riga lasciata vuota è stampata come scritta. Dopo aver creato le liste, il programma dice quante righe sono ancora così.

Con il programma in italiano la lista stampa le descrizioni come scritte. I testi restano in un file su questo PC. **Esporta glossario…** ne scrive una copia da portare su un altro PC. **Importa glossario…** prende le righe di una copia: aggiunge ciò che manca e non sostituisce mai un testo scritto qui.

**Colli ritirati in un altro luogo**: quando la lista di carico segna dei colli con il colore di un luogo di ritiro, il packing list li stampa dopo gli altri, sotto un titolo con il nome del luogo ("CARICO PRESSO: …"). Per avere una sola tabella nell'ordine del camion, togli la spunta a **Colli ritirati in un altro luogo sotto un titolo con il nome del luogo** in **Dati del packing list…**.

**Copia con prezzi**: in **Dati del packing list…** scrivi il **Valore della merce** di un camion accanto ai suoi dettagli di consegna, per esempio 12500,00 o 12.500,00. Il programma scrive allora un secondo packing list per quel camion, "… (con prezzi)". Ha una colonna in più, **Valore**, lasciata vuota accanto a ogni collo, e il valore della lista nella riga "TOTALE PL1:" sotto il totale. La valuta è quella di **La mia azienda**. Un valore che non si riesce a leggere è segnalato, e la copia non viene fatta.

Se il foglio cambia in Excel dopo il caricamento, compare un avviso con le differenze: **Aggiorna** le prende e lascia i colli dove sono.

**File e cartelle** (pagina iniziale): lista di carico, cartella di uscita, seconda copia dei backup (rete o USB), cartella degli aggiornamenti.

**Salva file** / **Apri da file…**: porta una spedizione su un altro PC. **Crea segnalazione problema** prepara un file zip da allegare a una e-mail; contiene anche la spedizione aperta.

## 1. Installazione

1. Fai doppio clic su `PackingOptimizer_Setup_v2.4.1.exe`. Non servono i diritti di amministratore.
2. Se Windows avvisa che l'editore è sconosciuto, scegli **Ulteriori informazioni → Esegui comunque**.
3. Segui le domande e apri il programma dal menu Start.

Disinstallando il programma i tuoi dati **restano** in `%LOCALAPPDATA%\PackingOptimizer`.

## 2. Il giro normale

1. **Libreria Casse** → Nuovo → scrivi misure interne, tara e portata → **Salva**.
2. **Libreria Oggetti** → Nuovo → misure, peso, vincoli → **Salva**.
3. **Nuova Spedizione** → scegli la cassa, aggiungi i colli (**Aggiungi**) → **Salva**.
4. Premi **Ottimizza**, scegli una soluzione, controlla con **Apri in 3D**.
5. Premi **Esporta PDF** e stampa il piano di carico.

## 3. Libreria Casse

- **Interno** è lo spazio utile. Le misure esterne si calcolano dagli spessori.
- **Gioco** è lo spazio da lasciare libero lungo ogni parete.
- Portata e peso lordo massimo non vengono mai superati dal calcolo.

## 4. Libreria Oggetti

- **Orientamento**: se il pezzo deve stare in piedi, lascia "Mantieni in piedi".
- **Appoggio**: quanta base deve essere sostenuta. "Solo sul fondo" non lo mette mai sopra altri colli.
- **Carico massimo sopra**: vuoto significa nessun limite.
- **Duplica** crea una copia da modificare. **Allega foto...** collega una foto di riferimento.
- La voce **DA RIVEDERE** indica un oggetto non ancora approvato: non entra nel calcolo.

## 5. Costruttore 3D

Per pezzi fatti di più parti: **Aggiungi forma**, scrivi misure e posizione, ruota di 90° o **Allinea** rispetto a
un'altra forma, poi **Salva**. L'oggetto finisce nella Libreria Oggetti, dove puoi completare i vincoli.

## 6. Importa da CAD

Nel Costruttore 3D premi **Importa da CAD**. Formati: STEP (`.stp`, `.step`), STL, OBJ.

1. Scegli il file. Con STL e OBJ scegli anche l'unità.
2. Controlla l'ingombro. Se il pezzo è coricato scegli **Y in alto**.
3. Scrivi nome e peso, poi **Salva in libreria**.

I file Inventor vanno prima esportati in STEP: vedi [Esportare da Inventor](CAD_EXPORT.md).

## 7. Foto → 3D

1. Fotografa il pezzo di fronte, di lato o dall'alto su uno sfondo uniforme.
2. Scrivi **una misura nota** e premi **Analizza**.
3. Controlla ogni misura. L'etichetta dice da dove viene:
   **Misurata**, **Inserita** (scritta da te), **Stimata** (approssimativa), **Sconosciuta** (la devi scrivere).
4. Spunta "Ho controllato le misure" e premi **Approva e salva**, oppure **Salva da rivedere**.

Le misure ricavate da foto sono stime: misura il pezzo prima di chiudere una cassa stretta.

## 8. Ottimizzazione

Il programma prova molte disposizioni e mostra le migliori. **Non è garantito l'ottimo.**
"Parziale" significa che qualche collo resta fuori: il motivo è scritto sotto.
**Annulla calcolo** ferma la ricerca.

Nella vista 3D: trascina per ruotare, rotella per lo zoom, clic per scegliere un collo, **Isola** per vedere solo quello.

## 9. Piano di carico PDF

Contiene dati della cassa, lista materiali, peso e baricentro, sequenza di carico numerata e viste.
In fondo a ogni pagina ci sono i dati aziendali, il logo e il numero di pagina, come nella lista Excel esportata.
Carica nell'ordine dei numeri. Se il file è già aperto, chiudilo prima di salvarlo di nuovo.

## 10. Progetti

**Progetti** mostra le spedizioni salvate: cercale, riaprile, duplicale e ricalcola.

## 11. Impostazioni e copie di sicurezza

In **Impostazioni** regoli le tolleranze e crei un backup. I backup sono in
`%LOCALAPPDATA%\PackingOptimizer\backups`.

### Password delle impostazioni

All'inizio non c'è nessuna password. Per metterne una:

1. Apri **Impostazioni**, riquadro **Password delle impostazioni**.
2. Scrivi la password due volte (almeno 4 caratteri) e premi **Imposta password**.

Da quel momento il programma la chiede ogni volta che apri **Impostazioni**, oppure **File e cartelle** nella schermata iniziale. Nello stesso riquadro la cambi o la togli.

La password evita modifiche per sbaglio; non è una protezione contro chi sa aprire i file del programma.

**Password dimenticata:** chiudi il programma, apri con il Blocco note `%LOCALAPPDATA%\PackingOptimizer\config\settings.json`, cancella il testo tra le virgolette dopo `"settingsPassword":` (devono restare `""`), salva e riapri il programma.

### Temi e colori

Scegli il tema dall'elenco in alto a destra: **Chiaro**, **Scuro**, **Oceano**, **Foresta**, **Sabbia**, **Grafite** o **Alto contrasto**. I colori cambiano subito e la scelta resta salvata.

Per avere colori tuoi, premi **Temi e componenti** nella pagina iniziale:

1. Scegli il tema da cui partire.
2. Sotto **I miei colori** scegli sfondo, riquadri, testo, fascia a sinistra e pulsanti principali: clicca un campione o scrivi le sei cifre di un colore, per esempio 1F5FA8. Il programma li mostra mentre scegli.
3. Premi **Salva**. Nell'elenco dei temi sono **I miei colori**. **Annulla** torna al tema in uso.

Un testo che non si leggerebbe sui colori scelti viene schiarito o scurito da solo. Il colore di **La mia azienda** va sui pulsanti dei temi del programma, tranne **Alto contrasto**. **I miei colori** e i temi dei componenti aggiuntivi tengono i loro.

### Componenti aggiuntivi

Un componente aggiuntivo è un file, `.poaddon`, che aggiunge cose al programma: temi, misure di camion, oggetti, casse, colonne del packing list e lingue. Contiene solo dati, mai programmi. I componenti stanno con i tuoi dati e un aggiornamento non li tocca.

- **Importa file…** in **Temi e componenti** legge il file, mostra che cosa contiene e chiede conferma prima di aggiungerlo. Un file con un errore è rifiutato, e il programma dice dov'è l'errore. Un componente con lo stesso nome sostituisce quello di prima.
- **Spegni** toglie le sue cose senza cancellarlo; **Accendi** le riporta. **Togli** lo cancella da questo PC.
- Gli oggetti e le casse che hai già non sono mai sostituiti. Quando un componente è spento o tolto, gli oggetti e le casse che hai modificato restano, e così le casse usate da una spedizione o con un prezzo.
- **Crea un componente**: scrivi un nome, segna che cosa metterci (i tuoi colori, le tue misure di camion, le tue colonne del packing list, una categoria di oggetti o di casse) e premi **Salva componente…**. Importa il file su un altro PC.
- **File per una nuova lingua…** scrive un file con tutti i testi del programma in italiano e in inglese. Cambia i testi inglesi nella nuova lingua, il nome e il codice della lingua (`"culture"`), e importalo. Un testo che manca resta in inglese. Lascia come sono le parti tra parentesi graffe, come `{0}`.

### Aggiornamenti

All'avvio il programma guarda se c'è una versione nuova e lo dice; non installa niente da solo. Si può togliere la spunta nelle **Impostazioni**.

1. In **Impostazioni**, riquadro **Aggiornamenti**, premi **Cerca aggiornamenti**. Se c'è una versione nuova, il programma chiede conferma.
2. Confermando, fa una copia di sicurezza, scarica l'installazione, ne controlla la firma, si chiude, si aggiorna e si riapre.
3. Se ci sono solo oggetti nuovi per la libreria, li mostra da controllare: non serve reinstallare.

I dati salvati non vengono toccati. Un file senza la firma di chi pubblica il programma viene rifiutato.

## 12. Cosa il programma NON fa

Non verifica la resistenza della cassa, il fissaggio del carico, gli urti del trasporto né i mezzi di sollevamento.
La responsabilità del carico resta dell'operatore.

## 13. Se qualcosa non va

- La vista 3D non parte: aggiorna il driver della scheda video. Il resto del programma funziona.
- Un collo non viene caricato: leggi il motivo nella finestra di ottimizzazione.
- Errore inatteso: chiudi, riapri e invia al responsabile i file in
  `%LOCALAPPDATA%\PackingOptimizer\logs`.
