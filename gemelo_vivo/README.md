# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 14:20 (hora de Ciudad de México).

## Último pronóstico: 15/12 14:20 a 15:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 1.00 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 24 | 0.99 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 0 / 31 | 0.98 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.98 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 13 | 0.95 | 0.01 | 0-5 |
| 116 Londres-Roma | 20 / 21 | 0.00 | 0.86 | 13-21 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.83 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 4 / 9 | 0.78 | 0.03 | 0-5 |
| 020 Reforma- Río Támesis | 2 / 18 | 0.77 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (20/21) a 010 (0/24)
2. Llevar **14 bicis** de 098 (26/29) a 041 (0/27)
3. Llevar **10 bicis** de 119 (18/28) a 003 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2032 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.048 |
| Sin resincronizar | 0.200 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
