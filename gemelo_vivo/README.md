# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 07:12 (hora de Ciudad de México).

## Último pronóstico: 15/12 07:12 a 08:12

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 32 / 32 | 0.00 | 0.98 | 26-32 |
| 012 Río Lerma - Villalongín | 13 / 14 | 0.00 | 0.89 | 7-14 |
| 256 Gómez Farías-Sadi Carnot | 20 / 21 | 0.00 | 0.81 | 12-20 |
| 118 Liverpool-Dinamarca | 11 / 18 | 0.00 | 0.81 | 16-18 |
| 048 Independencia - Azueta | 6 / 7 | 0.05 | 0.73 | 2-7 |
| 086 Sullivan-Insurgentes | 2 / 12 | 0.65 | 0.05 | 0-8 |
| 008 Reforma - General Prim | 12 / 14 | 0.00 | 0.62 | 11-14 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.54 | 7-14 |
| 010 Reforma - Ramírez | 22 / 25 | 0.00 | 0.49 | 14-25 |
| 263 Sadi Carnot - Gómez Farias | 28 / 29 | 0.00 | 0.32 | 20-28 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 118 (11/18) a 086 (2/12)
2. Llevar **13 bicis** de 270 (32/32) a 114 (2/23)
3. Llevar **6 bicis** de 012 (13/14) a 116 (4/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2002 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.090 |
| Persistencia 0/1 | 0.199 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
