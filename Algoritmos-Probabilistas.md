## ¿Qué es un algoritmo probabilista?
Un algoritmo probabilístico es un tipo de algoritmo que utiliza el azar o la aleatoriedad en su proceso de toma de decisiones para alcanzar una solución. A diferencia de los algoritmos deterministas, que siempre siguen el mismo camino para un conjunto de entradas dado, los algoritmos probabilísticos pueden tomar diferentes caminos en diferentes ejecuciones, aunque en promedio, deberían llevar a una buena solución.
**Características:**
* El mismo algoritmo puede comportarse de distinta forma aplicado a los mismos datos
* A un algoritmo determinista nunca se le permite que no termine: hacer una división por 0, entrar en un bucle infinito, etc.
* A un algoritmo probabilista se le puede permitir siempre que eso ocurra con una probabilidad muy pequeña para datos cualquiera.
>  Si ocurre, se aborta el algoritmo y se repite su ejecución con los mismos datos.
* No siempre garantizan la solución óptima, pero sí ofrecen una alta probabilidad de encontrar una buena solución. 


## Ejemplo de la Fabula del Tesoro, dragón, elfo. 
* En A o B hay un tesoro de x lingotes de oro pero no sé si está en A o B. Ir a cualquier punto toma 5 días.
* Un dragón visita cada noche el tesoro llevándose y lingotes.
* Sé que si permanezco 4 días más en O con mi computador resolveré el
misterio.
* Un elfo me ofrece un trato: Me da la solución ahora si le pago el
equivalente a la cantidad que se llevaría el dragón en 3 noches.
* ¿Qué debo hacer?
✦ Si me quedo, obtendré x-9y lingotes
✦ Si acepto el trato, encontrare allí x-5y lingotes de los cuales debo pagar 3y al elfo.
Obtendré x-8y.
<img width="205" height="288" alt="image" src="https://github.com/user-attachments/assets/b03847b4-51c5-47f6-91d5-764bdd631e60" />
 
### Hay una manera sencilla de descubrir la solución:
Usar una moneda, lanzarla al aire para decidir a qué lugar voy primero
(A o B).
* Si acierto a ir en primer lugar al sitio adecuado, obtengo x-5y lingotes.
* Si no acierto, voy al otro sitio después y me conformo con x-10y lingotes.
* El beneficio esperado medio es x-7.5y lingotes.

## Formula de Probabilidades 
<img width="924" height="132" alt="image" src="https://github.com/user-attachments/assets/848f1f3a-3ec0-4b3f-8aca-20a1395e6f3a" />

## Generación de numeros Pseudoaleatorios 
Los números pseudoaleatorios son valores generados por algoritmos deterministas que simulan el comportamiento de números aleatorios. Aunque son calculados mediante fórmulas precisas, poseen propiedades estadísticas similares a los números verdaderamente aleatorios, lo que los hace útiles en algoritmos probabilistas y simulaciones.

### Método del generador lineal congruencial
Este es el método más utilizado y se basa en esta formula recursiva.
<img width="770" height="58" alt="image" src="https://github.com/user-attachments/assets/788cb8ab-7179-4199-8e75-9db63acd927b" />

** Donde: **
x! Es la semilla inicial 
a, c, m son constantes enteras elegidas cuidadosamente 

### Ejemplo en código Java

```java
public class GeneradorPseudoaleatorio {

    public static void main(String[] args) {
        int cantidad = 10;
        long semilla = 12345;

        double[] numeros = generarPseudoaleatorios(semilla, cantidad);

        System.out.println("Números pseudoaleatorios generados:");
        for (double num : numeros) {
            System.out.println(num);
        }
    }

    public static double[] generarPseudoaleatorios(long semilla, int cantidad) {
        // Parámetros del generador (Numerical Recipes)
        long a = 1664525;
        long c = 1013904223;
        long m = (long) Math.pow(2, 32);

        double[] resultados = new double[cantidad];
        long x = semilla;

        for (int i = 0; i < cantidad; i++) {
            x = (a * x + c) % m;
            resultados[i] = (double) x / m; // Normalización a [0, 1)
        }

        return resultados;
    }
}
```
## Resolución del Taller planteado 
https://github.com/ntnsergi/AnalisisDeAlgoritmos2B/blob/main/GeneradorPseudoaleatorio.java



