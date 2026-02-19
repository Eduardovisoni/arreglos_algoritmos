# Ingeniería Inversa del archivo .jar

## Clases encontradas

Existen 5 clases principales:

-   BubbleSort\
-   MergeSortDemo\
-   QuickSort\
-   SumArray\
-   App (MAIN)

Al realizar la ingeniería inversa, se observan dos apartados
principales: **array** e **introduction**.\
En **array** se encuentran las clases que luego se utilizan como
instancias dentro de la clase **App**, la cual está ubicada en
**introduction**.

Dentro de `app.java` se instancian todas las clases y se utilizan sus
métodos.

------------------------------------------------------------------------

## Clase SumArray

``` java
package umg.edu.gt.data_structure.array;

public class SumArray
{
  public int sum(int[] nums) {
    int total = 0;
    for (int n : nums) {
      total += n;
    }
    return total;
  }
}
```

Esta clase toma los valores del arreglo y los suma.

------------------------------------------------------------------------

## Descripción de cada clase

-   **BubbleSort.java**\
    Recorre el arreglo (ejemplo: `{ 8, 3, 7, 4, 9, 2 }`) comparando cada
    número con el que tiene al lado hasta que todo queda ordenado.

-   **MergeSortDemo.java**\
    Divide el arreglo en partes más pequeñas para luego unirlas ya
    ordenadas.

-   **QuickSort.java**\
    Divide el arreglo (ejemplo: `{ 10, 7, 8, 9, 1, 5 }`) tomando un
    valor como referencia y acomodando los menores a la izquierda y los
    mayores a la derecha.

-   **SumArray.java**\
    Toma los valores del arreglo (ejemplo: `{ 3, 5, 2, 9 }`) y los suma.

------------------------------------------------------------------------

# Pseudocódigo

    PROCEDIMIENTO encontrarSegundo(arreglo)

        SI tamaño(arreglo) < 2 ENTONCES
            MOSTRAR "Se necesitan al menos 2 elementos"
            TERMINAR
        FIN SI

        mayor ← -infinito
        segundoMayor ← -infinito

        menor ← +infinito
        segundoMenor ← +infinito

        PARA CADA numero EN arreglo HACER

            // SEGUNDO MAYOR
            SI numero > mayor ENTONCES
                segundoMayor ← mayor
                mayor ← numero
            SINO SI numero > segundoMayor Y numero ≠ mayor ENTONCES
                segundoMayor ← numero
            FIN SI

            // SEGUNDO MENOR
            SI numero < menor ENTONCES
                segundoMenor ← menor
                menor ← numero
            SINO SI numero < segundoMenor Y numero ≠ menor ENTONCES
                segundoMenor ← numero
            FIN SI

        FIN PARA

        MOSTRAR "Segundo mayor: ", segundoMayor
        MOSTRAR "Segundo menor: ", segundoMenor

    FIN PROCEDIMIENTO

------------------------------------------------------------------------

# ¿Por qué funciona este algoritmo?

Este algoritmo funciona porque revisa los números uno por uno y va
guardando solamente los dos más grandes y los dos más pequeños que ha
visto hasta ese momento. Cada vez que aparece un número nuevo, compara
si es más grande que el que actualmente es el mayor, o si al menos puede
ocupar el segundo lugar; si es más grande que el primero, el que era
primero baja al segundo lugar. Lo mismo ocurre con los más pequeños,
pero al contrario. Como siempre mantiene actualizados esos cuatro
valores mientras avanza, no necesita ordenar el arreglo ni revisarlo
varias veces, y al final se sabe correctamente cuál es el segundo número
más grande y el segundo más pequeño.

------------------------------------------------------------------------

# Análisis de Complejidad

## Tiempo (notación O)

El programa tarda un tiempo que depende de cuántos números tenga el
arreglo, ya que revisa cada uno una sola vez. Si hay 10 números, hace 10
revisiones; si hay 1000, revisa 1000 veces. No vuelve a empezar ni
repite el proceso varias veces. Por eso se dice que es **O(n)**, lo que
significa que el tiempo aumenta al mismo ritmo que aumenta la cantidad
de números.

## Espacio (notación O)

El programa casi no necesita memoria extra, porque solo guarda cuatro
valores para ir comparando (los dos más grandes y los dos más pequeños).
No importa si el arreglo tiene pocos o muchos números, siempre usa la
misma cantidad de espacio adicional. Por eso se dice que es **O(1)**, es
decir, el uso de memoria se mantiene igual sin importar el tamaño del
arreglo.
