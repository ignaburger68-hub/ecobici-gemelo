# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 15:10 (hora de Ciudad de México).

## Último pronóstico: 10/12 15:09 a 16:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.98 | 0.00 | 0-5 |
| 116 Londres-Roma | 19 / 19 | 0.00 | 0.98 | 12-19 |
| 119 Turín-Abraham González | 25 / 25 | 0.00 | 0.93 | 14-24 |
| 010 Reforma - Ramírez | 1 / 22 | 0.89 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 11 / 12 | 0.01 | 0.88 | 5-12 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.76 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 2 / 19 | 0.64 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.62 | 9-18 |
| 003 Reforma - Insurgentes | 26 / 28 | 0.00 | 0.59 | 21-28 |
| 012 Río Lerma - Villalongín | 4 / 13 | 0.52 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 116 (19/19) a 085 (0/15)
2. Llevar **8 bicis** de 086 (11/12) a 010 (1/22)
3. Llevar **9 bicis** de 119 (25/25) a 263 (1/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1692 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.207 | 0.084 |
| Persistencia 0/1 | 0.207 | 0.084 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
