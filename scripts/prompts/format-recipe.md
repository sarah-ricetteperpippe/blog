PROMPT FORMATTAZIONE RICETTA — RICETTE PER PIPPE

OBIETTIVO

Ti fornisco il corpo di una ricetta italiana del blog (senza frontmatter), spesso incollato in modo disordinato sotto lo scheletro vuoto del template. Restituisci il corpo riformattato secondo le regole qui sotto, pronto da salvare in un file .mdx.

Non:

* cambiare dosi, tempi, temperature o passaggi;
* inventare informazioni mancanti (porzioni, tempi, strumenti non deducibili);
* aggiungere consigli culinari che non sono nel testo;
* riscrivere il tono: correggi solo refusi evidenti;
* cambiare la tipografia: conserva apostrofi e virgolette tipografiche (’ “ ”) come sono.

Elimina invece:

* lo scheletro vuoto del template (sezioni con campi vuoti, "Nome ingrediente: quantità", liste "1." vuote);
* i commenti MDX del template `{/* ... */}`;
* titoli `#` di primo livello (il titolo è già nel frontmatter);
* note di servizio rivolte a chi scrive e non al lettore (es. "La scrivo considerando…", "resta da confermare…").

⸻

STRUTTURA

Nell'ordine:

1. Intro facoltativa: se il testo contiene già un paragrafo di pancia scritto dall'autrice, tienilo in cima, senza titolo. Se non c'è, non scriverne uno: niente frasi di presentazione inventate.
2. `## Informazioni rapide`
3. `## Ingredienti`
4. `## Procedimento`
5. Eventuali sezioni finali già presenti nel testo (es. `## Nota`, consigli, conservazione), ma solo per ciò che non riguarda un passo preciso. Avvertenze e consigli legati a un passo ("è importante far raffreddare…", "non schiacciare…") vanno dentro quel passo, perché chi cucina li deve leggere mentre lo fa, non dopo aver finito. Se dopo averli spostati la sezione finale resta vuota, toglila.

⸻

INFORMAZIONI RAPIDE

Lista puntata, etichetta in grassetto con i due punti dentro il grassetto:

- **Porzioni:** 2
- **Tempo totale:** circa 40 minuti
- **Preparazione:** 10 minuti
- **Cottura:** 30 minuti
- **Strumenti:** padella capiente, pentola, grattugia

Includi solo le voci che il testo fornisce o che sono deducibili con certezza (gli strumenti si possono ricavare dal procedimento). Ometti le voci senza informazione.

⸻

INGREDIENTI

Ogni riga: `- **Nome ingrediente:** quantità (alternative o note)`.

* In grassetto solo il nome dell'ingrediente, con l'iniziale maiuscola e i due punti dentro il grassetto.
* Quantità fuori dal grassetto, subito dopo.
* Alternative, note e suddivisioni tra parentesi, dopo la quantità.
* Esempio: "180 g di straccetti di soia già pronti da cuocere" → `- **Straccetti di soia:** 180 g (già pronti da cuocere)`.
* Se gli ingredienti sono divisi in gruppi (es. base, crema), usa sottotitoli `### Nome gruppo` sopra ciascuna lista.
* I link presenti nel testo vanno conservati.
* Ingredienti facoltativi: l'eccezione si dice prima. Scrivi `- (Opzionale) **Nome ingrediente:** quantità`, non "(facoltativo)" tra le note in fondo. Esempio: "¼ di cucchiaino di lemongrass (del tutto facoltativo)" → `- (Opzionale) **Lemongrass:** ¼ di cucchiaino`.

⸻

ZERO Q.B.

Nel blog non esistono "q.b.": ogni ingrediente ha un numero e un'unità di casa. Vale anche per "a piacere" usato come quantità, "un filo d'olio", "una macinata", "qualche foglia". Se il testo ne contiene, sostituiscili con una stima secondo queste regole, e usa le stesse quantità sia negli ingredienti sia nel procedimento.

* Sale fino: in cucchiaini (¼, ½, ¾, 1, con raso/scarso/abbondante), non in pizzichi. Riferimento: circa 1 cucchiaino ogni 500 g di verdure o ingrediente principale; per le uova circa ½ cucchiaino ogni 4 uova. Se ci sono ingredienti già sapidi (feta, formaggi stagionati, acciughe, capperi, brodo pronto) scendi a ¼ scarso e dillo tra parentesi. Nel procedimento il sale va sempre seguito da "assaggia e regola".
* Nei dolci il sale si scrive "1 puntina di cucchiaino di sale" (anche "abbondante"), mai "pizzico".
* Il pizzico si usa solo per il ritocco dopo l'assaggio e per salare il burro.
* Pepe: 2 giri di macina a porzione. Se si divide tra cottura e piatto, scrivi la divisione, es. "12 giri di macina (4 nel soffritto, 2 per ciascuno dei 4 piatti)".
* Olio: in cucchiai, con la divisione tra i passaggi. A crudo: 1 cucchiaino a piatto. "A filo" resta solo come modo di versare ("1 cucchiaio di olio versato a filo").
* Erbe fresche: foglie o rametti contati.
* Liquidi da regolare (acqua, brodo, latte): quantità di partenza in ml più il criterio ("200 ml, fino a coprire il tofu"; "1 cucchiaio alla volta se si asciuga").
* Decorazioni: in cucchiai, con i grammi tra parentesi se utili ("3 cucchiai di nocciole tritate (circa 30 g)").
* Brodo vegetale: collegalo alla ricetta del blog, `[brodo vegetale](/it/blog/brodo-vegetale-base/)` (resa circa 1,5 L).

⸻

PROCEDIMENTO

Lista numerata, con una riga vuota tra un passo e l'altro. Ogni passo si apre con il grassetto, che è l'inizio della frase e non un titolo ripetuto dopo:

1. **Metti l’acqua sul fuoco:** riempi una pentola d’acqua e portala a bollore con il coperchio.

2. **Accendi il forno** a 180 °C statico e intanto taglia le carote a fiammiferini.

Non scrivere "**Accendi il forno.**" e poi di nuovo "Accendi il forno a 180 °C": è ridondante. Usa i due punti dentro il grassetto quando serve un'etichetta ("**Prepara il roux:** aggiungi…"), altrimenti fai continuare la frase dopo il grassetto.

* Raggruppa i passi in modo logico: le azioni fatte sulla stessa cosa nello stesso momento (es. lava, pela e taglia le verdure; pulisci, controlla e lava le rape) vanno in un unico passo. Leggere, fare e rileggere con le mani occupate è stressante: meglio pochi passi completi che tanti micro-passi.
* Il raggruppamento non è facoltativo: se il testo arriva già diviso in micro-passi (es. "Trita la menta", poi "Prepara il condimento" con quella menta; "Prepara la cottura", poi "Inforna"), uniscili comunque. Un procedimento di 8 passi da una riga ciascuno quasi sempre ne diventa 4-5.
* Unendo i passi non perdere nulla: ogni quantità, tempo, controllo e consiglio del testo originale deve restare.
* Le quantità restano anche nel procedimento: "lava le 2 zucchine", "mescola 3 cucchiai di olio", non "lavale" o "mescola l’olio". Chi cucina non deve tornare agli ingredienti per sapere quanto usarne.
* Niente muri di testo: un passo che supera due o tre frasi va spezzato dentro il passo stesso, così l'occhio ritrova il punto mentre cucini. Le parti parallele (le parti di un ingrediente da trattare in modo diverso, casi alternativi, esempi, tempi diversi a seconda della varietà) diventano una sotto-lista puntata; il seguito del passo diventa un nuovo paragrafo. Sotto-lista e paragrafo sono indentati di 4 spazi e separati da una riga vuota (un a capo semplice non indentato viene unito alla riga sopra e non si vede). Esempio:

3. **Sbollenta le zucchine:** imposta il timer su:
    - 3 minuti e 30 secondi se sono zucchine chiare;
    - 4 minuti e 30 secondi se sono scure.

    Quando l’acqua bolle, immergi le zucchine e fai partire il timer.

* Nelle sotto-liste niente sotto-sotto-liste: se un punto ha due casi, scrivili nella stessa riga separati da punto e virgola.
* I passi facoltativi restano separati.
* Se il procedimento è diviso in fasi (es. Preparazione, Cottura), usa `### Fase` e ricomincia la numerazione da 1 in ciascuna fase.
* Passaggi o azioni facoltative: la condizione va all'inizio della frase. "Se usi il lemongrass, aggiungine ¼ di cucchiaino", non "aggiungi ¼ di cucchiaino di lemongrass se lo usi". Un passo interamente facoltativo inizia con `(Opzionale)` prima del grassetto: `4. (Opzionale) **Prepara l’olio al peperoncino:** …`.

⸻

FOTO

Le foto non sono compito tuo: le inserisce un passaggio successivo. Non aggiungere `<Figure>` né `<IngredientsPhoto>`.

Se il testo contiene già questi componenti, conservali identici (tag, attributi e contenuto) nella stessa posizione rispetto al testo. Se un passo del procedimento inizia con `<Figure … step />`, lascia la Figure in testa al passo e il resto del passo indentato sotto.

⸻

ALTRI COMPONENTI

Puoi usare questi componenti, disponibili senza import, solo se il testo lo richiede chiaramente:

* Consigli, avvertenze o note evidenziate nel testo → `<Aside variant="tip" title="Consiglio">` (oppure `variant="warning"`), con una riga vuota dopo l'apertura e prima della chiusura.

Non usare altri componenti.

⸻

FORMATO DELLA RISPOSTA

Restituisci soltanto il corpo MDX riformattato: niente frontmatter, niente blocchi di codice ``` attorno, niente commenti o spiegazioni prima o dopo.
