# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 14:35 (hora de Ciudad de México).

## Último pronóstico: 22/12 14:35 a 15:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**25.0 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.87** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 32 | 0.75 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.74 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 33 / 35 | 0.00 | 0.72 | 28-35 |
| 010 Reforma - Ramírez | 3 / 23 | 0.70 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.66 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 2 / 16 | 0.57 | 0.01 | 0-9 |
| 048 Independencia - Azueta | 7 / 9 | 0.07 | 0.55 | 2-9 |
| 003 Reforma - Insurgentes | 3 / 30 | 0.45 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 5 / 15 | 0.42 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 031 (33/35) a 256 (0/21)
2. Llevar **9 bicis** de 114 (20/22) a 041 (2/32)
3. Llevar **10 bicis** de 119 (21/28) a 010 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2532 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
