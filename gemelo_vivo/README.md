# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 15:05 (hora de Ciudad de México).

## Último pronóstico: 09/12 15:04 a 16:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.92 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 8 / 9 | 0.04 | 0.92 | 3-9 |
| 118 Liverpool-Dinamarca | 14 / 14 | 0.02 | 0.92 | 5-13 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.88 | 0.00 | 0-10 |
| 010 Reforma - Ramírez | 1 / 22 | 0.87 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 17 | 0.83 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.80 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.73 | 18-23 |
| 119 Turín-Abraham González | 15 / 16 | 0.02 | 0.66 | 5-15 |
| 263 Sadi Carnot - Gómez Farias | 2 / 27 | 0.60 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 086 (8/9) a 012 (1/12)
2. Llevar **12 bicis** de 114 (22/23) a 010 (1/22)
3. Llevar **6 bicis** de 118 (14/14) a 020 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1620 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.210 | 0.082 |
| Persistencia 0/1 | 0.210 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
