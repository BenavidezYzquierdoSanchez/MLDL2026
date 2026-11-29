# Unidad 1 · Producto 1

## Machine Learning y Deep Learning  
**Escuela de Posgrado – UPG de Ingeniería y Arquitectura · Universidad Peruana Unión**

---

## Descripción

Esta unidad contiene el **Producto 1 · Proyecto integrador** del curso *Machine Learning y Deep Learning*.

El entregable consiste en la **definición del problema**, la **preparación de los datos** y la construcción de un **modelo de referencia k-NN** con análisis de sesgo–varianza.

## Contenido

| Archivo | Descripción |
|---------|-------------|
| `S01_Producto1.ipynb` | Notebook del Producto 1. Incluye un ejemplo de referencia completo con el conjunto de datos `diabetes` de scikit-learn (regresión). |

## Estructura del notebook

1. **Configuración** – Librerías y semilla de reproducibilidad.
2. **Definición del problema** – Dominio, pregunta de investigación, variable de respuesta, métrica principal y costo de los errores.
3. **Carga y descripción de los datos**.
4. **Preparación de los datos** (imputación, escalado, partición).
5. **Modelo de referencia trivial** (`DummyRegressor` / `DummyClassifier`).
6. **Modelo k-NN** con selección de hiperparámetros y análisis de sesgo–varianza (curvas de aprendizaje y validación).
7. **Evaluación final** en el conjunto de prueba.
8. **Discusión** de resultados, limitaciones y próximos pasos.
9. **Reproducibilidad** y referencias.

## Cómo usar

1. Abrir `S01_Producto1.ipynb` en [Google Colab](https://colab.research.google.com/) o Jupyter.
2. Ejecutar **Entorno de ejecución → Reiniciar y ejecutar todas**.
3. Sustituir el ejemplo de referencia (dataset `diabetes`) por los datos del proyecto propio en las celdas marcadas con `# TODO`.
4. Si el problema es de clasificación, utilizar las alternativas indicadas (`KNeighborsClassifier`, tasa de error, partición estratificada, etc.).

## Autor

**Benavidez Yzquierdo Sanchez**  
Ingeniero de Sistemas – Especialidad en Ciencia de Datos  
Universidad Peruana Unión

## Docente

**Johann A. Ospina-Galindez**

---

*Curso: Machine Learning y Deep Learning · 2026*
