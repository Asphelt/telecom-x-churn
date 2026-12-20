# Telecom X — Análisis y modelo de evasión de clientes (churn)

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Asphelt/telecom-x-churn/blob/main/TelecomX.ipynb)

Este proyecto analiza por qué los clientes de Telecom X cancelan el servicio (churn) y construye modelos que estiman qué clientes tienen mayor probabilidad de irse.

## Resultados principales

- La tasa de churn general es de **26.5%**.
- El churn es de **41.3%** en contratos mes a mes, frente a **2.8%** en contratos de dos años.
- Los clientes con fibra óptica tienen churn de **40.6%**, contra **18.4%** con DSL.
- El cheque electrónico tiene el churn más alto (**43.8%**).
- Los clientes que cancelan tienen una mediana de antigüedad de **10 meses**, frente a **38 meses** de los que se quedan.
- Regresión logística: ROC AUC de **0.843** (recall de churn 0.52). Random Forest: ROC AUC de **0.826** (recall de churn 0.64).

El detalle completo y las recomendaciones están en las secciones 9 y 10 del notebook.

## Datos

Archivo `TelecomX_Data.json` con 7,267 registros y 6 columnas, cuatro de ellas anidadas:

| Columna | Descripción |
|---|---|
| `customerID` | Identificador del cliente |
| `Churn` | Si el cliente canceló (`Yes`/`No`) |
| `customer` | Género, `SeniorCitizen`, `Partner`, `Dependents`, `tenure` |
| `phone` | `PhoneService`, `MultipleLines` |
| `internet` | `InternetService`, seguridad, respaldo, protección de dispositivo, soporte, streaming |
| `account` | `Contract`, `PaperlessBilling`, `PaymentMethod`, `Charges.Monthly`, `Charges.Total` |

Fuente de los datos: reto de Alura Latam, proyecto Telecom X.

## Cómo ejecutarlo

Requiere Python 3.8 o superior.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook TelecomX.ipynb
```

Coloca `TelecomX_Data.json` en la misma carpeta del notebook y ejecuta las celdas en orden. También puedes abrirlo directamente en Google Colab con el botón de arriba, después de subir el JSON al entorno.

## Estructura

```
telecom-x-churn/
├── TelecomX.ipynb             # Limpieza, EDA, modelos y conclusiones
├── TelecomX_Data.json         # Datos
└── README.md
```

## Notas de limpieza

- Se eliminan 224 registros sin etiqueta de `Churn`.
- Los 11 nulos de `Charges.Total` corresponden a clientes con `tenure = 0`, por lo que se imputan con 0.
- Se descarta `Cuentas_Diarias`, ya que es una transformación lineal de `Charges.Monthly` y genera colinealidad.
