# Robot cartesiano per integratori: i documenti di interfaccia da chiudere prima del collaudo

Quando un integratore ci chiede un robot cartesiano, la conversazione parte quasi sempre dalla macchina: quanti assi, che corsa, che portata, che velocità. Domande giuste, per carità. Solo che la macchina, da sola, non si integra con niente. Si integra con una linea che esiste già, con un quadro che qualcuno sta disegnando, con un PLC che parla una sua lingua e con un operatore che dovrà capire, alle tre di notte, perché il ciclo si è fermato. E tutto questo non sta nel catalogo. Sta nei documenti di interfaccia.

Noi in LinearLEAD lo vediamo a ogni commessa: i collaudi tranquilli non sono quelli con la macchina più semplice, sono quelli in cui le interfacce erano state chiuse prima, sulla carta, quando correggere costava una riga in un disegno e non una giornata in reparto. I collaudi difficili, invece, hanno quasi sempre la stessa storia: ognuno aveva in testa una versione leggermente diversa della stessa macchina.

Il punto, detto senza giri, è che [il robot cartesiano si integra dai documenti di interfaccia, non dal catalogo](https://assilineari.it/robot-cartesiano/). Il catalogo dice cosa la macchina può fare. I documenti dicono cosa farà lì, in quella cella, con quei segnali, quelle quote e quelle eccezioni. Sono cinque documenti, o cinque capitoli dello stesso fascicolo. Eccoli nell'ordine in cui conviene chiuderli.

## Il disegno di ingombro con le quote che servono davvero

Il primo documento è geometrico. Non il rendering bello da presentare, ma il disegno con ingombri reali, punti di fissaggio, passaggi cavi, ingombri di servizio per la manutenzione e, soprattutto, l'**area di lavoro** disegnata sopra il layout della linea: dove l'asse arriva, dove non arriva, e cosa resta libero per rulliere, protezioni e accessi operatore.

Qui si gioca una distinzione che in specifica salta spesso: la corsa dichiarata non è la **corsa utile**. Tra finecorsa, zone di decelerazione, ingombro della testa montata sull'asse verticale e margini di sicurezza, lo spazio in cui il robot lavora davvero è sempre più piccolo di quello scritto in scheda. Se il layout dell'integratore è costruito sulla corsa nominale, il problema emerge al montaggio, quando spostare una rulliera costa molto più che spostare una linea sul disegno. Le **quote di interfaccia** vanno quindi quotate rispetto a un'origine dichiarata e condivisa: lo stesso [sistema di riferimento cartesiano](https://it.wikipedia.org/wiki/Sistema_di_riferimento_cartesiano) per chi disegna la struttura, chi programma gli assi e chi posiziona le stazioni a monte e a valle. Origine diversa, macchina diversa, anche se i numeri sembrano gli stessi.

![Assi lineari blu di un robot cartesiano pick and place: carrello verticale e traversa orizzontale, le quote di interfaccia si chiudono prima del collaudo](assets/robot-cartesiano-assi-motori-lineari-documenti-interfaccia.jpg)

*Assi lineari blu di un robot cartesiano pick and place: carrello verticale e traversa orizzontale, le quote di interfaccia si chiudono prima del collaudo*

## La tabella degli stati, prima dei segnali

Il secondo documento è quello che manca più spesso, ed è il più economico da scrivere: la **tabella degli stati**. Prima di elencare ingressi e uscite, si scrive in parole semplici cosa la macchina può fare e in che ordine: pronta, in ciclo, in attesa pezzo, in allarme, in manuale, in recupero dopo un fermo. Per ogni stato: chi lo comanda, chi lo conferma, cosa succede se la conferma non arriva entro un tempo dichiarato, e chi ha l'autorità di ripartire.

Sembra burocrazia. Non lo è. La maggior parte dei fermi strani al collaudo non nasce da un segnale mancante, nasce da due logiche che si aspettano a vicenda: il PLC aspetta il robot, il robot aspetta il PLC, e in mezzo non c'è nessun guasto, solo una conversazione mai scritta. Con la tabella chiusa prima, la lista dei segnali diventa una traduzione quasi meccanica. Senza, ogni segnale aggiunto in cantiere è una pezza, e le pezze si accumulano proprio dove poi si dovrà fare manutenzione.

## Carichi, ricette e casi limite dichiarati

Terzo documento: cosa la macchina muove davvero. Pezzi, formati, pesi, superfici di appoggio, varianti previste e, altrettanto importante, varianti escluse. La portata va letta con la testa montata e con il baricentro reale del carico, non col solo peso del pezzo: un carico leggero ma molto decentrato stressa guide e struttura più di uno pesante e compatto. Le ricette di lavoro, posizioni, sequenze, parametri per formato, vanno descritte come dati che l'integratore potrà modificare, con scritto chi può modificarli e cosa succede se un parametro esce dal campo previsto.

In questa pagina ci stanno anche i casi limite, quelli che in riunione si tende a rimandare: pezzo mancante, pezzo doppio, pezzo ruotato, stazione a valle piena, ripartenza con un pezzo già in presa. Non serve risolvere tutto in anticipo. Serve dichiarare, per ciascun caso, se la macchina si ferma, riprova, scarta o chiede l'operatore. Una eccezione dichiarata è una funzione. Una eccezione scoperta in produzione è un fermo.

## Sicurezze e accessi: chi protegge cosa

Quarto capitolo, da scrivere insieme a chi firma la valutazione dei rischi della cella: protezioni perimetrali, accessi operatore, zone in cui il robot può muoversi a velocità ridotta, procedure di recupero pezzo e di pulizia. Il confine va disegnato senza ambiguità: cosa protegge il fornitore della macchina, cosa protegge l'integratore con la cella, e dove i due perimetri si toccano. È il capitolo in cui le frasi generiche fanno più danno, perché una responsabilità non assegnata sulla carta tende a presentarsi al collaudo, con i tempi che tutti conosciamo.

Ci sta anche una cosa molto pratica: gli spazi di manutenzione. Guide, trasmissioni, catene portacavi e motori devono essere raggiungibili senza smontare mezza linea. Se per ingrassare una guida bisogna rimuovere una protezione e lavorare scomodi, quella manutenzione verrà rimandata. E una manutenzione rimandata, su assi che lavorano tutto il turno, si presenta puntuale sotto forma di gioco, rumore e ripetibilità che peggiora piano piano.

## La matrice di collaudo si scrive prima, non dopo

L'ultimo documento è la **matrice di collaudo**: l'elenco delle prove con cui si dichiarerà che la macchina è pronta. Prove nominali, certo, ciclo completo a regime con i formati principali. Ma anche le prove di eccezione coerenti con i casi limite dichiarati: fermo e ripartenza, pezzo mancante, cambio formato, recupero dopo allarme, funzionamento con la stazione a valle che rallenta. Per ogni prova: chi la esegue, con quali pezzi veri, e quale risultato chiude la riga.

Scritta prima, la matrice fa due lavori insieme. Dà all'integratore un criterio di accettazione condiviso, così il collaudo non diventa una trattativa. E costringe tutti, noi compresi, a scoprire in fase di progetto le prove che la macchina, così com'è disegnata, non supererebbe. È molto meglio scoprirlo leggendo una tabella che guardando un pallet mezzo vuoto.

Alla fine il fascicolo è breve: un disegno quotato sull'origine giusta, una tabella degli stati, i carichi e le eccezioni dichiarati, i confini di sicurezza assegnati, una matrice di prove. Cinque documenti che non rendono la macchina più veloce di un ciclo, ma decidono se quella velocità si vedrà in produzione o resterà una riga in offerta. Per un integratore, è lì che un robot cartesiano smette di essere un componente da catalogo e diventa una parte della linea che si può firmare, collaudare e mantenere senza sorprese.

## Domande frequenti

### Quali documenti chiedere al fornitore di un robot cartesiano?

Disegno di ingombro con quote di interfaccia e area di lavoro sul layout, tabella degli stati con segnali e autorità di ripartenza, carichi e ricette con casi limite dichiarati, confini di sicurezza della cella e matrice delle prove di collaudo. Se uno manca, chiedete quando verrà chiuso e in quale revisione.

### Perché la corsa utile è minore della corsa dichiarata?

Perché tra finecorsa, decelerazioni, ingombro della testa sull'asse verticale e margini di sicurezza, lo spazio di lavoro reale si riduce. Il layout va costruito sulla corsa utile, non su quella nominale di scheda.

### Cosa deve contenere una tabella degli stati?

Gli stati della macchina, chi comanda e chi conferma ogni transizione, i tempi di attesa dichiarati, il comportamento in allarme e chi può autorizzare la ripartenza. Si scrive in parole semplici prima della lista dei segnali.

### Quando va scritta la matrice di collaudo?

Prima del collaudo, idealmente in fase di progetto: prove nominali ed eccezioni, pezzi veri da usare, responsabile di ogni prova e criterio che chiude la riga. Scritta dopo, registra solo ciò che è già successo.
