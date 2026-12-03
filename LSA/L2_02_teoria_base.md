# L2 – Horner e bisezione: teoria base

**Informatica – Classe quinta, Liceo scientifico, opzione Scienze applicate**  
**Tempo indicativo: 50 minuti**

## 1. Dal problema reale alla funzione

Un modello computazionale associa a determinati ingressi un risultato. Per esempio, una funzione `risultato(x, p)` restituisce una grandezza di interesse in funzione di una variabile `x` e di un parametro `p`.

Uno **scenario** è una configurazione di parametri, condizioni iniziali e vincoli. Fissando `p` possiamo studiare una funzione di una sola variabile:

```python
def g(x):
    return risultato(x, p=3)
```

La funzione `risultato` è qui un'interfaccia esemplificativa, non una funzione già definita. Fissare un parametro è una scelta di modellizzazione: bisogna spiegare perché è ragionevole e quali confronti consente.

| Problema diretto | Problema inverso |
|---|---|
| Conosco x e calcolo g(x). | Conosco un obiettivo e cerco x. |
| Valutazione della funzione. | Ricerca di un valore che soddisfa una condizione. |

Nei confronti bisogna mantenere uguali le condizioni che non si vogliono studiare, rispettare le unità e verificare che gli ingressi appartengano al dominio ammissibile. Non è necessario che tutte le grandezze siano uguali: alcune possono cambiare come conseguenza dello scenario.

## 2. Valutazione diretta di un polinomio

Consideriamo il polinomio:

$$P(x)=2x^3-3x^2+4x-5$$

```python
def diretto(x):
    return 2*x**3 - 3*x**2 + 4*x - 5

print(diretto(2))               # valore calcolato 7
```

Per rappresentare un polinomio generico utilizziamo una lista di coefficienti in ordine crescente di grado. Per esempio per il polinomio precedente abbiamo: `[-5, 4, -3, 2]`. L'elemento di indice `i` moltiplica `x**i`.

```python
def valuta_diretto(c, x):
    return sum(ci * x**i for i, ci in enumerate(c))

c = [-5, 4, -3, 2]
print(valuta_diretto(c, 2))      # valore calcolato: 7
```

La valutazione diretta è leggibile e utile come riferimento per verificare altre implementazioni. Quando il grado cresce o il polinomio viene valutato molte volte, possiamo organizzare diversamente le operazioni.

## 3. Metodo di Horner

### 3.1 Riorganizzare il calcolo

Raccogliendo ripetutamente `x` si ottiene:

$$P(x)=((2x-3)x+4)x-5$$

```python
x = 2
p = ((2*x - 3)*x + 4)*x - 5
```

Per `x = 2`:

| Passaggio | Operazione | Risultato p |
|---|---|---:|
| Inizializzazione | coefficiente di grado massimo | 2 |
| 1 | 2 · 2 − 3 | 1 |
| 2 | 1 · 2 + 4 | 6 |
| 3 | 6 · 2 − 5 | 7 |

Ogni passaggio usa il risultato precedente. Non occorre calcolare separatamente le potenze.

### 3.2 Algoritmo generale di Horner

Per un polinomio di grado `n`, inizializza il risultato p con il coefficiente di grado massimo (quello che nel vettore si trova a destra). Percorre gli altri coefficienti dal grado più alto a quello più basso, moltiplicando il risultato per `x` e aggiungendo il coefficiente corrente.

```python
def horner(c, x):
    if len(c) == 0:
        raise ValueError("Lista dei coefficienti vuota")
    p = c[-1]                        # inizializza p con l'ultimo elemento della lista, coefficiente di grado massimo (2).
    for ci in reversed(c[:-1]):      # inserisce in ci tutti i coefficienti tranne l'ultimo ([-5, 4, -3]) partendo dal penultimo.
        p = p*x + ci
    return p

print(horner([-5, 4, -3, 2], 2))     # valore calcolato 7
```

I coefficienti mancanti devono essere rappresentati da zeri: `x**3 + 2` corrisponde a `[2, 0, 0, 1]`. Un polinomio costante ha una lista di un solo elemento.

### 3.3 Efficienza e correttezza

Horner richiede `n` moltiplicazioni e `n` addizioni per un polinomio di grado `n`: il costo aritmetico cresce linearmente con il grado. Una valutazione diretta che ricostruisce ogni potenza mediante moltiplicazioni ripetute richiede invece un numero quadratico di operazioni; altre implementazioni dirette possono riutilizzare le potenze e avere costo lineare.

Per il cubico dell'esempio, contando le potenze come moltiplicazioni ripetute e senza riutilizzarle, la forma diretta richiede 6 moltiplicazioni e 3 addizioni/sottrazioni; Horner ne richiede 3 e 3. L'operatore Python `**` non è necessariamente implementato in questo modo: il conteggio teorico non è una misura del tempo effettivo di esecuzione.

Le due forme sono matematicamente equivalenti. Con numeri floating point possono però produrre piccole differenze di arrotondamento. Per verificare automaticamente che horner e valuta_diretto diano lo stesso risultato per lo stesso polinomio su diversi valori di x, si può utilizzare un for che assegna a x i valori [-2, 0, 0.1, 1, 2]. Per ogni valore di x si controlla se i valori calcolati con horner(c, x) e con valuta_diretto(c, x) sono "identici" tollerando le piccole differenze di arrotondamento tipiche dei numeri in virgola mobile (isclose). La presenze di assert all'inizio dell'istruzione serve per segnalare un errore (AssertionError) se la discrepanza supera le soglie stabilite.

```python
from math import isclose

c = [-5, 4, -3, 2]
for x in [-2, 0, 0.1, 1, 2]:
    assert isclose(horner(c, x), valuta_diretto(c, x), rel_tol=1e-9, abs_tol=1e-12)
```

Questi test verificano alcuni casi, non dimostrano la correttezza per tutti gli ingressi.

**Quando scegliere Horner?** Quando il calcolo è polinomiale, specialmente se viene ripetuto molte volte. Per un'espressione molto semplice la forma diretta può essere altrettanto adeguata. Horner non è un algoritmo per trovare gli zeri.

## 4. Formulare un problema di ricerca degli zeri

Supponiamo di voler trovare il valore di `x` per cui `g(x)` raggiunge un obiettivo `T`.

$$g(x)=T \quad\Longleftrightarrow\quad f(x)=g(x)-T=0$$

La funzione `f` è chiamata **funzione residuo**. Un valore negativo indica che il risultato è inferiore all'obiettivo; uno positivo indica che lo supera.

Esempio indipendente dai problemi del laboratorio: trovare il valore positivo di `x` per cui `x**2` vale 2.

```python
def f(x):
    return x*x - 2
```

In questo esempio esiste una soluzione analitica, la radice quadrata di 2. La utilizziamo per capire e verificare un metodo numerico che sarà utile anche quando non disponiamo di una formula inversa semplice.

Supponiamo di voler risolvere:

$$2x^3 - 3x^2 + 4x - 5 = \cos(x)$$

Portando tutto a sinistra, la funzione residuo è:

$$f(x) = (2x^3 - 3x^2 + 4x - 5) - \cos(x)$$

Prima di scegliere il metodo, esploriamo la funzione con una tabella o un grafico e individuiamo un intervallo ammissibile. Un grafico suggerisce dove cercare, ma non garantisce da solo la presenza o l'assenza di uno zero.

## 5. Metodo di bisezione

### 5.1 Condizioni di applicabilità

Se `f` è continua nell'intervallo chiuso `[a,b]` e i valori agli estremi hanno segno opposto, esiste almeno uno zero interno. È la proprietà del valore intermedio. Se un estremo è già uno zero, possiamo restituirlo direttamente.

Il cambio di segno non garantisce l'unicità. La monotonia stretta è una condizione sufficiente per l'unicità, ma non è necessaria per applicare la bisezione.

Per `f(x)=x²−2`, scegliamo `[1,2]`: `f(1)=-1`, `f(2)=2`.

### 5.2 Dimezzare l'intervallo

Calcoliamo il punto medio `m=(a+b)/2`. Se `f(m)=0` abbiamo trovato uno zero; altrimenti conserviamo la metà dell'intervallo i cui estremi hanno segno opposto.

| Passaggio | a | b | m | f(m) | Intervallo conservato |
|---:|---:|---:|---:|---:|---|
| 1 | 1 | 2 | 1,5 | 0,25 | [1; 1,5] |
| 2 | 1 | 1,5 | 1,25 | −0,4375 | [1,25; 1,5] |
| 3 | 1,25 | 1,5 | 1,375 | −0,109375 | [1,375; 1,5] |
| 4 | 1,375 | 1,5 | 1,4375 | 0,06640625 | [1,375; 1,4375] |

```text
1                         1.5                        2
|--------------------------|--------------------------|
|==========================|                            1
             |=============|                            2
                    |======|                            3
                    |===|                               4
```

Il grafico schematico mostra gli intervalli conservati, non il valore della funzione. Per visualizzare anche la curva in Colab:

```python
import matplotlib.pyplot as plt
import numpy as np
x = np.linspace(1, 2, 200)
plt.plot(x, x*x - 2)
plt.axhline(0, color='black')
plt.axvspan(1.375, 1.4375, alpha=0.2)
plt.xlabel('x')
plt.ylabel('f(x)')
plt.grid()
plt.show()
```

### 5.3 Tolleranza e numero di iterazioni

Dopo `n` dimezzamenti, l'ampiezza dell'intervallo iniziale `L=b-a` diventa `L/2**n`. Se restituiamo il punto medio dell'intervallo finale, la distanza da almeno uno zero contenuto nell'intervallo è al massimo metà della sua ampiezza.

$$\text{errore massimo}\leq \frac{b-a}{2}$$

Qui `a` e `b` sono gli estremi finali. Per una tolleranza assoluta `eps` arrestiamo il procedimento quando `(b-a)/2 <= eps`.

Con intervallo iniziale `[1,2]` e tolleranza `0.01` bastano 6 dimezzamenti: la semilarghezza è `1/128 = 0.0078125`. La tolleranza ha la stessa unità della variabile cercata, non della funzione residuo.

### 5.4 Implementazione Python

```python
from math import isfinite

def bisezione(f, a, b, tolleranza, max_iter=100):
    if not all(isfinite(v) for v in (a, b, tolleranza)):
        raise ValueError("Estremi e tolleranza devono essere finiti")
    if a >= b or tolleranza <= 0 or max_iter < 0:  # si controllano l'intervallo, la tolleranza e il numero massimo di iterazioni
        raise ValueError("Intervallo, tolleranza o limite non validi")

    # si calcola la funzione agli estremi e si controlla che siano i valori siano finiti
    fa = f(a)
    fb = f(b)
    if not (isfinite(fa) and isfinite(fb)):
        raise ValueError("Funzione non finita agli estremi")

    # se la funzione agli estremi vale 0 la ricerca dello zero finisce qui
    if fa == 0:
        return a
    if fb == 0:
        return b
    # gli estremi devono soddisfare la condizione necessaria per applicare il teorema degli zeri
    if fa * fm > 0:
        raise ValueError("Nessun cambio di segno agli estremi")

    # metodo di bisezione
    n = 0
    while (b-a)/2 > tolleranza:
        if n >= max_iter:
            raise RuntimeError("Limite di iterazioni raggiunto")
        m = a + (b-a)/2
        if m == a or m == b:
            raise RuntimeError("Limite della precisione numerica")
        fm = f(m)
        if not isfinite(fm):
            raise ValueError("Funzione non finita")
        if fm == 0:
            return m
        if fa * fm > 0:
            a, fa = m, fm     #
        else:
            b, fb = m, fm
        n += 1
    return a + (b-a)/2

# calcoliamo lo zero di questa funzione $f(x) = x^2 - 2$, la cui radice è $\sqrt{2} \approx 1.4142135$
def f(x):
    return x**2 - 2

x = bisezione(f, 1, 2, 0.01)
print(x, f(x))          # valore di x  1.4140625, valore di f(x) -0.00042724609375

# L'algoritmo restituisce 1.4140625, che dista meno di 0.01 dalla radice reale (infatti $\frac{2 - 1}{2^7} = \frac{1}{128} = 0.0078125 \le 0.01$). In quel punto f(x) vale circa -0.000427, molto vicino a 0.
```

Nel Colab base estenderai questa interfaccia: restituirai una tripla `(x, numero_dimezzamenti, semilarghezza)` anziché il solo `x`. In caso di radice esatta, la semilarghezza restituita è zero. Nei Colab successivi riutilizza la versione del Colab base e accedi alla soluzione con `[0]`.

La funzione riceve un'altra funzione come parametro: per riutilizzare la bisezione non occorre modificare l'algoritmo, ma soltanto passare una diversa funzione residuo.

I controlli numerici non possono verificare automaticamente la continuità: questa è una responsabilità di chi sceglie il metodo. La versione didattica del Colab potrà esporre anche intervallo finale e numero di iterazioni.

## 6. Scelta, arresto e validazione

### 6.1 Scegliere lo strumento appropriato

| Situazione | Strumento da considerare |
|---|---|
| Valutazione di un polinomio | Diretta o Horner |
| Molte valutazioni polinomiali | Horner |
| Equazione facilmente invertibile | Soluzione analitica |
| Esplorazione approssimativa | Campionamento e grafico |
| Funzione continua con cambio di segno | Bisezione |
| Nessun cambio di segno | Ulteriore esplorazione |
| Funzione discontinua | Verificare altre condizioni o metodi |

Horner e bisezione sono complementari: se la funzione residuo contiene un polinomio, ogni valutazione effettuata dalla bisezione può utilizzare Horner.

**Due casi da non confondere:** `f(x)=(x-1)**2` ha uno zero in `[0,2]` pur avendo estremi dello stesso segno; una funzione che vale −1 per x negativo e +1 altrimenti cambia segno in `[-1,1]` ma non ha zeri. Nel secondo caso manca la continuità.

### 6.2 Verificare il risultato

- **Ammissibilità:** la soluzione appartiene al dominio dello scenario?
- **Precisione:** la semilarghezza finale rispetta la tolleranza richiesta?
- **Residuo:** sostituendo la soluzione nella funzione originale, quanto manca all'obiettivo?
- **Stabilità:** riducendo la tolleranza o il passo del simulatore, la conclusione cambia significativamente?
- **Plausibilità:** il risultato è coerente con unità, vincoli e andamento osservato?

Un residuo piccolo non garantisce da solo un piccolo errore sulla variabile cercata; viceversa, una tolleranza sulla variabile non garantisce un residuo piccolo in valore assoluto. Occorre interpretare entrambi rispetto al problema.

La precisione numerica non coincide con l'attendibilità del modello: un risultato con molte cifre decimali può essere ottenuto da dati sintetici o ipotesi semplificatrici. Nel riferire una conclusione, usa un arrotondamento coerente con il significato dei dati.

### 6.3 Scegliere e confrontare gli scenari

Prima di eseguire un confronto, indica quale parametro vuoi studiare, quali condizioni mantieni fisse, quali vincoli devono essere rispettati e quale risultato ti aspetti qualitativamente. Dopo il calcolo, verifica la previsione. Se cambi più parametri contemporaneamente, può diventare difficile attribuire la differenza osservata a uno solo di essi.

### 6.4 Schema operativo riutilizzabile

```text
Problema reale → Modello e scenario → Funzione da valutare
      → Eventuale residuo → Scelta del metodo
      → Calcolo → Validazione → Interpretazione
```

### 6.5 Autoverifica rapida

1. Quale lista di coefficienti rappresenta `3*x**2 - 2`? Quante moltiplicazioni richiede Horner?
2. Se vuoi trovare `x` per cui `g(x)=12`, quale funzione passi a un algoritmo di ricerca degli zeri?
3. Se gli estremi hanno lo stesso segno, puoi concludere che non esistono zeri?
4. Se l'intervallo finale è `[3.20, 3.22]`, quale punto restituisci e quale errore massimo puoi garantire?
5. Perché una soluzione molto precisa non dimostra che il modello rappresenti fedelmente la realtà?

**Soluzioni:** 1. `[-2,0,3]`, due moltiplicazioni. 2. `g(x)-12`. 3. No. 4. 3,21; errore massimo 0,01, sotto le ipotesi della bisezione. 5. La precisione riguarda il calcolo sul modello, non la validità delle ipotesi e dei dati.
