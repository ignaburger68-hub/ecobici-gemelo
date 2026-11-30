# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 07:37 (hora de Ciudad de México).

## Último pronóstico: 30/11 07:36 a 08:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 555 Ribera de San Cosme - Insurg | 0 / 28 | 1.00 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 22 | 1.00 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 15-19 |
| 256 Gómez Farías-Sadi Carnot | 0 / 17 | 0.92 | 0.00 | 3-11 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.87 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 3 / 11 | 0.86 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 2 / 9 | 0.70 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 118 (19/19) a 555 (0/28)
2. Llevar **10 bicis** de 115 (10/21) a 010 (0/22)
3. Llevar **11 bicis** de 119 (20/26) a 263 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

944 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.237 | 0.059 |
| Persistencia 0/1 | 0.237 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
