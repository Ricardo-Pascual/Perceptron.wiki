# Problema planteado

*  Un bibliotecario tiene una base de datos 500,000,000 libros.
*  Necesita clasificarlos en 4 conjuntos.
*  mediante 2 criterios "peso y frecuencia" de uso del libro .
*  Esto es para decir en que parte de la biblioteca serán colocados.
*  La base de datos contiene el peso y la frecuencia de uso de los libros.
*  Considere que el bibliotecario le proporciona los siguientes patrones de prueba.

## Clases
1. Ligeros y poco usados  [IdC]
2. Ligeros y muy usados   [IdC]
3. Pesados y poco usados  [IdC]
4. Pesados y muy usados   [IdC]
**IdC** = Identificador de clase

### Los siguientes datos representan [**peso kg**, **frecuencia de uso de prestamos por mes**]

* `p1 = [0.7;3]`
* `p2 = [1.5, 5]`
* `p3 = [2.0;9]`
* `p4 = [0.9;11]`
* `p5=  [4.2;0]`
* `p6 = [2.2;1]`
* `p7 = [3.6;7]`
* `p8 = [4.5;6]`

### Mostramos los resultados esperados según los datos de prueba.


***
 clase  |  salidas esperadas

*  ` 1     |      [0;0]`
*  ` 2     |      [0;1]`
* ` 3     |      [1;0]`
* ` 4     |      [1;1]`