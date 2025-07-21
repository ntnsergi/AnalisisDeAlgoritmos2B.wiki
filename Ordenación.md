## Ordenamiento por fusión
```java 
import java.util.Arrays;

public class OrdenarPorFusion {

    // Procedimiento auxiliar para ordenar por inserción para subarreglos pequeños
    private static void insertionSort(int[] T, int inicio, int fin) {
        for (int i = inicio + 1; i <= fin; i++) {
            int clave = T[i];
            int j = i - 1;
            while (j >= inicio && T[j] > clave) {
                T[j + 1] = T[j];
                j--;
            }
            T[j + 1] = clave;
        }
    }

    public static void ordenarPorFusion(int[] T) {
        ordenarPorFusion(T, 0, T.length - 1);
    }

    private static void ordenarPorFusion(int[] T, int inicio, int fin) {
        int n = fin - inicio + 1;

        if (n <= 7) { // "si n es suficientemente pequeño" - un umbral común es 7-15
            insertionSort(T, inicio, fin);
            return;
        }

        int medio = inicio + (fin - inicio) / 2;

        int[] U = Arrays.copyOfRange(T, inicio, medio + 1);
        int[] V = Arrays.copyOfRange(T, medio + 1, fin + 1);

        ordenarPorFusion(U, 0, U.length - 1);
        ordenarPorFusion(V, 0, V.length - 1);

        fusionar(U, V, T, inicio);
    }

    private static void fusionar(int[] U, int[] V, int[] T, int inicioOriginal) {
        int i = 0; // Índice para U
        int j = 0; // Índice para V
        int k = inicioOriginal; // Índice para T

        // Añadir centinelas (valores infinitos) para simplificar la lógica del bucle
        int[] U_con_centinela = Arrays.copyOf(U, U.length + 1);
        U_con_centinela[U.length] = Integer.MAX_VALUE;

        int[] V_con_centinela = Arrays.copyOf(V, V.length + 1);
        V_con_centinela[V.length] = Integer.MAX_VALUE;

        int totalElementos = U.length + V.length;

        for (int count = 0; count < totalElementos; count++) {
            if (U_con_centinela[i] <= V_con_centinela[j]) {
                T[k] = U_con_centinela[i];
                i++;
            } else {
                T[k] = V_con_centinela[j];
                j++;
            }
            k++;
        }
    }

    public static void main(String[] args) {}
}
``` 

Prueba de escritorio: 
<img width="702" height="787" alt="image" src="https://github.com/user-attachments/assets/054ff8ef-1885-4341-9b26-1af2df8ed4be" />

<img width="728" height="360" alt="image" src="https://github.com/user-attachments/assets/bf0d0782-5df0-4caa-a76d-b99606185ab3" />

### Algoritmo de MERGE-SORT
```java
import java.util.Arrays;

public class MergeSortAlgorithm {

    public static void mergeSort(int[] A, int p, int r) {
        if (p < r) {
            int q = (p + r) / 2;
            mergeSort(A, p, q);
            mergeSort(A, q + 1, r);
            merge(A, p, q, r);
        }
    }

    private static void merge(int[] A, int p, int q, int r) {
        int n1 = q - p + 1;
        int n2 = r - q;

        int[] L = new int[n1];
        int[] R = new int[n2];

        for (int i = 0; i < n1; i++) {
            L[i] = A[p + i];
        }
        for (int j = 0; j < n2; j++) {
            R[j] = A[q + 1 + j];
        }

        int i = 0;
        int j = 0;
        int k = p;

        while (i < n1 && j < n2) {
            if (L[i] <= R[j]) {
                A[k] = L[i];
                i++;
            } else {
                A[k] = R[j];
                j++;
            }
            k++;
        }

        while (i < n1) {
            A[k] = L[i];
            i++;
            k++;
        }

        while (j < n2) {
            A[k] = R[j];
            j++;
            k++;
        }
    }

    public static void main(String[] args) {
    }
}
```
Prueba de escritorio: 
<img width="721" height="704" alt="image" src="https://github.com/user-attachments/assets/247e3229-a00e-45bd-b846-0dfc2fdfb07e" />
<img width="623" height="772" alt="image" src="https://github.com/user-attachments/assets/e131265e-925e-4ac9-9840-8a630a94cac7" />

### Ordenación rápida (Quicksort)
```java
public static void quicksort(int[] T, int i, int j) {
        if (j - i <= 7) { // "si j - i es suficientemente pequeño entonces insertar(T[i..j])"
            insertionSort(T, i, j);
        } else {
            int l = pivote(T, i, j);
            quicksort(T, i, l - 1);
            quicksort(T, l + 1, j);
        }
    }

    private static int pivote(int[] T, int i, int j) {
        int p = T[i];
        int k = i;
        int l = j + 1;

        while (true) {
            do {
                k++;
            } while (k <= j && T[k] <= p);

            do {
                l--;
            } while (T[l] > p);

            if (k < l) {
                // intercambiar T[k] y T[l]
                int temp = T[k];
                T[k] = T[l];
                T[l] = temp;
            } else {
                break;
            }
        }
        // intercambiar T[i] y T[l]
        int temp = T[i];
        T[i] = T[l];
        T[l] = temp;
        
        return l; // Retorna la posición final del pivote
    }

```
Prueba de escritorio:
<img width="671" height="784" alt="image" src="https://github.com/user-attachments/assets/f1f55ea7-b6c0-43e1-8b55-469f9661fcdc" />
<img width="713" height="754" alt="image" src="https://github.com/user-attachments/assets/1de0e79a-5350-4fa6-ac36-39b3d03d0264" />

