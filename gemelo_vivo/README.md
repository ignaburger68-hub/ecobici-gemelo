# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 19:00 (hora de Ciudad de México).

## Último pronóstico: 11/12 19:00 a 20:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 1.00 | 30-34 |
| 114 Lucerna-Abraham González | 0 / 22 | 1.00 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 8 / 8 | 0.01 | 1.00 | 4-8 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 16-19 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.99 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 0 / 20 | 0.99 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.91 | 22-26 |
| 263 Sadi Carnot - Gómez Farias | 28 / 29 | 0.00 | 0.86 | 27-29 |
| 112 Av. Morelos-Abraham González | 22 / 23 | 0.00 | 0.81 | 18-23 |
| 256 Gómez Farías-Sadi Carnot | 20 / 21 | 0.00 | 0.81 | 15-21 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 029 (34/34) a 114 (0/22)
2. Llevar **14 bicis** de 260 (19/19) a 115 (0/20)
3. Llevar **7 bicis** de 048 (8/8) a 012 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1779 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.096 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
