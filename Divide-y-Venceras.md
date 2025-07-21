## Ejemplo con una multiplicación:

<img width="669" height="784" alt="image" src="https://github.com/user-attachments/assets/fb472ee3-3ec9-4297-86e4-98826e99a31d" />

## Búsqueda Binaria 
### Complejidad y eficiencia 
Mejor caso 
* El elemento buscado esta en el centro, solo se realiza una comparación. 
Peor caso
* El elemento a encontrar esta en una de las dos esquinas del arreglo. 

La velocidad de ejecución depende logarítmicamente del tamaño del arreglo 

### Algoritmo BusquedaBin y BinRec 
```java
public class BusquedaBinaria {

    public static int BinRec(int [] T, int i, int j, int x) {
        if (i == j) {
            return i;
        }
        int k = (i + j) / 2;
        if (x <= T[k]) {
            return BinRec(T, i, k, x);
        } else {
            return BinRec(T, k + 1, j, x);
        }
    }

    public static int BusquedaBin(int[] T, int x) {
        int n = T.length;
        if (n == 0 || x > T[n - 1]) {
            return n + 1;
        } else {
            return BinRec(T, 0, n, x);
        }
    }
}
```
Prueba de escritorio: 

<img width="724" height="621" alt="image" src="https://github.com/user-attachments/assets/af81af45-09a5-4565-88c3-0427b6cf972e" />

### Algortimo BinIter
```java
public static int BinIter(int [] T, int x) {
        int n = T.length;
        if (x > T[n - 1]) {
            return n + 1;
        }
        int i = 0;
        int j = n;
        while (i < j) {
            int k = (i + j) / 2;
            if (x <= T[k]) {
                j = k;
            } else {
                i = k + 1;
            }
        }
        return i;
    }
```

Prueba de escritorio: 

<img width="441" height="317" alt="image" src="https://github.com/user-attachments/assets/c3349bd6-9abe-4b55-b106-b225abb8c6f5" />
