# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 07:57 (hora de Ciudad de México).

## Último pronóstico: 09/12 07:57 a 08:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 8 | 0.99 | 0.08 | 0-3 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 2-10 |
| 119 Turín-Abraham González | 2 / 20 | 0.92 | 0.00 | 0-5 |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.83 | 0.00 | 4-14 |
| 026 Reforma - Versalles | 10 / 12 | 0.00 | 0.74 | 8-12 |
| 112 Av. Morelos-Abraham González | 2 / 20 | 0.72 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 8 / 30 | 0.70 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 14 | 0.62 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 10 / 16 | 0.00 | 0.62 | 10-16 |
| 012 Río Lerma - Villalongín | 11 / 12 | 0.10 | 0.59 | 1-11 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 117 (16/28) a 119 (2/20)
2. Llevar **7 bicis** de 118 (10/16) a 086 (0/8)
3. Llevar **8 bicis** de 026 (10/12) a 555 (8/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1590 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.096 |
| Persistencia | 0.212 | 0.083 |
| Persistencia 0/1 | 0.212 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
