# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 14:28 (hora de Ciudad de México).

## Último pronóstico: 14/12 14:28 a 15:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 17 | 0.99 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 0 / 30 | 0.98 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.97 | 8-16 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.95 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.86 | 23-31 |
| 119 Turín-Abraham González | 27 / 29 | 0.00 | 0.80 | 22-29 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.79 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.79 | 14-22 |
| 112 Av. Morelos-Abraham González | 21 / 22 | 0.00 | 0.74 | 14-22 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 029 (31/32) a 041 (1/27)
2. Llevar **15 bicis** de 119 (27/29) a 003 (0/30)
3. Llevar **8 bicis** de 118 (17/17) a 020 (0/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1962 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
