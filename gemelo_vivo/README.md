# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 13:12 (hora de Ciudad de México).

## Último pronóstico: 23/12 13:11 a 14:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**24.0 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.99 | 5-11 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 25 | 0.98 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.94 | 12-15 |
| 114 Lucerna-Abraham González | 21 / 22 | 0.00 | 0.84 | 17-22 |
| 555 Ribera de San Cosme - Insurg | 4 / 32 | 0.62 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.60 | 0.01 | 0-7 |
| 008 Reforma - General Prim | 3 / 17 | 0.55 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 5 / 30 | 0.46 | 0.00 | 0-8 |
| 263 Sadi Carnot - Gómez Farias | 2 / 29 | 0.45 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 3 / 28 | 0.44 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (14/15) a 555 (4/32)
2. Llevar **6 bicis** de 048 (11/11) a 259 (0/25)
3. Llevar **11 bicis** de 114 (21/22) a 041 (5/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2598 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.186 | 0.107 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
