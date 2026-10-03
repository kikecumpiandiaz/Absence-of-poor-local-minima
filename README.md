# Absence of poor local minima

Código y experimentos numéricos del Trabajo de Fin de Grado sobre la ausencia de mínimos locales pobres en determinados problemas de aprendizaje automático.

Los cuadernos complementan el desarrollo teórico mediante ejemplos de redes lineales profundas, factorización matricial y redes ReLU sobreparametrizadas. Se estudian la geometría de la función de pérdida, el comportamiento del descenso de gradiente y el efecto de la inicialización. El caso de completación matricial permite analizar, además, la diferencia entre ajustar las observaciones y recuperar la matriz original.

## Contenido

- `notebooks/`: experimentos con su formulación, implementación y resultados.
- `figures/tfg/`: figuras exportadas de los experimentos principales.
- `figures/supplementary/`: directorio reservado para figuras complementarias.
- `requirements.txt`: dependencias necesarias para ejecutar los cuadernos.

### Experimentos principales

| Notebook | Descripción |
|---|---|
| [01. Paisaje no convexo](notebooks/01_paisaje_no_convexo.ipynb) | Análisis de puntos críticos y trayectorias de descenso de gradiente para una pérdida escalar no convexa. |
| [02. Red lineal profunda](notebooks/02_red_lineal_profunda.ipynb) | Evolución de la pérdida y comparación de la matriz aprendida desde distintas inicializaciones. |
| [03. Factorización de rango bajo](notebooks/03_factorizacion_rango_bajo.ipynb) | Reconstrucción de una matriz completamente observada y efecto del rango de la factorización. |
| [04. Completación matricial](notebooks/04_completacion_matricial_no_unicidad.ipynb) | Completaciones distintas compatibles con las mismas observaciones y dependencia de la inicialización. |
| [05. Red ReLU sobreparametrizada](notebooks/05_red_relu_sobreparametrizada.ipynb) | Relación entre la anchura de la red, el rango de la matriz de activaciones y la capacidad de interpolación. |

Los experimentos complementarios analizan el [efecto del número de observaciones](notebooks/A1_efecto_numero_observaciones.ipynb) y la [completación matricial en baja dimensión](notebooks/A2_completacion_baja_dimension.ipynb).

## Ejecución

Los cuadernos se han comprobado con Python 3.12. Las dependencias se instalan desde la raíz del repositorio:

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Una vez abierto JupyterLab, seleccionar el cuaderno y ejecutar todas las celdas desde un kernel reiniciado. Los datos son sintéticos y se generan en los propios experimentos; no se requieren archivos externos. Las semillas aleatorias están fijadas para facilitar la reproducción de los resultados.

Los cuadernos incluyen las salidas de una ejecución completa y pueden consultarse directamente en GitHub. Algunas celdas exportan figuras PDF en el directorio de trabajo del cuaderno.

## Alcance de los experimentos

Los resultados numéricos ilustran los conceptos tratados en el TFG y no sustituyen las demostraciones teóricas. En el experimento ReLU, la interpolación se obtiene mediante mínimos cuadrados sobre los pesos de salida, manteniendo fija la primera capa. El descenso de gradiente se compara con esa solución durante un número finito de iteraciones; su convergencia depende del condicionamiento de la matriz de activaciones.
