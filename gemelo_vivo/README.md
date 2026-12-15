# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 12:12 (hora de Ciudad de México).

## Último pronóstico: 15/12 12:12 a 13:12

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 22 | 1.00 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 27 | 1.00 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 1.00 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 0 / 31 | 1.00 | 0.00 | 0-3 |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.99 | 16-22 |
| 107-108 Tolsa-Balderas | 0 / 58 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 13 | 0.98 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 28 / 28 | 0.00 | 0.98 | 19-27 |
| 010 Reforma - Ramírez | 1 / 25 | 0.95 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 116 (22/22) a 041 (0/27)
2. Llevar **16 bicis** de 117 (28/28) a 010 (1/25)
3. Llevar **15 bicis** de 098 (25/29) a 107-108 (0/58)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2023 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
