# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 10:47 (hora de Ciudad de México).

## Último pronóstico: 28/12 10:47 a 11:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.2 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.82 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 16 | 0.72 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 9 / 10 | 0.04 | 0.55 | 3-10 |
| 003 Reforma - Insurgentes | 2 / 25 | 0.52 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 5 / 24 | 0.32 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 3 / 29 | 0.23 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 4 / 23 | 0.21 | 0.00 | 1-7 |
| 270 De la República-Ponciano Arr | 6 / 29 | 0.19 | 0.00 | 0-8 |
| 118 Liverpool-Dinamarca | 15 / 19 | 0.00 | 0.16 | 11-18 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 118 (15/19) a 086 (0/17)
2. Llevar **3 bicis** de 048 (9/10) a 256 (1/22)
3. Llevar **7 bicis** de 098 (26/30) a 008 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2943 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
