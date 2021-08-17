Un _tipo di dato astratto_ o **ADT** (**A**bstract **D**ata **T**ype) è un tipo di dato che viene definito distinguendo la sua _interfaccia_, ovvero le operazioni che vengono fornite per la manipolazione del dato, e la sua implementazione interna, ovvero il modo in cui le informazioni di stato sono conservate. La conseguente inaccessibilità dell'implementazione viene spesso identificata con l'espressione **incapsulamento** (_information hiding_).

La **pila** e la **coda** sono due esempi di ADT. Sono un insieme ordinato di **dati di tipo uguale**, in cui è possibile effettuare operazioni di inserimento e di estrazione. Per questo, vengono, di solito, implementate mediante l'utilizzo di un array e di un indice che ne definisce lo stato corrente, ovvero l'indice dell'ultimo elemento inserito.

```
  0      pos    DIM-1   
+---+---+---+---+---+
| 1 | 2 | 3 |   |   |
+---+---+---+---+---+
```

## Pila
La _pila_ segue la regola di accesso **LIFO** (**L**ast **I**n **F**irst **O**ut), in cui l’ultimo dato inserito è il primo ad essere estratto. Le operazioni che modificano lo stato della pila sono:

- `push`: per inserire un elemento in pila

- `pop`: per estrarre l'ultimo elemento dalla pila

#### Implementazione

```c
#include <stdio.h>

#define DIM 5

typedef int T;

typedef struct {
  int pos;
  T stack[DIM];
} pila;

void init(pila *p){
  (*p).pos = -1;
}

int empty(pila *p){
  if ((*p).pos == -1) return 1;
  return 0;
}

int full(pila *p){
  if ((*p).pos == DIM - 1) return 1;
  return 0;
}

int push(pila *p, T elem){
  if (full(p)) return 0;
  (*p).stack[++(*p).pos] = elem;
  return 1;
}

int pop(pila *p, T *elem){
  if (empty(p)) return 0;
  *elem = (*p).stack[(*p).pos--];
  return 1;
}

void stampa(pila *p){
  for (int i = (*p).pos; i >= 0; i--){
    printf("%d: %d\n", i, (*p).stack[i]);
  }
}
```

## Coda
La _coda_ segue la regola di accesso **FIFO** (**F**irst **I**n **F**irst **O**ut), in cui il primo dato inserito è il primo ad essere estratto. Le operazioni che modificano lo stato della coda sono:

- `enqueue`: per inserire un elemento in coda

- `dequeue`: per estrarre il primo elemento dalla coda

#### Implementazione

```c
#include <stdio.h>

#define DIM 5

typedef int T;

typedef struct {
  int pos;
  T stack[DIM];
} coda;

void init(coda *c){
  (*c).pos = -1;
}

int empty(coda *c){
  if ((*c).pos == -1) return 1;
  return 0;
}

int full(coda *c){
  if ((*c).pos == DIM - 1) return 1;
  return 0;
}

int enqueue(coda *c, T elem){
  if (full(c)) return 0;
  (*c).stack[++(*c).pos] = elem;
  return 1;
}

int dequeue(coda *c, T *elem){
  if (empty(c)) return 0;
  *elem = (*c).stack[0];
  for (int i = 0; i < (*c).pos; i++){
    (*c).stack[i] = (*c).stack[i+1];
  }
  (*c).pos--;
  return 1;
}

void stampa(coda *c){
  for (int i = (*c).pos; i >= 0; i--){
    printf("%d: %d\n", i, (*c).stack[i]);
  }
}
```

