# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 15:21 (hora de Ciudad de México).

## Último pronóstico: 08/12 15:21 a 16:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.3 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 1.00 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.98 | 18-23 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.98 | 10-19 |
| 118 Liverpool-Dinamarca | 16 / 16 | 0.01 | 0.96 | 8-16 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.94 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.81 | 0.00 | 1-8 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.77 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.72 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.67 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.66 | 19-29 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 114 (23/23) a 270 (1/31)
2. Llevar **9 bicis** de 116 (20/20) a 263 (0/28)
3. Llevar **8 bicis** de 118 (16/16) a 010 (4/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1549 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.094 |
| Persistencia | 0.213 | 0.081 |
| Persistencia 0/1 | 0.213 | 0.081 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
