Welcome to the tl1-tp3-2026-MiguelMuro06 wiki!
# # Respuesta del Trabajo Practico N°3
## ¿Que es?
Una **Wiki** es un sitio web cuyas páginas pueden ser editadas por múltiples usuarios directamente desde el navegador. El ejemplo más famoso es Wikipedia. En el desarrollo de software, es el lugar donde vive la documentación de un proyecto.
## ¿Para que suele usarse?
1. Documentación técnica: Explicar cómo funciona el código.

2. Guías de instalación: Pasos para que otro programador corra tu programa.

3. Glosario: Definir términos técnicos del proyecto.

4. Bitácora de diseño: Explicar por qué se tomaron ciertas decisiones (como el uso de punteros dobles).

## Memoria dinamica vs memoria estatica
La gran diferencia es por tema del espacio y quien lo gestiona. en la estatica se define antes que el programa corra, en la dinamica se solicita mientras el programa esta funcionando.

### ¿Cuales son las caracteristicas de cada una?
**Memoria Estatica**: la ubicacion de ella es en el stack (Pila). Su tamaño es fijo, no se puede cambiar durante la ejecución. El compilador maneja automáticamente el control. Tiempo de vida Dura lo que dura la función o el programa.

**Memoria Dinamica**: la ubicacion de ella se guarda en el Heap (Montículo). Su tamaño es variable, se puede pedir más o menos espacio.. El control  lo maneja el programador con (malloc, free) . Tiempo de vida Dura hasta que el programador la libera con free.

## ¿En qué casos se debe usar cada una?
**La memoria dinamica**: cuando no sabes cuantos datos habra. Los datos son muy grandes(como un arreglo de 10.000 estructuras) para no saturar el Stack. Necesitás que los datos sobrevivan después de que una funcion termine (como el retorno del nombre en tu función BuscarNombre).

**La memoria estatica**: Sabes de cuantos datos vas a utlizar (ej: los meses del año).Necesitas velocidad, ya que el acceso al Stack es más rápido. Son variables pequeñas o simples (enteros, caracteres sueltos).   