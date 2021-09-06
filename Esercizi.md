### Esercizio 1

Scrivere una funzione che, prendendo come parametro un array di _n_ interi positivi, restituisce `1` se 10 è ocntenuto nell'array, `0` altrimenti. Implementare questa funzione in 3 versioni differenti:

- `int cerca10for(int v[], int n)` usando il ciclo `for`
- `int cerca10while(int v[], int n)` usando il costrutto `while`
- `int cerca10ric(int v[], int n)` usando la ricorsione

Testare la soluzione con un array `a = [7,2,5,4]` dove la funzione deve restituire `0`

Testare la soluzione con un array `a = [7,10,5,4]` dove la funzione deve restituire `1`

###  Esercizio 2

Scrivere un programma che gestisce conti bancari. Ogni conto bancario è caratterizzato da un `numeroConto`, `intestatario` e `saldo`. Su questo conto è possibile eseguire operazioni di prelevamento, deposito e trasferimento (quest'ultimo tra due conti bancari). Prelevamento e trasferimento vanno a buon fine se ci sono abbastanza soldi (`saldo`) sul conto.

Per darti un'idea, nel `main` deve essere possibile esegiure le seguenti operazioni:

```c
int main(){
  ContoBancario c1 = {1, "Alice", 100.0};
  ContoBancario c2 = {2, "Bob", 50.0};
  preleva(&c1, 30.0); 	       // preleva 30 da c1
  deposita(&c2, 10.0); 	       // deposita 10 in c2
  trasferisci(&c1, &c2, 20.0); // trasferisci 20 da c1 a c2
  visualizzaConto(&c1);	       // Numero conto: 1\nIntestatario: Federica\nSaldo: 50.0
}
```

**Suggerimento**: Implementare `ContoBancario` con una struttura

### Esercizio 3

Dato un array di dimensione _n_, scrivere una funzione che estende l'array raddoppiando la sua dimensione. Gli elementi in posizione _n+i_ dovranno assumere valore uguale al quadrato degli elementi in posizione _i_.

Esempio:

```c
int main(){
  int n = 4;
  int v[] = {1, 2, 3, 4};
  stampa(v, n);
  int *vRaddoppiato = raddoppia(v, n);
  stampa(vRaddoppiato, n*2); // 1 2 3 4 1 4 9 16
  free(vRaddoppiato);
}
```

### Esercizio 4

Visualizzare a video un quadrato di dimensione _n>3_ nel seguente modo:

```c
int main(){
  int n = 4;
  visualizzaQuadrato(n);
}
// output:
// + + + +
// + o o +
// + o o +
// + + + +
```

### Esercizio 5

Dato una stringa, scrivere una funzione che la **modifichi** rendendo la seconda parte della stringa speculare alla prima rendendola palindroma.

Esempio:

```c
int main(){
  char s[] = "bymeacoffe";
  stringaSpeculare(s);
  printf("%s\n", s); // bymeaaemyb
}
```

### Esercizio 6

Scrivere una funzione ricorsiva che calcoli la somma dei primi _n_ interi **positivi** multipli di _k_.

Esempio:

```c
int main(){
  int n = 5;
  int k = 3;
  printf("%d\n", sommaNInteriMultipliDiK(n, k)); // 45 = 3 + 6 + 9 + 12 + 15
}
```
