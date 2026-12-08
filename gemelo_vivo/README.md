# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 13:11 (hora de Ciudad de México).

## Último pronóstico: 08/12 13:11 a 14:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 1.00 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.99 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 7-13 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.89 | 25-30 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.86 | 17-23 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.73 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 11 | 0.02 | 0.69 | 4-11 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.66 | 0.00 | 1-9 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.63 | 0.01 | 0-6 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.62 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 098 (29/30) a 041 (0/31)
2. Llevar **9 bicis** de 113 (13/13) a 256 (0/20)
3. Llevar **12 bicis** de 114 (22/23) a 010 (8/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1540 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.094 |
| Persistencia | 0.214 | 0.080 |
| Persistencia 0/1 | 0.214 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
