
Il linguaggio C è un tipo di linguaggio **compilato**, ovvero viene prima tradotto (**compilato**) in una forma comprensibile (**binario**) al processore, e poi eseguito.

Il programmatore deve:

1. Scrivere il codice sorgente;

2. Compilarlo tramite `gcc file_sorgente.c`;

3. Eseguire il file binario generato allo step 2 (default `./a.out`).

Il più semplice programma in C è il seguente:

```c
int main(){}
```

Il `main` costituisce il punto di ingresso di un programma C. Il _corpo_, compreso tra `{}`, contiene le varie istruzioni che vengono eseguite in ordine, una dopo l'altra, all'avvio del programma. Il programma termina quando l'ultima istruzione è stata eseguita.

Proviamo a scrivere qualcosa di più interessante:

```c
#include <stdio.h> /* printf, scanf, NULL */

int main(){
  printf("Hello World!\n");
  return 0;
}
```

Il linguaggio C, come altri linguaggi, ha a disposizione una serie di **librerie** che possono essere _incluse_ all'interno del codice mediante la direttiva `#include`. In questo caso, la `#include` copia il contenuto del file `stdio.h`, localizzato da qualche parte nel sistema operativo, e lo incolla al posto della `#include`. 
Le librerie contengono al loro interno definizioni di funzioni utili al programmatore come la funzione `printf()`, utile per stampare a video.

NOTA: ogni istruzione deve terminare con il carattere `;`.

## Oggetti

Un oggetto è un gruppo di celle di memoria che vengono considerate dal programmatore come un'unica cella informativa.
Un oggetto è caratterizzato da:

- **indirizzo** della prima cella

- **valore** rappresentato dal contenuto delle celle

Inoltre a ogni oggetto è associato un **tipo** che permette di rilevare in maniera automatica valori che non siano compresi nell'insieme di definizione e operazioni non consentite.

## Tipi e Variabili

Il linguaggio C è un tipo di linguaggio **fortemente tipizzato**: il programmatore è tenuto a specificare il tipo di ogni elemento sintattico che durante l'esecuzione denota un valore (es. una variabile), e il linguaggio garantisce che tale valore sia utilizzato in modo coerente con il tipo specificato.

I tipi si distinguono in _fondamentali_ (predefiniti e enumerazione) e _derivati_ (ottenuti a partire dai predefiniti).

La **dichiarazione** di una variabile è `tipo nome_variabile` dove:

- **tipo** può essere `int` (intero), `char` (carattere), `float` e `double` (reale)

- **nome variabile** è specificata dal programmatore

Per esempio:

```c
int a;
```

`a` è una variabile di nome _a_ di tipo intero. Per **assegnare** un valore ad `a`:

```c
a = 5;
```

Il nome a sinistra dell'operatore di assegnamento individua una variabile (_lvalue_), l'espressione a destra dell'operatore assegnamento rappresenta un valore (_rvalue_).

**NOTA**: In C, il tipo _booleano_ (`true`/`false`) viene rappresentato da un valore di tipo intero: `0` (_false_), `non-zero` (_true_).

## Operatori aritmetici

| Nome operatore | Sintassi |
| --- | --- |
| Addizione | `a + b` |
| Sottrazione | `a - b ` |
| Moltiplicazione | `a * b` |
| Divisione | `a / b` |
| Modulo (Resto) | `a % b` |
| Incremento | `a++` o `++a` |
| Decremento | `a--` o `--a` |

## Operatori di confronto

I tipi aritmetici possono utilizzare gli operatori di confronto, che si dividono in:

- operatori di uguaglianza (`==` e `!=`)
- operatori di relazione

I primi hanno una precedenza più bassa degli altri.

| Nome operatore | Sintassi |
| --- | --- |
| Uguale a | `a == b` |
| Diverso da | `a != b ` |
| Maggiore di | `a > b` |
| Minore di | `a < b` |
| Maggiore o uguale a | `a >= b` |
| Minore o uguale a | `a <= b` |

Il risultato vale `zero` se la condizione espressa dall'operatore non è verificata (_false_), `non-zero` altrimenti (_true_).

## Operatori logici

| Nome operatore | Sintassi |
| --- | --- |
| Negazione (NOT) | `!a` |
| AND logico | `a && b ` |
| OR logico | `a \|\| b` |


## Input/Output

Le funzioni utili per la gestione di input e output sono contenute nella libreria `stdio.h` (**st**an**d**ard **i**nput and **o**utput).
La stampa a video di qualsiasi oggetto viene effettuata tramite la `printf`. Il primo parametro specifica il formato della stringa che include dei segnaposto per le variabili da stampare. I segnaposto vengono rimpiazzati dai valori degli argomenti specificati successivamente.

La lettura da tastiera viene effettuata tramite la funzione `scanf`. Il primo parametro specifica, mediante dei segnaposto, il tipo di oggetto che deve essere letto. L'oggetto viene memorizzato nelle locazioni di memoria specificate dagli argomenti successivi.
Quando viene chiamata la funzione `scanf`, il programma si arresta in attesa di dati fino a quando non viene battuto il tasto invio.

I segnaposto più comuni sono:

- `%d` stampa l'argomento come intero;

- `%c` stampa l'argomento come carattere;

- `%s` tratta l'argomento come puntatore a stringa;

- `%p` stampa l'argomento come indirizzo di memoria.

Esempio:

```c
char c;
do {
  scanf("%c", &c);
  printf("%c", c);
} while (c != '.');
```

## Istruzioni strutturate

Le istruzioni strutturate consentono di specificare azioni complesse per mezzo di delimitatori `{}`.

### Istruzioni condizionali

#### If

```c
if (condizione) {
  ...
}
else if (condizione) {
  ...
}
else {
  ...
}
```

#### Switch

```c
switch (espressione){
  case espressione_costante:
    ...
    break;
  default:
    ...
}
```

- _espressione_: costituita da una variabile a valori discreti

- _espressione\_costante_: individua una delle alternative e il valore deve essere del tipo del risultato dell'_espressione_.

### Istruzioni ripetitive

#### While

```c
while (condizione){
  ...
}
```

Esempio:

```c
int n = 5;
while (n > 0){
  printf("*");
  n--;
}
```

#### Do-while

```c
do {
  ...
} while(condizione)
```

1. Viene eseguita l'istruzione racchiusa nel corpo del `do`

2. Viene valutata l'espressione

3. Se l'espressione risulta vera, l'istruzione `do` viene ripetuta; se risulta falsa termina

NOTA: il corpo dell'istruzione `do` viene eseguito almeno una volta, prima della valutazione della condizione di terminazione.

Esempio:

```c
int n = 5;
do {
  printf("*");
  n--;
} while (n > 0);
```

Se `n = 0`, il carattere `*` viene stampato almeno una volta.

#### For

```c
for (inizializzazione; condizione; passo){
  ...
}
```

L'istruzione `for` viene eseguita come se fosse scritta nel seguente modo:

```c
inizializzazione;
while (condizione){
  ...
  passo;
}
```

Esempio:

```c
for (int i = n; i > 0; i--){
  printf("*");
}
```

oppure

```c
for (int i = 0; i < n; i++){
  printf("*");
}
```

## Istruzioni di salto

### Break

L'istruzione `break` provoca un salto all'istruzione immediatamente successiva al **corpo** del ciclo che la contiente:

```c
while(...){
  ...
  break;
  ...
}
// sono qui
```

### Continue

L'istruzione `continue` provoca la terminazione di un'**iterazione** del ciclo che la contiene e salta alla parte del ciclo che valuta di nuovo la condizione di controllo:

```c
while(...){
  ...
  continue;
  ...
  // sono qui
}
```