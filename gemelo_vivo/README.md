# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 14:52 (hora de Ciudad de México).

## Último pronóstico: 08/12 14:52 a 15:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.3 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 20 / 20 | 0.00 | 0.97 | 14-20 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.96 | 0.00 | 0-9 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.90 | 14-20 |
| 048 Independencia - Azueta | 1 / 10 | 0.78 | 0.06 | 1-8 |
| 010 Reforma - Ramírez | 3 / 24 | 0.71 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 2 / 20 | 0.70 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 23 / 24 | 0.00 | 0.62 | 12-23 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.61 | 16-23 |
| 118 Liverpool-Dinamarca | 15 / 16 | 0.01 | 0.59 | 8-16 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 116 (19/20) a 263 (0/29)
2. Llevar **10 bicis** de 020 (20/20) a 010 (3/24)
3. Llevar **10 bicis** de 098 (27/29) a 256 (2/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1547 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
