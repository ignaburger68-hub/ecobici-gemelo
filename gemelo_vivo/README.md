# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 16:07 (hora de Ciudad de México).

## Último pronóstico: 19/12 16:07 a 17:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.4 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 20 / 20 | 0.00 | 0.99 | 17-20 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.97 | 8-15 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.96 | 9-15 |
| 119 Turín-Abraham González | 28 / 29 | 0.00 | 0.95 | 25-29 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.81 | 23-27 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.65 | 12-18 |
| 048 Independencia - Azueta | 9 / 11 | 0.04 | 0.55 | 4-11 |
| 031 Hamburgo - Insurgentes | 31 / 35 | 0.00 | 0.55 | 26-35 |
| 116 Londres-Roma | 18 / 22 | 0.00 | 0.54 | 15-22 |
| 107-108 Tolsa-Balderas | 2 / 58 | 0.48 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 119 (28/29) a 107-108 (2/58)
2. Llevar **12 bicis** de 114 (20/20) a 041 (6/29)
3. Llevar **6 bicis** de 113 (15/15) a 026 (3/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2326 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
