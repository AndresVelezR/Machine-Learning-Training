# Machine Learning Training

Fundamentos de ciencia de datos y machine learning **implementados desde cero**, en 11 notebooks de Jupyter que van de pandas y visualización
hasta una CNN (LeNet-5) en PyTorch y un solucionador SAT (DPLL).

La idea de cada notebook es la misma: primero se implementa el algoritmo a mano con NumPy (convolución, sigmoide, max-pooling,
softmax, descenso de gradiente…) y después se compara con la librería de referencia (scikit-learn, OpenCV, PyTorch), en resultados y en tiempo.

## Contenido

| # | Notebook | Qué se hace | Herramientas |
|---|---|---|---|
| 02 | [Visualización de datos](notebooks/02-data-visualization/02-data-visualization.ipynb) | EDA de costos de seguros médicos: histogramas, densidad, violín, box plots y barras agrupadas por fumador, región y sexo. | pandas, matplotlib, seaborn |
| 03 | [Repaso de Python](notebooks/03-python-review/03-python-review.ipynb) | Comprensión de listas, diccionarios, lectura de archivos y conteo de frecuencias sobre datos de vivienda. | Python, pandas |
| 04 | [NumPy y regresión lineal](notebooks/04-numpy-linear-regression/04-numpy-linear-regression.ipynb) | Operaciones matriciales con NumPy y regresión lineal con visualización de la recta y los residuos. | NumPy, scikit-learn |
| 05 | [Limpieza y transformación de datos](notebooks/05-data-wrangling-pandas/05-data-wrangling-pandas.ipynb) | Filtrado, métricas derivadas, agregaciones, ordenamiento y valores faltantes (libros de Goodreads y datos diarios de COVID-19). | pandas |
| 06 | [Regresión logística desde cero](notebooks/06-logistic-regression-from-scratch/06-logistic-regression-from-scratch.ipynb) | Sigmoide, actualización por gradiente y frontera de decisión implementadas a mano; comparación con `LogisticRegression`. | NumPy, scikit-learn |
| 07 | [Filtros de imagen y convolución](notebooks/07-image-filtering-convolution/07-image-filtering-convolution.ipynb) | Convolución con bucles: filtro de media, enfoque y gradientes; detección de bordes con Sobel. | NumPy, OpenCV |
| 08 | [Esquinas de Harris y clasificación](notebooks/08-harris-corners-feature-classification/08-harris-corners-feature-classification.ipynb) | Detector de Harris, convolución vectorizada (bucle vs. NumPy, en tiempo) y clasificación de imágenes con mapas de características manuales. | OpenCV, NumPy |
| 09 | [Capas de una CNN desde cero](notebooks/09-cnn-layers-from-scratch/09-cnn-layers-from-scratch.ipynb) | Convolución, ReLU, max-pooling, capa lineal y softmax a mano, validadas contra `torch.nn` y comparadas en tiempo. | NumPy, PyTorch |
| 10 | [LeNet-5 en MNIST](notebooks/10-lenet5-mnist-pytorch/10-lenet5-mnist-pytorch.ipynb) | Arquitectura LeNet-5 capa por capa, entrenada 10 épocas: **98,26 % de exactitud** en el conjunto de prueba (10.000 imágenes). | PyTorch, torchvision |
| 11 | [Lógica proposicional y SAT](notebooks/11-propositional-logic-sat/11-propositional-logic-sat.ipynb) | Fórmulas y satisfacibilidad con SymPy, recursión (Fibonacci y su costo) y búsqueda en profundidad. | SymPy |
| 12 | [Solucionador SAT DPLL](notebooks/12-dpll-sat-solver/12-dpll-sat-solver.ipynb) | Lectura de CNF en DIMACS, propagación unitaria, eliminación de literales puros y DPLL completo; comparación con el solver Glucose. | Python, Glucose |

## Cómo ejecutarlo

```bash
git clone https://github.com/AndresVelezR/Machine-Learning-Training.git
cd Machine-Learning-Training
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

- Los datasets pequeños vienen en la carpeta de cada notebook. MNIST/EMNIST se descargan solos la primera vez (notebooks 02, 08 y 10).
- El notebook 12 incluye el código fuente de Glucose 4.2.1 (`glucose-4.2.1.zip`); se compila con `make` desde el propio notebook.
  Las fórmulas de prueba (`randcnf/`) no están en el repositorio: pon tus archivos `.cnf` en esa carpeta para correr la comparación.

## Qué muestra este repositorio

- Entender qué hay **dentro** de los modelos y no solo llamarlos: cada pieza se programa y se verifica contra la implementación de referencia.
- Medir: comparaciones de tiempo bucle → NumPy → PyTorch, y DPLL frente a un solver industrial.
- Flujo completo de datos: carga, limpieza, EDA, modelado y visualización.

---

Autor: **Andrés Vélez Rendón** · [GitHub](https://github.com/AndresVelezR)
