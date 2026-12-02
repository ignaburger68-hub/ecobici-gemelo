# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 15:02 (hora de Ciudad de México).

## Último pronóstico: 02/12 15:02 a 16:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.2 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 16 | 0.99 | 0.00 | 0-7 |
| 107-108 Tolsa-Balderas | 7 / 7 | 0.31 | 0.97 | 1-7 |
| 012 Río Lerma - Villalongín | 10 / 10 | 0.07 | 0.96 | 3-10 |
| 114 Lucerna-Abraham González | 19 / 19 | 0.00 | 0.95 | 14-19 |
| 008 Reforma - General Prim | 1 / 13 | 0.92 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 17 / 18 | 0.01 | 0.92 | 8-18 |
| 031 Hamburgo - Insurgentes | 27 / 28 | 0.00 | 0.82 | 20-28 |
| 048 Independencia - Azueta | 1 / 9 | 0.70 | 0.13 | 1-8 |
| 116 Londres-Roma | 19 / 21 | 0.00 | 0.69 | 14-21 |
| 450 Ramos Arizpe- Av México Teno | 26 / 28 | 0.00 | 0.68 | 22-28 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 119 (17/18) a 118 (0/16)
2. Llevar **9 bicis** de 031 (27/28) a 008 (1/13)
3. Llevar **10 bicis** de 114 (19/19) a 115 (5/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1117 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
