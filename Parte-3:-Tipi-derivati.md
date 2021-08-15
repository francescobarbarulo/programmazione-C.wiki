I tipi derivati sono ottenuti a partire dai tipi predefiniti:

- puntatori (`*`)

- array (`[]`)

- strutture (`struct`)

## Puntatori

Un puntatore è un oggetto il cui valore rappresenta l'indirizzo di un altro oggetto o di una funzione.
Il tipo del puntatore identifica il tipo dell'oggetto o della funzione da esso puntati.

Esempio:

```c
char a = 'a', b = 'b';
char *p = &a, *q = &b;      // operatore indirizzo
p = q;
printf("%c\t%c\n", a, b);   // a  b 

*p = *q;                    // operatore di indirezione
printf("%c\t%c\n", a, b);   // b  b
```

Un puntatore può costituire un argomento di una funzione: nel corpo della funzione, per mezzo di indirezioni, si possono modificare gli oggetti puntati.

Esempio:

```c
void scambia(int *a, int *b){
  int c = *a;
  *a = *b;
  *b = c;
}

int main(){
  int i = 2, j = 3;
  scambia(&i, &j);
  printf("%d\t%d\n", i, j); // 3  2
}
```


## Array

Un array di dimensione _n_ è una n-upla ordinata di elementi dello **stesso tipo**, ai quali ci si riferisce mediante un indice, che rappresenta la loro posizione all'interno dell'array.

La dichiarazione di un array deve specificare la grandezza della dimensione, che può essere omessa se inizializzato.

Esempio:

```c
int a[] = {0, 1, 2, 3};   // array di 4 elementi
int b[6] = {0, 1, 2, 3};  // array di N elementi
```

Se non specificata, la dimensione può essere ricavata facendo uso dell'operatore `sizeof`, che restituisce il numero di bytes occupati in memoria.

Esempio:

```c
printf("Dimensione array: %lu\t%lu\n", sizeof a, sizeof b); // Dimensione array: 16 24
                                                            
int numero_elementi_a = sizeof a/sizeof(int);
int numero_elementi_b = sizeof b/sizeof(int);
printf("Numero di elementi: %d\t%d\n", numero_elementi_a, numero_elementi_b);

for (int i = 0; i < numero_elementi_a; i++){
  printf("%d\t", a[i]);   // operatore di selezione con indice
}
```

Operazioni aritmetiche (`a + b`), di confronto (`a == b`) e di assegnamento (`a = b`) **non** sono permesse.

NOTA: L'identificatore dell'array identifica l'indirizzo del primo elemento dell'array (`a` rappresenta `&a[0]`).

### Array e puntatori

L'**aritmetica dei puntatori** permette di calcolare indirizzi con la seguente regola:

> Se `p` rappresenta un valore indirizzo di un oggetto di tipo _T_ e _i_ è un intero, allora l'espressione `p+i` rappresenta l'indirizzo di un oggetto, sempre di tipo _T_, che si trova in memoria dopo _i_ posizioni.

NOTA: Se `p` ha come valore _addr_ e _T_ occupa _n_ locazioni di memoria, l'espressione `p+i` ha come valore _addr+n*i_.

L'artimetica dei puntatori si utilizza quando si hanno degli oggetti dello stesso tipo in posizioni adiacenti in memoria (array).

Esempio:

```c
int v[4];
int *p = v;
for (int i = 0; i < 4; i++){
  *(p+i) = i*i;
}
```

### Array e funzioni

Un vettore come argomento formale di una funzione può essere dichiarato nei due seguenti modi equivalenti:

- `void fun(int v[], int n)`

- `void fun(int *v, int n)`

NOTA: Nella funzione, `sizeof v` non restituisce il numero di bytes occupati dal vettore, ma quelli occupati dal puntatore.
Di solito, viene passata esplicitamente anche la dimensione (`n`).

L'array può essere passato come _riferimento_ nei due seguenti modi equivalenti:

- `fun(b, 6)`;

- `fun(&b[0], 6)`;


## Array multidimensionali

La dichiarazione di un vettore a più dimensioni deve specificare la grandezza di tutte le dimensioni, o di tutte le dimensioni tranne la prima se inizializzato.

La dichiarazione di un array a più dimensioni come argomento formale deve specificare la grandezza di tutte le dimensioni tranne la prima.

Esempio:

```c
void stampa(int m[][3], int r, int c){
  for (int i = 0; i < r; i++){
    for (int j = 0; j < c; j++){
      printf("%d\t", m[i][j]);
    }
    printf("\n");
  }
}

int main(){
  int m1[2][3] = {1, 2, 3, 4, 5, 6};    // anche: int m1[][3]
  int m2[][3] = {{1, 2, 3}, {4, 5, 6}};
  stampa(m1, 2, 3);
}
```

Gli array multidimensionali possono essere passati anche come argomento mediante l'utilizzo di puntatori. In questo caso è necessario utilizzare l'aritmetica dei puntatori.

Esempio:

```c
void inizializza(int *m, int r, int c){
  for (int i = 0; i < r; i++){
    for (int j = 0; j < c; j++){
      *(m + i*c + j) = i + j;
    }
  }
}

int main(){
  int mat[2][3];
  inizializza((int*)mat, 2, 3); // anche: &mat[0][0] o mat[0]
}
```

## Stringhe

In C non esiste il tipo stringa. L'oggetto stringa è un array di caratteri in cui è memorizzata una stringa (un carattere per elemento) e il carattere nullo (`'\0'`) finale.

La libreria `string.h` contiene alcune funzioni utili per manipolare le stringhe, tra cui `int strlen(const char*)`, che restituisce la lunghezza della stringa passata come argomento (NOTA: il valore restituito è inferiore di 1 al numero di caratteri effettivi, perché il carattere nullo non viene contato).

Esempio:

```c
char s1[] = "ciao";            // inizializzazione
printf("%lu\n", sizeof s1);    // 5
printf("%lu\n", strlen(s1));   // 4

char s2[6];
s2 = "ciao";                   // ERRORE: Assegnamento tra array
```

Per leggere una stringa da tastiera è possibile usare `scanf()` con il simbolo `%s`.

Esempio:

```c
char nome[20];
scanf("%s", nome);
printf("%s\n", nome);
```

### Stringhe e puntatori

Un oggetto stringa può essere rappresentato anche con puntatore a caratteri.

Esempio:

```c
char *s3 = "Firenze";
char *s4 = "Pisa";
s4 = s3;              // OK: Assegnamento tra puntatori
printf("%s\n", s3);   // Firenze
printf("%s\n", s4);   // Firenze
```

## Strutture

Una struttura rappresenta una collezione di informazioni su un dato oggetto.

È formata da elementi, detti **membri** (o **campi**), ciascuno dei quali ha uno specifico tipo e uno specifico nome, e contiene una data informazione.

Esempio:

```c
struct punto {
  double x;
  double y;
};

int main(){
  struct punto p;
}
```

Per semplificare la dichiarazioni di oggetti di tipo struttura, di solito, si definisce un alias per il tipo di dato mediante la parola chiave `typedef`.
L'esempio precedente è equivalente al seguente:

```c
typedef struct {
  double x;
  double y;
} punto;

int main(){
  punto p;
}
```

Esempio:

```c
int main(){
  punto p1 = {0.0, 1.0};  // inizializzazione
  p1.x = 2.0;             // selettore di membro

  punto *p2 = &p1;
  printf("<%f, %f>\n", (*p2).x, (*p2).y); // anche: p2->x, p2->y

  punto p3 = p1;          // copia membro a membro
  // if (p3 != p1)        ERRORE: Non sono definite operazioni di confronto
}
```