# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 16:53 (hora de Ciudad de México).

## Último pronóstico: 01/12 16:53 a 17:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.99 | 0.00 | 0-8 |
| 008 Reforma - General Prim | 13 / 13 | 0.04 | 0.97 | 4-13 |
| 555 Ribera de San Cosme - Insurg | 1 / 29 | 0.87 | 0.00 | 3-17 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.86 | 0.00 | 1-10 |
| 012 Río Lerma - Villalongín | 2 / 12 | 0.83 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 8 / 9 | 0.02 | 0.82 | 5-9 |
| 010 Reforma - Ramírez | 4 / 25 | 0.81 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 1 / 14 | 0.79 | 0.01 | 0-8 |
| 086 Sullivan-Insurgentes | 13 / 16 | 0.00 | 0.78 | 9-16 |
| 270 De la República-Ponciano Arr | 2 / 29 | 0.70 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (13/16) a 041 (0/30)
2. Llevar **7 bicis** de 008 (13/13) a 010 (4/25)
3. Llevar **6 bicis** de 048 (8/9) a 555 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1054 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.236 | 0.081 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
