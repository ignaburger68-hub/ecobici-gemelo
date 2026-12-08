# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 15:35 (hora de Ciudad de México).

## Último pronóstico: 08/12 15:35 a 16:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.1 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 0 / 31 | 1.00 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.99 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 20 / 20 | 0.00 | 0.99 | 15-20 |
| 048 Independencia - Azueta | 0 / 10 | 0.94 | 0.02 | 0-5 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.01 | 0.94 | 6-13 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.92 | 17-23 |
| 450 Ramos Arizpe- Av México Teno | 1 / 27 | 0.84 | 0.00 | 0-5 |
| 116 Londres-Roma | 18 / 19 | 0.00 | 0.74 | 9-18 |
| 107-108 Tolsa-Balderas | 1 / 57 | 0.67 | 0.00 | 1-12 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.67 | 18-28 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 114 (22/23) a 270 (0/31)
2. Llevar **12 bicis** de 020 (20/20) a 263 (0/28)
3. Llevar **7 bicis** de 116 (18/19) a 450 (1/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1550 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.094 |
| Persistencia | 0.213 | 0.081 |
| Persistencia 0/1 | 0.213 | 0.081 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
