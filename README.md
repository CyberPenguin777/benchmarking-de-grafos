# Rendimiento de algoritmos de rutas mínimas

¿Cuánto tiempo y memoria cuesta encontrar una ruta en una red grande? La aplicación compara Dijkstra con una variante de Bellman-Ford que usa una cola de vértices pendientes (SPFA). El tamaño de la red y la cantidad de conexiones influyen en el costo de cada cálculo.

![Panel de comparación de rutas](Manual/img/imagen2.png)

## Ejecución local

Usa Python 3 con Tkinter en Linux o macOS. La medición de memoria utiliza el módulo `resource`. Desde la raíz del proyecto ejecuta lo siguiente.

```bash
python3 -m pip install customtkinter scipy numpy matplotlib Pillow reportlab networkx Markdown
python3 ui.py
```

## Prueba comparativa

Empieza con una red pequeña y pesos positivos. Ejecuta ambos algoritmos sobre el mismo grafo desde el mismo origen. Comprueba que coincidan las distancias antes de comparar tiempos. Aumenta la densidad de conexiones sin cambiar la cantidad de vértices y exporta los resultados en PDF.

Dijkstra requiere pesos no negativos. Si incorporas una arista negativa, la comparación de rendimiento pierde sentido cuando los algoritmos devuelven distancias distintas.

[Manual de uso](Manual/Manual_Usuario.md) · Lenguajes y Autómatas II, unidad de optimización
