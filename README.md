# Análisis de supervivencia en Titanic - Proyecto Codex

<p align="center">
  <img src="project_banner.png" alt="Codex Banner" width="100%">
</p>

## Descripción

Este proyecto de analítica de datos fue desarrollado como parte del curso **Talento Tech** del Ministerio TIC de Colombia. Se enfoca en el análisis del conjunto de datos del Titanic (`tested.csv`), implementando un flujo profesional de ciencia de datos que incluye limpieza, exploración y modelado predictivo.

> **TALENTO TECH cambiará tu futuro.** Este proyecto es testimonio del aprendizaje adquirido en la visión de Colombia como **#PotencIAdigital**.

## Tecnologías Utilizadas

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,pandas,numpy,sklearn,jupyter,html,css&theme=dark" />
  </a>
</p>

## Archivos del Proyecto

| Archivo | Descripción |
|---|---|
| `RL_Housing.ipynb` | Cuaderno principal con el análisis completo en español |
| `tested.csv` | Conjunto de datos utilizado por el cuaderno |
| `index.html` | Página simple para publicar el proyecto en GitHub Pages |
| `README.md` | Descripción general del repositorio |

## Contenido del Cuaderno

1. Contexto del conjunto de datos.
2. Carga del archivo CSV.
3. Diccionario y tabla de datos.
4. Revisión de calidad: nulos, duplicados y estadísticas.
5. Análisis exploratorio con tablas y gráficos.
6. Preparación de variables para modelado.
7. Entrenamiento de Regresión Logística y Random Forest.
8. Evaluación con accuracy, validación cruzada, reporte de clasificación y matriz de confusión.
9. Interpretación de variables importantes.
10. Predicción con nuevos pasajeros.
11. Conclusiones metodológicas.

## Requisitos

El notebook utiliza estas librerías:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Cómo ejecutarlo

1. Abre `RL_Housing.ipynb` en Jupyter Notebook, JupyterLab, Google Colab o VS Code.
2. Verifica que `tested.csv` esté en la misma carpeta del cuaderno.
3. Ejecuta las celdas de arriba hacia abajo.

## Observación analítica importante

En este archivo, `Survived` coincide perfectamente con `Sex`: los registros masculinos aparecen como `0` y los femeninos como `1`. Esto puede generar modelos con resultados perfectos, pero también indica que se debe interpretar el desempeño con cautela porque podría existir una variable objetivo derivada o simplificada.

## Publicación en GitHub Pages

Para publicar la página:

1. Sube este repositorio a GitHub.
2. Entra a **Settings > Pages**.
3. Selecciona la rama principal y la carpeta raíz.
4. GitHub usará `index.html` como página de inicio.

---
*Este proyecto fue realizado para el curso de Bases de Machine Learning en **Talento Tech**.*
