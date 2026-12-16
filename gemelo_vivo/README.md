# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 12:53 (hora de Ciudad de México).

## Último pronóstico: 16/12 12:53 a 13:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.7 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 112 Av. Morelos-Abraham González | 0 / 18 | 0.98 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.97 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 0 / 23 | 0.97 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 0 / 11 | 0.96 | 0.01 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 26 | 0.93 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.81 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 24 / 25 | 0.00 | 0.79 | 18-25 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.74 | 10-17 |
| 116 Londres-Roma | 20 / 22 | 0.00 | 0.72 | 16-22 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 114 (20/20) a 041 (1/26)
2. Llevar **12 bicis** de 116 (20/22) a 010 (0/23)
3. Llevar **7 bicis** de 115 (24/25) a 086 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2097 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.198 | 0.093 |
| Persistencia 0/1 | 0.198 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
