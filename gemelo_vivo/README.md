# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 06:56 (hora de Ciudad de México).

## Último pronóstico: 16/12 06:56 a 07:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.4 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 1.00 | 10-13 |
| 008 Reforma - General Prim | 0 / 17 | 0.96 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 12 / 13 | 0.00 | 0.90 | 7-13 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.60 | 10-18 |
| 270 De la República-Ponciano Arr | 27 / 30 | 0.00 | 0.52 | 23-30 |
| 114 Lucerna-Abraham González | 2 / 20 | 0.52 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 28 / 29 | 0.00 | 0.40 | 21-28 |
| 119 Turín-Abraham González | 25 / 27 | 0.00 | 0.40 | 21-27 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.40 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.38 | 6-11 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 026 (13/13) a 041 (3/27)
2. Llevar **8 bicis** de 012 (12/13) a 008 (0/17)
3. Llevar **12 bicis** de 270 (27/30) a 114 (2/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2072 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
