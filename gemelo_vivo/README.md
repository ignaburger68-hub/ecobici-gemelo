# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 13:37 (hora de Ciudad de México).

## Último pronóstico: 02/12 13:37 a 14:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 23 | 1.00 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 0 / 9 | 1.00 | 0.01 | 0-3 |
| 270 De la República-Ponciano Arr | 0 / 25 | 0.99 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.98 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 1 / 10 | 0.94 | 0.01 | 0-5 |
| 031 Hamburgo - Insurgentes | 1 / 31 | 0.93 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 1 / 26 | 0.92 | 0.00 | 0-7 |
| 003 Reforma - Insurgentes | 1 / 27 | 0.90 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 13 | 0.89 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 113 (13/14) a 048 (0/9)
2. Llevar **9 bicis** de 114 (15/18) a 555 (1/26)
3. Llevar **8 bicis** de 117 (16/29) a 003 (1/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1111 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.239 | 0.083 |
| Persistencia | 0.241 | 0.060 |
| Persistencia 0/1 | 0.241 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
