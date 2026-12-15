# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 16:42 (hora de Ciudad de México).

## Último pronóstico: 15/12 16:42 a 17:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.6 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 13 / 14 | 0.00 | 0.99 | 10-14 |
| 048 Independencia - Azueta | 9 / 9 | 0.03 | 0.99 | 5-9 |
| 003 Reforma - Insurgentes | 0 / 31 | 0.98 | 0.00 | 0-8 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.98 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 13 / 14 | 0.00 | 0.91 | 8-14 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.83 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 24 / 25 | 0.00 | 0.77 | 17-25 |
| 010 Reforma - Ramírez | 2 / 23 | 0.68 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 3 / 22 | 0.64 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 086 (13/14) a 041 (0/27)
2. Llevar **9 bicis** de 012 (13/14) a 003 (0/31)
3. Llevar **6 bicis** de 048 (9/9) a 020 (1/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2042 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.048 |
| Sin resincronizar | 0.200 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
