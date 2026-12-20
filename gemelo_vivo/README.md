# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 18:01 (hora de Ciudad de México).

## Último pronóstico: 19/12 18:01 a 19:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.2 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.93 | 11-21 |
| 008 Reforma - General Prim | 1 / 16 | 0.80 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.78 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 5 / 23 | 0.71 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 2 / 10 | 0.66 | 0.03 | 0-6 |
| 012 Río Lerma - Villalongín | 12 / 14 | 0.00 | 0.63 | 10-14 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.53 | 6-13 |
| 118 Liverpool-Dinamarca | 15 / 18 | 0.00 | 0.49 | 13-18 |
| 026 Reforma - Versalles | 4 / 15 | 0.46 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 2 / 24 | 0.44 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 116 (22/22) a 041 (2/29)
2. Llevar **8 bicis** de 012 (12/14) a 112 (5/23)
3. Llevar **7 bicis** de 118 (15/18) a 008 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2334 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
