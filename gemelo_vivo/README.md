# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 20:22 (hora de Ciudad de México).

## Último pronóstico: 18/12 20:22 a 21:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.9 °C** · sin lluvia · viento 13 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.91** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 1.00 | 25-27 |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.99 | 28-31 |
| 010 Reforma - Ramírez | 0 / 22 | 0.99 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 1 / 22 | 0.90 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 28 / 29 | 0.00 | 0.87 | 23-29 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.85 | 7-10 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.81 | 11-15 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.70 | 9-15 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.69 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 2 / 15 | 0.63 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 029 (31/31) a 010 (0/22)
2. Llevar **14 bicis** de 098 (27/27) a 115 (1/22)
3. Llevar **10 bicis** de 270 (28/29) a 112 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2272 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.191 | 0.107 |
| Persistencia | 0.189 | 0.097 |
| Persistencia 0/1 | 0.189 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
