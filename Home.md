# Introducción

Chuyma es un programa para diseñar tablas de deducciones de la [lógica de lo contradictorio](https://github.com/AyarWPM/Chuyma/wiki/L%C3%B3gica-de-lo-contradictorio).

# Desarrollo

Su desarrollo fue iniciado en el mes de octubre del 2015 por Ayar WPM, de manera completamente voluntaria y gratuita pero enmarcada en las voluntades de desarrollo de metodologías de investigación de la reciprocidad del Colectivo de Investigación de la Reciprocidad (CREAR).

El lenguaje empleado es **Python**, por su simplicidad y gratuidad.

## Actualizaciones

**23/09/2015**

Una primera versión ha sido ingresada en el repertorio de github, pero rápidamente los dos archivos van a ser modificados.

**25/09/2015**

Dos archivos comprendiendo la base del funcionamiento del programa han sido actualizados:

* elementos.py Que comprendre la clase 'Elemento' a la cual pertenecen TODOS los elementos (importante: ¿qué entendemos por elemento? es la unidad más fundamental del análisis lógico contradiccional, otros sinónimos son 'fenómeno' o 'evento lógico') necesarios para construir una tabla de deducciones: un elemento y un anti-elemento SON elementos, una implicación y una anti-implicación TAMBIÉN son elementos. Diferenciamos estas dos categorías por medio de atributos.

* constructores.py Que comprendre funciones que facilitan la construcción de implicaciones entre dos elementos en cualquiera de las tres ramificaciones: deducción positiva, deducción negativa y deducción cuántica.
Estos dos archivos permiten la creación de instancias representando los elementos lógicos (eventos lógicos o implicaciones).

## Potencializaciones

**Artículos wiki sobre la lógica**

* El Postulado fundamental
* El Principio de Antagonismo
* Las conjunciones e implicaciones contradiccionales de base
* La tabla de deducciones, las orto y para deducciones
* La metodología contradiccional
* Etc.

**Artículos wiki sobre Chuyma**

* Explicaciones sobre la clase Elemento (las funciones esActual, esPotencial, esTercero, relaciona y orden) contenida en el archivo elementos.py
* Explicaciones sobre las funciones contenidas en el archivo constructores.py (nuevoElem, crearAnti, nuevaImpli, nuevaRama, corregirEstado).

**El  programa**

* Añadir nuevas funciones constructores, por ejemplo una que permita crear tantos niveles deductivos como sean indicados.
* Añadir atributos para identificar los niveles deductivos, quizás por medio de un método de la clase Contador (en el archivo constructores.py).
* Crear una interfaz gráfica por medio de la cual sea posible manipular las ramas de la tabla de deducciones gráficamente.
* Integrar el programa con una base de datos, quizás MySQL.
* Pulir las funciones más útiles: creación de ramificaciones, creación de cuantas observaciones (o eventualidades) sean necesarias en cada rama, edición de las ramas...
* Integrar el programa con programas estadísticos, quizás gretl.
* Habilitar una versión web.
* Adaptar completamente el programa para el estudio de la reciprocidad antropológica, facilitando in fine el funcionamiento de la sociedad sin el dinero de por medio.