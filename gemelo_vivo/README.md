# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 15:18 (hora de Ciudad de México).

## Último pronóstico: 22/12 15:17 a 16:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**25.0 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.98 | 0.00 | 0-7 |
| 003 Reforma - Insurgentes | 0 / 30 | 0.97 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 1 / 22 | 0.95 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 14 | 0.83 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 33 / 35 | 0.00 | 0.83 | 29-35 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.81 | 0.00 | 0-9 |
| 048 Independencia - Azueta | 8 / 9 | 0.05 | 0.81 | 3-9 |
| 010 Reforma - Ramírez | 2 / 24 | 0.78 | 0.00 | 0-6 |
| 119 Turín-Abraham González | 25 / 28 | 0.00 | 0.51 | 20-28 |
| 118 Liverpool-Dinamarca | 16 / 18 | 0.00 | 0.43 | 8-17 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 031 (33/35) a 115 (1/22)
2. Llevar **12 bicis** de 119 (25/28) a 010 (2/24)
3. Llevar **5 bicis** de 048 (8/9) a 256 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2535 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
