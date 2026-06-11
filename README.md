# Portafolio de Aprendizaje Automatico

Este repositorio reune los notebooks desarrollados durante la asignatura de Aprendizaje Automatico. El contenido esta organizado por tema, empezando con clasificacion supervisada y procesamiento de datos, continuando con redes neuronales para texto y cerrando con aprendizaje por refuerzo.

La idea del repositorio es dejar evidencia del proceso completo: preparacion de datos, extraccion de caracteristicas, entrenamiento de modelos, ajuste de hiperparametros, evaluacion de resultados y comparacion entre metodos.

## Guia de uso local con uv

Requisitos previos:

- Tener `uv` instalado.
- Usar Python 3.10, definido en `.python-version`.

Crear el entorno e instalar dependencias:

```bash
uv sync
```

Registrar el kernel para usarlo en Jupyter o VSCode:

```bash
uv run python -m ipykernel install --user --name aprendizaje-automatico-portafolio --display-name "Aprendizaje Automatico Portafolio"
```

Abrir JupyterLab:

```bash
uv run jupyter lab
```

Luego abre los notebooks desde la carpeta `notebooks/` y selecciona el kernel **Aprendizaje Automatico Portafolio**.

## Orden de los notebooks

| # | Notebook | Tema |
|---|---|---|
| 01 | `01_clasificacion_multimodal.ipynb` | Clasificacion multimodal con HOG, LBP, PCA y KNN |
| 02 | `02_descriptores_audio.ipynb` | Extraccion de caracteristicas de audio |
| 03 | `03_audio_random_forest_xgboost.ipynb` | Clasificacion de audio con Random Forest, GridSearchCV, RandomizedSearchCV y XGBoost |
| 04 | `04_rnn_lstm_clasificacion_texto.ipynb` | Clasificacion de texto con RNN y LSTM |
| 05 | `05_fundamentos_aprendizaje_refuerzo.ipynb` | Fundamentos de aprendizaje por refuerzo |
| 06 | `06_blackjack_montecarlo.ipynb` | Metodo Monte Carlo en Blackjack |
| 07 | `07_taxi_programacion_dinamica_montecarlo.ipynb` | Taxi-v3 con Programacion Dinamica y Monte Carlo |
| 08 | `08_cliffwalking_sarsa_qlearning.ipynb` | SARSA y Q-Learning en CliffWalking |

## Clasificacion multimodal

El primer notebook trabaja con clasificacion usando descriptores visuales. Se extraen caracteristicas mediante HOG y LBP, se aplica reduccion de dimensionalidad con PCA y se entrena un clasificador KNN.

Este ejercicio resume una parte importante del flujo clasico de machine learning: transformar datos no tabulares en vectores de caracteristicas, normalizarlos, visualizarlos y evaluar un modelo supervisado.

## Procesamiento y clasificacion de audio

Los notebooks de audio estan divididos en dos partes. Primero se extraen descriptores acusticos a partir de audios de numeros hablados. Luego se usan esas caracteristicas para entrenar y comparar modelos de clasificacion.

En esta seccion se aplican tecnicas como MFCC, escalamiento, PCA, Random Forest, busqueda en rejilla, busqueda aleatoria y XGBoost.

## Clasificacion de texto con RNN y LSTM

Este notebook explora una tarea de clasificacion binaria de texto usando redes neuronales recurrentes. Se comparan modelos RNN y LSTM, incluyendo ajustes de hiperparametros y reportes de clasificacion.

La comparacion permite observar como las arquitecturas recurrentes procesan secuencias y como cambia el rendimiento segun la configuracion del entrenamiento.

## Aprendizaje por refuerzo

La ultima parte del repositorio esta enfocada en aprendizaje por refuerzo. Primero se presentan fundamentos como evaluacion de politica, mejora de politica e iteracion de valores. Despues se aplican metodos en entornos clasicos:

- Blackjack con Monte Carlo.
- Taxi-v3 con Programacion Dinamica y Monte Carlo.
- CliffWalking con SARSA y Q-Learning.

Estos notebooks permiten comparar metodos basados en modelo, metodos libres de modelo, aprendizaje on-policy y aprendizaje off-policy.

## Estructura del repositorio

```text
aprendizaje-automatico-portafolio/
|-- README.md
|-- pyproject.toml
|-- uv.lock
|-- .python-version
|-- .gitignore
|-- notebooks/
|   |-- 01_clasificacion_multimodal.ipynb
|   |-- 02_descriptores_audio.ipynb
|   |-- 03_audio_random_forest_xgboost.ipynb
|   |-- 04_rnn_lstm_clasificacion_texto.ipynb
|   |-- 05_fundamentos_aprendizaje_refuerzo.ipynb
|   |-- 06_blackjack_montecarlo.ipynb
|   |-- 07_taxi_programacion_dinamica_montecarlo.ipynb
|   `-- 08_cliffwalking_sarsa_qlearning.ipynb
|-- assets/
`-- data/
```

## Notas importantes

- Los comandos `pip install` dentro de los notebooks fueron reemplazados por notas, porque las dependencias se gestionan con `uv` desde `pyproject.toml`.
- No se incluyen datasets pesados. En `data/README.md` se pueden documentar enlaces, fuentes o instrucciones de descarga.
- Algunos notebooks antiguos usaban `gym==0.17.3` y entornos como `FrozenLake-v0` o `Blackjack-v0`. El entorno principal usa `gym==0.23.1`; si aparece un error de entorno deprecado, se puede cambiar `-v0` por `-v1` en el notebook correspondiente.
- El notebook de Taxi usa `gymnasium`, por eso el entorno incluye tanto `gym` como `gymnasium`.
- La carpeta `.venv/` se crea localmente con `uv`, pero no se debe subir al repositorio.

## Tecnologias usadas

| Tecnologia | Descripcion |
|---|---|
| Python | Lenguaje principal usado en los notebooks. |
| uv | Gestion del entorno y dependencias. |
| Jupyter | Ejecucion interactiva de notebooks. |
| NumPy / Pandas | Analisis y manipulacion de datos. |
| Matplotlib | Visualizacion de resultados. |
| Scikit-learn | Modelos clasicos, metricas y optimizacion. |
| Scikit-image | Extraccion de caracteristicas visuales. |
| Librosa | Procesamiento y descriptores de audio. |
| TensorFlow | Modelos RNN y LSTM para texto. |
| Gym / Gymnasium | Entornos de aprendizaje por refuerzo. |
| XGBoost | Clasificacion supervisada basada en boosting. |
