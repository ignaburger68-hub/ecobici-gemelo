# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 21:21 (hora de Ciudad de México).

## Último pronóstico: 23/12 21:21 a 22:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.97 | 17-20 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.93 | 9-11 |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.92 | 31-34 |
| 041 Reforma - Av. de la Repúblic | 30 / 31 | 0.00 | 0.89 | 28-31 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.73 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.67 | 11-17 |
| 112 Av. Morelos-Abraham González | 1 / 22 | 0.67 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.54 | 15-19 |
| 270 De la República-Ponciano Arr | 28 / 31 | 0.00 | 0.51 | 25-31 |
| 008 Reforma - General Prim | 13 / 16 | 0.00 | 0.15 | 10-15 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (19/20) a 256 (1/23)
2. Llevar **14 bicis** de 029 (33/34) a 112 (1/22)
3. Llevar **17 bicis** de 041 (30/31) a 107-108 (21/57)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2632 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.184 | 0.108 |
| Persistencia | 0.180 | 0.096 |
| Persistencia 0/1 | 0.180 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
