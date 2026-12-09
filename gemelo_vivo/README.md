# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 15:33 (hora de Ciudad de México).

## Último pronóstico: 09/12 15:33 a 16:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.5 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 21 | 0.99 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 0 / 25 | 0.97 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 0 / 9 | 0.96 | 0.02 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 20 | 0.93 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.92 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.91 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.90 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 15 | 0.86 | 0.00 | 1-7 |
| 114 Lucerna-Abraham González | 20 / 23 | 0.00 | 0.67 | 17-23 |
| 086 Sullivan-Insurgentes | 8 / 10 | 0.11 | 0.65 | 2-10 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 114 (20/23) a 010 (0/21)
2. Llevar **13 bicis** de 107-108 (26/56) a 041 (1/29)
3. Llevar **6 bicis** de 119 (15/16) a 259 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1622 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.210 | 0.082 |
| Persistencia 0/1 | 0.210 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
