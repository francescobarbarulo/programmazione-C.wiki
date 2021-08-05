## Concetto di funzione

Una funzione è un blocco di codice riutilizzabile che può essere **chiamato/invocato** dal `main` o da un'altra funzione.
Una funzione deve essere **dichiarata** prima di essere utilizzata e può essere **definita** in un secondo momento.
Le funzioni possono **ritornare** un oggetto, il quale può essere assegnato ad una variabile.

La dichiarazione/definizione comprende:

1. **tipo** dell'oggetto ritornato (`void` se non ritorna niente)

2. **nome** della funzione

3. una serie di **argomenti formali**

```c
tipo_ritorno nome_funzione(tipo1, ..., tipoN); // dichiarazione

int main(){
  ...
  nome_funzione(param1, ..., paramN); // chiamata
  ...
}

// definizione
tipo_ritorno nome_funzione(tipo1 arg1, ..., tipoN argN){
  ...
}
```

Esempio:

```c
int potenza(int base, int esponente){
  int r = 1;
  for (int i = 0; i < esponente; i++){
    r *= base;
  }
  return r;
}

int main(){
  int a = 3, b = 2;
  int a_elevato_b = potenza(a, b);
  int b_elevato_a = potenza(b, a);
  printf("a^b = %d\nb^a = %d\n", a_elevato_b, b_elevato_a);
}
```

Le variabili definite in una funzione si dicono _locali_ alla funzione e sono **visibili** (utilizzabili) solo nella funzione in cui sono definite.

Alla chiamata:

1. gli argomenti formali e le variabili locali vengono allocati in memoria;

2. gli argomenti formali vengono inizializzati con i valori degli argomenti attuali (passaggio per valore);

3. gli argomenti formali e le variabili locali vengono utilizzati per le dovute elaborazioni;

4. al termine della funzione, essi vengono deallocati, e la memoria da essi occupata viene resa disponibile per altri usi.

Quando una funzione viene invocata, un'**istanza** di funzione viene creata in memoria. 
L'istanza ha un tempo di vita pari al tempo di esecuzione della funzione.

### Funzione ricorsiva

Una funzione si dice _ricorsiva_ quando invoca se stessa.
È naturale quando il problema risulta formulato in maniera ricorsiva.

Esempio:

```c
int fattoriale(int n){
  if (n == 0) return 1;     // caso base
  return n*fattoriale(n-1)  // passo ricorsivo
}
```

- individuazione di uno o più **casi base** nei quali termina la successione delle chiamate ricorsive;

- definizione di uno o, condizionatamente, di più **passi ricorsivi**;

- la ricorsione è controllata dal valore di un **argomento di controllo**, in base al quale si sceglie se si tratta di un vaso base o di un passo ricorsivo;

- in un passo ricorsivo, la funzione viene chiamata nuovamente passandole un nuovo valore dell'argomento di controllo.

NOTA: ogni funzione può essere formulata sia in maniera ricorsiva che in maniera iterativa.
Spesso, la formulazione iterativa è più conveniente in termini di tempo di esecuzione e di occupazione di memoria.

Esempio:

```c
// output
// ***
// **
// *

// iterativa
void stampaTriangolo(int n){
  for (int i = 0; i < n; i++){
    for (int j = i; j < n; j++){
      printf("*");
    }
    printf("\n");
  }
}

// ricorsiva
void stampaTriangolo(int n){
  if (n == 0) return;
  for (int i = 0; i < n; i++){
    printf("*");
  }
  printf("\n");
  stampaTriangolo(n-1);
}
```