# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 07:28 (hora de Ciudad de México).

## Último pronóstico: 09/12 07:28 a 08:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.3 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 14 | 0.98 | 0.00 | 0-5 |
| 116 Londres-Roma | 0 / 18 | 0.98 | 0.01 | 2-11 |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.81 | 0.00 | 5-18 |
| 119 Turín-Abraham González | 3 / 19 | 0.73 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 2 / 20 | 0.72 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 11 / 12 | 0.06 | 0.65 | 2-11 |
| 115 Roma-Dinamarca | 1 / 22 | 0.54 | 0.00 | 2-13 |
| 086 Sullivan-Insurgentes | 7 / 11 | 0.45 | 0.14 | 1-10 |
| 118 Liverpool-Dinamarca | 5 / 16 | 0.00 | 0.40 | 8-16 |
| 010 Reforma - Ramírez | 8 / 22 | 0.40 | 0.00 | 2-12 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 118 (5/16) a 119 (3/19)
2. Llevar **9 bicis** de 117 (13/28) a 112 (2/20)
3. Llevar **4 bicis** de 012 (11/12) a 116 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1588 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
