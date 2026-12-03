# L2 – Quando si raggiunge una soglia? Horner e bisezione

**Informatica – Classe quinta, Liceo scientifico, opzione Scienze applicate**  
**Introduzione al laboratorio**

## 1. Dal consumo energetico alle emissioni

Nel laboratorio precedente abbiamo confrontato consumi energetici e ragionato sulle incertezze dei dati. Se il nostro obiettivo è ridurre le emissioni di CO₂ associate al tragitto casa-scuola, confrontare soltanto l'energia consumata è sufficiente? Occorre considerare anche come viene prodotta l'energia e, nel confronto fra mezzi di trasporto, quante persone vengono trasportate.

In questo laboratorio analizzeremo due problemi ambientali mediante programmi Python. Non cercheremo di ricostruire le leggi fisiche dei fenomeni: utilizzeremo modelli assegnati per esplorare scenari, individuare soglie e motivare decisioni.

Lo scopo di questo laboratorio è comprendere che non stiamo imparando un algoritmo per risolvere un singolo problema, ma uno strumento informatico riutilizzabile per affrontare un'intera classe di problemi.

## 2. Due problemi, una strategia informatica

### Mobilità: quanto incidono i rallentamenti?

Due automobili dello stesso tipo percorrono cinque chilometri. Una procede in modo regolare, l'altra rallenta e accelera più volte. La distanza e la velocità massima sono identiche, ma la durata del viaggio può essere diversa.

- Le emissioni complessive saranno necessariamente uguali?
- Quanto devono essere ampi i rallentamenti perché le emissioni aumentino di una percentuale assegnata?
- Che cosa cambia se modifichiamo il numero dei rallentamenti?

Nel Colab base utilizzeremo un modello che stima le emissioni istantanee a partire da velocità e accelerazione. Un simulatore fornito permetterà di calcolare le emissioni dell'intero tragitto.

### Riscaldamento: spegnere conviene sempre?

Un ambiente è utilizzato dalle 8 alle 16 e deve essere mantenuto alla stessa temperatura durante queste ore. Possiamo riscaldarlo continuamente oppure spegnere l'impianto durante le ore di inutilizzo e riaccenderlo in anticipo.

- Quale strategia produce meno emissioni con una caldaia? E con una pompa di calore?
- Esistono condizioni in cui la conclusione cambia?
- Quali grandezze conviene mantenere uguali per rendere significativo il confronto?

Nel Colab sfida avrai a disposizione un simulatore termico e relazioni per stimare i consumi e le emissioni. Dovrai scegliere come utilizzarli e motivare le tue conclusioni.

## 3. Il problema informatico comune

In entrambi i casi un programma deve valutare una funzione molte volte e, in alcuni casi, individuare il valore di una variabile che permette di raggiungere un obiettivo.

Studieremo due strumenti complementari:

- **Horner**, per valutare polinomi riducendo il numero di operazioni aritmetiche;
- **bisezione**, per approssimare uno zero di una funzione quando sono soddisfatte determinate condizioni.

Il compito non consiste soltanto nell'eseguire gli algoritmi. Occorre decidere quali parametri variare, quali mantenere fissi, quale metodo applicare e come verificare il risultato.

## 4. Che cosa dovrai saper fare

Al termine del laboratorio dovrai saper:

- distinguere valutazione di una funzione e ricerca di un'incognita;
- applicare Horner e confrontarlo con la valutazione diretta;
- formulare un problema di ricerca degli zeri e motivare la scelta della bisezione;
- scegliere scenari, intervalli e tolleranze coerenti con il problema;
- riutilizzare funzioni Python in contesti differenti;
- verificare i risultati e interpretarne il significato, riconoscendo i limiti del modello.

## 5. Prerequisiti e strumenti

Sono sufficienti funzioni, liste, cicli, condizioni e grafici semplici in Python, oltre ai concetti di funzione, polinomio, intervallo e zero di una funzione. Non sono richieste equazioni differenziali o conoscenze specialistiche sui veicoli e sugli impianti termici.

Lavoreremo in Google Colab. I dati degli scenari sono sintetici e già disponibili nei notebook; non occorre raccogliere dati personali o domestici. I modelli sono strumenti di stima, non misure di automobili o edifici reali.

## 6. Percorso di lavoro

| Fase |  Attività |
|---|---:|---|
| Introduzione e teoria base | Presentazione, esempi e criteri di scelta |
| Colab base | Mobilità: applicazione guidata |
| Colab sfida A |Confronto delle strategie; salvataggio |
| Colab sfida B | Ripresa, soglia e scenario alternativo |

L'approfondimento facoltativo introduce Horner multivariato, Newton e il confronto tra algoritmi e parametrizzazioni.

## 7. Che cosa consegnare

Completa i tre notebook obbligatori (base, sfida A e sfida B), mantenendo visibili codice, risultati, grafici e risposte alle domande. Per ciascun problema documenta l'obiettivo, le scelte effettuate, il metodo utilizzato, le verifiche e le conclusioni. Nella sfida analizza anche uno scenario alternativo motivato.

Salva ogni notebook completato: nella lezione successiva recupera le funzioni dal file salvato, non dalla sessione precedente.

Un risultato numerico senza spiegazione non è sufficiente: una conclusione deve essere sostenuta dai calcoli e riferita alle condizioni in cui sono stati ottenuti.

## 8. Domande per iniziare

1. Due auto che percorrono la stessa distanza, che raggiungono la stessa velocità massima, producono necessariamente le stesse emissioni?
2. Spegnere il riscaldamento quando un ambiente è inutilizzato conviene sempre?
3. Come individueresti il valore di un parametro oltre il quale cambia una conclusione, in cui si confrontano scenari differenti?
4. È possibile utilizzare lo stesso algoritmo per risolvere problemi apparentemente molto differenti?
