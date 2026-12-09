# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 07:43 (hora de Ciudad de México).

## Último pronóstico: 09/12 07:43 a 08:43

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
| 116 Londres-Roma | 0 / 17 | 0.98 | 0.03 | 2-13 |
| 119 Turín-Abraham González | 1 / 19 | 0.94 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 0 / 22 | 0.93 | 0.00 | 2-13 |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.87 | 0.00 | 5-15 |
| 008 Reforma - General Prim | 1 / 14 | 0.71 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 3 / 20 | 0.62 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 5 / 10 | 0.53 | 0.23 | 0-7 |
| 118 Liverpool-Dinamarca | 7 / 16 | 0.00 | 0.50 | 9-16 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.50 | 0.00 | 1-8 |
| 048 Independencia - Azueta | 4 / 9 | 0.50 | 0.01 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 117 (14/28) a 119 (1/19)
2. Llevar **6 bicis** de 118 (7/16) a 112 (3/20)
3. Llevar **3 bicis** de 026 (8/12) a 116 (0/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1589 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
