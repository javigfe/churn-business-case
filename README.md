# Predicción de churn de clientes

Proyecto completo de *machine learning* para identificar qué clientes tienen riesgo
de darse de baja, con el fin de poder contactarlos a tiempo.

## Metodología

- Preparación de los datos
- Modelo XGBoost con scikit-learn
- Ajuste de hiperparámetros con `GridSearchCV`
- Evaluación con matriz de confusión, `classification_report`
  e importancia de variables

## Cómo ejecutarlo

### En el navegador

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/javigfe/churn_business_case/HEAD)

1. Pulsa el botón y espera a que cargue (puede tardar unos minutos).
2. Abre el archivo `.ipynb`.
3. En el menú, selecciona **Run → Run All Cells**.

### En tu ordenador

Necesitas Python 3.12 o superior (recomendado 3.13).

1. Descarga el proyecto con **Code → Download ZIP** y descomprímelo,
   o clona el repositorio.
2. En una terminal, desde la carpeta del proyecto, instala las librerías:

   ```
   python -m pip install -r requirements.txt
   ```

3. Abre el archivo `.ipynb` con Jupyter (`jupyter notebook`),
   VS Code o el editor que prefieras.
