# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 14:40 (hora de Ciudad de México).

## Último pronóstico: 24/12 14:40 a 15:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · sin lluvia · viento 14 km/h · día hábil

El clima multiplica los **retiros por 0.75** y las **devoluciones por 0.81** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.99 | 28-34 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 25 | 0.98 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.98 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.96 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.96 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 1 / 24 | 0.92 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 27 / 29 | 0.00 | 0.83 | 26-29 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.80 | 22-26 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.72 | 6-11 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (34/34) a 115 (1/24)
2. Llevar **14 bicis** de 450 (27/29) a 114 (0/23)
3. Llevar **13 bicis** de 259 (25/26) a 010 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2675 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
