Come abbiamo visto, un oggetto è memorizzato in un gruppo di celle di memoria. Esistono, però, tre tipi di memoria:

- **memoria statica** dove vengono allocate le variabili globali

- **stack** usata per memorizzare i _record di attivazione_ delle funzioni. Un record di attivazione è costituito da: (i) l' indirizzo di ritorno, (ii) i parametri della funzione, (iii) le variabili locali della funzione

- **memoria dinamica** (o **heap**) che consente di allocare spazi di memoria la cui dimensione si conosce solo in fase di esecuzione

In C, l'allocazione nella memoria heap e la sua liberazione sono espliciti, cioè si usano apposite chiamate a funzioni.
La libreria `stdlib.h` mette a disposizione due funzioni per allocare e deallocare _dinamicamente_ spazio di memoria:

- `void* malloc(size_t size)`: alloca spazio di memoria restituendo un puntatore al primo byte allocato. In caso di fallimento restituisce `NULL`. Il parametro `size` specifica il numero di bytes da allocare.

- `void free(void *p)`: dealloca spazio di memoria precedentemente allocato con la `malloc`. Il parametro `p` specifica l’indirizzo del primo byte di memoria del blocco da liberare

NOTA: La memoria allocata va sempre liberata una volta terminato il suo uso. Ad ogni `malloc` corrisponde una `free`.

Esempio:

```c
#include <stdio.h>
#include <stdlib.h>

int main(){
  int dim;
  scanf("%d", &dim);
  int *arr = malloc(sizeof(int) * dim);
  if (arr != NULL){
    // spazio allocato
    for (int i = 0; i < dim; i++){
      scanf("%d", &arr[i]);
    }
    free(arr);
  }
}
```

Per allocare dinamicamente un array multidimensionale è utile far riferimento alla figura riportata qui sotto:

```
 mat
+---+    +---+    +---+---+---+---+
|   | -> |   | -> |   |   |   |   |
+---+    +---+    +---+---+---+---+
         |   | -> |   |   |   |   |
         +---+    +---+---+---+---+
         |   | -> |   |   |   |   |
         +---+    +---+---+---+---+
```

In questo esempio, per semplicità, si vuole allocare dinamicamente una matrice di interi.

1. Prima di tutto dobbiamo allocare un array di puntatori a interi di dimensione pari al numero di righe.

2. Ogni elemento di questo array, è un puntatore che punta ad un array di interi di dimensione pari al numero di colonne, anch'esso allocato dinamicamente.

Esempio:

```c
#include <stdlib.h>

int main(){
  int n, m;
  scanf("%d", &n);                             // numero di righe
  scanf("%d", &m);                             // numero di colonne
  int **mat = (int**)malloc(sizeof(int*) * n); // passo 1
  for (int i = 0; i < n; i++){
    mat[i] = (int*)malloc(sizeof(int) * m);    // passo 2
  }
}
```

Per deallocate lo spazio occupato dalla matrice è necessario procedere in modo contrario:

1. Si dealloca ogni array puntato da ciascun elemento contenuto nell'array di puntatori

2. Si dealloca l'array di puntatori

Esempio (continuo dell'esempio precedente):

```c
for (int i = 0; i < n; i++){
  free(mat[i]);              // passo 1
}
free(mat);                   // passo 2
```

