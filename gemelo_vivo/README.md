# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 20:47 (hora de Ciudad de México).

## Último pronóstico: 16/12 20:47 a 21:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 21 | 1.00 | 0.00 | 0-1 |
| 008 Reforma - General Prim | 0 / 15 | 1.00 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 0 / 19 | 1.00 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 15-21 |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 0.98 | 26-29 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.90 | 6-10 |
| 112 Av. Morelos-Abraham González | 1 / 22 | 0.88 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.74 | 26-30 |
| 029 Reforma - Bucareli | 29 / 31 | 0.00 | 0.72 | 23-31 |
| 118 Liverpool-Dinamarca | 3 / 17 | 0.61 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (21/21) a 115 (0/21)
2. Llevar **11 bicis** de 029 (29/31) a 008 (0/15)
3. Llevar **6 bicis** de 048 (9/10) a 114 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2130 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.050 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.196 | 0.095 |
| Persistencia 0/1 | 0.196 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
