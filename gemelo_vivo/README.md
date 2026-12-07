# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 15:05 (hora de Ciudad de México).

## Último pronóstico: 07/12 15:05 a 16:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.99 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 0 / 30 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.93 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.84 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.81 | 0.00 | 0-6 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.80 | 14-22 |
| 115 Roma-Dinamarca | 4 / 25 | 0.76 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 3 / 18 | 0.73 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 20 / 21 | 0.00 | 0.58 | 15-21 |
| 003 Reforma - Insurgentes | 3 / 26 | 0.56 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 116 (21/22) a 115 (4/25)
2. Llevar **8 bicis** de 114 (20/21) a 085 (2/14)
3. Llevar **9 bicis** de 119 (23/25) a 263 (0/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1476 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.217 | 0.094 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
