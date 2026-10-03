# TFG — Absence of poor local minima

Experimentos numéricos sobre paisajes no convexos, redes lineales profundas, factorización matricial, completación matricial y sobreparametrización ReLU.

## Notebooks principales

| Notebook | Experimento | Figura de la memoria indicada en la conversación del TFG |
|---|---|---|
| `notebooks/01_paisaje_no_convexo.ipynb` | Paisaje de ½(uv−1)², puntos de silla y trayectorias | 4.1 |
| `notebooks/02_red_lineal_profunda.ipynb` | Red lineal de tres matrices de pesos | 3.2 |
| `notebooks/Principales/03/03_factorizacion_rango_bajo.ipynb` | Factorización completamente observada y efecto del rango | 4.2 |
| `notebooks/Principales/05/04_completacion_matricial_no_unicidad.ipynb` | Dos completaciones exactas compatibles con las mismas observaciones | 4.3 |
| `notebooks/Principales/A1/05_relu_sobreparametrizada.ipynb` | Rango de las características ReLU e interpolación | 5.2 |

La correspondencia de figuras procede de la conversación «Consultar notebooks»; no se ha cotejado con el PDF final de la memoria.

## Experimentos auxiliares

- `notebooks/Principales/04/A1_efecto_numero_observaciones.ipynb`: efecto de la cantidad de observaciones.
- `notebooks/Principales/A2/A2_completacion_baja_dimension.ipynb`: recuperación de una matriz pequeña y comparación con una máscara pobre.

## Reproducción

Entorno comprobado: Python 3.12, con las versiones de `requirements.txt`.

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m jupyterlab
```

Abrir un notebook y ejecutar todas las celdas desde un kernel reiniciado. Los datos son sintéticos y se generan en los propios cuadernos; no hacen falta archivos de datos externos. Los experimentos usan semillas fijas. Algunas celdas guardan figuras PDF en el directorio de trabajo del notebook.

Los cuadernos incluyen resultados y figuras de una ejecución desde cero. Estos ejemplos ilustran fenómenos concretos y no constituyen demostraciones de los teoremas generales.

## Observaciones de la revisión

- En la red ReLU, mínimos cuadrados alcanza una pérdida cercana a cero, pero 5.000 pasos de descenso de gradiente aún dejan una pérdida aproximada de 5,05. El rango completo garantiza la existencia de una solución, no la rapidez de convergencia.
- La comparación de anchuras ReLU selecciona la mejor pérdida entre 50 semillas por anchura; no representa una media ni una probabilidad de éxito.
- La máscara pobre del auxiliar A2 ajusta las observaciones mucho mejor que las entradas ocultas, lo que ilustra la falta de recuperación con información insuficiente.
- En el notebook 04 se corrigió una actualización adicional después de la última medición y se asegura que se registra la iteración final. También se normalizó la numeración de sus secciones.
- Se excluyeron los checkpoints y las versiones de desarrollo. Los originales del escritorio se conservaron.

Revisión realizada el 3 de octubre de 2026. Véase `REVISION.md`.
