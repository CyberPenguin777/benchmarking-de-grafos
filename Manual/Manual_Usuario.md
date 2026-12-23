![Instituto Tecnológico Superior de Valladolid](img/logo.png)

# Manual de usuario de la plataforma de rutas mínimas

Ingeniería en Sistemas Computacionales · 6.º C
Lenguajes y Autómatas II · Unidad 3, optimización

**Equipo:** Pedro Antonio Cauich Pat, Brenda Argelia Chan Xooc, Gabriel Danneshe Corona Noh y Karla Cristina Pat Canche.

**Docente:** M.M.D. José Leonel Pech May
6 de mayo de 2026 · [Repositorio del proyecto](https://github.com/CyberPenguin777/benchmarking-de-grafos)

---

## Cómo comparar dos rutas

Una entrega puede costar menos si pasa por un punto intermedio. Si el trayecto directo cuesta 9 y los dos tramos de la alternativa cuestan 3 y 4, la ruta más barata cuesta 7. En el grafo, cada punto es un nodo y cada tramo tiene un peso. La distancia que muestra el programa es la suma de los pesos.

Dijkstra calcula distancias mínimas con pesos no negativos. La variante de Bellman-Ford que usa esta aplicación se llama SPFA. Mantiene en una cola los nodos cuyas distancias mejoraron y revisa sus conexiones pendientes. Admite pesos negativos, aunque un ciclo negativo puede impedir que exista un costo mínimo.

## Instalación

Usa Python 3 con Tkinter en Linux o macOS. El módulo de medición importa `resource`, que no está disponible en Python nativo para Windows. Abre una terminal en la carpeta que contiene `ui.py`.

```sh
python3 -m pip install customtkinter scipy numpy matplotlib Pillow reportlab networkx Markdown
python3 ui.py
```

Si aparece `ModuleNotFoundError`, comprueba que instalaste los paquetes con el mismo intérprete que inicia la aplicación. El botón **Descargar manual de uso** abre esta guía en el navegador. Puedes imprimirla o guardarla en PDF.

![Inicio de la aplicación desde la terminal](img/imagen1.png)

![Pantalla de bienvenida y acceso al manual](img/imagen2.png)

## Primera prueba

Escribe los siguientes valores en **Parámetros del grafo**.

| Campo | Valor | Interpretación |
| --- | --- | --- |
| Nodos | 10 | Los identificadores van de 0 a 9. |
| Densidad | 20 | Se solicita el 20 % de las conexiones dirigidas posibles. |
| Nodo origen | 0 | Punto de partida. |
| Nodo destino | 9 | Punto cuyo costo se comparará. |

Pulsa **Generar grafo aleatorio**. Con diez nodos hay 90 conexiones dirigidas posibles si se excluyen los enlaces de un nodo consigo mismo. Una densidad del 20 % corresponde a 18 conexiones. La columna U indica el origen de una arista y V, su destino. Una conexión de 2 a 5 no implica que exista la de regreso.

![Campos para definir el grafo](img/imagen3.png)

![Vista del grafo generado](img/imagen4.png)

Pulsa **Confirmar grafo** y luego **Ejecutar benchmark**. Compara primero la distancia final de ambos algoritmos. Con pesos positivos debería coincidir, aunque haya varios caminos de igual costo. Si vuelves a generar el grafo, los pesos pueden cambiar incluso con los mismos parámetros.

## Pesos negativos y ciclos

Para estudiar una arista negativa, genera un grafo pequeño y usa **Inyectar negativo** antes de confirmar. Empieza con una sola modificación. El panel indica cuántas admite el grafo actual.

![Controles para cambiar pesos e introducir ciclos](img/imagen5.png)

Una arista negativa reduce el costo de un trayecto. Por sí sola no forma un ciclo. Si Dijkstra y SPFA coinciden en este caso, la coincidencia no garantiza que Dijkstra funcione con cualquier peso negativo.

Usa **Limpiar pesos inyectados** antes de probar **Inyectar ciclo**. Un ciclo de costo negativo permite reducir la suma en cada vuelta. Si se puede llegar a él desde el origen y luego continuar al destino, la ruta carece de un mínimo finito.

![Aviso de ciclo negativo](img/imagen6.png)

![Resultados de una prueba con anomalías](img/imagen7.png)

## Grafos grandes

El generador usa listas de adyacencia hasta 20 nodos con una densidad máxima del 30 %. Si se supera cualquiera de esos límites, utiliza una matriz dispersa que almacena las conexiones por filas. La interfaz puede ocultar la tabla de aristas para evitar dibujar una red demasiado grande.

![Vista de una prueba de mayor tamaño](img/imagen8.png)

El campo admite hasta diez millones de nodos. La memoria disponible limita el tamaño que puedes procesar. Empieza con una densidad baja y aumenta la cantidad de nodos por etapas. Duplicar los nodos con la misma densidad puede acercar el número de conexiones al cuádruple.

## Interpretar las mediciones

**Tiempo.** El programa mide la llamada al algoritmo con `time.perf_counter()` y presenta la duración en milisegundos. Una diferencia pequeña en una sola ejecución puede deberse a otras tareas del equipo. Compara varias ejecuciones antes de atribuirla al algoritmo.

![Tiempos de ejecución de ambos algoritmos](img/imagen9.png)

**Memoria.** La aplicación calcula la diferencia entre los máximos de memoria residente del proceso antes y después del cálculo. Si el máximo anterior no se supera, la diferencia puede ser cero aunque se haya usado memoria. Por debajo de 0.1, el programa sustituye esa diferencia ya convertida por una estimación de 0.05 KB por nodo.

El cálculo divide el dato de `ru_maxrss` entre 1024. En macOS el valor original se expresa en bytes y en Linux ya viene en KiB. Por ese motivo, evita comparar las cifras entre sistemas y toma la escala de memoria en Linux como una limitación de esta versión.

![Panel de comparación de memoria](img/imagen10.png)

## Guardar y repetir la prueba

Selecciona **Reporte PDF** y elige la carpeta de destino. Antes de cerrar la aplicación, abre el archivo y revisa que corresponda al caso que quieres conservar. El reporte contiene los resultados de la prueba. El manual se abre desde la pantalla de bienvenida.

![Opción para exportar el reporte](img/imagen11.png)

![Ejemplo de reporte en PDF](img/imagen12.png)

Si detectas un dato equivocado después de confirmar, pulsa **Modificar**. Para empezar otro caso desde los resultados, usa **Nueva prueba**.

![Controles disponibles durante la prueba](img/imagen13.png)

## Ejercicios de interpretación

Las capturas corresponden a ejecuciones concretas. Las cifras varían con el equipo y con las conexiones generadas.

### Revisar una ruta a mano

Suma los pesos de una ruta visible. Si el costo calculado por el programa es menor, busca un desvío que explique la diferencia.

![Prueba con un grafo pequeño](img/imagen14.png)

### Comparar tamaños

Mantén la densidad mientras cambias el número de nodos. Anota en qué punto deja de aparecer el dibujo y comprueba si ambos algoritmos siguen devolviendo la misma distancia.

![Comparación en una red de mayor tamaño](img/imagen15.png)

### Observar el uso de recursos

Revisa el tiempo de cálculo al aumentar el tamaño del grafo. Si la memoria crece en proporción exacta al número de nodos, comprueba si la cifra coincide con la estimación descrita antes.

![Mediciones de una prueba de carga](img/imagen16.png)

### Distinguir una arista negativa de un ciclo

Compara la distancia de la primera captura con el diagnóstico de la segunda. Si se informa de un ciclo negativo, determina qué nodos son alcanzables desde él antes de interpretar la distancia al destino.

![Prueba con pesos negativos](img/imagen17.png)

![Prueba con un ciclo negativo](img/imagen18.png)
