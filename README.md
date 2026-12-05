# Identificación de modelos SARIMA en R

Dieciséis series temporales para practicar el ajuste de modelos ARIMA y SARIMA, de la asignatura de Predicción de Series Temporales (Comillas ICAI, curso 2026-2027).

Cada script `Lab_SARIMA_XX.r` sigue el mismo método con su serie `ARIMA_XX.dat`:

1. Representar la serie y estabilizar la varianza (Box-Cox) si hace falta.
2. Decidir las diferenciaciones regular y estacional, con ayuda del test ADF.
3. Proponer el modelo a partir de la ACF y la PACF.
4. Estimarlo y comprobar que los coeficientes son significativos (`coeftest`).
5. Validar los residuos (ruido blanco) y predecir.

## Cómo ejecutarlo

Abre `SARIMA_Examples_v2/SARIMA_Examples_v2.Rproj` en RStudio e instala los paquetes:

```r
install.packages(c("fpp2", "ggplot2", "readxl", "lmtest", "tseries", "tidyverse"))
```

`MLTools` es el paquete de la asignatura y se instala aparte.

## Autores

Alonso Bernabé y Miguel Pajuelo.
