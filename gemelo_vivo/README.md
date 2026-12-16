# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 12:11 (hora de Ciudad de México).

## Último pronóstico: 16/12 12:11 a 13:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 31 / 31 | 0.00 | 1.00 | 28-31 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 0.99 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 24 / 25 | 0.00 | 0.78 | 17-25 |
| 020 Reforma- Río Támesis | 1 / 16 | 0.77 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 1 / 19 | 0.75 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 28 / 30 | 0.00 | 0.74 | 23-30 |
| 048 Independencia - Azueta | 1 / 11 | 0.73 | 0.02 | 0-7 |
| 114 Lucerna-Abraham González | 16 / 20 | 0.00 | 0.69 | 15-20 |
| 118 Liverpool-Dinamarca | 16 / 18 | 0.00 | 0.54 | 10-18 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 098 (31/31) a 041 (0/26)
2. Llevar **12 bicis** de 114 (16/20) a 256 (0/20)
3. Llevar **9 bicis** de 115 (24/25) a 020 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2094 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
