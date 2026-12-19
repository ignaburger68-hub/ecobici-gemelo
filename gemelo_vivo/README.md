# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 16:35 (hora de Ciudad de México).

## Último pronóstico: 19/12 16:35 a 17:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.98 | 16-22 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.98 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.97 | 6-11 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.96 | 9-15 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.96 | 0.01 | 0-8 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.81 | 23-27 |
| 031 Hamburgo - Insurgentes | 33 / 35 | 0.00 | 0.76 | 27-35 |
| 119 Turín-Abraham González | 27 / 29 | 0.00 | 0.74 | 23-29 |
| 114 Lucerna-Abraham González | 18 / 20 | 0.00 | 0.66 | 15-20 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.60 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (22/22) a 041 (0/28)
2. Llevar **7 bicis** de 031 (33/35) a 086 (0/15)
3. Llevar **12 bicis** de 119 (27/29) a 010 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2328 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
