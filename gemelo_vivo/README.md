# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 13:26 (hora de Ciudad de México).

## Último pronóstico: 23/12 13:26 a 14:26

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
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 11-15 |
| 555 Ribera de San Cosme - Insurg | 2 / 33 | 0.82 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.71 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 21 / 22 | 0.00 | 0.65 | 16-22 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.65 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 3 / 17 | 0.61 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 11 | 0.03 | 0.54 | 4-11 |
| 263 Sadi Carnot - Gómez Farias | 2 / 29 | 0.49 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 3 / 29 | 0.40 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.40 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (15/15) a 555 (2/33)
2. Llevar **8 bicis** de 114 (21/22) a 008 (3/17)
3. Llevar **6 bicis** de 118 (14/19) a 012 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2599 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
