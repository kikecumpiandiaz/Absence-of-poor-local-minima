# Revisión de notebooks

Fecha: 3 de octubre de 2026.

Origen: `TFG jupyter/Principales` del escritorio. Selección de cinco notebooks principales coincidente con la lista del chat «Consultar notebooks» del proyecto TFG. Se incluyen también los dos auxiliares con nombres A1 y A2.

Se validó el formato de los siete notebooks y se ejecutaron sus celdas en orden, partiendo de un espacio de variables vacío para cada cuaderno. Se revisaron las fórmulas de los gradientes y la coherencia de las conclusiones con los resultados.

| Experimento | Resultado comprobado |
|---|---|
| Paisaje escalar | Hessiana en el origen con autovalores −1 y 1; mínimos sobre uv=1 |
| Red lineal profunda | Las diez inicializaciones alcanzan pérdidas del orden de 10⁻³¹ |
| Factorización de rango bajo | Rango 2 alcanza pérdidas del orden de 10⁻³¹; rango 1 deja pérdida aproximada de 0,455 |
| Completación no única | Dos soluciones simbólicas exactas de rango 2; semillas 0 y 1 convergen a completaciones distintas; cambiar entradas ocultas no altera el entrenamiento |
| ReLU | Matriz ancha de rango 30 y pérdida por mínimos cuadrados del orden de 10⁻²⁶; descenso de gradiente con pérdida aproximada de 5,05 tras 5.000 pasos |
| Auxiliar A1 | Con pocas observaciones puede existir buen ajuste observado y mala reconstrucción global |
| Auxiliar A2 | Error no observado aproximadamente 4,3×10⁻¹⁴ con la primera máscara; aproximadamente 1,125 con la máscara pobre |

Las dos copias locales del notebook 02 tienen código idéntico. Difieren únicamente en delimitadores de matemáticas y puntuación de tres celdas de texto; se seleccionó la copia dentro de `Principales`. Los resultados publicados se regeneran desde cero.

Cambios de código: notebook 04, corrección del desfase de una actualización y registro de la última iteración. Cambios de texto: numeración del notebook 04 y explicación de la convergencia finita del descenso de gradiente en el notebook 05.

No se cotejó la numeración de figuras con la memoria final ni se puede certificar que estos archivos sean idénticos a los adjuntos históricos del 21 de julio: esa identificación procede del texto de la conversación recuperada.
