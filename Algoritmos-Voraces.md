## ¿Qué son los algoritmos voraces?
Es un tipo de algoritmo de optimización que toma decisiones basadas en la mejor opción disponible en cada paso, sin considerar el impacto futuro de esas decisiones. A pesar de su simplicidad, no siempre garantiza la solución óptima global, pero puede ser eficiente para encontrar buenas soluciones en muchos problemas.

### Algunas de sus características son: 
* Rápidos y fáciles de implementar
* Se aplica en problemas de optimización 
* No siempre garantiza una solución óptima 
* Sigue una heurística en la que toma decisiones propias 

### Ventajas y Desventajas 
• Ventajas
– Son fáciles de implementar
– Producen soluciones eficientes
– A veces encuentran la solución óptima
• Desventajas
– No todos los problemas de optimización se resuelven con algoritmos voraces
– La búsqueda de un óptimo local no implica encontrar un óptimo global
– Dificultad de encontrar la función de selección que garantice la selección optima

## Ejemplo de algoritmos voraces 

Codigo para dar vuelto, este codigo devuelve la cantidad exacta de cambio a un cliente usando la menor cantidad de monedas posibles.

``` java 
import java.util.*;

public class CambioMonedas {

    public static List<Integer> devolverCambio(int n) {
        // Monedas disponibles (ordenadas de mayor a menor)
        int[] C = {100, 25, 10, 5, 1};

        List<Integer> S = new ArrayList<>(); // Lista que contendrá la solución
        int s = 0; // Suma acumulada

        while (s != n) {
            boolean encontrado = false;

            for (int x : C) {
                if (s + x <= n) {
                    S.add(x);
                    s += x;
                    encontrado = true;
                    break; // Sale del for y vuelve al while
                }
            }

            if (!encontrado) {
                System.out.println("No encuentro la solución");
                return Collections.emptyList();
            }
        }

        return S;
    }

    public static void main(String[] args) {
        int cantidad = 289;
        List<Integer> cambio = devolverCambio(cantidad);

        if (!cambio.isEmpty()) {
            System.out.println("Cambio para " + cantidad + ": " + cambio);
        }
    }
}

```

## Ejemplo de Prueba de escritorio 

1:

<img width="686" height="787" alt="image" src="https://github.com/user-attachments/assets/a7b7a5d9-a6fe-4cdd-851e-3e1250b65767" />

2:

<img width="872" height="776" alt="image" src="https://github.com/user-attachments/assets/3f93412e-92be-4a6e-b082-76407d30959a" />
