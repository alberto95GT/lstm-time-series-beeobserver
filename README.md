# LSTM Time Series Forecasting — BeeObserver

**[English](#english)** · **[Español](#español)**

---

## English

Individual project for the *Deep Learning / Computational Learning II* course (University of Málaga), serving as groundwork for a future multivariate Bachelor's Thesis (TFG).

### Abstract

This study addresses internal beehive temperature forecasting using *Long Short-Term Memory* (LSTM) recurrent neural networks within the framework of precision beekeeping. Using real hourly measurements from the **BeeObserver** project, it examines how LSTM architectures respond to key time series challenges such as the 24-hour daily cycle and the sharp seasonal shift between summer and winter. The work evaluates prediction formulation, weight initialization, learning rate, capacity and depth, historical window, dropout, and forecast horizon, comparing LSTM against simple persistence, regularized linear regression (Ridge), and other recurrent architectures (Vanilla RNN and GRU). The results highlight the importance of increment-based modeling with cyclical hour encoding under seasonal shift, the value of compact depth over width on limited data, and the strong competitiveness of linear models in short univariate settings—motivating a future multivariate extension.

To explore the methodology, experiments, figures, and conclusions in detail, please open the **PDF article** directly.

### Contents

- `lstm_forecasting_beeobserver.pdf` — Technical article (English, 6 pages).
- `lstm_forecasting_beeobserver.ipynb` — Reproducible PyTorch notebook (English).
- `lstm_prediccion_beeobserver.pdf` — Technical article (Spanish, 6 pages).
- `lstm_prediccion_beeobserver.ipynb` — Reproducible PyTorch notebook (Spanish).

### Data & Requirements

The dataset comes from the official **BeeObserver** repository on Zenodo ([doi.org/10.5281/zenodo.10407693](https://doi.org/10.5281/zenodo.10407693), Senger et al., 2024). To re-run the notebooks, provide `datos.xlsx` in the expected path using Python 3.10+ with `torch`, `numpy`, `pandas`, `scikit-learn`, `matplotlib`, and `openpyxl` (verified on Google Colab GPU).

> **Note:** The plots and printed/table outputs embedded in the English notebook (`lstm_forecasting_beeobserver.ipynb`), as well as the figures in the English PDF article (`lstm_forecasting_beeobserver.pdf`), are preserved from the original Spanish execution. Re-running the English notebook with `datos.xlsx` will regenerate all plots and outputs in English.

### Author

**Alberto Gallego Tamayo** — Double Degree in Mathematics and Computer Science, University of Málaga.

---

## Español

Proyecto individual de la asignatura *Aprendizaje Profundo / Aprendizaje Computacional II* (Universidad de Málaga), concebido además como base para una futura extensión multivariante en el Trabajo de Fin de Grado (TFG).

### Resumen

En este trabajo se aborda la predicción de la temperatura interna de una colmena mediante redes neuronales recurrentes *Long Short-Term Memory* (LSTM), en el marco de la apicultura de precisión. A partir de mediciones horarias reales del proyecto **BeeObserver**, se analiza el comportamiento de arquitecturas LSTM ante retos propios de estos datos, como el ciclo diario de 24 horas y el acusado cambio estacional entre verano e invierno. El estudio evalúa el tipo de predicción, la inicialización de pesos, la tasa de aprendizaje, la capacidad y profundidad, la ventana histórica, el dropout y el horizonte futuro, comparando la LSTM frente a la persistencia simple, una regresión lineal regularizada (Ridge) y otras arquitecturas recurrentes (RNN Vanilla y GRU). Los resultados destacan la importancia de formular el problema en incrementos con codificación cíclica de la hora ante el cambio estacional, la ventaja de una arquitectura compacta y profunda con datos limitados y la competitividad de los modelos lineales en un escenario univariante corto, motivando el futuro paso a un enfoque multivariante.

Para consultar la metodología, los experimentos, las gráficas y las conclusiones del estudio, abre directamente el **artículo en PDF**.

### Contenido

- `lstm_prediccion_beeobserver.pdf` — Artículo técnico (español, 6 páginas).
- `lstm_prediccion_beeobserver.ipynb` — Cuaderno reproducible en PyTorch (español).
- `lstm_forecasting_beeobserver.pdf` — Artículo técnico (inglés, 6 páginas).
- `lstm_forecasting_beeobserver.ipynb` — Cuaderno reproducible en PyTorch (inglés).

### Datos y requisitos

Los datos proceden del repositorio oficial de **BeeObserver** en Zenodo ([doi.org/10.5281/zenodo.10407693](https://doi.org/10.5281/zenodo.10407693), Senger et al., 2024). Para reejecutar los cuadernos, añade `datos.xlsx` en la ruta esperada con Python 3.10+ y las librerías `torch`, `numpy`, `pandas`, `scikit-learn`, `matplotlib` y `openpyxl` (verificado en Google Colab con GPU).

> **Nota:** Las gráficas y salidas de texto/tablas embebidas en el cuaderno en inglés (`lstm_forecasting_beeobserver.ipynb`), así como las figuras del artículo en PDF en inglés (`lstm_forecasting_beeobserver.pdf`), provienen directamente de la ejecución original en castellano. Al reejecutar el cuaderno en inglés con `datos.xlsx` se regenerarán todas las gráficas y salidas en inglés.

### Autor

**Alberto Gallego Tamayo** — Doble Grado en Matemáticas e Ingeniería Informática, Universidad de Málaga.
