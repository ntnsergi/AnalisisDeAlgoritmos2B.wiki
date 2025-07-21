## Árbol de recubrimiento mínimo 
El costo de un árbol de cubrimiento esta determinado por la suma de los costos de las aristas del propio árbol. 

## Grafo
Llamamos grafo a un conjunto de nodos o vértices que pueden estar o no conectados por líneas que denominamos como aristas.
Cada vértice del grafo se identifica con una etiqueta numérica o alfanumérica que lo diferencia de todos los demás. 

### Existen diferentes tipos de grafos 
1. Grafos conexos y no conexos 
2. Grafos dirigidos y no dirigidos 
3. El camino entre dos vértices
4. Grafos ponderados 
5. Vértices adyacentes y matriz de adyacencias

## Algoritmo de Kruskall
El algoritmo de Kruskall también ofrece una solución al problema de hallar el árbol recubridor mínimo de un grafo, pero en este caso el análisis pasa por las aristas.

La estrategia de este algoritmo consiste en incorporar, una a una, las aristas de menor peso, siempre y cuando no formen ciclos. Dado que buscamos formar un árbol, la cantidad de aristas que debemos incorporar será n-1. 

```java 
import java.util.*;

public class AlgoritmoKruskal {

    static class Arista implements Comparable<Arista> {
        int origen;
        int destino;
        int peso;

        public Arista(int origen, int destino, int peso) {
            this.origen = origen;
            this.destino = destino;
            this.peso = peso;
        }

        @Override
        public int compareTo(Arista otra) {
            return Integer.compare(this.peso, otra.peso);
        }

        @Override
        public String toString() {
            return "(" + origen + " - " + destino + ", peso: " + peso + ")";
        }
    }

    static class ConjuntosDisjuntos {
        int[] padre;
        int[] rango;

        public ConjuntosDisjuntos(int numNodos) {
            padre = new int[numNodos + 1];
            rango = new int[numNodos + 1];
            for (int i = 0; i <= numNodos; i++) {
                padre[i] = i;
                rango[i] = 0;
            }
        }

        public int buscar(int i) {
            if (padre[i] == i) {
                return i;
            }
            return padre[i] = buscar(padre[i]);
        }

        public void fusionar(int i, int j) {
            int raizI = buscar(i);
            int raizJ = buscar(j);

            if (raizI != raizJ) {
                if (rango[raizI] < rango[raizJ]) {
                    padre[raizI] = raizJ;
                } else if (rango[raizI] > rango[raizJ]) {
                    padre[raizJ] = raizI;
                } else {
                    padre[raizJ] = raizI;
                    rango[raizI]++;
                }
            }
        }
    }

    public List<Arista> kruskal(int numNodos, List<Arista> aristas) {
        List<Arista> arbolRecubrimientoMinimo = new ArrayList<>();

        Collections.sort(aristas);

        ConjuntosDisjuntos dsu = new ConjuntosDisjuntos(numNodos);

        for (Arista arista : aristas) {
            int raizOrigen = dsu.buscar(arista.origen);
            int raizDestino = dsu.buscar(arista.destino);

            if (raizOrigen != raizDestino) {
                dsu.fusionar(raizOrigen, raizDestino);
                arbolRecubrimientoMinimo.add(arista);
                if (arbolRecubrimientoMinimo.size() == numNodos - 1) {
                    break;
                }
            }
        }
        return arbolRecubrimientoMinimo;
    }

    public static void main(String[] args) {}
}
```
## Algoritmo de Prim 
```java
import java.util.*;

public class AlgoritmoPrim {

    static class Arista {
        int origen;
        int destino;
        int peso;

        public Arista(int origen, int destino, int peso) {
            this.origen = origen;
            this.destino = destino;
            this.peso = peso;
        }

        @Override
        public String toString() {
            return "(" + origen + " - " + destino + ", peso: " + peso + ")";
        }
    }

    static class NodoArista implements Comparable<NodoArista> {
        int nodo;
        int peso;
        int padre;

        public NodoArista(int nodo, int peso, int padre) {
            this.nodo = nodo;
            this.peso = peso;
            this.padre = padre;
        }

        @Override
        public int compareTo(NodoArista otra) {
            return Integer.compare(this.peso, otra.peso);
        }
    }

    public List<Arista> prim(int numNodos, List<List<Arista>> adj) {
        List<Arista> arbolRecubrimientoMinimo = new ArrayList<>();
        boolean[] enMST = new boolean[numNodos + 1];
        PriorityQueue<NodoArista> pq = new PriorityQueue<>();

        int nodoInicial = 1;

        pq.add(new NodoArista(nodoInicial, 0, -1));

        while (!pq.isEmpty() && arbolRecubrimientoMinimo.size() < numNodos - 1) {
            NodoArista actual = pq.poll();
            int u = actual.nodo;

            if (enMST[u]) {
                continue;
            }

            enMST[u] = true;

            if (actual.padre != -1) {
                arbolRecubrimientoMinimo.add(new Arista(actual.padre, u, actual.peso));
            }

            for (Arista arista : adj.get(u)) {
                int v = arista.destino;
                if (!enMST[v]) {
                    pq.add(new NodoArista(v, arista.peso, u));
                }
            }
        }
        return arbolRecubrimientoMinimo;
    }

    public static void main(String[] args) {

    }
}
```

### Taller de implementación 
Pruebas de escritorio del Algortimo Prim: 

1:

<img width="623" height="778" alt="image" src="https://github.com/user-attachments/assets/1aaafa89-65de-46df-9de0-7e20fea15297" />


2:

<img width="638" height="714" alt="image" src="https://github.com/user-attachments/assets/3c364e17-7a9f-4ccf-b125-da0be06e927c" />

 
