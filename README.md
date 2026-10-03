# Absence of poor local minima

Este repositorio recoge los experimentos de mi TFG sobre la ausencia de mínimos locales pobres en algunos problemas de aprendizaje automático.

Los notebooks acompañan la parte teórica con ejemplos de redes lineales profundas, factorización de matrices y redes ReLU. También incluyen un caso de completación matricial en el que dos soluciones distintas ajustan las mismas entradas observadas.

## Contenido

- `notebooks/`: cuadernos con el código, las explicaciones y los resultados.
- `figures/`: carpeta reservada para las figuras exportadas.
- `requirements.txt`: dependencias de Python.

### Experimentos principales

| Notebook | Qué se estudia |
|---|---|
| [01. Paisaje no convexo](notebooks/01_paisaje_no_convexo.ipynb) | Una función sencilla con un punto de silla y varios mínimos globales. |
| [02. Red lineal profunda](notebooks/02_red_lineal_profunda.ipynb) | Entrenamiento desde distintas inicializaciones. |
| [03. Factorización de rango bajo](notebooks/Principales/03/03_factorizacion_rango_bajo.ipynb) | Reconstrucción de una matriz y efecto del rango elegido. |
| [04. Completación matricial](notebooks/Principales/05/04_completacion_matricial_no_unicidad.ipynb) | Falta de unicidad y dependencia de la inicialización. |
| [05. Red ReLU sobreparametrizada](notebooks/Principales/A1/05_relu_sobreparametrizada.ipynb) | Relación entre anchura, rango e interpolación de los datos. |

Hay dos cuadernos complementarios: uno sobre el [número de observaciones](notebooks/Principales/04/A1_efecto_numero_observaciones.ipynb) y otro sobre [completación en baja dimensión](notebooks/Principales/A2/A2_completacion_baja_dimension.ipynb).

## Cómo ejecutarlos

Los experimentos se han probado con Python 3.12. Para instalar las dependencias y abrir JupyterLab:

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Después, abre el notebook que quieras y ejecuta las celdas en orden. Los datos se generan en cada cuaderno y las semillas están fijadas para poder repetir los experimentos. Los resultados ya están guardados, así que también puedes consultarlos directamente en GitHub.

Los ejemplos sirven para ilustrar los resultados del TFG. En el caso ReLU, la solución por mínimos cuadrados interpola los datos, mientras que el descenso de gradiente necesita más iteraciones para acercarse a ella.
