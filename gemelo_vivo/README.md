# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 11:56 (hora de Ciudad de México).

## Último pronóstico: 16/12 11:56 a 12:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 29 / 29 | 0.00 | 1.00 | 24-29 |
| 098 Emilio Dondé-Av. Balderas | 31 / 31 | 0.00 | 0.99 | 28-31 |
| 112 Av. Morelos-Abraham González | 0 / 19 | 0.98 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.85 | 11-17 |
| 114 Lucerna-Abraham González | 18 / 20 | 0.00 | 0.85 | 17-20 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.84 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 1 / 16 | 0.72 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.62 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.61 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 2 / 11 | 0.50 | 0.01 | 0-6 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 117 (29/29) a 256 (1/20)
2. Llevar **11 bicis** de 114 (18/20) a 112 (0/19)
3. Llevar **13 bicis** de 098 (31/31) a 041 (2/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2093 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.198 | 0.093 |
| Persistencia 0/1 | 0.198 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
