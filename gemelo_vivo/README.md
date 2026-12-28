# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 11:02 (hora de Ciudad de México).

## Último pronóstico: 28/12 11:02 a 12:02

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
| 008 Reforma - General Prim | 0 / 16 | 1.00 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 1 / 27 | 0.74 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.74 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.64 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 10 | 0.01 | 0.64 | 4-10 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.51 | 26-30 |
| 003 Reforma - Insurgentes | 3 / 27 | 0.31 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 16 / 19 | 0.00 | 0.29 | 12-18 |
| 263 Sadi Carnot - Gómez Farias | 4 / 29 | 0.09 | 0.00 | 1-6 |
| 112 Av. Morelos-Abraham González | 5 / 23 | 0.09 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 098 (28/30) a 270 (1/27)
2. Llevar **4 bicis** de 048 (9/10) a 008 (0/16)
3. Llevar **7 bicis** de 118 (16/19) a 086 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2944 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
