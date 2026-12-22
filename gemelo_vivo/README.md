# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 11:29 (hora de Ciudad de México).

## Último pronóstico: 22/12 11:29 a 12:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.7 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.82** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 0.98 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.97 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.80 | 15-19 |
| 098 Emilio Dondé-Av. Balderas | 30 / 31 | 0.00 | 0.74 | 28-31 |
| 012 Río Lerma - Villalongín | 13 / 14 | 0.00 | 0.69 | 9-14 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.64 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.61 | 8-14 |
| 048 Independencia - Azueta | 7 / 9 | 0.05 | 0.41 | 2-8 |
| 026 Reforma - Versalles | 11 / 13 | 0.00 | 0.40 | 7-13 |
| 259 Tómas Alva Edison-Ponciano A | 4 / 26 | 0.31 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 118 (18/19) a 041 (0/32)
2. Llevar **8 bicis** de 098 (30/31) a 256 (0/21)
3. Llevar **6 bicis** de 012 (13/14) a 086 (2/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2519 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.185 | 0.095 |
| Persistencia 0/1 | 0.185 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
